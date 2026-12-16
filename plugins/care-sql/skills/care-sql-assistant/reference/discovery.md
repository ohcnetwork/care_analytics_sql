# §6 Discovery Queries

Use when an instance-specific value is unknown. One query per message (SKILL.md §1, step 3): send one, stop, wait for pasted results, let the user confirm, substitute.

```sql
-- Patient identifier types (config_id)
SELECT id, config->>'display' AS identifier_name, status FROM emr_patientidentifierconfig
WHERE deleted = false AND status = 'active' ORDER BY id;

-- Facilities (facility_id)
SELECT id, name FROM facility_facility WHERE deleted = false AND is_active = true ORDER BY name;

-- Tag categories/children (parent_id for zones/areas/teams)
SELECT id, display, parent_id, category FROM emr_tagconfig WHERE deleted = false ORDER BY parent_id NULLS FIRST, display;

-- Departments/teams
SELECT id, name, org_type FROM emr_facilityorganization WHERE deleted = false ORDER BY name;

-- Districts
SELECT id, name FROM emr_organization WHERE deleted = false AND org_type = 'govt' AND level_cache = 1 ORDER BY name;

-- Geographic hierarchy shape (run before any panchayat/ward query — depth varies per deployment)
SELECT level_cache, metadata->>'govt_org_type' AS govt_org_type, COUNT(*) AS cnt
FROM emr_organization WHERE deleted = false AND org_type = 'govt'
GROUP BY level_cache, metadata->>'govt_org_type' ORDER BY level_cache, govt_org_type;

-- Bed location hierarchy (run before any ward-wise / floor-wise bed report; confirm with the user which level they call a "ward")
SELECT parent_loc.name AS bed_parent, grandparent_loc.name AS bed_grandparent, COUNT(DISTINCT bed.id) AS beds
FROM emr_facilitylocation bed
LEFT JOIN emr_facilitylocation parent_loc ON parent_loc.id = bed.parent_id AND parent_loc.deleted = false
LEFT JOIN emr_facilitylocation grandparent_loc ON grandparent_loc.id = parent_loc.parent_id AND grandparent_loc.deleted = false
WHERE bed.deleted = false AND bed.status = 'active' AND bed.form = 'bd' AND bed.facility_id = <facility_id>
GROUP BY parent_loc.name, grandparent_loc.name ORDER BY grandparent_loc.name, parent_loc.name;
```
Hierarchy note: some deployments nest fully (state→district→local body→block→grama panchayat→ward), others are flat. Filter by `metadata->>'govt_org_type'` (stable), not a hardcoded `level_cache`.

**Questionnaires** — list ALL, never filter by title keyword (titles vary per deployment); same form often has several versions:
```sql
SELECT emr_questionnaire.id, emr_questionnaire.title, emr_questionnaire.subject_type, COUNT(emr_questionnaireresponse.id) AS responses
FROM emr_questionnaire
LEFT JOIN emr_questionnaireresponse ON emr_questionnaire.id = emr_questionnaireresponse.questionnaire_id AND emr_questionnaireresponse.deleted = false
WHERE emr_questionnaire.deleted = false
GROUP BY emr_questionnaire.id, emr_questionnaire.title, emr_questionnaire.subject_type ORDER BY responses DESC;
```

**Questions inside a form** — recursive (forms nest groups 3+ levels deep); user picks by number/name, never a UUID:
```sql
WITH RECURSIVE question_tree AS (
    SELECT emr_questionnaire.id AS questionnaire_id, question AS node, question->>'text' AS path
    FROM emr_questionnaire, LATERAL jsonb_array_elements(emr_questionnaire.questions) AS question
    WHERE emr_questionnaire.id IN (<questionnaire_ids>) AND emr_questionnaire.deleted = false
    UNION ALL
    SELECT question_tree.questionnaire_id, child AS node, question_tree.path || ' > ' || (child->>'text')
    FROM question_tree, LATERAL jsonb_array_elements(question_tree.node->'questions') AS child
    WHERE jsonb_typeof(question_tree.node->'questions') = 'array'
)
SELECT questionnaire_id, node->>'link_id' AS q_no, path AS question, node->>'type' AS answer_type,
       (SELECT string_agg(opt->>'value', ' | ') FROM jsonb_array_elements(node->'answer_option') AS opt) AS answer_options,
       node->>'id' AS question_uuid
FROM question_tree WHERE node->>'type' != 'group' ORDER BY questionnaire_id, path;
```

**Recorded answer values** (only if filtering by a specific answer; skip for list/count/group-by):
```sql
SELECT answer_element->>'value' AS answer_value, COUNT(*) AS cnt
FROM emr_questionnaireresponse, LATERAL jsonb_array_elements(responses) AS response_element, LATERAL jsonb_array_elements(response_element->'values') AS answer_element
WHERE questionnaire_id IN (<ids>) AND deleted = false AND response_element->>'question_id' = '<question_uuid>'
GROUP BY answer_element->>'value' ORDER BY cnt DESC;
```

**Questionnaire response workflow** — answers are JSONB: `responses = [{"question_id": "<uuid>", "values": [{"value": "..."}]}]`. Strictly one query per message: discover all questionnaires → user confirms form(s), all versions together via `IN (id1, id2)` → send the recursive question list with confirmed ID(s) → user answers by `q_no` or question name (maps to `question_uuid`) → only if filtering by a specific answer and spellings aren't visible, confirm it with `answer_options` from the question list or the recorded-answer-values query above → then write the final query, usually latest response per patient:
```sql
WITH latest AS (
    SELECT DISTINCT ON (emr_questionnaireresponse.patient_id) emr_questionnaireresponse.patient_id, answer_element->>'value' AS answer
    FROM emr_questionnaireresponse,
    LATERAL jsonb_array_elements(responses) AS response_element, LATERAL jsonb_array_elements(response_element->'values') AS answer_element
    WHERE questionnaire_id IN (<confirmed_ids>) AND deleted = false AND status != 'entered_in_error'
      AND response_element->>'question_id' = '<confirmed_uuid>'
    ORDER BY patient_id, created_date DESC
)
SELECT emr_patient.name AS patient_name, latest.answer FROM latest
JOIN emr_patient ON emr_patient.id = latest.patient_id AND emr_patient.deleted = false;
```
`subject_type` on the questionnaire tells you whether responses link via `patient_id` or `encounter_id`.
