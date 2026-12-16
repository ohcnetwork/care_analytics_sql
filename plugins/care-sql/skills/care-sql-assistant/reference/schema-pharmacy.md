# §7.5 Table Schemas — Medications and Pharmacy

Standard audit columns are on every table and not repeated. Many tables here carry a `tags` int4[] — see "Generic tags column" in `patterns.md`.

### 7.5 Medications and pharmacy

**emr_medicationrequest**: `status (active/ended/entered_in_error), intent, category, priority, do_not_perform (bool), medication (jsonb), dosage_instruction (jsonb), authored_on, dispense_status, patient_id, encounter_id, requester_id`.
**emr_medicationstatement** (patient-reported): `status, medication (jsonb), effective_period (jsonb), dosage_text, patient_id, encounter_id`.
**emr_medicationrequestprescription**: `name, status (active/completed/cancelled), approval_status, prescribed_by_id, patient_id, encounter_id` — `emr_medicationrequest.prescription_id` points here.
**emr_medicationdispense**: `status (completed/preparation/in_progress/cancelled/declined/on_hold/stopped/entered_in_error), quantity, days_supply, when_handed_over, item_id → emr_product (nullable), authorizing_request_id → emr_medicationrequest, charge_item_id → emr_chargeitem, order_id, patient_id, encounter_id, location_id`. "Dispensed" = `status='completed'`; revenue via `charge_item_id`. Medicine name: join `item_id → emr_product → product_knowledge_id → emr_productknowledge.name` (don't parse `medication` jsonb here — that field lives on request/statement instead).
**emr_medicationadministration** (e.g. IV): `status (completed/in_progress/not_done/on_hold/cancelled/stopped/entered_in_error), medication (jsonb), occurrence_period_start/end, dosage (jsonb), request_id, patient_id, encounter_id`.

**Pharmacy chain**: productknowledge (catalogue) → product (batch) → inventoryitem (stock) → supplyrequest/supplydelivery (movement) → medicationdispense (given).

**Two separate order chains — never cross them:**
- Request: `emr_requestorder → emr_supplyrequest` (`emr_supplyrequest.order_id → emr_requestorder.id`).
- Delivery: `emr_deliveryorder → emr_supplydelivery` (`emr_supplydelivery.order_id → emr_deliveryorder.id`, NOT requestorder). `supply_request_id` optionally links back but is nullable, so it isn't a dependable way to find "the order" — reports on deliveries must join `emr_deliveryorder` directly.

**Internal vs external transfers** (same pattern on both order tables): internal = `origin_id` set (→ `emr_facilitylocation`) + `supplier_id` NULL, moves stock within a facility; external = `origin_id` NULL + `supplier_id` set (→ `emr_organization`, `org_type='product_supplier'`), brings in new stock. `destination_id` always set on both.

- **emr_productknowledge**: `slug, status, product_type, code (jsonb), name, names_cache, category_id, facility_id`.
- **emr_product** (batch): `status, batch (jsonb), expiration_date, purchase_price (unit price — × quantity for total), standard_pack_size, product_knowledge_id, charge_item_definition_id, facility_id`.
- **emr_inventoryitem** (stock): `status('active'), net_content, product_id, location_id → emr_facilitylocation`.
- **emr_requestorder** (no `patient_id`): `name, status (draft/pending/in_progress/completed/abandoned/entered_in_error), priority, intent, category, reason, supplier_id, origin_id, destination_id`.
- **emr_supplyrequest**: `status (active/completed/processed/cancelled/draft/entered_in_error), quantity, item_id → emr_productknowledge, order_id → emr_requestorder`.
- **emr_deliveryorder**: `name, status (as above), supplier_id, origin_id, destination_id, patient_id (nullable, patient-specific external purchase), patient_invoice_id → emr_invoice (nullable)`.
- **emr_supplydelivery**: `status (in_progress/completed/abandoned/entered_in_error), supplied_item_quantity, supplied_item_condition, delivery_type (product/device), total_purchase_price, supplied_item_id → emr_product (nullable, set for external), supplied_inventory_item_id → emr_inventoryitem (nullable, set for internal), supply_request_id (nullable), order_id → emr_deliveryorder`.
- **emr_dispenseorder** — a *third*, separate order type (pharmacy to a specific patient, no origin/destination/supplier): `name, status, patient_id, location_id → emr_facilitylocation, facility_id`.

Product on a delivery: external → `supplied_item_id → emr_product → emr_productknowledge` directly; internal → `supplied_inventory_item_id → emr_inventoryitem.product_id → emr_product → emr_productknowledge` (`supplied_item_id` is typically NULL). `emr_productknowledge.name` is required/never NULL — no `COALESCE(name, slug)`. `total_purchase_price`/`purchase_price` are nullable (commonly unset on internal transfers) — compute as `supplied_item_quantity * emr_product.purchase_price` instead of trusting the stored total.
```sql
-- Products transferred between locations, internal transfers only
SELECT emr_productknowledge.name AS product_name, emr_supplydelivery.supplied_item_quantity AS quantity,
       emr_product.purchase_price, emr_supplydelivery.supplied_item_quantity * emr_product.purchase_price AS total_purchase_price,
       emr_supplydelivery.created_date, emr_supplydelivery.status AS delivery_status, emr_deliveryorder.status AS order_status,
       origin_loc.name AS origin_location, dest_loc.name AS destination_location
FROM emr_supplydelivery
JOIN emr_deliveryorder ON emr_deliveryorder.id = emr_supplydelivery.order_id AND emr_deliveryorder.deleted = false
JOIN emr_facilitylocation AS origin_loc ON origin_loc.id = emr_deliveryorder.origin_id AND origin_loc.deleted = false
JOIN emr_facilitylocation AS dest_loc ON dest_loc.id = emr_deliveryorder.destination_id AND dest_loc.deleted = false
LEFT JOIN emr_inventoryitem ON emr_inventoryitem.id = emr_supplydelivery.supplied_inventory_item_id AND emr_inventoryitem.deleted = false
LEFT JOIN emr_product ON emr_product.id = emr_inventoryitem.product_id AND emr_product.deleted = false
LEFT JOIN emr_productknowledge ON emr_productknowledge.id = emr_product.product_knowledge_id AND emr_productknowledge.deleted = false
WHERE emr_supplydelivery.deleted = false AND emr_supplydelivery.status != 'entered_in_error' AND emr_deliveryorder.origin_id IS NOT NULL
ORDER BY emr_supplydelivery.created_date DESC LIMIT 100;
```
