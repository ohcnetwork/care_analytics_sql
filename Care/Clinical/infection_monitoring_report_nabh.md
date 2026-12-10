# Infection Monitoring Report 

> Healthcare-associated infection (HAI) incidents recorded through the infection questionnaire, with patient details

## Purpose

Each completed response to the infection questionnaire that has an infection type becomes one row showing when it was recorded, the infection type, report type, HAI status and the patient's name, gender and age.

## Parameters

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `start_date` | DATE | Optional. Include responses created on or after this date (IST) | `2026-04-01` |
| `end_date` | DATE | Optional. Include responses created on or before this date (IST) | `2026-04-30` |
| `infection_type` | TEXT | Optional. Exact match on the infection type answer | `CLABSI` |

---

## Query

```sql
WITH answers AS (
    SELECT qr.id AS response_id,
           rs->>'question_id' AS qid,
           STRING_AGG(v->>'value', ', ') AS val
    FROM emr_questionnaireresponse qr
    CROSS JOIN LATERAL jsonb_array_elements(qr.responses) AS rs
    CROSS JOIN LATERAL jsonb_array_elements(rs->'values') AS v
    WHERE qr.deleted = false
      AND qr.status = 'completed'
      AND qr.questionnaire_id = 248
    --   [[AND (qr.created_date AT TIME ZONE 'Asia/Kolkata')::date >= {{start_date}}]]
    --   [[AND (qr.created_date AT TIME ZONE 'Asia/Kolkata')::date <= {{end_date}}]]
    GROUP BY qr.id, rs->>'question_id'
),
incidents AS (
    SELECT response_id,
           MAX(val) FILTER (WHERE qid = '9cb30d1b-6e1b-4407-bd76-fc2a5f5419a1') AS hai_status,
           MAX(val) FILTER (WHERE qid = 'af3fa723-2d18-4a8f-b611-24b5a86087ab') AS infection_type,
           MAX(val) FILTER (WHERE qid = '39ebcc81-c4f5-4b2b-bbb3-f9b5e79a5137') AS report_type,
           MAX(val) FILTER (WHERE qid = 'a539228e-27d2-459d-8d9f-f65f421cde80') AS reported_datetime,
           MAX(val) FILTER (WHERE qid = 'fe97eacf-6a5c-4176-b876-9ceb319d8252') AS reported_by
    FROM answers
    GROUP BY response_id
)
SELECT qr.created_date AT TIME ZONE 'Asia/Kolkata'     AS response_created_at_ist,
       i.infection_type,
       i.report_type,
       i.hai_status,
       p.name                                          AS patient_name,
       p.gender,
       COALESCE(DATE_PART('year', AGE(p.date_of_birth))::int,
                EXTRACT(year FROM now())::int - p.year_of_birth) AS age
FROM incidents i
JOIN emr_questionnaireresponse qr ON qr.id = i.response_id
JOIN emr_patient p                ON p.id = qr.patient_id AND p.deleted = false
LEFT JOIN users_user u            ON u.id = qr.created_by_id
WHERE i.infection_type IS NOT NULL
--   [[AND i.infection_type = {{infection_type}}]]
ORDER BY qr.created_date DESC;
```


## Notes

- **Hardcoded values:**
  - `qr.questionnaire_id = 248` — the infection questionnaire. Update it if the questionnaire is recreated or differs per deployment.
  - The `question_id` UUIDs map to questions in that questionnaire: `9cb30d1b-…` HAI status, `af3fa723-…` infection type, `39ebcc81-…` report type, `a539228e-…` reported date/time, `fe97eacf-…` reported by. Update them if the questionnaire is changed.
- Multi-valued answers are combined into one comma-separated string per question.
- Responses without an infection type are excluded.
- Date filters use the response creation date in `Asia/Kolkata`.
- Age uses `year_of_birth` only when `date_of_birth` is null.

*Last updated: 2026-12-10*
