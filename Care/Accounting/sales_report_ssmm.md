
# Sales Report (GST Register) - SSMM

> Bill-wise GST sales register: invoice value, party, taxable value and GST 0% / 5% / 18% breakup (gross, CGST, SGST, IGST) per bill, plus a Total row

## Purpose

GST sales register for SSMM, used for GST filing / handover to accounts. One row per sales bill in the date range, with tax split by slab in the format accounts expects. It can optionally be restricted to one or more resource categories (e.g. pharmacy only).

## Parameters

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `date_from` | DATE | **Required.** Start of bill date range (inclusive) | `'2026-11-01'` |
| `date_to` | DATE | **Required.** End of bill date range (inclusive) | `'2026-11-30'` |
| `category` | Field filter | Optional. Bound to an `emr_resourcecategory` field (e.g. `title`) on the charge item definition's category | `'Medicines'` |

---

## Query

```sql
WITH bills AS (
    SELECT inv.id, inv.number, inv.patient_id, inv.total_gross,
           DATE(CASE WHEN inv.issue_date < TIMESTAMPTZ '2026-06-18 00:00:00+05:30'
                     THEN inv.issue_date AT TIME ZONE 'UTC'
                     ELSE inv.issue_date AT TIME ZONE 'Asia/Kolkata' END) AS bill_date
    FROM emr_invoice inv
    WHERE inv.status IN ('issued', 'balanced')
      AND inv.is_refund = FALSE
      AND inv.deleted = FALSE
      AND DATE(CASE WHEN inv.issue_date < TIMESTAMPTZ '2026-06-18 00:00:00+05:30'
                    THEN inv.issue_date AT TIME ZONE 'UTC'
                    ELSE inv.issue_date AT TIME ZONE 'Asia/Kolkata' END) BETWEEN {{date_from}} AND {{date_to}}
),
lines AS (
    SELECT ci.paid_invoice_id AS bill_id,
           COALESCE({{category}}, FALSE) AS counted,
           ci.total_price,
           ci.total_price - t.cgst - t.sgst - t.igst AS taxable,
           -- The slab is CGST + SGST, or IGST alone on an inter-state line.
           CASE WHEN t.intra_rate > 0 THEN t.intra_rate ELSE t.igst_rate END AS rate,
           t.cgst, t.sgst, t.igst
    FROM emr_chargeitem ci
    JOIN bills b ON b.id = ci.paid_invoice_id
    LEFT JOIN emr_chargeitemdefinition cid ON cid.id = ci.charge_item_definition_id
    -- No alias: the Category field filter writes "emr_resourcecategory".<column> into the query.
    LEFT JOIN emr_resourcecategory ON emr_resourcecategory.id = cid.category_id
    -- Tax factors are stored as text ("2.5" or "2.50"); amounts are for the whole line.
    CROSS JOIN LATERAL (
        SELECT COALESCE(SUM((c->>'factor')::numeric) FILTER (WHERE c->'code'->>'code' IN ('cgst', 'sgst')), 0) AS intra_rate,
               COALESCE(SUM((c->>'factor')::numeric) FILTER (WHERE c->'code'->>'code' = 'igst'), 0) AS igst_rate,
               COALESCE(SUM((c->>'amount')::numeric) FILTER (WHERE c->'code'->>'code' = 'cgst'), 0) AS cgst,
               COALESCE(SUM((c->>'amount')::numeric) FILTER (WHERE c->'code'->>'code' = 'sgst'), 0) AS sgst,
               COALESCE(SUM((c->>'amount')::numeric) FILTER (WHERE c->'code'->>'code' = 'igst'), 0) AS igst
        FROM jsonb_array_elements(ci.total_price_components::jsonb) c
        WHERE c->>'monetary_component_type' = 'tax'
    ) t
    WHERE ci.deleted = FALSE
),
per_bill AS (
    SELECT bill_id,
           BOOL_AND(counted) AS all_counted,
           SUM(total_price) FILTER (WHERE counted) AS counted_total,
           COALESCE(SUM(taxable) FILTER (WHERE counted AND rate = 0), 0) AS gst_0,
           COALESCE(SUM(taxable) FILTER (WHERE counted AND rate = 5), 0) AS gross_5,
           COALESCE(SUM(cgst) FILTER (WHERE counted AND rate = 5), 0) AS cgst_5,
           COALESCE(SUM(sgst) FILTER (WHERE counted AND rate = 5), 0) AS sgst_5,
           COALESCE(SUM(igst) FILTER (WHERE counted AND rate = 5), 0) AS igst_5,
           COALESCE(SUM(taxable) FILTER (WHERE counted AND rate = 18), 0) AS gross_18,
           COALESCE(SUM(cgst) FILTER (WHERE counted AND rate = 18), 0) AS cgst_18,
           COALESCE(SUM(sgst) FILTER (WHERE counted AND rate = 18), 0) AS sgst_18,
           COALESCE(SUM(igst) FILTER (WHERE counted AND rate = 18), 0) AS igst_18,
           -- Care only charges 0, 5 and 18% on these items; any other rate still counts in
           -- Taxable Value.
           COALESCE(SUM(taxable) FILTER (WHERE counted AND rate NOT IN (0, 5, 18)), 0) AS gross_other
    FROM lines
    GROUP BY bill_id
    HAVING BOOL_OR(counted)
),
register AS (
    SELECT 1 AS sort_key,
           b.number AS bill_no,
           b.bill_date,
           -- The bill total when every line counts, otherwise the counted lines with their GST.
           CASE WHEN pb.all_counted THEN b.total_gross ELSE pb.counted_total END AS invoice_value,
           -- Every bill is a Kerala sale; Care charges no IGST on these items.
           '32 - KERALA' AS place_of_supply,
           p.name AS party,
           pb.gross_5 + pb.gross_18 + pb.gross_other AS taxable_value,
           pb.gst_0,
           pb.gross_5, pb.cgst_5, pb.sgst_5, pb.igst_5,
           pb.gross_18, pb.cgst_18, pb.sgst_18, pb.igst_18
    FROM per_bill pb
    JOIN bills b ON b.id = pb.bill_id
    LEFT JOIN emr_patient p ON p.id = b.patient_id
)
SELECT bill_no AS "Bill No",
       bill_date AS "Bill Date",
       invoice_value AS "Invoice Value",
       place_of_supply AS "Place Of Supply",
       party AS "Party",
       taxable_value AS "Taxable Value",
       gst_0 AS "GST 0%",
       gross_5 AS "GST 5% GROSS", cgst_5 AS "GST 5% CGST", sgst_5 AS "GST 5% SGST", igst_5 AS "GST 5% IGST",
       gross_18 AS "GST 18% GROSS", cgst_18 AS "GST 18% CGST", sgst_18 AS "GST 18% SGST", igst_18 AS "GST 18% IGST"
FROM (
    SELECT * FROM register
    UNION ALL
    SELECT 0, 'Total', NULL, SUM(invoice_value), NULL, NULL, SUM(taxable_value), SUM(gst_0),
           SUM(gross_5), SUM(cgst_5), SUM(sgst_5), SUM(igst_5),
           SUM(gross_18), SUM(cgst_18), SUM(sgst_18), SUM(igst_18)
    FROM register
) r
ORDER BY sort_key, bill_date, bill_no;
```


## Notes

- **Bills included:** only `issued` / `balanced`, non-refund, non-deleted invoices. Returns aren't netted off.
- **Bill date timezone switch:** invoices issued before `2026-06-18 00:00 IST` take their date in UTC, and later ones in IST. This corrects for a past change in how `issue_date` was stored. Keep it in sync with the other SSMM sales reports.
- **Tax breakup comes from `emr_chargeitem.total_price_components`:**
  - **Tax amounts:** the line's `cgst` / `sgst` / `igst` tax components (`monetary_component_type = 'tax'`, matched on `code.code`).
  - **Pre-tax value:** `total_price` minus those tax amounts.
  - **Slab:** CGST + SGST factors added together, or the IGST factor when there's no CGST/SGST.
- **Slab matching is exact:** only rates of exactly `0`, `5` and `18` get their own columns.
  - Any other rate (e.g. 12%) is added to `Taxable Value` but has no breakup column, so the slab columns won't add up to `Taxable Value` if such lines exist.
  - The tax amounts on those lines aren't shown anywhere.
- **`Taxable Value` excludes 0% lines.** These are shown separately in `GST 0%`.
- **Invoice Value differs with a category filter:** with no filter, or when every line on a bill matches, it's the invoice's `total_gross`. Otherwise it's only the matching lines' `total_price`.
- **Hardcoded:** `Place Of Supply` is always `'32 - KERALA'`, and IGST columns are kept for format but are expected to be `0`.
- **Category filter:** `{{category}}` is a Metabase field filter. Bind it to a column on `emr_resourcecategory` — the table has no alias, since the field filter writes `"emr_resourcecategory".<column>` into the query.
  - When it's empty, Metabase substitutes `1 = 1`, so every line counts.
  - Bills with no matching lines are dropped.
- **Total** row comes first because `sort_key = 0`. Amounts aren't rounded.

*Last updated: 2026-11-29*
