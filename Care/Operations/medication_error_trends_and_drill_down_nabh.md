# Medication Error Trends and Drill-Down - NABH

> Monthly counts of erroneous, cancelled and total medication requests over the last 12 months, with a drill-down to individual requests

## Purpose

Tracks medication request quality over time. For each of the last 12 months it shows how many medication requests were entered in error, how many were cancelled/declined/stopped, and the total. The drill-down lists the underlying requests for a selected month and bucket.

## Parameters

*The main query has no parameters.*

The drill-down query takes:

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `month` | DATE | Month to drill into (any date within the month) | `2026-04-01` |
| `bucket` | TEXT | `error`, `cancelled` or `all` | `error` |

---

## Query

```sql
WITH m AS (
    SELECT DATE_TRUNC('month', created_date)::date AS month,
           COUNT(*) FILTER (WHERE status = 'entered_in_error')                    AS error_cnt,
           COUNT(*) FILTER (WHERE status IN ('cancelled', 'declined', 'stopped')) AS cancelled_cnt,
           COUNT(*)                                                               AS total_cnt
    FROM emr_medicationrequest
    WHERE deleted = false
      AND created_date >= NOW() - INTERVAL '12 months'
    GROUP BY 1
)
SELECT month, 'error'     AS bucket, error_cnt     AS count FROM m
UNION ALL
SELECT month, 'cancelled' AS bucket, cancelled_cnt AS count FROM m
UNION ALL
SELECT month, 'all'       AS bucket, total_cnt     AS count FROM m
ORDER BY month, bucket;
```

## Drill-Down Query

Returns the individual medication requests behind a month/bucket cell of the main query.

```sql
SELECT mr.created_date::date                         AS date,
       p.name                                        AS patient,
       mr.medication->>'display'                     AS medication,
       mr.status,
       mr.status_reason,
       mr.category,
       mr.priority,
       TRIM(u.first_name || ' ' || COALESCE(u.last_name, '')) AS requested_by,
       e.encounter_class
FROM emr_medicationrequest mr
JOIN emr_patient p ON p.id = mr.patient_id
LEFT JOIN users_user u ON u.id = mr.requester_id
LEFT JOIN emr_encounter e ON e.id = mr.encounter_id
WHERE mr.deleted = false
  AND DATE_TRUNC('month', mr.created_date) = DATE_TRUNC('month', {{month}}::date)
  AND CASE {{bucket}}
        WHEN 'error'     THEN mr.status = 'entered_in_error'
        WHEN 'cancelled' THEN mr.status IN ('cancelled', 'declined', 'stopped')
        ELSE TRUE
      END
ORDER BY mr.created_date DESC;
```


## Notes

- The main query covers a rolling window of `NOW() - INTERVAL '12 months'`, so the oldest month may be partial.
- Buckets overlap with `all`: `error` and `cancelled` are subsets of the `all` count.
- `cancelled` groups the statuses `cancelled`, `declined` and `stopped`.
- Month boundaries use the database session time zone.
- The drill-down has no 12-month limit; it returns whatever month is passed in `month`.
- No hardcoded facility or ID values.

*Last updated: 2026-12-10*
