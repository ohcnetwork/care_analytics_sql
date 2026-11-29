
# Active IP Patients Bed Occupancy Report - SSMM

> Live list of in-patients currently occupying a bed, with their bed, ward, floor and care team

## Purpose

Point-in-time bed census for SSMM: who is in which bed right now, where that bed is (ward/floor), and which staff are on each patient's care team. Used by nursing/front office for ward rounds and patient lookup by SSMM ID.

## Parameters

No paramters.

---

## Query

```sql
WITH occupied_beds AS (
    SELECT
        emr_patient.name AS patient_name,
        emr_patient.address,
        pi.value AS ssmm_id,
        fl.name AS bed_name,
        parent_loc.name AS ward_name,
        COALESCE(grandparent_loc.name, parent_loc.name) AS floor,
        emr_encounter.id AS encounter_id,
        emr_encounter.care_team
    FROM emr_facilitylocation fl
    LEFT JOIN emr_facilitylocation parent_loc ON fl.parent_id = parent_loc.id
    LEFT JOIN emr_facilitylocation grandparent_loc ON parent_loc.parent_id = grandparent_loc.id
    JOIN emr_encounter ON fl.current_encounter_id = emr_encounter.id
    JOIN emr_patient ON emr_encounter.patient_id = emr_patient.id
    LEFT JOIN emr_patientidentifier pi ON emr_patient.id = pi.patient_id AND pi.config_id = 21
    WHERE fl.deleted = FALSE
      AND fl.status = 'active'
      AND fl.form = 'bd'
      AND fl.current_encounter_id IS NOT NULL
      AND fl.root_location_id != 300
      AND emr_encounter.encounter_class = 'imp'
      AND fl.parent_id NOT IN (19, 44)
      AND emr_encounter.deleted = FALSE
      
),

care_team_info AS (
    SELECT
        occupied_beds.encounter_id,
        STRING_AGG(ct_elem -> 'role' ->> 'display', ', ' ORDER BY ct_elem -> 'role' ->> 'display') AS care_team_roles,
        STRING_AGG(TRIM(u.first_name || ' ' || COALESCE(u.last_name, '')), ', ' ORDER BY u.first_name) AS care_team_users
    FROM occupied_beds
    CROSS JOIN LATERAL jsonb_array_elements(occupied_beds.care_team) AS ct_elem
    LEFT JOIN users_user u ON (ct_elem ->> 'user_id')::int = u.id
    WHERE jsonb_typeof(occupied_beds.care_team) = 'array'
    GROUP BY occupied_beds.encounter_id
)

SELECT
    ob.patient_name,
    ob.address,
    ob.ssmm_id,
    ob.bed_name,
    ob.ward_name,
    ob.floor,
    cti.care_team_roles AS care_team,
    cti.care_team_users AS doctor_names
FROM occupied_beds ob
LEFT JOIN care_team_info cti ON ob.encounter_id = cti.encounter_id
ORDER BY patient_name;
```


## Notes

- **Live snapshot, no date filter:** occupancy comes from `emr_facilitylocation.current_encounter_id`, so the report always shows the current state. Encounter status isn't checked; it relies on the bed being released on discharge.
- **Beds included:** active, non-deleted beds (`form = 'bd'`) holding a non-deleted IP (`encounter_class = 'imp'`) encounter.
- **Hardcoded exclusions/IDs:**
  - `root_location_id != 300` excludes fake beds.
  - `parent_id NOT IN (19, 44)` excludes beds under two specific SSMM wards/rooms.
  - `pi.config_id = 21` is the SSMM ID identifier.
  - Update these if the locations or identifier config change.
- **`care_team` and `doctor_names` don't line up:** roles are sorted by role name and users by first name, so the nth role isn't necessarily the nth person.
- `doctor_names` lists **all** care-team members, not just doctors. Members whose `users_user` row can't be found are skipped.
- Patients with an empty or non-array `care_team` still appear, with `NULL` care-team columns.

*Last updated: 2026-11-29*
