# ADR 0024: Branches

Date: 2026-12-30
Status: proposed. Decided by Claude under Jason's delegation of 2026-12-30
("take over, decide for me from this point moving forward. use context.dev
to help decide in case you need me."). It is not Jason's own decision. It
follows PD7 of ADR 0021, which is accepted. It becomes accepted when it is
merged, and Jason can overturn any line before or after.

## Context

[ADR 0020](0020-build-toward-itemcount-parity.md) accepts increment 15 of
the [parity roadmap](../design/2026-12-01-itemcount-parity-roadmap.md),
"Branches: per-branch stock, cut-off and delivery days; transfers", and
requires an ADR before its code merges.
[ADR 0021](0021-parity-decisions-pd2-to-pd11.md) PD7 settles the shape:
each branch has its own cut-off, delivery days and stock; a reseller
belongs to exactly one branch and their link orders from it; every
business gets one branch when this increment migrates; a business with
one branch sees no branch screens. PD7 leaves open what else moves to the
branch, what an order remembers, how goods move between branches, how a
branch ends, and how the release before this one keeps working.

[ADR 0023](0023-stock-on-hand.md) already says what stock becomes:
`stock_level` and `stock_movement` gain a branch, the level's key becomes
variant and branch, committed filters by the order's branch, and the lock
target and its place do not change.
[ADR 0025](0025-lots-and-expiry.md) puts lots under a level: their
identity, their number and what is available of them follow the level.

What the code has when this increment starts (after increments 12 to 14,
as their shared outline fixes them):

- One `stock_level` per variant, unique on the variant, written by a
  trigger with the variant; lots hang under a level; a movement changes
  one level. Production runs, purchase orders and their receipts are
  documents that move stock.
- The cut-off and delivery days are columns of `business`; the cut-off by
  weekday and the days without delivery are rows keyed by the business.
- The previous release must start and work on the new schema
  ([ADR 0009](0009-flyway-migrates-at-api-start.md)).
- Two roles, with the level declared per operation
  ([ADR 0022](0022-staff-accounts-and-roles.md)).

Research, gathered on 2026-12-30 from the public help and developer pages
of Shopify, Square, Odoo, ERPNext and Zoho Inventory, the PostgreSQL
manual, and a local test on PostgreSQL 16:

- Every system gives a business one location before the owner knows it,
  and old records belong to it. Stock is per location and product; the
  product, its prices and the customers belong to the business.
- A new location starts with no stock. A used location is closed, never
  erased, and closing is blocked while it has open work.
- Every system offers a transfer in one step beside the one with goods in
  transit.
- No system documents moving a customer between locations.
- Staff limited to a location matter only where many staff have logins.
- With the old key and the new key both in place, a second level for a
  variant is refused by the old key. After the old key is dropped, code
  that addresses a level by variant alone changes both branches' rows
  without an error. So the change cannot be one deploy.

Alternatives considered:

- A reseller who chooses a branch, or orders from two. PD7 says one.
- Goods in transit, with sent and received as two steps. See Decision 6.
- An order that follows its reseller to the new branch. It would release
  stock at one branch and take it at another for an order that is already
  promised, and ADR 0012 says an order is not edited.
- Levels written when first used, instead of for every variant and
  branch. Placement would have nothing to lock for goods never received
  (ADR 0023, Decision 2).
- Staff assigned to branches. See Decision 8.
- Days without delivery kept with the business. A local holiday closes
  one city's branch and not the other's.
- Deleting a branch. Its orders and movements would lose their place.

## Decision

### 1. What a branch is

- A branch is a place the business delivers from: a name, a cut-off, the
  cut-off of weekdays that have their own, delivery days, days without
  delivery, and stock. Nothing else: no address, no number series, no
  ordering hours, no prices, no product list.
- Every business has one from the moment it exists. The migration writes
  one for each business, and a database trigger writes one with a new
  business, so the previous release, which does not know the table, can
  still create a business. This is the **first branch**: it takes the
  business's cut-off, delivery days, weekday cut-offs and days without
  delivery as they were, and every reseller, order, level and movement
  there is.
- The first branch is never closed. It is what an operation that names no
  branch means, where Decision 9 allows that.
- A business with one branch is shown no branch name, picker, column or
  filter anywhere. The one new thing it can see is "Add a branch" on
  Settings.
- A business has at most 10 open branches and 20 in all.

### 2. What is per branch, and what stays with the business

| Per branch | With the business |
|---|---|
| Stock level, its reorder point, its lots; hence expired, available and low | Products, variants, units, selling units, prices, price tiers, recipes, the tracking and lot switches |
| Movements; committed (an order holds stock at its own branch) | Suppliers; order, quote and purchase order numbers |
| Cut-off, cut-off by weekday, delivery days, days without delivery | Ordering hours and closed weekdays |
| A reseller's branch; each order's branch | Staff and roles; the audit log |
| A production run; a purchase order and its receipts | The minimum order per product, tallied per reseller per delivery date across branches (PD7's reason) |
| A transfer names two | A reseller's link, their price tier, their own delivery days, their statement |

- A recipe says what a product is made of wherever it is made; a run is
  made at one branch and uses and adds stock there.
- A purchase order is delivered to one branch, chosen when it is created
  and not changed afterwards, and what is received enters that branch. A
  wrong branch is put right by cancelling the draft and writing another.
- Tracking is switched on for the product in every branch at once. The
  opening count is one figure for each variant in each open branch.
- A new variant has a level of 0 in every branch; a new branch has a
  level of 0 for every variant. Two triggers write them, and both take
  one advisory lock of the business first, so a variant and a branch
  added at the same moment cannot miss each other.

### 3. What an order and a quote record

- An order records its branch when it is placed: the branch of its
  reseller at that moment. It never changes. The order's delivery date is
  worked out from that branch's calendar, its stock is checked against
  that branch, it holds stock there while open, and delivering it lowers
  stock there.
- A quote records no branch. Its estimated delivery date is its
  reseller's branch's when it is created. Accepting it is a placement:
  the order takes the reseller's branch at acceptance, and stock is
  checked there.
- Nothing a reseller's link returns names or numbers a branch.

### 4. A reseller's branch

- A reseller is created in one branch and belongs to exactly one.
- The owner may move a reseller to another open branch. From then on the
  link's price list is dated by the new branch and new orders are placed
  there. Open orders stay where they were placed and are delivered from
  there; they are not moved, repriced or redated. The link does not
  change.
- A reseller's own delivery days stay. Where none of them is a delivery
  day of the new branch, the reseller follows the branch's days, as the
  delivery calendar already rules for a business.

### 5. Closing a branch

- A branch is closed, never deleted. Its orders, movements and audit
  entries keep naming it.
- Closing is refused while the branch is the first, has a reseller, has a
  placed or confirmed order, has a purchase order that is a draft or
  ordered, or has any stock of a tracked product on hand, above or below
  zero, in a level or in any one of its lots (a level can stand at zero
  while a lot holds goods and the goods without a lot are below zero).
  The refusal says which.
- Nothing is placed, received, made, counted or transferred at a closed
  branch, and its calendar is not edited. Its name is free for another.
  A lot's code or date can still be corrected there (ADR 0025,
  Decision 2): it moves no stock.
- A closed branch is not opened again. Add one.
- When tracking is started for a product, each of its levels in a closed
  branch gets an opening movement of 0, written by the one writer of
  levels like any other, so a level stays the sum of its movements
  (ADR 0023). If the set of open branches changed while the count was
  taken, the start is refused and the owner counts again.
- A closed branch's stock history stays readable, by naming the branch.

### 6. Transfers

- A transfer is one step: the goods leave one branch and are in the other
  in one transaction. There is no in-transit state, no receiving step and
  no partial receipt.
- It names two different open branches and up to 50 lines. A line names
  goods without a lot by variant, or one lot, and a quantity. It cannot
  take more than that lot, or the goods without a lot, has on hand: the
  fix is a count. It cannot take the receiving level past the bound a
  receipt has, nor past the number of lots a level may hold; then nothing
  moves.
- A lot keeps its code and expiry: it enters the lot of the same code and
  expiry at the other branch, made if there is none.
- Each line writes two movements, `transfer_out` and `transfer_in`, both
  naming the transfer. The business's total does not change.
- It takes an idempotency key, checked under the locks before anything
  else, as an adjustment's is. A key stands for one level or one
  transfer: an adjustment or a count sent again with the same key for
  another branch is refused, not answered as a replay.
- A transfer is not cancelled or reversed. A slip is put right by a
  transfer back, and a loss on the way by a write-off where the goods
  arrived.
- The owner and staff may transfer.

### 7. Locks

The lock target `stock_level` and its place, last, do not change
(ADR 0023, Decision 9). A variant now has several levels; they are
taken by ascending id like any others.

| Workflow | Locks, in order |
|---|---|
| Place an order, accept a quote, deliver | as ADR 0023, with the levels of the order's branch |
| Adjust, count, reorder point | the variant's product (shared), then its level at the branch named |
| Turn tracking or lots on or off | the product (for writing), then the levels of its variants in every branch |
| Transfer | the products of its lines (shared, ascending), then the levels of those variants in both branches, ascending |
| Add or edit a branch, save its calendar | the business (for writing) |
| Close a branch | the business (for writing), then every level of the branch, ascending |
| Create a reseller in a branch, move a reseller | the reseller if it exists (for writing), then the business (shared) |
| Create a purchase order at a branch | as before branches; the business row, which numbering it already holds, guards the branch |
| Record a run at a branch | as before branches, with the levels of the branch named and no business row; whether the branch is open, and whether it is the only one when none was named, is read after the levels |

- Two transfers in opposite directions take the same levels in the same
  order, so they cannot deadlock.
- Whether a branch is open is read after the levels are held, in a
  separate statement that reads the row afresh and not a copy loaded
  before the lock, as tracking is. A close holds the levels it checks,
  so a movement and a close cannot both succeed. Starting tracking reads
  the set of open branches the same way, after its levels.
- `branch` and `stock_transfer` are not lock targets. A branch is guarded
  by the business row, which placement already holds when it reads the
  calendar. A transfer is written once and never changed.
- The advisory lock of Decision 2 is taken only inside the two triggers.
  No workflow takes the business row after it has inserted a variant, so
  it cannot form a cycle.

### 8. Who may do what

| Member (owner and staff) | Owner only |
|---|---|
| Read the branches; read and move stock at any branch; transfer | Add, rename or close a branch; its cut-off and delivery days; its calendar; a reseller's branch |

- Staff are not limited to a branch. A small wholesaler has a handful of
  staff, the same people often serve both sites, and PD7 does not ask for
  it. Look again when a wholesaler asks: assigned branches, denied by
  default.
- Owner-only changes are recorded in the audit log. An entry about one
  branch (a branch change, a calendar save, a reorder point, a lot
  correction, a purchase order when it is created) records that branch beside its target. A
  transfer names its own user.

### 9. The previous release, and naming no branch

- The change is two releases. The first adds `branch`, gives every table
  of Decision 2 its branch with a trigger that fills it for a row the
  previous release inserts, keeps the old keys beside the new, and reads
  and writes with the branch everywhere. It cannot create a second
  branch. The second drops the old keys and the fill triggers, and only
  then can a branch be added.
- The first release must have run as its own release before the second.
  A release older than the first cannot run on the second's schema, and
  fails there rather than writing to the wrong branch.
- The business's own cut-off and delivery days stay as columns through
  both releases, written with the first branch's values, and are dropped
  later.
- An operation that existed before branches and edits settings (the
  settings, the delivery calendar, the preview) means the first branch
  when it names none. An operation that moves or sets stock, records a
  run or creates a purchase order or a reseller must name its branch from
  the second release on; in the first release, naming none means the one
  branch there is. A list or a file that names none shows every branch.
  A read that adds up over branches gives no figure of stock on hand,
  expired or short while two or more branches are open; the production
  day's "left to make" is each branch's own, added up.
- Four of these are created by screens that, in the first release, have
  no branch field: a reseller, an import of resellers, a run and a
  purchase order. For them, naming none keeps meaning the only branch
  while the business has exactly one, and is refused once it has two.
  This goes when the legacy columns go.

## Consequences

- PD7 is carried out as written.
- ADR 0023 is amended as it foresaw: Decision 1's "one number per
  variant" and Decision 2's "one row per variant" become one per variant
  and branch; Decision 4's opening count is per variant and open branch;
  Decision 8's reorder point is per level. Its invariant, its single
  writer, its refusals and its lock order hold unchanged.
- ADR 0025 reads with branches. Its Decision 1's "at most 50 lots of a
  variant hold stock" is per level, so per variant and branch. A lot's
  identity (its code and expiry), the goods without a lot, and available
  less expired hold per variant and branch too, so a transfer makes a lot
  of the same code and expiry at the other branch. Its Decision 2 holds
  unchanged: a lot is corrected whatever it holds.
- ADR 0009 holds, over two releases instead of one.
- ADR 0012 holds: no order is edited when a reseller moves.
- A wholesaler whose goods are lost between branches sees them at the
  receiving branch until someone writes them off. Sent and received as
  two steps can be added later without changing a row written now: a
  transfer would gain a status and the `transfer_in` movements a later
  time.
- A mistaken transfer leaves four movements instead of two.
- With two branches the owner enters a national holiday twice. A new
  branch copies the first one's calendar, which softens it.
- Not decided here: branch addresses, a branch on printed documents,
  per-branch prices or product lists, staff limited to a branch, a
  reseller ordering from two branches, moving an open order, and whether
  a Philippine branch needs its own registration or invoice series.

## Security

**Assets.** A tenant's branches and their calendars; which branch each
reseller orders from; stock per branch and the ledger of what moved
between branches; the order book, which must not promise one branch's
goods from another.

**Actors.** Owner; staff member; removed staff member; reseller holding a
link; anonymous caller; owner or staff of another tenant.

**Entry points.** The branch operations for the owner; the stock,
production and purchasing operations that now name a branch; transfers;
placing an order and accepting a quote through a link.

| Abuse case | Control |
|---|---|
| A request names another tenant's branch, in a path, a query or a body | Every branch id is looked up inside the caller's business; 404 otherwise; composite foreign keys make such a row unstorable |
| A reseller picks the branch, or learns a branch's name or stock | The branch comes from the reseller's row, never from the request; no answer under the link names one; a refusal still shows one figure, of the reseller's own branch |
| An order is promised from one branch's stock and delivered from another | The order's branch is written once at placement; committed and delivery both read it |
| A reseller is moved to drop their open orders or their holds | Open orders stay at their branch and keep holding stock there |
| A transfer to the same, a closed or an unknown branch; more than is on hand; sent twice | Refused; the quantity is checked under the level's lock; an idempotency key checked first |
| Two transfers in opposite directions, or a transfer racing a delivery, a count or a close | One lock order; levels by ascending id; tests on real locks |
| A branch is closed with resellers, open orders or stock (also stock in a lot under a level at zero), or goods are moved into it as it closes | Checked under the business lock and the branch's levels and their lots; movements read "open" afresh after their levels; a purchase order's branch never changes |
| A stock change is sent again with its key but for another branch, and is answered as done | A key replays only for the same level; otherwise refused with nothing moved |
| Tracking is started while a branch is added or closed | The open branches are read again under the levels; a change refuses the start |
| Staff add, rename or close a branch, or move a reseller | Owner only, refused 403 before the body is read |
| Staff move stock between branches to hide a loss | Accepted, as writing off is (ADR 0023): the movements are append-only and name who, when and from where |
| A removed staff member, a link token or no credential on a branch operation | 404, 401 and 401, as on every member operation |
| The previous release writes a row with no branch, or a second level for a variant | A fill trigger in the first release; the old key refuses a second level until the second release |
| A variant and a branch are added at the same moment and one level is missing | Both triggers take the business's advisory lock before they read |
| An unbounded or malformed name, time, day, quantity, note or branch id | Typed inputs with bounds; 422 with the errors map |

Nothing here weakens tenant isolation, authentication, validation or
secrets handling. There is no new secret, no new runtime dependency and no
outbound call. Rate limiting stays at the Cloudflare edge.
