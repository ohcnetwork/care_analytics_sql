# Discharge Disposition Split by Percentage 

> Percentage split of discharged in-patient encounters by discharge disposition

## Purpose

Shows how discharged in-patient (`encounter_class = 'imp'`) encounters are distributed across discharge dispositions (e.g. Home, LAMA/DAMA, Expired).

## Parameters

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `date_from` | DATE | Optional. Include encounters discharged on or after this date | `2026-04-01` |
| `date_to` | DATE | Optional. Include encounters discharged on or before this date | `2026-04-30` |

---

## Query

```sql
SELECT CASE hospitalization->>'discharge_disposition'
           WHEN 'home'      THEN 'Home'
           WHEN 'alt_home'  THEN 'Alternative Home'
           WHEN 'other_hcf' THEN 'Other Healthcare Facility'
           WHEN 'hosp'      THEN 'Hospice'
           WHEN 'long'      THEN 'Long-term Care'
           WHEN 'aadvice'   THEN 'Left Against Advice (LAMA/DAMA)'
           WHEN 'exp'       THEN 'Expired'
           WHEN 'psy'       THEN 'Psychiatric Hospital'
           WHEN 'rehab'     THEN 'Rehabilitation'
           WHEN 'snf'       THEN 'Skilled Nursing Facility'
           WHEN 'oth'       THEN 'Other'
           ELSE 'Not Specified'
       END AS discharge_disposition,
       ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER ()) AS percentage
FROM emr_encounter
WHERE deleted = false
  AND encounter_class = 'imp'
  AND status IN ('discharged', 'completed')
  -- [[AND (period->>'end')::timestamptz >= {{date_from}}::date]]
  -- [[AND (period->>'end')::timestamptz <  {{date_to}}::date + 1]]
GROUP BY hospitalization->>'discharge_disposition';
```


## Notes

- Encounters with `discharged` or `completed` status are included; both date filters are optional and apply to the encounter end date.
- `date_to` is inclusive: the query uses `< date_to + 1 day`.
- Percentages are rounded, so they may not add up to exactly 100.
- No hardcoded facility or ID values.

*Last updated: 2026-12-10*
