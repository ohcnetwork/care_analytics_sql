# Discharge Report with Discharge Disposition - NABH

> In-patient discharges with admission/discharge dates and the recorded discharge disposition

## Purpose

Lists in-patient (`encounter_class = 'imp'`) encounters that are `discharged` or `completed`, along with the discharge disposition (e.g. Home, LAMA / DAMA, Expired) captured in `hospitalization`.
## Parameters

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `date_from` | DATE | Optional. Include encounters discharged on or after this date | `2026-04-01` |
| `date_to` | DATE | Optional. Include encounters discharged on or before this date | `2026-04-30` |

---

## Query

```sql
SELECT p.name                                          AS patient,
       e.external_identifier                           AS ip_no,
       (e.period->>'start')::timestamptz               AS admitted_on,
       (e.period->>'end')::timestamptz                 AS discharged_on,
       e.status                                        AS encounter_status,
       CASE e.hospitalization->>'discharge_disposition'
            WHEN 'home'      THEN 'Home'
            WHEN 'alt_home'  THEN 'Alternative Home'
            WHEN 'other_hcf' THEN 'Other Healthcare Facility'
            WHEN 'hosp'      THEN 'Hospice'
            WHEN 'long'      THEN 'Long-term Care'
            WHEN 'aadvice'   THEN 'LAMA / DAMA'
            WHEN 'exp'       THEN 'Expired'
            WHEN 'psy'       THEN 'Psychiatric Hospital'
            WHEN 'rehab'     THEN 'Rehabilitation'
            WHEN 'snf'       THEN 'Skilled Nursing Facility'
            WHEN 'oth'       THEN 'Other'
            ELSE 'Not Specified'
       END                                             AS discharge_disposition
FROM emr_encounter e
JOIN emr_patient p ON p.id = e.patient_id
WHERE e.deleted = false
  AND e.encounter_class = 'imp'
  AND e.status IN ('discharged', 'completed')
--   [[AND (e.period->>'end')::timestamptz >= {{date_from}}::date]]
--   [[AND (e.period->>'end')::timestamptz <  {{date_to}}::date + 1]]
ORDER BY discharged_on;
```

## Notes

- Both date filters are optional Metabase field-filter-style clauses (`[[ ... ]]`); omit them to return all discharges.
- Disposition codes not in the mapping (and encounters with no disposition) appear as `Not Specified`.
- No hardcoded facility or ID values.

*Last updated: 2026-12-10*
