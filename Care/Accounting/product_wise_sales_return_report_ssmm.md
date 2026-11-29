
# Product Wise Sales Return Report - SSMM

> Bill-wise sales return register listing each returned item (with batch, qty, rate, amount) and refund-bill-level total, discount, net and rounded return amount, plus a Grand Total row

## Purpose

Counterpart to the [Product Wise Sales Report](product_wise_sales_report_ssmm.md) for SSMM, built on **refund invoices** instead of sales bills. It lists the items returned over a date range, optionally restricted to one or more resource categories, so returns can be checked against the refund bills and netted off the sales register.

## Parameters

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `date_from` | DATE | **Required.** Start of refund bill date range (inclusive) | `'2026-11-01'` |
| `date_to` | DATE | **Required.** End of refund bill date range (inclusive) | `'2026-11-30'` |
| `category` | Field filter | Optional. Bound to an `emr_resourcecategory` field (e.g. `title`) on the charge item definition's category | `'Medicines'` |

---

## Query

```sql
WITH bills AS (
    SELECT inv.id, inv.number, inv.external_id,
           DATE(CASE WHEN inv.issue_date < TIMESTAMPTZ '2026-06-18 00:00:00+05:30'
                     THEN inv.issue_date AT TIME ZONE 'UTC'
                     ELSE inv.issue_date AT TIME ZONE 'Asia/Kolkata' END) AS bill_date
    FROM emr_invoice inv
    WHERE inv.status IN ('issued', 'balanced')
      AND inv.is_refund = TRUE
      AND inv.deleted = FALSE
      AND DATE(CASE WHEN inv.issue_date < TIMESTAMPTZ '2026-06-18 00:00:00+05:30'
                    THEN inv.issue_date AT TIME ZONE 'UTC'
                    ELSE inv.issue_date AT TIME ZONE 'Asia/Kolkata' END) BETWEEN {{date_from}} AND {{date_to}}
),
lines AS (
    SELECT ci.id AS line_id,
           ci.paid_invoice_id AS bill_id,
           ci.title AS item,
           pr.lot AS batch_code,
           ABS(ci.quantity) AS quantity,
           COALESCE({{category}}, FALSE) AS counted,
           a.amount - ABS(ci.total_price) AS discount,
           a.amount AS amount
    FROM emr_chargeitem ci
    JOIN bills b ON b.id = ci.paid_invoice_id
    LEFT JOIN emr_chargeitemdefinition cid ON cid.id = ci.charge_item_definition_id
    LEFT JOIN emr_resourcecategory ON emr_resourcecategory.id = cid.category_id
    -- Return charge items have no dispense; the batch comes from the product that owns the definition.
    LEFT JOIN LATERAL (
        SELECT p.batch->>'lot_number' AS lot
        FROM emr_product p
        WHERE p.charge_item_definition_id = ci.charge_item_definition_id
          AND p.deleted = FALSE
        ORDER BY p.id
        LIMIT 1
    ) pr ON TRUE
    CROSS JOIN LATERAL (
        SELECT COALESCE(SUM(ABS((c->>'amount')::numeric)) FILTER (WHERE c->>'monetary_component_type' IN ('base', 'surcharge')), 0) AS pre_net,
               COALESCE(SUM(ABS((c->>'amount')::numeric)) FILTER (WHERE c->>'monetary_component_type' = 'discount'), 0) AS disc
        FROM jsonb_array_elements(ci.total_price_components::jsonb) c
    ) d
    CROSS JOIN LATERAL (
        SELECT CASE WHEN d.pre_net - d.disc > 0
                    THEN ABS(ci.total_price) * d.pre_net / (d.pre_net - d.disc)
                    ELSE ABS(ci.total_price) + d.disc END AS amount
    ) a
    WHERE ci.deleted = FALSE
),
per_bill AS (
    SELECT bill_id,
           SUM(amount)   FILTER (WHERE counted) AS bill_total,
           SUM(discount) FILTER (WHERE counted) AS bill_discount
    FROM lines
    GROUP BY bill_id
    HAVING BOOL_OR(counted)
),
bill_vals AS (
    SELECT bill_id, bill_total, bill_discount,
           ROUND(bill_total - bill_discount) AS return_amt
    FROM per_bill
),
register AS (
    SELECT 1 AS sort_key,
           b.bill_date,
           b.number AS bill_no,
           b.external_id AS invoice_external_id,
           CASE WHEN rn = 1 THEN bv.bill_total END    AS bill_total,
           CASE WHEN rn = 1 THEN bv.bill_discount END AS bill_discount,
           CASE WHEN rn = 1 THEN ROUND(bv.bill_total - bv.bill_discount, 2) END AS bill_net,
           CASE WHEN rn = 1 THEN bv.return_amt END      AS return_amt,
           l.item,
           l.batch_code,
           l.quantity,
           ROUND(l.amount / NULLIF(l.quantity, 0), 2) AS rate,
           l.amount
    FROM (
        SELECT l.*, ROW_NUMBER() OVER (PARTITION BY l.bill_id ORDER BY l.item, l.line_id) AS rn
        FROM lines l
        WHERE l.counted
    ) l
    JOIN bill_vals bv ON bv.bill_id = l.bill_id
    JOIN bills b ON b.id = l.bill_id
)
SELECT bill_date AS "Bill Date",
       bill_no AS "Bill No",
       invoice_external_id AS "Invoice External Id",
       bill_total AS "Total",
       bill_discount AS "Discount",
       bill_net AS "Net",
       return_amt AS "Return Amt",
       item AS "Item",
       batch_code AS "Batch Code",
       quantity AS "Qty",
       rate AS "Rate",
       amount AS "Amount"
FROM (
    SELECT * FROM register
    UNION ALL
    SELECT 0, NULL, 'Grand Total', NULL,
           (SELECT SUM(bill_total) FROM bill_vals),
           (SELECT SUM(bill_discount) FROM bill_vals),
           (SELECT ROUND(SUM(bill_total - bill_discount), 2) FROM bill_vals),
           (SELECT SUM(return_amt) FROM bill_vals),
           NULL, NULL, NULL, NULL, SUM(amount)
    FROM register
) r
ORDER BY sort_key, bill_date, bill_no, item;
```


## Notes

- **Same logic as the sales report, but for refund invoices** (`is_refund = TRUE`), with one difference: `quantity` and `total_price` are wrapped in `ABS()`, since return charge items are stored as negative values. Subtract these figures from the sales report yourself to get net sales.
- **Bills included:** only `issued` / `balanced`, non-deleted refund invoices. Lines are the charge items paid by that refund invoice (`emr_chargeitem.paid_invoice_id`).
- **Amount is pre-discount:** `ABS(total_price)` is scaled back up by `(base + surcharge) / (base + surcharge - discount)`, since tax is charged on the discounted price. `Discount` is then `amount - ABS(total_price)`. If a line is fully discounted, `ABS(total_price) + discount` is used instead.
- **Batch code is approximate:** return charge items have no linked dispense, so the batch is the lot number of the first (lowest `id`) non-deleted `emr_product` linked to the charge item definition. That isn't necessarily the batch actually returned.
- **Category filter:** `{{category}}` is a Metabase field filter. Bind it to a column on `emr_resourcecategory` — the table is referenced by its full name, not an alias, so the field filter works.
- `Total`, `Discount` and `Amount` aren't rounded, so they may show many decimals.

*Last updated: 2026-11-29*
