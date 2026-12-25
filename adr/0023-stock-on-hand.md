# ADR 0023: Stock on hand

Date: 2026-12-24
Status: proposed. Decided by Claude under Jason's delegation of 2026-12-03
("use context.dev to research and help decide to resolve blockers on your
own"). It is not Jason's own decision. It becomes accepted when it is
merged, which Jason approved for this batch of work on 2026-12-24, and he
can overturn any line before or after. Asked on 2026-12-24 to read the
stock rules, and told that a refusal shows a reseller what is left, he
answered "use context.dev to research and decide on my behalf"; Decision
10 is what Claude then decided.

## Context

[ADR 0020](0020-build-toward-itemcount-parity.md) accepts increment 11 of
the [parity roadmap](../design/2026-12-01-itemcount-parity-roadmap.md),
"Tracked stock, adjustments, reorder point, low-stock flag (W7)", and
requires an ADR before its code merges.
[ADR 0021](0021-parity-decisions-pd2-to-pd11.md) PD6 settles when stock
moves: tracking is switched on per product; a tracked product has stock on
hand and stock committed, and available is the difference; placing an order
commits its quantities and an order line above what is available is refused
at placement, with the available quantity in the refusal; accepting a quote
is a placement; confirming changes nothing; delivering lowers on hand and
committed together; cancelling releases; there is no switch to sell past
zero. PD6 leaves open where the numbers live, how they stay right under
concurrency, who may change them, and what the lock order becomes.

What the code has when this increment starts (after increments 9 and 10):

- `product` → `product_variant` → `selling_unit`. A variant is the goods on
  the shelf; a selling unit is one way they are sold and holds `contains`,
  a whole number of the product's base unit. Every order, quote and report
  line names a selling unit; order and quote lines store `base_quantity =
  quantity x contains`.
- Placement locks the reseller, the business and its products by ascending
  id (shared), in that order
  ([ADR 0013](0013-ordering-persistence-uses-panache.md)). The product lock
  guards everything under the product. Accepting a quote locks the
  reseller, the business and the quote, and no product. Delivering and
  cancelling lock the order. Added lock targets follow the four, in the
  order `api/README.md` lists
  ([ADR 0015](0015-added-lock-targets-follow-the-canonical-four.md)):
  `price_tier`, `quote`, `staff_invitation`.
- Orders are immutable after placement
  ([ADR 0012](0012-orders-are-immutable-after-placement.md)). A delivery
  report is a record beside a delivered order and credits nothing.
- Two roles, with the access level declared per operation
  ([ADR 0022](0022-staff-accounts-and-roles.md)).
- The previous release must start and work on the new schema
  ([ADR 0009](0009-flyway-migrates-at-api-start.md)).

Research, gathered on 2026-12-24 from the public help and developer pages
of Shopify, Odoo, ERPNext, Zoho Inventory and Square, the PostgreSQL
manual, and a local test on PostgreSQL 16
([note with sources](../research/2026-12-24-stock-on-hand-research.md)):

- All five keep on hand, committed and available. On hand falls when goods
  leave, not when they are ordered.
- Committed is stored as reservations by Shopify and Odoo, and worked out
  from open order lines by ERPNext and by Zoho's reporting.
- Corrections are new ledger lines, never edits. A count is sent with the
  figure the screen showed and refused when that is stale (Shopify), or as
  a change (Square); a blind "set to" loses a concurrent sale.
- Turning tracking on with open orders is refused by Odoo and ERPNext
  (users then duplicate the product and lose its history) and starts at
  zero in Square (items then read as sold out).
- Low stock is compared with on hand by Zoho and Square, and with a
  forecast that subtracts demand by Odoo and ERPNext.
- In Read Committed, a sum of other rows inside the statement that takes a
  lock does not see what a transaction it waited for committed: two
  sessions each took 7 of 10. Locking a row and summing in the next
  statement refused the second. Taking rows in one order everywhere
  prevents deadlock.

Alternatives considered:

- A count on the product (playbook W7's `product.stock_on_hand`). It
  cannot tell a 250 g pack from a 500 g one.
- A count per selling unit. A case and a pack of the same goods would not
  share one shelf.
- A stored committed counter beside on hand. One conditional `UPDATE`
  decides, but placement, acceptance, cancel and deliver must each keep it
  right, cancel gains a lock, turning tracking on needs a backfill, and a
  missed path drifts for ever.
- No stored on hand, only the ledger summed on every read. Correct, but
  placement would lock nothing that exists before the first movement.
- Refusing to turn tracking on while orders are open, or starting at zero.
- Lowering on hand when an order is confirmed or placed. PD6 says
  delivery.
- A delivery report that moves stock. See Decision 7.

## Decision

### 1. What is counted, and in which unit

- Tracking is a switch on the **product** (PD6): `product.stock_tracked`.
  The count is per **variant**, in the product's **base unit**. Every
  selling unit of a variant draws on the same count through the line's
  `base_quantity`.
- A product's base unit cannot change once any of its variants has a
  movement, also after tracking has stopped: the figures and the history
  would keep their numbers and change their meaning. The change is refused
  and nothing is written.
- There is one number per variant: no locations, lots, incoming or
  set-aside states.

### 2. What is stored, and what is worked out

- `stock_level` holds one row per variant, tracked or not, with `on_hand`
  and an optional `reorder_point`. The row exists from the moment the
  variant does: a database trigger writes one when a variant is inserted,
  and the migration, after creating that trigger, writes one for every
  variant already there. That is what lets the previous release, which
  does not know the table, add a variant, also while the migration runs,
  without leaving a lock target missing.
- A variant added to a product that is already tracked therefore starts
  at 0 on hand: it cannot be ordered until it is received or counted, and
  the screen that adds it says so. A variant made active again keeps the
  level it had.
- `stock_movement` is the ledger: variant, change, on hand afterwards,
  reason, note, the order if any, the acting user, the time, and an
  idempotency key for the movements a person sends. It is append-only by
  trigger, as `audit_entry` is. A mistake is corrected by a new movement.
- `on_hand` is kept beside the ledger and always equals the sum of the
  variant's movements and the `on_hand_after` of the newest. One class
  writes both, in one transaction, under the row's lock.
- **Committed is never stored.** It is the sum of `base_quantity` of the
  variant's lines on orders that are placed or confirmed. Available is on
  hand less committed. Cancelling therefore releases with no write and no
  new lock, a delivered order stops counting in the transaction that
  lowers on hand, an order placed before tracking was switched on counts
  at once, and the figure cannot drift.
- `on_hand` may be negative. No constraint ties it to zero or to
  committed. What a person types is bounded; the stored figures are wider
  than any result valid input can reach, so a delivery or a count is never
  stopped by a column.

### 3. How each action moves stock

- **Placing an order and accepting a quote** refuse the whole order when,
  for any variant of a tracked product, its lines together exceed
  available. Nothing is written and no order number is used. Otherwise
  the order is written and, by Decision 2, is committed.
- **Confirming** changes nothing. **Cancelling** writes nothing.
- **Delivering** lowers on hand by the order's base quantities, one
  `delivered` movement per variant of a product that is tracked at that
  moment. It is never refused for stock: the goods have left, so on hand
  may go below zero and is shown as short. A unique index on the order and
  variant of a `delivered` movement backs the order's own status rule, so
  a retry cannot lower twice.
- **Adjusting** (goods in or out) sends a quantity and a reason. Reasons
  are an enum, each with one direction: `received` and `returned` add;
  `damaged`, `spoiled`, `lost` and `own_use` remove. A removal that would
  take on hand below zero is refused: the fix is a count.
- **Counting** sends the counted total and the on hand the screen showed.
  If on hand has moved since, it is refused with the figure now, and
  nothing is written. A true count is never refused for being below
  committed: it is saved and available shows negative.
- `opening`, `count` and `delivered` are written only by the system. There
  is no free-form correction: a count is the correction.
- Adjusting and counting take an idempotency key, checked under the lock
  before anything else. A replay with the same content returns the
  movement it wrote, whatever has happened since. The same key with a
  different reason, quantity, counted total or note, or on another variant
  or action, is a conflict that shows nothing: a corrected figure sent
  under a spent key is never reported as saved, and a retry is never
  applied twice.

### 4. Turning tracking on and off

- Turning it on is never refused for open orders and never starts at
  zero. It takes a count for every variant of the product, including
  goods already set aside for open orders, and writes an `opening`
  movement for each. The screen shows, before saving, how much is already
  promised and so how much will be available.
- The request carries the promised figure the screen showed for each
  variant. If it has changed when the rows are locked, nothing is written
  and the owner is shown the figure now. Without this an order delivered
  while the count was being typed, which moves no stock because the
  product is not yet tracked, would leave goods on the books that have
  left: the blind "set to" the research warns against.
- Turning it off keeps the rows and the history and stops the check and
  the lowering. Turning it on again takes a new count.
- Both are single actions with their own operation; neither takes a flag.

### 5. Who may do what

Following PD5 and ADR 0022's rule that every operation declares a level:

| Member (owner and staff) | Owner only |
|---|---|
| Read stock, a variant's movements and its open orders; adjust; count | Turn tracking on or off; set a reorder point |

- Receiving goods, writing off waste and counting are daily work. Turning
  tracking on decides whether resellers are refused, and the reorder point
  is a setting; both stay with the owner and are recorded in the audit
  log.
- A movement names the user who made it, taken from the verified subject,
  so adjusting and counting record nothing in the audit log, as order
  actions do not. Wherever a movement is shown, the user is shown with the
  role, as the audit log shows it: a display name is the person's own and
  must not pass for the owner.
- Nothing under `/api/order/{token}` gains an operation.

### 6. What a reseller sees

- A reseller's price list carries no stock figure and no sold-out mark.
- A refusal names every line of a short variant and gives one figure for
  that variant:
  - nothing available: the goods are out of stock;
  - one line, and at least one of its selling unit is left: what is left
    **in that line's own selling unit, rounded down**;
  - one line whose selling unit is bigger than what is left: what is left
    in the base unit, and that it is not enough for one of that unit;
  - several lines of the variant: what they need together and what is
    left, both in the base unit.
  The line's own unit has no true sentence in the last two cases: each
  line of a pair may already fit by itself, and "0 left" is false while
  smaller units can still be ordered.
- That is the available quantity PD6 puts in the refusal, and it is all a
  link ever learns: not on hand, not committed, not the reorder point, and
  nothing about a line that fits.
- Confirming and delivering are never refused by stock.

### 7. Delivery reports do not move stock

A short-delivery report (ADR 0012) changes no stock, when filed or when
resolved. county cannot know whether goods reported short never left the
shelf or were lost on the way; the first is put right by a count or a
`returned` adjustment, the second needs nothing. A report stays
information only.

### 8. Reorder point and the low-stock flag

- A reorder point is optional, per variant, in the base unit.
- A variant is flagged low when its product is tracked and active, the
  variant is active, a point is set, and **available** is at or below it.
  Available, because goods already promised cannot be sold again. No
  point, no flag.
- The flag is a mark and a filter on the stock list. It sends nothing.

### 9. Locks

`stock_level` is an added lock target under ADR 0015, fourth in the list
of `api/README.md`, after `staff_invitation`. The whole order becomes:

1. reseller;
2. business;
3. products by ascending id;
4. order;
5. `price_tier`;
6. `quote`;
7. `staff_invitation`;
8. `stock_level`, several rows by ascending id, for writing.

No workflow takes a stock row before any other lock it takes, and none
takes another lock while holding one.

| Workflow | Locks, in order |
|---|---|
| Place an order | reseller, business, products (shared), then the stock rows of the tracked variants on the order |
| Accept a quote | reseller, business, quote, then the stock rows of every variant on the quote |
| Deliver | order, then the stock rows of every variant on the order |
| Adjust, count, set a reorder point | the variant's product (shared), then its stock row |
| Turn tracking on or off | the product (for writing), then the stock rows of its variants |
| Confirm, cancel | as today; no stock row |

- Accepting and delivering hold no product lock, so they lock the rows of
  every variant on their lines and read `stock_tracked` afterwards;
  turning tracking on or off holds those same rows, so the two cannot
  interleave.
- After the rows are locked, on hand, tracking and committed are read in a
  **separate statement**, and the decision is made on that. A sum inside
  the locking statement is forbidden.
- A stock row is never read without its lock earlier in a transaction that
  locks it later.
- The rows are locked with the mode a plain update takes, so a movement's
  foreign key does not wait on them.
- `stock_movement` is not a lock target: rows are inserted and never
  locked.

### 10. The questions this left open

Decided by Claude on Jason's behalf on 2026-12-24, after the research in
section 9 of the note. None changes the decisions above; each can be
reopened when a wholesaler asks.

- **A refusal keeps saying how much is left.** Hiding it would not keep it
  from a reseller, who can find it with a few orders and cancels; it would
  only make an honest one guess, or message the wholesaler, on a page that
  works without JavaScript. WooCommerce puts the figure in this same
  message, and NetSuite's shows it when the merchant ticks a box. What is
  worth hiding, the stock of goods the reseller did not ask for, stays
  hidden (Decision 6). A setting to leave the figure out is not built
  until a wholesaler asks for one.
- **A placed order holds its goods until it is delivered or cancelled.**
  Nothing expires. The systems that release stock by themselves do it for
  orders waiting on an online payment, or tell someone the day before;
  county waits on no payment and sends no notices yet, so a reseller would
  lose goods without being told. The owner sees which orders hold a
  variant, by delivery date, and cancels one that is dead. Look again with
  notifications (increment 19).
- **Staff may write goods off, as `lost` or `own_use` too.** Splitting the
  duty between people is the textbook control and needs more people than a
  small wholesaler has; the usual stand-in is a record that cannot be
  edited and an owner who reads it. The ledger is that record.
- **Approving a short-delivery report does not offer to put goods back.**
  It stays as Decision 7 says; the `returned` reason is there for it.
- **Low is at or below the reorder point.** The point then reads as "order
  again when you are down to this many". Vendors use both readings.

## Consequences

- PD6 is carried out as written. The roadmap's "no new lock" hope does not
  hold: adjusting, counting and delivering change on hand without the
  business lock, so placement needs a row they share.
- Committed is one grouped query over open order lines per check, bounded
  by the lines of one tenant's open orders. Revisit with a stored counter
  only if that is measured to matter.
- Placement and acceptance in one business are already serial behind the
  business lock; the stock rows add waiting only against adjustments,
  counts and deliveries of the same variants.
- A wholesaler who delivers goods county thinks it does not have sees a
  negative on hand until a count. That is a prompt to count, not an
  error.
- ADR 0009 holds. The migration adds a defaulted column, two tables and
  triggers. The previous release ignores them: rolled back, it neither
  refuses nor lowers, and it does not refuse a change of base unit, so
  after rolling forward a count is due for each tracked variant.
  Committed heals by itself; on hand does not.
- ADR 0012 holds: an order is never edited for stock.
- What it leaves for later increments, none of it built here:
  - 12 (lots and expiry): `stock_lot` under `stock_level`; `on_hand` stays
    the total; a movement gains a lot; first-expiry-first-out is chosen by
    the one writer at delivery.
  - 13 (recipes): an ingredient is a tracked variant with no active
    selling unit; new reasons `produced` and `used`.
  - 14 (suppliers): receiving is a `received` movement that names a
    purchase line.
  - 15 (branches): `stock_level` and `stock_movement` gain a branch and
    the level's key becomes variant and branch; committed filters by the
    order's branch; the lock target and its place do not change.
- Not decided here: a switch to sell past zero (PD6: when a wholesaler
  asks), an expiry for old open orders that hold stock, and cost or
  valuation.

## Security

**Assets.** A tenant's stock figures and reorder points; the ledger of who
moved stock and why; the order book, which must not promise goods twice.

**Actors.** Owner; staff member; removed staff member; reseller holding a
link; anonymous caller; owner or staff of another tenant.

**Entry points.** The stock operations for members and the owner; placing
an order and accepting a quote through a link; delivering an order.

| Abuse case | Control |
|---|---|
| A reseller, or two at once, orders or accepts more than is available | Stock rows locked in one order; on hand and committed read in the next statement; the whole order refused |
| A reseller reads the wholesaler's stock | No figure on the price list; a refusal shows one figure, and only for a variant the caller asked too much of (Decision 6). Residual, accepted by PD6: one oversized order reveals what is available of each product on it |
| A request names stock figures, an actor, a time or a tenant | Never read from a request; the actor and tenant come from the credential and the time from the clock |
| A delivery or an adjustment is sent twice, or a spent key is sent again with a corrected figure | The order's status rule and a unique index for delivery; an idempotency key for adjusting and counting, checked first, and a conflict when its content differs |
| A count overwrites a movement made since the screen loaded; an opening count includes goods delivered meanwhile | The count carries the on hand it saw, and turning tracking on the promised figure it saw; each is refused when stale |
| A staff member's display name reads as the owner on a movement | The actor is always shown with the role, taken from the membership |
| The base unit of a counted product is changed, so 12 packs read as 12 kg | Refused once a movement exists (Decision 1) |
| The previous release adds a variant while or after the schema changes | The trigger exists before the existing variants are given their rows |
| A movement is edited or removed to hide a loss | Append-only by trigger; no operation updates or deletes one; each names its user |
| A staff member turns tracking on or off, or changes a reorder point | Owner only, refused 403 before the body is read |
| A staff member raises stock to let an order through, or writes stock off | Accepted: adjusting is daily work. The ledger names who, when and why, and only a count resets it |
| A removed staff member, a link token or no credential on a stock operation | 404, 401 and 401, as on every member operation |
| Another tenant's caller reads or moves this tenant's stock, or its orders count here | Tenant from the membership; ids looked up inside it; 404 otherwise; composite foreign keys |
| Two orders naming the same variants in opposite order, or an order racing a delivery, a count or the tracking switch | The single lock order above; tests on real locks, in pairs |
| An unbounded or malformed quantity, reason or note | Typed inputs with bounds, an enum of reasons, 422 with the errors map |

Nothing here weakens tenant isolation, authentication, validation or
secrets handling. There is no new secret, no new runtime dependency and no
outbound call. Rate limiting stays at the Cloudflare edge.
