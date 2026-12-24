# Stock on hand for order-taking: what established systems do

Read on 2026-12-24. Sections 1 to 5 report sources. Section 6 is a local test. Sections 7 and 8 are
inference and are not decisions. "Source code" means the vendor's public repository, not its manual.

## 1. What each system does

### Shopify
- On hand = committed + unavailable + available. Committed = units in unfulfilled orders, reserved drafts and ready transfers. [S1]
- Placing an order lowers available and raises committed. Fulfilling lowers on hand and committed; available does not change. [S2][S3]
- Cancel has a "Restock inventory" box, ticked by default. A partly fulfilled order cannot be cancelled. [S4]
- Adjusting is "Set to" (after a count) or "Adjust by" (goods in or out). A reason is optional: correction, count, received, return restock, damaged, theft or loss, promotion or donation. [S5][S6]
- History shows date, activity, who, the change and the new total for each state. An order placed appears as committed +5, available -5. [S6]
- Default is to stop selling at zero; "Sell when out of stock" is per product. POS staff are only warned and may go below zero. [S7]
- Oversold units show as negative available. On hand goes below zero only once those orders are fulfilled. [S8]
- API writes take the last known quantity and fail if it is stale (compare and swap), and need an idempotency key. [S9]
- Low stock is not a product field in the pages read; it is an automation (Flow) with a threshold. [S10]

### Odoo
- Forecasted = on hand + incoming - outgoing. Confirming a sales order lowers forecasted. [O1][O2]
- Reservation is set per operation: at confirmation (only if stock is there), manual, or some days before delivery. [O3]
- An order can be confirmed without enough stock; the line turns red and stays unreserved. [O1]
- Cancelling a stock move unreserves it. A done move cannot be cancelled; a return must be made. (source code, 18.0) [O4]
- A count is recorded, then applied; applying writes a move for the difference, with a reason text. Reverting adds a new "[reverted]" line and keeps the old one. [O5]
- Reordering rule: minimum and maximum, triggered when *forecasted* falls below the minimum. [O6]

### ERPNext
- Projected = actual + planned + requested + ordered - reserved quantities. "Reserved Qty" rises when a sales order is submitted and falls on delivery. [E1]
- That figure is demand, not a hold. A hold is a separate, optional Stock Reservation Entry, which other transactions cannot use; partial holds are optional. [E2]
- Reserved Qty is recomputed from submitted order lines whose order is not On Hold or Closed, less delivered. (source code, v15) [E3]
- The ledger is append-only: cancelling adds an opposite row. Do not delete ledger rows. [E4]
- Negative stock is refused unless allowed globally or per item. [E5]
- Reconciliation *sets* the balance at a posting date and time. [E6]
- Reorder is per warehouse (level and quantity). Suggested level = safety stock + average daily use x lead time. [E7] Projected quantity is what the re-order point is monitored against. [E1]

### Zoho Inventory
- Available for sale = stock on hand - committed. Committed = on a sales order, not yet shipped (physical mode) or not yet invoiced (accounting mode). [Z1]
- Zoho's own reporting formula for committed sums order lines whose status is not draft or void, less invoiced and cancelled quantity. So voiding releases it. [Z2]
- Adjustments need a reason from an editable list. A used reason can only be made inactive. Enter the new quantity or the change; the other is worked out. [Z3]
- Two separate settings: prevent stock below zero, or show an out-of-stock warning that can be passed. The block covers accounting stock only, not shipments. [Z4]
- Low stock = stock *on hand* below the reorder level. An item with no level is never flagged. [Z5]

### Square
- On hand is total stock. Available is on hand less stock committed to open checks, saved carts and scheduled orders. [Q1]
- Count = all adjustments since the last physical count, ordered by the time each happened, not the time it arrived. [Q2]
- With tracking on, every change needs a reason. Each reason has a fixed direction, up or down. Food-relevant ones: received, damaged, spoilage or waste, samples, internal use, vendor return. "Sale", "recount" and "cancelled sale" are system-only. [Q1][Q3]
- Low-stock alert when the in-stock count falls below a per-item threshold: a marker on the list, plus an email after closing time. [Q4]

## 2. Where they agree
- Three numbers: on hand (physical), committed (promised), available = on hand - committed (less any units set aside).
- Placing an order does not change on hand. On hand falls when goods leave (Zoho accounting mode: when invoiced; Square: when paid or completed).
- Cancelling before delivery gives the promise back. After delivery it is a return, a new movement.
- Every manual change leaves a record. ERPNext and Odoo correct by adding a line, not editing one.
- Overselling is a per-item or organisation choice in Shopify, ERPNext and Zoho.

## 3. Where they differ, and why
| Question | Positions | Likely reason (inferred) |
|---|---|---|
| Not enough stock at order time | Shopify refuses buyers; Odoo confirms and leaves unreserved; Zoho blocks or warns | Anonymous buyers versus staff who can buy more in |
| Committed: stored or worked out | ERPNext and Zoho reporting work it out from open orders; Shopify and Odoo keep reservations | Volume, warehouses, lots |
| Low stock compared with | Zoho on hand; Square in-stock; Odoo forecasted; ERPNext projected | The last two know incoming purchases |
| Reason | Required in Square and Zoho; optional in Shopify; free text in Odoo | Audit needs |
| Recount | Shopify applies the difference; ERPNext sets a balance at a time; Square orders by time counted | Offline tills, back-dating |

## 4. The two hard cases

### Turning tracking on when orders are already open
- **Odoo** refuses if the product has done moves or is currently reserved, and says to unreserve first. (source code, 18.0) [O7]
- **ERPNext** freezes the setting once a ledger entry exists [E8], and refuses when a submitted sales order holds the item, because reserved quantity depends on it. (source code, v15) [E9]
- **Square** bulk-enable sets the count to 0 for items never counted; its help says to adjust afterwards so they are not marked sold out. [Q5]
- **Shopify** asks for the number of *available* units when tracking is turned on. [S7] The pages read do not say what happens to orders placed earlier.
- **Zoho**: no statement found.
- Forum users meeting the Odoo block duplicate the product and archive the old one. [O8] That loses the product's history.

### Recounts while orders are open
- **Odoo** warns that stock can move between counting and applying, and asks for confirmation. [O5]
- **Shopify** compares counted with expected *on hand*, and approval applies the difference. [S11] Its API example: a blind "set to 90" after a sale loses 20 units; compare and swap refuses it. [S9]
- **Square** says never to compute a level and send it as a count; send a change instead. A sale timed before the count does not lower it again. [Q2]
- **Odoo**: setting to zero a product reserved for orders makes the forecast negative and marks it unavailable for those deliveries. [O5] So a count below committed is accepted and shown.

## 5. Preventing overselling in PostgreSQL
- Read Committed is the default. An UPDATE that meets a locked row waits, then re-checks its WHERE against the *new* row version. [P1] So `UPDATE ... SET committed = committed + n WHERE id = ? AND on_hand - committed >= n` is safe on one row; 0 rows updated means not enough, and is not an error. [P1][P2]
- The same command does **not** see the other transaction's effect on *other* rows. [P1] CYBERTEC shows FOR UPDATE returning a new total beside old child rows. [C1]
- Deadlock: the best defence is to take locks in one consistent order everywhere, strongest mode first. Otherwise retry. [P3] Deadlock is SQLSTATE 40P01; retry the whole transaction, including the decisions. [P4]
- Row locks can be taken in order with `ORDER BY ... FOR UPDATE`; ORDER BY is applied first. Results can look out of order only if the sort column changes, which an id does not. [P2][P5]
- `FOR UPDATE` blocks inserts of rows that reference the locked row by foreign key; `FOR NO KEY UPDATE` does not, and is what a normal UPDATE takes. [P3][C2]
- A CHECK sees only its own row; one that reads other rows is not supported. [P6] It can protect `on_hand >= 0`, not "sum of open orders <= on hand".
- `SKIP LOCKED` gives an inconsistent view and is for queue-like tables. [P5] Shopify uses it with one row per unit because one quantity row could not take flash-sale load; the same article reports deadlocks fixed by one table order, and gains from keeping reservations and ledger in one database. [S12] A wholesaler does not have that load (inferred).

## 6. Local test (PostgreSQL 16, Read Committed, two sessions each wanting 7 of 10)
| Pattern | Result |
|---|---|
| Stored counter, conditional UPDATE | second got 0 rows; correct |
| Sum of order lines inside the statement that takes the lock | both succeeded, 14 sold of 10; **oversold** |
| Lock the product row, then sum in the *next* statement | second refused; correct |
| Two products updated in opposite order | deadlock detected |
| Two products updated in the same order | no deadlock |

## 7. What looks right for tens of products (inferred)
1. Store **on hand**; show committed and available beside it. Do not add incoming, locations, lots or an "unavailable" state; damaged goods leave through an adjustment.
2. **Work committed out from open order lines** rather than storing it. Cancelling releases it with no extra write, it cannot drift, and orders placed before tracking count at once. A stored counter is the alternative: one statement, but every status change must keep it right and turning tracking on needs a backfill.
3. **Placing an order**, one transaction: lock the *product* rows (they always exist, tracked or not) `ORDER BY id FOR NO KEY UPDATE`; in a **separate** statement read tracking, on hand and committed; refuse the whole order naming the short lines; insert. Merge duplicate lines for one product first. Fit this into the lock order the code already has.
4. Every path that raises committed or changes on hand takes the same lock: place, edit up, reopen, deliver, adjust, recount, turn tracking on or off. Test each in pairs, including two orders listing the same products in opposite order.
5. **On hand falls when goods leave**, once per order. Make that movement unique per order line, so a retry cannot deduct twice.
6. **Movement ledger, append-only**: product, change, resulting on hand, reason, optional note, order if any, who, when. Correct with a new line. Manual reasons: received, returned, damaged, spoiled, lost, samples or own use, correction. System reasons: opening count, recount, delivered.
7. **Two owner actions**: "Received or removed" sends a change; "Count" sends the counted total plus the on hand the screen showed. If on hand has changed since, refuse and show the new figure. Both take an idempotency key.
8. **Turning tracking on**: require a count of everything physically there, *including* goods set aside for open orders, and show "N already promised, so M available" before saving. Do not start at zero (Square) or refuse (Odoo, ERPNext).
9. **Never refuse a true count** because it is below committed. Save it, show available as negative ("short by 4") and list the affected orders. So no CHECK of the form `committed <= on_hand`.
10. **Resellers get a hard stop; the owner gets a warning**, as Shopify separates online buyers from staff.
11. **Low stock**: optional reorder point per product, flag when *available* is at or below it; no point set, no flag. Available, because goods already promised cannot be sold again. A flag on the list is enough to start.

## 8. Pitfalls and what the sources did not settle
- Labels confuse people even in vendor help: one Square page describes "Stock" as available and "Available to sell" as on hand [Q6], against its own definition [Q1]. Use plain words and show the sum.
- At or below, or strictly below? Odoo's own pages say both [O6][O9].
- When goods leave: at hand-over, at "ready", or at payment? The business must say. The systems differ.
- An order delivered when on hand is too low: go negative (Shopify), or ask for a recount first? This decides whether `CHECK (on_hand >= 0)` is right.
- May a reseller see the exact quantity left, or only "not enough stock"? See section 9.
- Whole units or part-kilos? Not researched. No Philippine-specific source was read.
- Do old unfulfilled orders hold stock for ever? No expiry for confirmed orders was found in these pages; see section 9.

## 9. Second reading: the questions the ADR left open
Read later on 2026-12-24.

### Does a buyer learn how much is left?
- **WooCommerce** has a "Never show amount" display setting [W1], but the cart's own error still says "we do not have enough ... to fulfill your order (N available)". (source code, trunk) [W2] A shop owner who had hidden stock asked how to remove it, and noted that the quantity box's maximum shows it as well. [W3]
- **NetSuite** lists the short items at checkout and how many are left; a box decides whether the figure is shown. [N1]
- **Shopify** adds the most it can to the cart and says "You can't add more", so the buyer reads the figure from the cart. [S13]
- **Wholesale portals**: Traede shows stock to buyers by default and can hide it. [T1] Cin7 Omni can hide it. [K1] Sana Commerce can show the amount, a text or an indicator, per type of customer. [A1]
- Inferred: where the figure can be found by trying smaller amounts, hiding it slows a buyer down and does not stop them.

### Do old orders hold stock for ever?
- **WooCommerce** cancels unpaid checkout orders after the "Hold stock" minutes; an order on hold for a bank transfer keeps its stock. (an extension's manual) [W4]
- **SKU.io** can release a reserved unpaid order after a set number of days; it is a choice per sales channel. [U1]
- **Kerridge** releases temporary holds after a set number of days and can email the day before; permanent holds stay. [D1]
- Inferred: releasing by itself goes with waiting for a payment, or with telling someone first.

### Who may write goods off?
- Guidance for small teams accepts that duties cannot be fully split, and asks for compensating controls: a second look by management, periodic counts and logs that are watched. [L1]

## Sources
Shopify help = https://help.shopify.com/en/manual ; Odoo 19 = https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage ; PG = https://www.postgresql.org/docs/current
- S1 Shopify help /inventory-and-locations/fundamentals/inventory-states ; S2 https://shopify.dev/docs/apps/build/inventory-management-apps ; S3 Shopify help /inventory-and-locations/fundamentals/understanding-inventory-management ; S4 Shopify help /fulfillment/managing-orders/canceling-orders
- S5 Shopify help /inventory-and-locations/adjusting-inventory/adjusting-inventory-quantities ; S6 same folder /adjustment-history ; S7 Shopify help /inventory-and-locations/setup/initial-inventory-setup and /setup/selling-when-out-of-stock ; S8 Shopify help /reports-and-analytics/shopify-reports/report-types/default-reports/inventory-reports
- S9 https://shopify.dev/docs/apps/build/inventory-management-apps/manage-quantities-states ; S10 (search excerpt only) Shopify help /shopify-flow/getting-started/workflow-examples ; S11 Shopify help /inventory-and-locations/inventory-counts ; S12 https://shopify.engineering/scaling-inventory-reservations
- O1 https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/inventory/shipping_receiving/reservation_methods/at_confirmation.html ; O2 Odoo 19 /reporting/forecast.html ; O3 the O1 folder's parent, reservation_methods.html ; O5 Odoo 19 /inventory_management/count_products.html ; O6 Odoo 19 /replenishment/reordering_rules.html ; O9 Odoo 19 /replenishment.html
- O4 https://raw.githubusercontent.com/odoo/odoo/18.0/addons/stock/models/stock_move.py ; O7 same folder /product.py ; O8 https://www.odoo.com/forum/help-1/how-to-update-product-type-from-consumable-to-tracked-after-a-sale-has-already-been-completed-263762
- E1 https://docs.frappe.io/erpnext/projected-quantity.md ; E2 same site /stock-reservation.md ; E4 /immutable-ledger-in-erpnext ; E5 /stock-settings.md ; E6 /stock-reconciliation.md ; E7 /item.md ; E8 /maintain-stock-field-frozen-in-item-master.md
- E3 https://raw.githubusercontent.com/frappe/erpnext/version-15/erpnext/stock/stock_balance.py ; E9 same folder /doctype/item/item.py
- Z1 https://www.zoho.com/us/inventory/kb/items/stock-tracking-mode.md ; Z2 https://www.zoho.com/analytics/help/connectors/zoho-inventory.html ; Z3 https://www.zoho.com/us/inventory/help/items/inventory-adjustments.html ; Z4 https://www.zoho.com/us/inventory/help/settings/preferences.html ; Z5 https://www.zoho.com/us/inventory/kb/items/item-low-stock.html
- Q1 https://squareup.com/help/us/en/article/8495-beta-item-availability ; Q2 https://developer.squareup.com/docs/inventory-api/how-it-works ; Q3 same folder /adjustment-reasons ; Q4 https://squareup.com/help/us/en/article/8333-create-inventory-alerts ; Q5 and Q6 https://squareup.com/help/us/en/article/8330-use-inventory-tracking-for-square-invoices (Q5's sold-out remark: search excerpt of article 7746)
- P1 PG /transaction-iso.html ; P2 PG /sql-update.html ; P3 PG /explicit-locking.html ; P4 PG /mvcc-serialization-failure-handling.html ; P5 PG /sql-select.html ; P6 PG /ddl-constraints.html
- C1 https://www.cybertec-postgresql.com/en/transaction-anomalies-with-select-for-update/ ; C2 https://www.cybertec-postgresql.com/en/select-for-update-considered-harmful-postgresql/
- W1 https://woocommerce.com/document/configuring-woocommerce-settings/products/ ; W2 https://raw.githubusercontent.com/woocommerce/woocommerce/trunk/plugins/woocommerce/includes/class-wc-cart.php ; W3 https://stackoverflow.com/questions/45302593/remove-the-stock-quantity-from-woocommerce-cart-error-messages ; W4 (search excerpt only) https://woocommerce.com/document/elite-balance/checkout-and-wallet-payments/
- N1 https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/article_0304044915.html ; S13 https://shopify.dev/docs/api/ajax/reference/cart ; T1 https://help.traede.com/hc/en-us/articles/14608849412625-Show-hide-available-quantities-in-B2B-webshop ; K1 https://help.omni.cin7.com/hc/en-us/articles/9052674306319-Stock-settings ; A1 https://support.sana-commerce.com/Content/Sana-User-Guide/Inventory/Stock-Presentation.htm
- U1 https://www.sku.io/docs/release-notes/2026/07/18/unpaid-orders/ ; D1 https://cary.kerridgecsna.com/ca/secdoc/dis_mapcap/content/Concepts_and_Situations/Holds%20(Unconfirmed%20Orders).htm ; L1 https://preventloss.org/articles/segregation-of-duties-inventory-purchasing-examples.html
