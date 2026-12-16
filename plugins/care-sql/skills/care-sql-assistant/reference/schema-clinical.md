# §7.1–7.4 Table Schemas — Clinical

Standard audit columns (`id`, `external_id`, `created_date`, `modified_date`, `deleted`, `created_by_id`/`updated_by_id`, `history`/`meta`) are on every table and not repeated. Many tables also carry a `tags` int4[] — see "Generic tags column" in `patterns.md`.

### 7.1 Patients and identifiers

**emr_patient**: `name, gender (male/female/other/unknown), date_of_birth (nullable), year_of_birth (used when exact DOB unknown), phone_number, address, pincode, blood_group, instance_tags (array), instance_identifiers (jsonb), facility_identifiers (jsonb, per facility), facility_tags (jsonb, per facility), geo_organization_id → emr_organization, deceased_datetime`. There is **no `age` column** (the app computes it) — derive from `COALESCE(date_of_birth, MAKE_DATE(year_of_birth, 1, 1))`. Don't use `organization_cache` for geography (it mixes in membership-row IDs) — climb `geo_organization_id → parent_cache` (§8, `patterns.md`). No `facility_id` — scope via `emr_encounter.facility_id`, `emr_patientidentifier.facility_id`, or `emr_patientorganization`/`facility_tags`. "Live/active/alive" = `deceased_datetime IS NULL` in addition to `deleted = false` (independent flags — never assume one implies the other).

**emr_patientidentifier**: `value` (shown to users), `config_id → emr_patientidentifierconfig`, `patient_id`, `facility_id`.
**emr_patientidentifierconfig**: `config` (jsonb: display/system/use), `status (active/inactive/draft)`, `facility_id` — name is `config->>'display'`.
**emr_patientuser** (volunteers etc.): `patient_id, user_id, role_id → security_rolemodel`.

### 7.2 Clinical records

**emr_condition** (diagnoses/symptoms/chronic conditions, split by `category`): `code (jsonb), clinical_status, verification_status, category, severity, body_site (jsonb), onset (jsonb), abatement (jsonb, mirrors onset), recorded_date, note, patient_id, encounter_id`.
`category`: `encounter_diagnosis`=diagnosis, `problem_list_item`=symptom, `chronic_condition`=chronic — always filter, or these mix together. Coded jsonb → use `code->>'display'`, not `code->>'text'` (that key isn't populated and returns NULL). Check the shape with `SELECT code FROM emr_condition LIMIT 5;` if unsure.
```sql
-- Latest diagnosis per patient, last 60d
WITH latest_diagnosis AS (
    SELECT DISTINCT ON (patient_id) patient_id, code->>'display' AS diagnosis_name, recorded_date
    FROM emr_condition WHERE deleted = false AND verification_status != 'entered_in_error' AND category = 'encounter_diagnosis'
      AND recorded_date >= NOW() - INTERVAL '60 days' AND recorded_date <= NOW()
    ORDER BY patient_id, recorded_date DESC)
SELECT diagnosis_name, COUNT(*) AS patient_count FROM latest_diagnosis GROUP BY diagnosis_name ORDER BY patient_count DESC;

-- Diagnosis count per patient, last 60d (NOT the same request as above — see SKILL.md §1 grain vs. metric)
SELECT emr_patient.name AS patient_name, COUNT(*) AS diagnosis_count
FROM emr_condition JOIN emr_patient ON emr_patient.id = emr_condition.patient_id AND emr_patient.deleted = false
WHERE emr_condition.deleted = false AND emr_condition.verification_status != 'entered_in_error' AND emr_condition.category = 'encounter_diagnosis'
  AND emr_condition.recorded_date >= NOW() - INTERVAL '60 days' AND emr_condition.recorded_date <= NOW()
GROUP BY emr_patient.id, emr_patient.name ORDER BY diagnosis_count DESC;
```

**emr_encounter**: `status (planned/in_progress/on_hold/discharged/completed/cancelled/discontinued/entered_in_error/unknown — note underscore, not hyphen), encounter_class (imp=inpatient, amb=outpatient, emer=emergency, hh=home health, obsenc=observation, vr=virtual), priority, period (jsonb: period->>'start'/'end'), status_history (jsonb: status_history->'history', array of {"status":..., "moved_at":...}), hospitalization (jsonb, FHIR-style), care_team (jsonb array of {"role":{...,"display":...},"user_id":...} — see "Resolving people" in `patterns.md`), patient_id, appointment_id → emr_tokenbooking (nullable), current_location_id → emr_facilitylocation (nullable; use emr_facilitylocationencounter for full history), facility_id`.
"Closed" encounter (as the app defines it) = `status IN ('completed','cancelled','entered_in_error','discontinued')`; "open/active" = everything else.
Link to appointment: `appointment_id = emr_tokenbooking.id` (or reverse `associated_encounter_id`) — never guess by matching dates; both sides nullable.
Discharged: `discharged` is a real `status`, but a discharged encounter often moves on to `completed`, so for "ever discharged" use `encounter_class='imp'` AND `status_history->'history' @> '[{"status":"discharged"}]'::jsonb`. **Discharge date/time = `period->>'end'`** (the encounter end datetime) — never the `moved_at` in `status_history`, which is only when the status was changed in the app. It is text inside JSON, so add `period->>'end' IS NOT NULL` and convert it the way the production queries do: `(period->>'end')::timestamp AT TIME ZONE 'UTC' AT TIME ZONE 'Asia/Kolkata'`.

**emr_observation** (vitals/labs): `status (final/amended/entered_in_error), category (jsonb — see warning), main_code (jsonb, LOINC), value_type, value (jsonb), component (jsonb), reference_range (jsonb), interpretation (jsonb, e.g. high/low/normal — use this, not interpretation_old which is legacy varchar), observation_definition_id → emr_observationdefinition, effective_datetime, patient_id, encounter_id, questionnaire_response_id, diagnostic_report_id`. Vitals from forms also land here as coded observations (e.g. LOINC 8480-6 = systolic BP). Use `status != 'entered_in_error'` (not `='final'` — that drops `amended` corrections).
`category` is a JSONB column holding either a plain string (`"vital_signs"`) or an empty object `{}` when no category was set (confirmed on a real deployment: the `object` rows were all `{}`). Unwrap with `CASE WHEN jsonb_typeof(category) = 'string' THEN category #>> '{}' END` (NULL when unset). Never use `category->>'display'` or `category->>'code'` (NULL for strings, and `{}` has no keys), and don't use `category #>> '{}'` alone (returns the text `{}` for unset rows). Known values: `vital_signs, laboratory, imaging, social_history, activity, procedure, survey, exam, therapy`. Different type from `emr_condition.category` (varchar).

**emr_allergyintolerance**: `clinical_status, verification_status, category, criticality, code (jsonb), recorded_date, patient_id, encounter_id`.
**emr_consent**: `status, category, date, decision, encounter_id` (no direct `patient_id`).
**emr_notethread**/**emr_notemessage** (free text, not questionnaires): `title, patient_id, encounter_id` / `message, thread_id, created_by_id`.

### 7.3 Questionnaires

**emr_questionnaire**: `title, slug, status (active/draft/retired), subject_type (patient/encounter), questions (jsonb)`.
**emr_questionnaireresponse**: `questionnaire_id, patient_id, encounter_id, responses (jsonb), status (completed/entered_in_error)` — always filter `status != 'entered_in_error'`.
**emr_valueset** (answer lists): `slug, name, status, compose (jsonb)` — `SELECT compose FROM emr_valueset WHERE slug = '<answer_value_set>'` for value-set questions.
Questionnaire answer workflow and discovery queries: `discovery.md`.

### 7.4 Diagnostics and orders

**emr_servicerequest** (lab/imaging/procedure orders): `title, category (laboratory/imaging/surgical_procedure/counselling), status (active/completed/on_hold/revoked/entered_in_error), intent, priority, do_not_perform (bool), code (jsonb), occurance, patient_id, encounter_id, facility_id, healthcare_service_id, requester_id → users_user`. Count by `category`; exclude `entered_in_error`, `revoked`, normally `do_not_perform=true`.
**emr_diagnosticreport**: `status (registered/preliminary/final), category (jsonb), code (jsonb), conclusion, patient_id, encounter_id, facility_id, service_request_id`. "Completed" = `status='final'`; one report per service request.
**emr_specimen**: `accession_identifier, status (available/draft/unsatisfactory/unavailable/entered_in_error), specimen_type (jsonb), received_time, patient_id, encounter_id, service_request_id`.
**emr_activitydefinition** (orderable test definitions): `slug, title, status, kind, code (jsonb), charge_item_definitions (array), facility_id` — `emr_servicerequest.activity_definition_id` joins here for the canonical name.
