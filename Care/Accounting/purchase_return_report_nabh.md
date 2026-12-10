# Purchase Return Report 

> Items returned to suppliers, with batch, expiry, original purchase date and reason for return

## Purpose

Lists completed supply deliveries that were returned, i.e. delivery orders whose destination is the configured return location. For each returned item it shows the medicine, batch number, expiry, supplier, the date it was first purchased, the quantity returned and the reason. Used for NABH purchase-return reporting.

## Parameters

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `date_from` | DATE | Optional. Include returns created on or after this date | `2026-04-01` |
| `date_to` | DATE | Optional. Include returns created on or before this date | `2026-04-30` |

---

## Query

```sql
SELECT
    DATE(sd.created_date)                       AS date_of_return,
    pk.name                                     AS medicine,
    p.batch->>'lot_number'                      AS batch_no,
    p.expiration_date                           AS expiry_date,
    sup.name                                    AS supplier,
    orig.purchase_date                          AS date_of_purchase,
    sd.supplied_item_quantity                   AS qty_returned,
    COALESCE(NULLIF(delivery_order.note, ''), delivery_order.name) AS reason_for_return
FROM emr_supplydelivery sd
JOIN emr_deliveryorder delivery_order ON sd.order_id = delivery_order.id
JOIN emr_inventoryitem ii ON sd.supplied_inventory_item_id = ii.id
JOIN emr_product p ON ii.product_id = p.id
JOIN emr_productknowledge pk ON pk.id = p.product_knowledge_id
LEFT JOIN LATERAL (
    SELECT d.supplier_id, d.created_date::date AS purchase_date
    FROM emr_supplydelivery sd0
    JOIN emr_deliveryorder d ON d.id = sd0.order_id
         AND d.deleted = FALSE AND d.supplier_id IS NOT NULL
    LEFT JOIN emr_inventoryitem ii0 ON ii0.id = sd0.supplied_inventory_item_id
    WHERE sd0.deleted = FALSE
      AND sd0.status <> 'entered_in_error'
      AND (sd0.supplied_item_id = p.id OR ii0.product_id = p.id)
    ORDER BY d.created_date
    LIMIT 1
) orig ON TRUE
LEFT JOIN emr_organization sup ON sup.id = COALESCE(delivery_order.supplier_id, orig.supplier_id)
WHERE delivery_order.destination_id = 494
  AND sd.deleted = FALSE
  AND delivery_order.deleted = FALSE
  AND sd.status IN ('completed')
  AND delivery_order.status IN ('completed')
--   [[AND sd.created_date >= {{date_from}}::date]]
--   [[AND sd.created_date <  {{date_to}}::date + 1]]
ORDER BY sd.created_date DESC, pk.name;
```


## Notes

- **Hardcoded values:**
  - `delivery_order.destination_id = 494` — the location that return delivery orders are sent to. Update it for a different deployment or return location.
- Only `completed` supply deliveries on `completed` delivery orders are included; deleted records are excluded.
- `date_of_purchase` and the fallback supplier come from the earliest non-deleted, non-`entered_in_error` delivery order that supplied the same product (matched on `supplied_item_id` or the inventory item's product). It is the first purchase of that product, not necessarily of the returned batch.
- `reason_for_return` has no dedicated field, so it is taken from the delivery order note, then its name.
- Both date filters are optional; `date_to` is inclusive and both apply to the return creation date.

*Last updated: 2026-12-10*
