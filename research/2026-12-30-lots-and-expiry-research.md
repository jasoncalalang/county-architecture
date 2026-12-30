# Lots and expiry for a small food wholesaler: what established systems do

Read on 2026-12-30. Sections 1 to 5 report sources; section 6 is a local test; section 7 is inference, not decision.
"Source code" means the vendor's public repository, on the branch named, which can differ from the current manual.
FEFO = first expiry, first out.

## 1. What each system does

### Odoo
- A lot is made on the receipt, or in advance on the lot page. A tracked product cannot be received without one. By default a delivery can only use existing lots. [O1]
- On a receipt the number is typed or pasted. On the lot page the next number is offered and can be overwritten. A separate field holds an in-house reference next to the supplier's number. [O1]
- Expiry is worked out as receipt date plus the product's shelf-life days, and can be overwritten. Three more dates hang off it: best before, removal, alert. [O2]
- FEFO sorts by *removal* date, not expiry. The lot is chosen when the order is confirmed; a person can change lots and quantities on the delivery. [O1][O3]
- Expired lot: skipped when stock is reserved; if a person delivers one anyway, a dialog says it is expired and asks to confirm. (source code, 18.0) [O4][O5]
- A count has one line per lot, with an optional expiry column, and can create a lot. Scrap asks for the lot and can be started from the lot page. [O6][O7]
- Turning lots on with goods in stock only warns. The manual's way out is two adjustments: count the old line to zero, then add the goods back under a lot. It says switching late "can lead to inconsistent records". [O8]
- Untracked goods stay as a line with no lot and count as available. (source code, 18.0) [O5]
- Expiring soon: a filter on the lot list, plus a reminder to the person responsible for the product. The manual says it is sent when the expiry date passes; the 18.0 code sends it at the *alert* date, once. [O2][O4]

### ERPNext
- A batch is made by hand first, or automatically on receipt from a number series if none is typed. Every stock transaction must name one. [E1]
- Expiry is per item: "Has Expiry Date". Missing expiry is filled from manufacturing date plus shelf life; with neither, saving is refused. (source code, v15) [E2]
- Automatic picking follows a company setting: FIFO, LIFO or Expiry. A person can enter batches instead and split a line. [E1][E3]
- Expired batch: left out of the pick list and refused on a delivery, measured against the document's *posting date*. "Material Issue" and "Material Transfer" are exempt, so expired goods can still be moved or removed. (source code, v15) [E4]
- A batch cannot go negative unless allowed for that batch or for all. It can be set "Disabled". [E1]
- A count can cover chosen batches, or all. "All" zeroes every batch that is not listed. [E5]
- Batch tracking cannot be turned on once the item has stock transactions. [E1]
- Expiring soon: a report with from and to dates: item, batch, quantity, expires on, days left. Batches with stock only, soonest first. (source code, v15) [E6]

### Zoho Inventory
- Batches are added on a bill, a receive, an adjustment, with opening stock, or on the item page. Fields: batch number, manufacturer batch number, made on, expires on. [Z1][Z2]
- Naming a batch is optional unless "Mandate" is ticked. If not, a banner on the transaction and a "missing details" report show what is still to be filled in. Duplicate batch numbers are a setting. [Z3]
- The picker is sorted soonest expiry first; the person picks. [Z4]
- Expired batch: staff said twice on the forum, most recently "1 year ago", that sale of expired batches cannot be restricted. [Z5] No later change was found. A batch can be marked inactive. [Z2]
- Expiring soon: the batch report filtered to the next 30, 60 or 90 days, hiding empty batches: expiry, remaining stock, batch. [Z6] Opening a batch shows where it came from and which customers got it. [Z7]
- Turning it on for an item already in stock: no statement found.

### Cin7 Core
- Batch number and expiry are entered when goods are received; the number is generated if left blank. Uniqueness is *not* checked. [C1][C2]
- Expiry is mandatory for a FEFO product. (The same page's conversion table calls it optional when switching from FIFO.) [C1][C2]
- FEFO is a property of the product. An auto-picked FEFO batch cannot be changed on the web; "Special" products let a person choose. Scanning another batch can be ignored, warned about, or refused, by setting. [C2][C3]
- Expired batch: a setting leaves it out of automatic picking, but "does not apply validation to manual scanning/selection". [C2]
- Turning batches on for goods in stock: enter one batch number and expiry, applied to all stock that has none. [C2]
- Lot expiry report: batches expiring before a chosen date, with quantity on hand. [C4]
- A user asks for the expiry date on the write-off screen, which shows only the batch number. [C5]

### Katana
- A batch is typed on receipt or adjustment. Number unique per variant; expiry optional. [K1][K2]
- Lots may be filled in later: delivery is not blocked unless "Require traceability" is on, and batches on finished documents can be edited. [K3]
- A person picks for normal orders. Imported shop orders are filled automatically: soonest expiry, then oldest, expired skipped, and what is left goes to "Unbatched", which may go negative. [K3]
- Expired batch: "cannot be added to new orders", and listed last. The same page also says this applies after more than one month. [K1]
- Adjustments should name a batch; "expired" is a given reason to reduce one. [K2]
- Turning it on moves all present stock into one placeholder, **"Unbatched"**. It can be sold, cannot hold an expiry date, and is emptied by an adjustment that takes from it and adds to a real batch, net zero. [K4][K2]

### Square
- No lot or expiry field was found in the help pages searched. Square staff called expiry tracking "a common request" in September 2025; sellers use a third-party tool. [Q1]

## 2. Where they agree
- A lot belongs to one product or variant, starts when goods arrive, and holds number, expiry and quantity. The product's total is the sum of its lots.
- The number is typed from the pack; Odoo, ERPNext and Cin7 can generate one.
- Where automatic picking is on, one line may be filled from several lots, soonest first.
- Automatic picking skips expired lots. No page read describes an automatic write-off: a person removes them, naming the lot.
- The expiring list shows lots with stock left, soonest first, for a period the reader chooses.
- The delivery keeps the lots it used, so one lot can be traced to its customers.

## 3. Where they differ, and why
| Question | Positions | Likely reason (inferred) |
|---|---|---|
| Expired lot at delivery | ERPNext refuses; Odoo asks to confirm; Katana hides it; Cin7 only auto-pick skips it; Zoho lets it through | Pharmacy-grade control versus general trade |
| Changing the lot chosen | Free in Odoo, ERPNext, Katana; fixed in Cin7 FEFO on the web | In Cin7 the lot also sets the cost |
| Goods with no lot | Odoo and Katana keep a "no lot" balance; ERPNext forbids it; Cin7 gives all one lot | Whether tracking can start late |
| Expiry required | Cin7 FEFO and ERPNext (per item) yes; Katana no; Odoo fills it in | Not all goods expire |
| Lot missing on a document | ERPNext and Odoo refuse; Katana and Zoho let you finish and flag it | Speed at the door versus clean records |

## 4. Pitfalls they document
- **The expiry day itself.** In ERPNext three screens disagreed on whether a batch expiring today is usable; the fix made the day inclusive. [E7]
- **One lot chosen for a line that needs two.** ERPNext put a line of 5 on a lot of 3, and failed later with a confusing negative-stock error. [E8]
- **Checking expiry on a document that moves nothing.** An invoice was refused because the batch had expired *after* delivery. [E9]
- **Filling expiry from shelf life** gives a date nobody read off the pack (Odoo uses the receipt date). The risk is inferred.
- **Duplicate lot numbers** happen when suppliers number the same way. [C1]
- **Switching late.** ERPNext forbids it, Odoo needs two adjustments. Katana's placeholder is the gentlest.
- **The placeholder can go negative** when more leaves than the lots explain. [K4]
- **Write-off without the date in view** makes people keep a second screen open. [C5]

## 5. Philippine rules on lots and expiry (not legal advice)
- **Food Safety Act (RA 10611), section 27**: a food business operator must be able to identify who supplied it with food and which other businesses it supplied, and give this to the regulator on demand. [P1]
- **Its rules (Joint DA-DOH AO 2015-0007), rule 27.1**: the system must show "at the minimum where the food/food ingredient immediately came from and where it will immediately proceed". Rule 14a.6: have a recall programme. In the text read, the traceability rules do not name a lot number or an expiry date and give no period for keeping records. [P2]
- **Unsafe food in a lot**: all food in that "batch, lot or consignment" is presumed unsafe. [P1] So without lot records a recall covers more goods (inferred).
- **Recall (FDA Circular 2016-012)** covers wholesalers. The recall notice carries the lot or batch number; establishments are contacted "as per distribution records"; reports count what is on hand and what came back. Others in the chain must cooperate with the holder of the authorisation. [P3] A 2024 draft would add mock recalls; whether it was issued was not found. [P4]
- **Expired food**: the Consumer Act (RA 7394) defines the expiry date as the one "after which it is no longer permissible to sell them". Its list of prohibited acts names expired drugs and devices, not food. [P5] The labelling order says that after the date "the food should not be regarded as marketable". [P6] Using expired ingredients is adulteration under RA 10611. [P1]
- **On the label (AO 2014-0030)**: prepackaged food carries a lot code and an expiry date (alcoholic drinks need no date), written day, month in words, year. [P6] The FDA says "Best before" is not accepted in its place. [P7]
- **Licence (AO 2014-0029)**: covers wholesalers of processed food, not fresh or raw food; it asks for good distribution and storage practice and says nothing about lot records. [P8] A draft to replace it was open for comment in late 2024 [P9]; its outcome was not found.
- Short version: supplier-in and customer-out are required by law. Lots are the practical way to answer a recall; no text read makes a small wholesaler record them.

## 6. PostgreSQL
- Ascending order puts nulls last, so a lot with no expiry comes after all dated ones. [G1]
- A plain unique index allows many rows with a null; `NULLS NOT DISTINCT` does not. [G2] A partial unique index also works for "one no-lot row per variant". [G2]
- Row locks cannot be combined with aggregation. [G3] Lock first, then calculate in the next statement.
- Local test, PostgreSQL 16, 5 wanted from lots of 2, 5 and 5, the last two with the same date: a running sum ordered by date alone took **2**, because rows with equal dates are summed together by default. [G3] Ordered by date *and id* it took 2 + 3. `FOR UPDATE` with a window function was refused. A second (null, null) lot was accepted by a plain unique index and refused by `NULLS NOT DISTINCT`.

## 7. What looks right for tens of products (inferred)
1. **Switch per product**, on top of stock tracking, off by default. Rice sacks may not need it; milk does.
2. **A lot is**: variant, lot code (optional), expiry, quantity on hand, created when. Require **at least one** of code and expiry. Require expiry unless the person says "no expiry date on the pack". Never fill expiry from a shelf life; that is a later convenience.
3. **Type the code printed on the pack; generate nothing.** If there is none, the expiry date names the lot ("expires 14 Feb 2027"). Same variant, code and expiry = add to the lot already there. Same code with another date = a new lot, with a warning, as it is often a typing slip.
4. **One "no lot recorded" row per variant**, as in Katana, shown in those words. Turning lots on puts all present stock there: no new count, no refusal, no invented date. "Sort into lots" moves quantity out of it, net zero, and leaves the total alone.
5. **The variant's on hand stays the total** and equals the sum of its lots including "no lot". One writer changes both, under the lock on the stock row that exists already; lots then need no lock of their own.
6. **At delivery the system proposes lots by FEFO**: not expired, soonest first, undated lots next, "no lot" last, ties by id, split as needed. The person sees the split before confirming and may change it. Keep what was used per order line; that is the trace.
   Placing "no lot" last is a choice: it may hide older goods, so the screen should press people to sort it.
7. **Expiry day counts as usable, expired from the next day**, by Manila date. One function used by the list, the split and the badge, tested on the day before, the day and the day after.
8. **An expired lot cannot be chosen for a delivery**; the way out is to correct a mistyped date (recorded) or write it off. This follows [P5][P6] and ERPNext. Odoo's confirm dialog is the softer choice.
9. **Do not refuse the delivery itself for lack of good lots.** The goods have left. Put the uncovered part on "no lot", let it go negative, and show "3 left without a lot, count this". Never check expiry on past deliveries.
10. **Stock offered to resellers leaves out expired goods**, as Odoo does when it reserves; otherwise orders are accepted that cannot be filled. On the stock page show it as its own figure: "on hand 20, of which 4 expired". Comparing with the delivery date instead of today is more exact and more to explain; start with today.
11. **Write-off names a lot** and shows its expiry beside it. Nothing is written off automatically. Add an `expired` reason only if the existing "spoiled" does not serve. Write-off must accept expired lots.
12. **A count is per lot** when lots are on: every lot with its expiry and what the system thinks, plus "add a lot found on the shelf". A lot left blank is *not counted*, never zero (ERPNext's "all" option zeroes it).
13. **Expiring list**: product, lot, expiry, days left, quantity; soonest first; stock above zero; expired group on top with "write off"; choice of 7, 30, 60 or 90 days; and a line for goods with no lot, so a clean list does not mislead. No notification yet.
14. **Trace page per lot**: where it came from (free-text supplier until suppliers exist) and which resellers received it, when, how much. This is the page that answers section 5.
15. **Dates on screen** as day, month in words, year, matching the label.
16. **Leave out**: separate best-before, removal and alert dates, manufacturing date, FIFO/LIFO choice, cost per lot, barcodes, lot numbers shown to resellers.

## 8. What the sources did not settle
- How long to keep lot and delivery records: no period found. Whether the 2024 drafts became rules.
- Whether selling expired *food* is a listed offence, or only follows from the definition and the labelling order. Ask a lawyer before the app says "illegal".
- Goods returned by a reseller: back to the same lot (a Zoho setting) or always checked first?
- Fresh meat and fish come under Department of Agriculture bodies; their record rules were not read.
- AO 2014-0030, the 2015 rules and the 2016 circular are image scans on official sites, so private transcriptions were read. Check the wording against [P2b] and [P6b] before quoting it.

## Sources
Odoo 20 = https://www.odoo.com/documentation/20.0/applications/inventory_and_mrp/inventory ; Odoo code = https://raw.githubusercontent.com/odoo/odoo/18.0/addons ; EN = https://docs.frappe.io/erpnext ; EN code = https://raw.githubusercontent.com/frappe/erpnext/version-15/erpnext ; Zoho = https://www.zoho.com/us/inventory ; Cin7 = https://help.core.cin7.com/hc/en-us ; Katana = https://support.katanamrp.com/en/articles
- O1 Odoo 20 /product_management/product_tracking/lots.html ; O2 same folder /expiration_dates.html ; O3 Odoo 20 /shipping_receiving/removal_strategies/fefo.html ; O4 Odoo code /product_expiry/models/production_lot.py, stock_picking.py, stock_quant.py and /wizard/confirm_expiry.py ; O5 Odoo code /product_expiry/models/stock_move.py and /stock/models/stock_quant.py ; O6 Odoo 20 /warehouses_storage/inventory_management/count_products.html ; O7 same folder /scrap_inventory.html ; O8 O1's folder /reassign.html
- E1 EN /batch.md ; E2 EN code /stock/doctype/batch/batch.py ; E3 EN /serial-and-batch-bundle.md ; E4 EN code /controllers/stock_controller.py and /stock/doctype/serial_and_batch_bundle/serial_and_batch_bundle.py ; E5 EN /stock-reconciliation.md ; E6 EN code /stock/report/batch_item_expiry_status/batch_item_expiry_status.py ; E7, E8, E9 https://github.com/frappe/erpnext/issues/58735 , /58640 , /65083
- Z1 Zoho /kb/advanced-inventory-tracking/adding-batch-numbers.html ; Z2 https://help.zoho.com/portal/en/community/topic/batch-tracking-enhancements-in-zoho-inventory-1 ; Z3 Zoho /help/settings/preferences.html ; Z4 Z1's folder /first-expiring-batch.html ; Z5 https://help.zoho.com/portal/en/community/topic/prevent-selling-expired-items ; Z6 Zoho /kb/reports/batches-expiring-soon.html ; Z7 Zoho /help/reports/advanced-inventory-reports.html
- C1 Cin7 /articles/9034605081231 ; C2 /articles/9034464614415-Costing-Methods ; C3 /articles/10848183141519-Pick-items-for-a-sale ; C4 /articles/9034504240655-Lot-Expiry-Report ; C5 /community/posts/15369223825423
- K1 Katana /5966905-basics-of-batch-tracking ; K2 /5966874-adjusting-stock-for-batch-trackable-items ; K3 /5966890-how-to-assign-batches-for-sales-items-on-a-sales-order-so ; K4 /5966883-what-is-an-unbatched-batch ; Q1 https://community.squareup.com/orders-inventory-3/expiration-date-tracking-130739
- P1 https://lawphil.net/statutes/repacts/ra2013/ra_10611_2013.html ; P2 (transcription) https://laws.chanrobles.com/republicacts/107_republicacts.php?id=10710 ; P2b (official scan, not readable here) https://nmis.gov.ph/wp-content/uploads/2026/07/fsa-irr-ao2015-0007.pdf ; P3 (transcription) https://legaldex.com/laws/guidelines-on-product-recall ; P4 https://www.fda.gov.ph/draft-for-comments-supplemental-guidelines-on-the-management-and-conduct-of-product-recall-for-prepackaged-processed-food-products/
- P5 https://lawphil.net/statutes/repacts/ra1992/ra_7394_1992.html ; P6 (transcription) https://legaldex.com/laws/revised-rules-and-regulations-governing-the-labeling-of-prepackaged-food ; P6b (official scan) https://www.fda.gov.ph/wp-content/uploads/2021/03/Administrative-Order-No.-2014-0030.pdf ; P7 https://www.fda.gov.ph/faqs/ ; P8 https://faolex.fao.org/docs/pdf/phi174226.pdf ; P9 https://www.fda.gov.ph/draft-for-comments-new-rules-and-regulations-covering-the-licensing-of-food-business-operators-and-registration-of-processed-food-and-other-authorizations-repealing-administrative-order-2014-0029/
- G1 https://www.postgresql.org/docs/current/queries-order.html ; G2 same site /ddl-constraints.html ; G3 /sql-select.html
