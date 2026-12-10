# Report on Medical Implants and Its Procedures 

> Patients who received a medical implant, with implant details and the associated procedure, from the implant questionnaire responses

## Purpose

Each completed response to the implant questionnaire becomes one row showing the patient, who recorded it, the implant details (type, identifier, batch, serial number) and the associated procedure (surgeon, date, procedure, anesthesia, post-op diagnosis). Responses with none of the four implant fields filled in are excluded.

## Parameters

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `start_date` | DATE | Optional. Include responses created on or after this date (IST) | `2026-04-01` |
| `end_date` | DATE | Optional. Include responses created on or before this date (IST) | `2026-04-30` |
| `implant_type` | TEXT | Optional. Case-insensitive partial match on implant type | `stent` |

---

## Query

```sql
SELECT p.name                                             AS patient_name,
       p.gender,
       COALESCE(DATE_PART('year', AGE(p.date_of_birth))::int,
                EXTRACT(year FROM now())::int - p.year_of_birth) AS age,
       TRIM(CONCAT_WS(' ', u.first_name, u.last_name))    AS recorded_by,

       -- implant details
       MAX(rs->'values'->0->>'value') FILTER (WHERE rs->>'question_id' = '2cdda318-1246-4011-add2-065615e24644') AS implant_type,
       MAX(rs->'values'->0->>'value') FILTER (WHERE rs->>'question_id' = 'ef96ce6f-8083-4a18-97e2-8a32c00d8942') AS implant_identifier,
       MAX(rs->'values'->0->>'value') FILTER (WHERE rs->>'question_id' = 'b6f7b38a-c6c3-4328-838e-dab857513d53') AS batch_number,
       MAX(rs->'values'->0->>'value') FILTER (WHERE rs->>'question_id' = '1e83d2fc-14af-40ca-b45c-30d98115c2c0') AS serial_number,

       -- associated procedure details
       MAX(rs->'values'->0->>'value') FILTER (WHERE rs->>'question_id' = '22fa45fe-f5b0-4bef-8179-a26117f6808d') AS surgeon,
       MAX(rs->'values'->0->>'value') FILTER (WHERE rs->>'question_id' = '3aed8540-9f01-49f2-bd1b-7faef4dc787c') AS date_of_procedure,
       MAX(rs->'values'->0->>'value') FILTER (WHERE rs->>'question_id' = '940e0401-a2ab-44a5-9d18-696997af79a2') AS procedure_done,
       MAX(rs->'values'->0->>'value') FILTER (WHERE rs->>'question_id' = 'b2f7222e-5e7b-4948-b38e-a664ddc40db7') AS anesthesia_type,
       MAX(rs->'values'->0->>'value') FILTER (WHERE rs->>'question_id' = '36ec5346-c9f9-40c5-80e0-ad6434336e35') AS post_op_diagnosis
FROM emr_questionnaireresponse qr
JOIN emr_patient p     ON p.id = qr.patient_id AND p.deleted = false
LEFT JOIN users_user u ON u.id = qr.created_by_id
CROSS JOIN LATERAL jsonb_array_elements(qr.responses) AS rs
WHERE qr.deleted = false
  AND qr.status = 'completed'
  AND qr.questionnaire_id = 241
--   [[AND (qr.created_date AT TIME ZONE 'Asia/Kolkata')::date >= {{start_date}}]]
--   [[AND (qr.created_date AT TIME ZONE 'Asia/Kolkata')::date <= {{end_date}}]]
GROUP BY qr.id, qr.created_date, p.name, p.gender, p.date_of_birth, p.year_of_birth, u.first_name, u.last_name
HAVING COUNT(*) FILTER (
         WHERE rs->>'question_id' IN ('2cdda318-1246-4011-add2-065615e24644',
                                      'ef96ce6f-8083-4a18-97e2-8a32c00d8942',
                                      'b6f7b38a-c6c3-4328-838e-dab857513d53',
                                      '1e83d2fc-14af-40ca-b45c-30d98115c2c0')
           AND COALESCE(rs->'values'->0->>'value', '') <> ''
       ) > 0
--   [[AND MAX(rs->'values'->0->>'value') FILTER (WHERE rs->>'question_id' = '2cdda318-1246-4011-add2-065615e24644') ILIKE '%' || {{implant_type}} || '%']]
ORDER BY qr.created_date DESC;
```

## Notes

- **Hardcoded values:**
  - `qr.questionnaire_id = 241` — the implant questionnaire. Update it if the questionnaire is recreated or differs per deployment.
  - The `question_id` UUIDs map to the implant and procedure questions in that questionnaire: `2cdda318-…` implant type, `ef96ce6f-…` implant identifier, `b6f7b38a-…` batch number, `1e83d2fc-…` serial number, `22fa45fe-…` surgeon, `3aed8540-…` date of procedure, `940e0401-…` procedure done, `b2f7222e-…` anesthesia type, `36ec5346-…` post-op diagnosis. Update them if the questionnaire is changed.
- One row per completed questionnaire response; answers are pivoted from the `responses` JSON using the first value of each question.
- The `HAVING` clause drops responses where implant type, identifier, batch and serial number are all empty.
- `date_of_procedure` is the raw answer text, not a cast date.
- Date filters use the response creation date in `Asia/Kolkata`. The `implant_type` filter is applied after pivoting, as a case-insensitive contains match.
- Age uses `year_of_birth` only when `date_of_birth` is null.

*Last updated: 2026-12-10*
