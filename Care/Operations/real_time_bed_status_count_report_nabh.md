# Real-Time Bed Status Count Report - NABH

> Current count of vacant, occupied, reserved and under-maintenance beds per floor and unit, with a grand total

## Purpose

Gives a live snapshot of bed availability and occupancy for reporting. Every active bed (`form = 'bd'`) is classified into exactly one state as of `now()`, then counted per floor and unit, with an overall `Total` row and an occupancy percentage.

## Parameters

*This query has no parameters.*

---

## Query

```sql
WITH all_beds AS (
    SELECT fl.id AS bed_id,
           parent_loc.name AS unit,
           COALESCE(grandparent_loc.name, parent_loc.name) AS floor,
           fl.operational_status,
           fl.system_availability_status
    FROM emr_facilitylocation fl
    LEFT JOIN emr_facilitylocation parent_loc ON fl.parent_id = parent_loc.id
    LEFT JOIN emr_facilitylocation grandparent_loc ON parent_loc.parent_id = grandparent_loc.id
    WHERE fl.deleted = false
      AND fl.status = 'active'
      AND fl.form = 'bd'
),
occupied AS (
    SELECT DISTINCT fle.location_id AS bed_id
    FROM emr_facilitylocationencounter fle
    JOIN emr_encounter e ON e.id = fle.encounter_id
         AND e.deleted = false AND e.encounter_class = 'imp'
    WHERE fle.deleted = false
      AND fle.status = 'active'
      AND fle.start_datetime <= now()
      AND (fle.end_datetime IS NULL OR fle.end_datetime > now())
),
reserved AS (
    SELECT DISTINCT fle.location_id AS bed_id
    FROM emr_facilitylocationencounter fle
    WHERE fle.deleted = false
      AND fle.status IN ('reserved', 'planned')
      AND (fle.end_datetime IS NULL OR fle.end_datetime > now())
),
beds AS (
    SELECT ab.floor, ab.unit,
           CASE
               WHEN ab.operational_status IN ('C', 'H', 'K')  THEN 'Under Maintenance'
               WHEN o.bed_id IS NOT NULL                      THEN 'Occupied'
               WHEN r.bed_id IS NOT NULL
                 OR ab.system_availability_status = 'reserved' THEN 'Reserved'
               ELSE 'Vacant'
           END AS bed_state
    FROM all_beds ab
    LEFT JOIN occupied o ON o.bed_id = ab.bed_id
    LEFT JOIN reserved r ON r.bed_id = ab.bed_id
),
stats AS (
    SELECT floor, unit,
           COUNT(*)                                                AS total_beds,
           COUNT(*) FILTER (WHERE bed_state = 'Vacant')            AS vacant,
           COUNT(*) FILTER (WHERE bed_state = 'Occupied')          AS occupied,
           COUNT(*) FILTER (WHERE bed_state = 'Reserved')          AS reserved,
           COUNT(*) FILTER (WHERE bed_state = 'Under Maintenance') AS under_maintenance
    FROM beds
    GROUP BY floor, unit
)
SELECT floor, unit, total_beds, vacant, occupied, reserved, under_maintenance,
       ROUND(100.0 * occupied / NULLIF(total_beds, 0)) AS occupancy_pct
FROM (
    SELECT * FROM stats
    UNION ALL
    SELECT 'Total', 'Total',
           SUM(total_beds), SUM(vacant), SUM(occupied), SUM(reserved), SUM(under_maintenance)
    FROM stats
) x
ORDER BY CASE WHEN floor = 'Total' THEN 1 ELSE 0 END, floor, unit;
```

## Notes

- Bed state precedence: **Under Maintenance** > **Occupied** > **Reserved** > **Vacant**, so each bed is counted exactly once.
- Under Maintenance uses operational status codes `C` (closed), `H` (housekeeping) and `K` (contaminated).
- Occupied requires an active bed-encounter link covering `now()` for a non-deleted `imp` encounter.
- Reserved comes from `reserved`/`planned` bed-encounter links that have not ended, or from `system_availability_status = 'reserved'`.
- The report is a live snapshot based on `now()`; results change on every run.
- `occupancy_pct` is based on all beds, including those under maintenance or reserved.
- No facility or location IDs are hardcoded, so the query covers every active bed in the instance.

*Last updated: 2026-12-10*
