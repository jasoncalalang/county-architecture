# Adding a second location: what established systems do

Read on 2026-12-30. "Source" lines report the page. "Inference" lines are mine. "Tested" lines come from a throwaway PostgreSQL 16 cluster.
A page marked (excerpt) was seen only as a search excerpt.

## 1. What each system does

### Shopify (locations)
- A store starts with one default location. [S1] A new location starts empty: existing products are not stocked or activated there. New products are added to every location at quantity 0. [S2][S3]
- Stock is per location and never pooled. A product has a separate active/inactive switch at each location. [S2]
- Delivery (zones by postcode or radius, minimum order, fee) is set up per location. [S4] The location that fulfils an order is chosen by routing rules, not by the customer record. [S5]
- One location: the "Default location" section shows only with more than one active location [S5], and the analytics location filter is hidden with one [S6].
- Transfer: Draft (nothing reserved) > Ready to ship (optional; reserved at origin) > In progress (incoming at destination) > Transferred; or Canceled. "Mark as transferred" does it in one step when goods have already moved. Origin and destination are fixed once processed. [S7]
- Receipt per line: Accept, Reject (recorded, changes no stock anywhere) or Cancel (never shipped; returns to origin). A partial receipt stays In progress. Received quantities can be corrected later. [S8]
- The whole transfer can be cancelled only in Draft or Ready to ship. [S8]
- Order: staff can change the fulfilment location, but not for a local delivery order. [S9]
- Staff: POS staff are assigned locations. They still see stock at all locations, and see other locations' orders only with an extra permission. [S10]
- Closing: deactivate first, then delete. Open orders and transfers must be finished or reassigned, the default location cannot be deactivated, one active location must remain, and history stays in reports. [S3]

### Square (locations)
- Sign-up creates the first location. A location has its own name, address, time zone, hours, bank account, language and reporting. Its item library can be matched from another location on creation. It cannot be deleted, only deactivated. [Q1]
- Online delivery is set per location: ordering hours (same as the location's, or different), delivery area, fee, minimum order. [Q2] There is a cut-off time; later orders go to the next day. [Q3]
- Customer profiles are records of the seller account, not of a location. [Q4]
- Transfer: DRAFT (editable, deletable, no stock change) > STARTED (leaves source, IN_TRANSIT) > PARTIALLY_RECEIVED > COMPLETED, or CANCELED. Receipt splits into received, damaged (to WASTE at destination) and cancelled (back to source). [Q5]
- Cancelling after start returns what was not received to the source; what was received stays. [Q6] The dashboard also has "Transfer instantly". An edit cannot go below the quantity already received. Items must be available at both locations. [Q7]
- Staff: assigned locations limit items, reports and other data. Someone assigned to A has no access to B. [Q8] In the API, a seller with one location gets staff assigned to it automatically; with several, new staff have none until told. [Q9] (excerpt)
- Reports: a location selector on the sales summary. [Q10] (excerpt)

### Odoo (warehouses)
- Every database has a pre-configured warehouse with the company's address. A new one needs a name, short code (printed on documents), address and company. "Resupply From" appears only with multiple warehouses. [O1]
- A transfer between warehouses is two documents: a delivery from the source and a receipt at the destination. Between them, stock sits in "Inter-warehouse transit" [O2], still owned by the company and still in its valuation [O3].
- A default warehouse can be set per user once there is more than one. [O4] A sales quotation has a Warehouse field. [O2]
- Partial receipt creates a second document (backorder). I found this only in vendor forum posts, not in the manual. [O5] (excerpt)

### ERPNext (warehouses)
- Balance is kept for each item and warehouse pair. Warehouses form a tree. One can be disabled. [E1]
- Transfer: one-step Material Transfer, or two steps with "Add to Transit" into a warehouse of type Transit, then "End Transit" at the destination. [E2] Stock is available at the destination only after the receiver confirms. [E3]
- Correction after submit is cancel and amend. [E2]
- Staff: limited with User Permissions on linked records, one of which can be the user's default. With none set, "see everything" or "see nothing" is a system setting. [E4]

### Zoho Inventory (locations, formerly warehouses and branches)
- Off until the admin enables it. The existing organisation becomes the Head Office / primary location. It cannot be switched off again. [Z1]
- Transactions from before that belong to the head office. New ones default to it, and staff must pick the branch by hand each time. [Z2]
- Per location: number series and address on documents, stock, primary contact, users. [Z1][Z2]
- Transfer: Draft > In Transit > Transferred, plus "Transfer and Receive" in one step. The help page shows receipt of the whole order only [Z3]; the API also lists `partially_transferred` and `void` [Z4]. The help page documents delete, not cancel. [Z3]
- Location on a transaction cannot be changed after payment or credit is recorded. [Z5] An estimate for one branch cannot become another branch's invoice. Payments can be taken across branches. [Z2]
- Reports: one branch, or all together, with an optional branch column. Not available on some reports. [Z2] Location with transactions: inactive only, never deleted. [Z6]

## 2. Where they agree
1. The business always has one location, even before the owner knows it. The first is created or converted for them, and old records belong to it.
2. Stock is per (location, product). The product itself, its name and its description belong to the business.
3. A new location starts with zero stock.
4. An order carries one location (Shopify may split fulfilment). Reports are the same reports with a location filter, plus "all".
5. Stock that has left is in neither location, but is still the business's. Every system also offers a one-step transfer.
6. A location that has been used is closed, not erased.
7. Customers belong to the business. No page I read gives a customer a home location or a "move customer" action.

## 3. Where they differ, and the likely reason (reasons are inference)
| Point | Split | Likely reason |
|---|---|---|
| Who picks the location | Shopify: rules. Zoho, Odoo: staff or a default. | Shopify ships parcels; the others serve a counter or a sales desk |
| Reserve before dispatch | Shopify has Ready to ship. Square and Zoho do not. | Larger warehouses pick long before the truck leaves |
| Cancel in transit | Square: whole remainder returns to source. Shopify: per line, at receipt only. | Shopify makes the receiver say what happened to each item |
| Damaged or short | Square: waste at destination. Shopify: Reject, no stock effect. | Square keeps a loss record; Shopify leaves it to a stock adjustment |
| Staff limits | Square hides other locations. Shopify shows stock but not orders. | Shopify wants staff to be able to say "the other shop has it" |
| Turning it on | Zoho: explicit, one way. Shopify, Square: just add a location. | Zoho also changes tax and number series |

## 4. Pitfalls they document
- Received but not sellable: transferring stock does not activate the product, so Available shows a dash. [S2]
- Everything lands on the head office because staff forget to choose. [Z2]
- Orders split or oversell when no single location has everything. [S5]
- Closing a location with open orders or transfers is blocked until they are dealt with. [S3]
- A wrong origin or destination cannot be edited after dispatch; cancel or duplicate instead. [S8]
- Carrier says delivered, stock does not change: someone must still press Received. [Z3]

## 5. What looks right for a wholesaler with tens of products (all inference)
**Moves to the location:** stock, cut-off, delivery days and closed dates, address and contact, each order (copied at order time, never recomputed), stock movements.
**Stays with the business:** products, photos, units, prices and price tiers, customers and their order links, payment details, owner login, order numbering. Prices per location were not researched; leave them out until asked.
**One location:** show no picker, filter, column or transfer screen, and keep today's words. The only new thing is "Add a branch". Adding the second reveals the rest.
**New branch:** copy cut-off and delivery days from the first and let the owner change them; stock starts at 0. Avoid a per-branch activation switch at first: zero stock already says it, and the switch is Shopify's most repeated pitfall.
**Transfer:** Draft is optional. Sent (leaves A, in transit) > Received, or Cancelled. Offer "Already moved" as one step. On receipt ask for the received count per product and what happened to the rest: still coming, came back, or lost/damaged. Cancel in transit returns only what is not yet received. Each step needs an idempotency key and a status check under lock, so a double tap cannot receive twice.
**Customer:** each has one home branch, which decides stock, cut-off and delivery days on the order page. Resellers should not choose. Moving changes future orders only; open orders keep their branch unless the owner moves each one, which must release stock at A and reserve at B in one transaction, or fail. The order link must survive the move. No vendor documents this, so it needs the owner's decision.
**Reports:** same report, All branches first, then a filter. Show in-transit as its own line so branch totals plus transit equal the business total.
**Staff:** limits matter only when staff have logins. If only the owner signs in, leave it out. If added later, copy Square (assigned branches; deny by default).
**Closing:** deactivate only. Block while there are open orders, stock, transit or assigned customers. Never close the last one.
**Naming trap:** Shopify's B2B "company location" is the buyer's shop, not the seller's branch. [S11]

## 6. PostgreSQL: widening a key that is in use
Example: `stock` key (tenant, product) becomes (tenant, location, product).

**What the manual says**
- `ADD COLUMN` with a non-volatile default, or none, does not rewrite the table. [P1]
- `NOT VALID` then `VALIDATE CONSTRAINT` avoids the long lock; validation takes only SHARE UPDATE EXCLUSIVE. [P1] In 17, NOT VALID covers only foreign keys and CHECK. [P2] The current manual (19) adds not-null.
- `SET NOT NULL` skips its scan if a valid CHECK already proves there are no nulls. [P2]
- `CREATE UNIQUE INDEX CONCURRENTLY` does not block writes but cannot run in a transaction block. A failed build leaves an INVALID index that may still enforce uniqueness: drop it and retry. [P3]
- `ADD CONSTRAINT ... PRIMARY KEY USING INDEX` is fast if the columns are already NOT NULL. [P1] Most ALTER TABLE forms take ACCESS EXCLUSIVE, which blocks reads too [P1][P4]; set `lock_timeout` [P5].
- `ON CONFLICT (cols)` needs a unique index on exactly those columns, or it raises an error. [P6]
- A foreign key must point at a primary key, unique constraint or non-partial unique index. [P7]

**Steps (inference from the above, core tested on 16)**
1. Release 1, migration: add `location_id` nullable; create one location per tenant; add the foreign key on (tenant, location) NOT VALID, then validate; add a BEFORE INSERT trigger that fills a null location with the tenant's first. The trigger covers inserts from the previous release.
2. Backfill nulls. Add CHECK (location_id IS NOT NULL) NOT VALID, validate, SET NOT NULL, drop the CHECK.
3. Build the wide unique index concurrently, in its own non-transactional migration. Keep the old key.
4. Release 1, code: read and write with the location everywhere, but do NOT allow a second location yet.
5. Release 2, once release 1 is the oldest version that can run or be rolled back to: re-point foreign keys that use the old key; in one transaction drop the old key and add the new one USING INDEX. Then drop the trigger and allow a second location.

**Tested on 16**
- With both keys, the old upsert works and the trigger fills the location.
- With both keys, a second location for the same product fails on the old key. So no second branch can exist before step 5.
- After the swap, the old upsert fails (42P10), and an old `UPDATE ... WHERE product = ?` silently changes both branches' rows. So step 5 cannot be rolled back to code from before release 1.
- Dropping the old key fails (2BP01) while a foreign key depends on it.
- **Both keys present and concurrent upserts:** 16 clients got duplicate-key errors from the index that ON CONFLICT did not name, with old and new code. With one key there were none. It was frequent when rows were being deleted and re-inserted, and seen once in about 81,000 when rows already existed. In steps 3 to 5, lock a parent row first or retry on 23505. `ON CONFLICT DO NOTHING` without a target did not fail.

For tables of this size a plain CREATE UNIQUE INDEX in a transaction would block writes only briefly. The release order above matters more than CONCURRENTLY.

## 7. Not settled
- No source shows moving a customer between branches, or what happens to their open orders.
- Delivery days per location were found only as hours, closed dates and cut-off, not as a weekly route.
- Odoo's partial receipt and Zoho's partial receipt and void are not described in the manuals I read.
- No Philippine rule was researched. Whether branches need their own registration or invoice series is a question for an accountant.

## Sources
Shopify, https://help.shopify.com/en/manual/ + : [S1] inventory-and-locations/setup/initial-inventory-setup (excerpt) [S2] inventory-and-locations/setup/multi-managed-inventory [S3] inventory-and-locations/locations/setup [S4] fulfillment/setup/delivery-methods/local-delivery [S5] inventory-and-locations/locations/fulfillment [S6] sell-in-person/getting-started/shopify-pos-from-admin/overview [S7] inventory-and-locations/inventory-transfers/creating-and-processing-transfers [S8] inventory-and-locations/inventory-transfers/receiving-and-managing-transfers [S9] fulfillment/fulfilling-orders/single-fulfillment [S10] sell-in-person/shopify-pos/staff-management/understanding-pos-staff-management [S11] b2b/sales-staff (excerpt)
Square, https://squareup.com/help/us/en/article/ + : [Q1] 5580-manage-multiple-locations-with-square [Q2] 8609-set-up-delivery-options-for-your-online-ordering-profile [Q3] 8608-set-up-pickup-options-for-your-online-ordering-profile [Q7] 8300-create-transfer-orders-with-square-for-retail [Q8] 8356-add-and-manage-team-members [Q10] 5381-in-app-summaries-and-reports. https://developer.squareup.com/docs/ + : [Q4] customers-api/what-it-does [Q5] transfer-orders-api [Q6] transfer-orders-api/transfer-orders-guide [Q9] team/integration
Odoo, https://www.odoo.com/ + : [O1] documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management/warehouses.html [O2] documentation/18.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/resupply_warehouses.html [O3] documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/inventory_management.html [O4] documentation/17.0/applications/services/field_service/product_management.html [O5] forum/help-1/can-you-explain-backorder-201603
ERPNext, https://docs.frappe.io/erpnext/ + : [E1] warehouse [E2] stock-entry [E3] how-to-manage-material-transfers-and-goods-in-transit [E4] user-permissions
Zoho, https://www.zoho.com/ + : [Z1] us/inventory/help/locations/basic-functions.html [Z2] inventory/help/branches/track-transactions.html (older Branches feature) [Z3] us/inventory/help/warehouses/transfer-orders.html [Z4] inventory/api/v1/transferorders/ [Z5] us/inventory/help/locations/other-actions.html [Z6] inventory/kb/locations/migrate-to-locations.html
PostgreSQL, https://www.postgresql.org/docs/ + : [P1] current/sql-altertable.html [P2] 17/sql-altertable.html [P3] current/sql-createindex.html [P4] 17/explicit-locking.html [P5] 17/runtime-config-client.html [P6] 17/sql-insert.html [P7] 17/ddl-constraints.html
