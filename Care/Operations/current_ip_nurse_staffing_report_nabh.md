# Current IP Nurse Staffing Report - NABH

> Current in-patient load per unit against the nurses active in the current shift, with the nurse shortfall

## Purpose

For the shift running right now, it counts the in-patients currently occupying a bed in each unit, the nurses who have recorded the selected nursing form for those patients during the shift, and how many more nurses are needed to keep a 1:3 nurse-to-patient ratio. A `TOTAL` row summarises all units.

## Parameters

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `form_id` | INTEGER | Required. ID of the nursing questionnaire whose responses identify nurses on duty | `123` |

---

## Query

```sql
WITH cur AS (
    SELECT CASE WHEN EXTRACT(hour FROM t) >= 21 THEN '3-Night'
                WHEN EXTRACT(hour FROM t) >= 14 THEN '2-Evening'
                WHEN EXTRACT(hour FROM t) >= 7  THEN '1-Morning'
                ELSE '3-Night' END AS shift,
           (CASE WHEN EXTRACT(hour FROM t) >= 21 THEN t::date + interval '21 hours'
                 WHEN EXTRACT(hour FROM t) >= 14 THEN t::date + interval '14 hours'
                 WHEN EXTRACT(hour FROM t) >= 7  THEN t::date + interval '7 hours'
                 ELSE t::date - interval '1 day' + interval '21 hours' END)
               AT TIME ZONE 'Asia/Kolkata' AS ws
    FROM (SELECT now() AT TIME ZONE 'Asia/Kolkata' AS t) x
),
cur_patients AS (
    SELECT DISTINCT fle.encounter_id, COALESCE(u.name, 'Unassigned') AS unit
    FROM emr_facilitylocationencounter fle
    JOIN emr_facilitylocation b ON b.id = fle.location_id AND b.form = 'bd' AND b.deleted = false
    LEFT JOIN emr_facilitylocation u ON u.id = b.parent_id
    JOIN emr_encounter en ON en.id = fle.encounter_id AND en.deleted = false AND en.encounter_class = 'imp'
    WHERE fle.deleted = false
      AND fle.status = 'active'
      AND fle.start_datetime <= now()
      AND (fle.end_datetime IS NULL OR fle.end_datetime > now())
),
form_entries AS (
    SELECT qr.encounter_id, qr.created_by_id
    FROM emr_questionnaireresponse qr
    JOIN users_user n ON n.id = qr.created_by_id AND n.user_type = 'nurse' AND n.deleted = false
    CROSS JOIN cur
    WHERE qr.deleted = false
      AND qr.questionnaire_id = {{form_id}}
      AND qr.created_date >= cur.ws
)
SELECT cur.shift                                                    AS current_shift,
       COALESCE(cp.unit, 'TOTAL')                                   AS unit,
       COUNT(DISTINCT cp.encounter_id)                              AS patients,
       COUNT(DISTINCT f.created_by_id)                              AS nurses,
       GREATEST(CEIL(COUNT(DISTINCT cp.encounter_id) / 3.0) - COUNT(DISTINCT f.created_by_id), 0) AS nurses_short
FROM cur_patients cp
CROSS JOIN cur
LEFT JOIN form_entries f ON f.encounter_id = cp.encounter_id
GROUP BY cur.shift, ROLLUP (cp.unit)
ORDER BY GROUPING(cp.unit), nurses_short DESC, cp.unit;
```

## Notes

- **Hardcoded values:**
  - Shift boundaries (IST): Morning 07:00–14:00, Evening 14:00–21:00, Night 21:00–07:00. Update if shifts differ.
  - `/ 3.0` — target of 3 patients per nurse. Update it to change the staffing ratio.
  - `b.form = 'bd'` — only bed-type facility locations.
- Nurses on duty are inferred from the form: a nurse counts only if they submitted `form_id` for a currently admitted patient since the shift start, and the user type is `nurse`. Nurses who have not filled the form are not counted, so `nurses_short` may overstate the shortage.
- Patients with no form entry in the shift are still counted in `patients` (left join).
- The `TOTAL` row is computed on the overall distinct counts, not by summing the units, so a nurse covering several units is counted once in the total.
- Live snapshot based on `now()`; results change on every run.

*Last updated: 2026-12-14*
