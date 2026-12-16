# §8 Common Query Patterns

Reusable join patterns. Examples are illustrations — add facility/date filters before reuse (SKILL.md §4 expensive-query triggers).

**Generic `tags` column**: many tables carry a `tags` int4[] of `emr_tagconfig.id`, not just `emr_patient.instance_tags` — including `emr_account`, `emr_activitydefinition`, `emr_chargeitem`, `emr_chargeitemdefinition`, `emr_deliveryorder`, `emr_dispenseorder`, `emr_encounter`, `emr_facilitylocation`, `emr_medicationrequestprescription`, `emr_requestorder`, `emr_servicerequest`, `emr_tokenbooking`, and possibly others (check `information_schema` for the full list on a given table). "Report on X's tags" = show resolved names, not just `tags IS NOT NULL`:
```sql
SELECT emr_account.id, emr_account.name, array_agg(emr_tagconfig.display) AS tag_names
FROM emr_account
LEFT JOIN LATERAL unnest(emr_account.tags) AS tag_id ON true
LEFT JOIN emr_tagconfig ON emr_tagconfig.id = tag_id AND emr_tagconfig.deleted = false
WHERE emr_account.deleted = false GROUP BY emr_account.id, emr_account.name;
```
To filter by a named tag, first discover its `emr_tagconfig.id`, then `<tag_id> = ANY(table.tags)`.

**Patient with identifier** (always filter `config_id`):
```sql
LEFT JOIN emr_patientidentifier ON emr_patient.id = emr_patientidentifier.patient_id
    AND emr_patientidentifier.deleted = false AND emr_patientidentifier.config_id = <confirmed_id>
-- Display: emr_patientidentifier.value AS patient_id
```

**Patient's child tag under a parent** (zone/area) — correlated subquery, expensive if unfiltered (filter patients by facility/date first):
```sql
COALESCE((SELECT emr_tagconfig.display FROM unnest(emr_patient.instance_tags) AS tag_id
     JOIN emr_tagconfig ON emr_tagconfig.id = tag_id AND emr_tagconfig.deleted = false
     WHERE emr_tagconfig.parent_id = <confirmed_parent_id> LIMIT 1), 'unassigned') AS zone
```

**Latest record per entity**: `SELECT DISTINCT ON (x_id) ... ORDER BY x_id, created_date DESC`.

**Bed occupancy (live)** — reliable check is `current_encounter_id IS NOT NULL`, not `system_availability_status` (see §7.8 in `schema-ops.md`) and no `encounter_class` restriction unless inpatients-only is explicitly asked.

Ward vs floor: in a typical deployment the bed's direct parent is the **ward** and the grandparent is the **floor** (floor → ward → bed). So "ward-wise" = group by `parent_loc.name`, "floor-wise" = group by `grandparent_loc.name` — never `COALESCE(grandparent, parent)` as "ward", that returns floors. The levels can differ per deployment (e.g. a room between bed and ward), so before the final query show the user one sample (`SELECT DISTINCT parent_loc.name, grandparent_loc.name` for a few beds, §6 in `discovery.md`) and confirm which level they call a ward. **Do not** use `parent_cache` / `form = 'wa'` — on a real deployment it matched no ward for any bed. Beds, parent and grandparent are the same table in three roles, so role aliases are allowed here (SKILL.md rule 5):
```sql
SELECT parent_loc.name AS ward,
       grandparent_loc.name AS floor,
       COUNT(DISTINCT bed.id) AS total_beds,
       COUNT(DISTINCT bed.id) FILTER (WHERE bed.current_encounter_id IS NOT NULL) AS occupied_beds
FROM emr_facilitylocation bed
LEFT JOIN emr_facilitylocation parent_loc ON parent_loc.id = bed.parent_id AND parent_loc.deleted = false
LEFT JOIN emr_facilitylocation grandparent_loc ON grandparent_loc.id = parent_loc.parent_id AND grandparent_loc.deleted = false
WHERE bed.deleted = false AND bed.status = 'active' AND bed.form = 'bd'
  AND bed.facility_id = <facility_id>
GROUP BY parent_loc.name, grandparent_loc.name
ORDER BY floor, ward;
```
Output only the level(s) the user asked for (drop the `floor` column and its `GROUP BY`/`ORDER BY` for ward-only; group by `grandparent_loc.name` alone for floor-wise). For a per-patient list instead of counts, drop the `GROUP BY`/aggregates and join `emr_encounter`/`emr_patient` on `bed.current_encounter_id`, filtering `bed.current_encounter_id IS NOT NULL`. For a plain bed list with no ward/floor breakdown, drop the `grandparent_loc` join.
For occupancy *history*, join `emr_facilitylocationencounter → emr_facilitylocation` (`form='bd'`, `status='active'`) instead — a separate audit log, not a live-check substitute.

**Resolving people** (practitioner, care team, requester, prescriber, assigned staff): always `TRIM(users_user.first_name || ' ' || users_user.last_name)` (no COALESCE, `last_name` is `blank=True` but never NULL). Two shapes:
- Single `*_id` FK (e.g. `emr_schedulableresource.user_id`, `emr_servicerequest.requester_id`, `emr_medicationrequestprescription.prescribed_by_id`, `emr_resourcerequest.assigned_to_id`, `emr_tokenbooking.booked_by_id`) → plain `LEFT JOIN users_user ON ... = users_user.id AND users_user.deleted = false`.
- JSONB array (only `emr_encounter.care_team`, shaped `{"role":{...,"display":...},"user_id":...}`) → unnest via `jsonb_array_elements`, join `users_user.id = (element->>'user_id')::int`, `string_agg(DISTINCT ...)` for one row per patient/encounter.

```sql
-- Practitioner for an appointment (single FK)
JOIN emr_tokenslot ON emr_tokenbooking.token_slot_id = emr_tokenslot.id AND emr_tokenslot.deleted = false
JOIN emr_schedulableresource ON emr_tokenslot.resource_id = emr_schedulableresource.id AND emr_schedulableresource.deleted = false
LEFT JOIN users_user ON emr_schedulableresource.user_id = users_user.id AND users_user.deleted = false
-- TRIM(users_user.first_name || ' ' || users_user.last_name) AS practitioner

-- Care team for an encounter (JSONB array) — use care_team; care_team_users is a separate, non-authoritative field. Narrow by facility/date first (LATERAL over JSONB, expensive on all encounters).
SELECT emr_encounter.id AS encounter_id,
       string_agg(DISTINCT ct_elem -> 'role' ->> 'display', ', ') AS care_team_roles,
       string_agg(DISTINCT TRIM(users_user.first_name || ' ' || users_user.last_name), ', ') AS care_team_members
FROM emr_encounter
CROSS JOIN LATERAL jsonb_array_elements(CASE WHEN jsonb_typeof(emr_encounter.care_team) = 'array' THEN emr_encounter.care_team ELSE '[]'::jsonb END) AS ct_elem
LEFT JOIN users_user ON users_user.id = (ct_elem ->> 'user_id')::int AND users_user.deleted = false
WHERE emr_encounter.deleted = false AND emr_encounter.facility_id = <facility_id> AND emr_encounter.created_date >= NOW() - INTERVAL '30 days' AND emr_encounter.created_date <= NOW()
GROUP BY emr_encounter.id;
```

**Department of a practitioner** — no department column on the user, chain through org membership (a user can belong to multiple depts, so one appointment can appear under several):
```sql
JOIN emr_facilityorganizationuser ON emr_facilityorganizationuser.user_id = emr_schedulableresource.user_id AND emr_facilityorganizationuser.deleted = false
JOIN emr_facilityorganization ON emr_facilityorganizationuser.organization_id = emr_facilityorganization.id
    AND emr_facilityorganization.deleted = false AND emr_facilityorganization.org_type = 'dept'
-- emr_facilityorganization.name AS department
```
(Department of an *encounter* is different — use `emr_encounterorganization` directly.)

**District from a facility**: `facility_facility.geo_organization_id → emr_organization`, then `district.id = ANY(geo.parent_cache) AND district.level_cache = 1` — INNER JOINs throughout (LEFT inflates counts).

**District from a patient** — same idea via `emr_patient.geo_organization_id`, which points to the most specific org (often a ward), never join it directly to a district-filtered org, always climb `parent_cache`:
```sql
INNER JOIN emr_organization AS patient_org ON patient_org.id = emr_patient.geo_organization_id AND patient_org.deleted = false
INNER JOIN emr_organization AS district_org ON district_org.id = ANY(patient_org.parent_cache)
   AND district_org.level_cache = 1 AND district_org.deleted = false
-- district_org.name AS district_name
```
`org_type='govt'` alone is not the district — `govt` orgs exist at every level, so without `level_cache=1` + the `parent_cache` climb this silently under-counts. That filter is only for discovering district *names*, not for joining up to one.

**User counts by district/department**: `emr_facilityorganizationuser → emr_facilityorganization` (name ILIKE) `→ users_user` (`is_active=TRUE`).

**Metabase optional date filter**: append `[[AND {{date_filter}}]]`, state which column it maps to.

**Encounter + appointment + charge item** ("corresponding" ⇒ INNER JOIN; shows the appointment's own fee, not encounter-level charges — confirm which one is meant, §7.6 in `schema-ops.md`):
```sql
SELECT emr_patient.name AS patient_name, emr_encounter.status AS encounter_status, emr_tokenbooking.status AS appointment_status,
       emr_chargeitem.status AS charge_item_status, emr_chargeitem.total_price, emr_encounter.created_date
FROM emr_encounter
JOIN emr_patient ON emr_patient.id = emr_encounter.patient_id AND emr_patient.deleted = false
JOIN emr_tokenbooking ON emr_tokenbooking.id = emr_encounter.appointment_id AND emr_tokenbooking.deleted = false
JOIN emr_chargeitem ON emr_chargeitem.id = emr_tokenbooking.charge_item_id AND emr_chargeitem.deleted = false
WHERE emr_encounter.deleted = false AND emr_encounter.created_date >= NOW() - INTERVAL '60 days' AND emr_encounter.created_date <= NOW()
ORDER BY emr_encounter.created_date DESC;
```
For encounter-level charges instead (labs/meds/bed — can be many), join `emr_chargeitem.encounter_id = emr_encounter.id` directly (one row per charge item, not per encounter).
