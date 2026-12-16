# §7.6–7.9 Table Schemas — Billing, Scheduling, Facilities, Users

Standard audit columns are on every table and not repeated. Many tables here carry a `tags` int4[] — see "Generic tags column" in `patterns.md`.

### 7.6 Billing and payments

**emr_invoice**: `number, title, status (draft/issued/balanced/cancelled/entered_in_error), is_refund (bool), total_net, total_gross, issue_date, patient_id, account_id, facility_id`. Exclude `cancelled` (and `entered_in_error`) and `is_refund=true` for revenue (refunds reverse money out) unless reporting refunds separately.
**emr_account**: `status, billing_status, name, patient_id, primary_encounter_id → emr_encounter (nullable), facility_id, tags (→ emr_tagconfig), total_net, total_gross, total_paid, total_balance (>0 = owes), total_billable_charge_items (billable, not yet invoiced)`. `total_paid`/`total_balance` pre-computed, no payment join needed.
**emr_chargeitem** (what was charged): `title, status (billable/billed/paid/aborted/not_billable/entered_in_error), code (jsonb), quantity, total_price, account_id, patient_id, encounter_id (nullable — see note), service_resource (service_request/medication_dispense/appointment/bed_association), facility_id, paid_invoice_id, paid_on`. Revenue = `SUM(total_price)` grouped by title/code, exclude `aborted/not_billable/entered_in_error`. `total_price` is already the line total (qty × unit price applied) — never multiply by `quantity` again (opposite of `emr_product.purchase_price`, which IS unit price).
The appointment fee is NOT reachable via `encounter_id` — that's only for encounter-level charges (labs/meds/bed). The appointment's own visit fee has `encounter = NULL`, linked only via `emr_tokenbooking.charge_item_id`. Ask which one if ambiguous.
**emr_paymentreconciliation**: `status (active/cancelled/draft/entered_in_error), outcome (queued/complete/partial/error), reconciliation_type (payment/advance/adjustment), method (cash/chck=cheque/cchk=credit card cheque/ccca=credit card/debc=debit card/ddpo/cdac), payment_datetime, amount, tendered_amount, returned_amount, reference_number, account_id, target_invoice_id, facility_id, location_id, is_credit_note`. "Payments collected" needs `status='active' AND outcome='complete'` (status alone isn't enough — mirrors the app's own balance calc); `partial` outcomes are a judgement call — ask if partial payments matter. Payment-mode split: `GROUP BY method`. Filter `reconciliation_type` only if the user distinguishes payments from advances/adjustments.
**emr_chargeitemdefinition** (rate card): `version, status, title, slug, price_components (jsonb), category_id, facility_id`.

### 7.7 Scheduling

**emr_tokenbooking**: `status, booked_on, note, patient_id, token_slot_id → emr_tokenslot, booked_by_id → users_user, charge_item_id → emr_chargeitem (nullable, this booking's own fee), associated_encounter_id → emr_encounter (nullable)`.
Status lifecycle: `proposed → pending → booked → arrived → checked_in → in_consultation → fulfilled`, branching to `cancelled`/`entered_in_error`/`rescheduled` or `noshow` at any point (also `waitlist` — patient queued for a full slot, not yet booked) — `booked`=slot reserved (default), `arrived`/`checked_in`=patient reached facility, `in_consultation`=being seen, `fulfilled`=completed (use for "completed appointments"), `noshow`=didn't attend, `cancelled`/`rescheduled`=called off/moved (reschedule closes old, creates new), `entered_in_error`=mistake, exclude always. **`booked_on` is NOT the appointment date** — it is auto-set when the booking row is created (same meaning as `created_date`). The appointment date/time is `emr_tokenslot.start_datetime` (join via `token_slot_id`). No `facility_id` on this table — scope via `emr_schedulableresource.facility_id` through the slot chain.
**Default interpretations** (don't block on these): "appointments booked/made" = all except `entered_in_error`, dated by `booked_on` (when it was booked); "appointments on/in <date>", "upcoming", "completed/seen/fulfilled", "no-shows" etc. = dated by `emr_tokenslot.start_datetime`; "completed/seen/fulfilled" = `status='fulfilled'`; "upcoming/active" = `status='booked'` with `start_datetime >= NOW()`; "no-shows" = `status='noshow'`; "cancelled" = `status='cancelled'`; "rescheduled" = `status='rescheduled'` (one row per reschedule). If the user just says "appointments in March", state which of the two dates you used.
```sql
-- Appointments booked per month (by when the booking was made; for appointments *held* per month use emr_tokenslot.start_datetime instead)
SELECT DATE_TRUNC('month', emr_tokenbooking.booked_on AT TIME ZONE 'Asia/Kolkata') AS month, COUNT(*) AS appointments_booked
FROM emr_tokenbooking
JOIN emr_tokenslot ON emr_tokenbooking.token_slot_id = emr_tokenslot.id AND emr_tokenslot.deleted = false
JOIN emr_schedulableresource ON emr_tokenslot.resource_id = emr_schedulableresource.id AND emr_schedulableresource.deleted = false
WHERE emr_tokenbooking.deleted = false AND emr_tokenbooking.status != 'entered_in_error'
  AND emr_schedulableresource.facility_id = <facility_id>  -- drop line + both JOINs for all facilities
  [[AND {{date_filter}}]]
GROUP BY 1 ORDER BY 1;
```
Status breakdown: same query, `GROUP BY emr_tokenbooking.status`. Per practitioner: add `LEFT JOIN users_user ON emr_schedulableresource.user_id = users_user.id AND users_user.deleted = false`.
**emr_tokenslot**: `start_datetime, end_datetime, resource_id → emr_schedulableresource`.
**emr_schedulableresource**: `user_id → users_user (NULL if not a person), healthcare_service_id, location_id, resource_type, facility_id`.
**emr_schedule**/**emr_availability**: `name, valid_from, valid_to, resource_id, charge_item_definition_id, revisit_charge_item_definition_id (cheaper rebooking price within revisit_allowed_days), revisit_allowed_days` / `slot_type, slot_size_in_minutes, tokens_per_slot, availability (jsonb weekly pattern), schedule_id`.
**emr_token** (walk-in, distinct from bookings): `number, status (UPPERCASE: CREATED/FULFILLED/IN_PROGRESS/CANCELLED/UNFULFILLED/ENTERED_IN_ERROR), patient_id, facility_id, booking_id, queue_id`. **emr_tokenqueue**: `name, date, resource_id, facility_id`.
**emr_healthcareservice**: `name, service_type (jsonb), internal_type, facility_id`.

### 7.8 Facilities, locations, organisations

**facility_facility**: `name, facility_type, is_active, verified, address, pincode, phone_number, geo_organization_id`.
**emr_facilitylocation** (beds/rooms/wards): `name, status (active/inactive), operational_status, system_availability_status (available/reserved — not a reliable occupancy signal, see below), form (enum: si, bu, wi, wa, lvl, co, ro, bd, ve, ho, ca, rd, area, jdn, vi — bd=bed, wa=ward, ro=room, ve=vehicle, bu=building; remaining codes are deployment-defined, run a discovery query if a report depends on them), parent_id, root_location_id, facility_id, current_encounter_id (authoritative occupancy pointer, nullable)`.
`system_availability_status` is **not a reliable occupancy signal** — a bed can be marked `reserved` with no encounter attached, or marked `available` while actually occupied. Use `current_encounter_id IS NOT NULL` as the ground truth instead, joined directly to `emr_encounter` (not via `emr_facilitylocationencounter` or this flag). Don't restrict `encounter_class` for occupancy either — occupied beds span several classes (`imp/hh/obsenc/amb/emer`), only filter it if the user asks for inpatients specifically.
The hierarchy above a bed is **not a fixed depth** — typically floor → ward → bed (so the direct parent is the ward and the grandparent the floor), but a deployment can add a room level or skip one. Checking only the direct parent can show the wrong level, so check parent **and** grandparent (§8, `patterns.md`) and confirm with the user which level they call a ward. **Do not** resolve the ward via `emr_facilitylocation.parent_cache` / `form = 'wa'` — tested on a real deployment, it matched no ward for any bed (all 484 beds came back as "No ward"), so `parent_cache` and the `form` codes can't be relied on in the data.
**emr_facilitylocationencounter** (bed assignment history): `start_datetime, end_datetime, status, encounter_id, location_id`.
**emr_organization** (geo/govt hierarchy): `name, org_type (govt/role/team/product_supplier), level_cache, parent_id, root_org_id, parent_cache (ancestor IDs), metadata (jsonb: govt_org_type), active`. Depth varies per deployment (only 0=state/1=district stable) — discover shape first (§6, `discovery.md`), filter by `metadata->>'govt_org_type'` not hardcoded levels.
**emr_facilityorganization** (dept/team inside a facility, distinct from `emr_organization`): `name, org_type (root/dept/team), active, parent_id, facility_id`.
**emr_facilityorganizationuser**: `organization_id → emr_facilityorganization, user_id, role_id → security_rolemodel`. "Users in dept X" = this + `emr_facilityorganization` (name ILIKE) + `users_user.is_active=TRUE`.
**Org membership links**: `emr_organizationuser` (user↔geo/govt/team org), `emr_encounterorganization` (encounter↔dept — department-wise encounter reports go here), `emr_patientorganization` (patient↔geo org) — all just `*_id, organization_id, deleted`.
**emr_tagconfig**: `display (tag name), description, category, parent_id → emr_tagconfig, root_tag_config_id, level_cache, has_children, resource, facility_id`.

### 7.9 Users, roles, and other tables

**users_user**: `username, first_name, last_name, email, phone_number, user_type (doctor/nurse/staff/volunteer), gender, date_of_birth, date_joined, last_login, is_active, home_facility_id, geo_organization_id`. Active-user counts: `is_active = TRUE`.
**security_rolemodel**: `name, is_system, is_archived` — join via `role_id` columns for the role name.
**emr_resourcerequest** (referrals/transfers): `title, status, emergency, category, priority (int), reason (text), is_assigned_to_user (bool), origin_facility_id, assigned_facility_id, approving_facility_id (nullable), assigned_to_id → users_user (nullable), related_patient_id`. Current status values: `pending/approved/rejected/cancelled/transportation_to_be_arranged/transfer_in_progress/completed`, but legacy rows may be uppercase or spaced (`PENDING`, `'ON HOLD'`) — normalise with `LOWER(REPLACE(status, ' ', '_'))`.
**emr_device** (equipment): `identifier, status, availability_status, manufacturer, user_friendly_name, serial_number, current_encounter_id, current_location_id, facility_id`.
