# ADR 0025: Lots and expiry

Date: 2026-12-30
Status: proposed. Decided by Claude under Jason's delegation of 2026-12-30
("take over, decide for me from this point moving forward. use context.dev
to help decide in case you need me."). It is not Jason's own decision. It
becomes accepted when it is merged, and he can overturn any line before or
after.

## Context

[ADR 0020](0020-build-toward-itemcount-parity.md) accepts increment 12 of
the [parity roadmap](../design/2026-12-01-itemcount-parity-roadmap.md),
"Lots with expiry, first-expiry-first-out, expiring-soon list".
[ADR 0023](0023-stock-on-hand.md) left it this shape: "`stock_lot` under
`stock_level`; `on_hand` stays the total; a movement gains a lot;
first-expiry-first-out is chosen by the one writer at delivery."

These lines of accepted records have to change for it, which is why this
is an ADR and not only a plan. The list is meant to be complete:

- ADR 0023 Decision 1: "There is one number per variant: no locations,
  lots, incoming or set-aside states." A variant now has lots.
- ADR 0021 PD6 and ADR 0023 Decision 2: "Available is on hand less
  committed." Expired goods now come off too.
- ADR 0023 Decision 3, delivering: "one `delivered` movement per
  variant", backed by "a unique index on the order and variant". It is now
  one per lot taken and one for the rest, and the index gains the lot.
- ADR 0023 Decision 3, adjusting: "`received` and `returned` add". For a
  product with lots on, adding by variant is refused; goods in name a lot.
- ADR 0023 Decision 3, adjusting: "A removal that would take on hand below
  zero is refused". With lots on the rule is per bucket.
- ADR 0023 Decision 3: "`opening`, `count` and `delivered` are written
  only by the system." `lotted` joins them.
- ADR 0023 Decision 3, the key: a conflict "on another variant or action".
  Also on another lot.
- ADR 0023 Decision 4: turning stock tracking off was never refused. It is
  now refused while lot tracking is on.

Decision 5's table and Decision 9's lock table gain rows and lose none.

Research ([notes](../research/2026-12-30-lots-and-expiry-research.md)), gathered
on 2026-12-30 from the public help pages and source of
Odoo, ERPNext, Zoho Inventory, Cin7 Core and Katana, Philippine food law,
the PostgreSQL manual and a local test on PostgreSQL 16:

- A lot belongs to one product or variant, starts when goods arrive and
  holds a number, an expiry and a quantity; the total is the sum of its
  lots. Automatic picking takes the soonest expiry first, splits a line
  over lots, and skips expired ones. Nothing is written off by itself.
- They differ on an expired lot at delivery (ERPNext refuses, Odoo asks,
  Zoho lets it through), on goods with no lot (Katana and Odoo keep a "no
  lot" balance, ERPNext forbids it) and on whether a person picks.
- Switching lots on late is refused by ERPNext and needs two adjustments
  in Odoo; Katana's "Unbatched" placeholder is the gentlest, and may go
  negative.
- RA 10611 section 27 requires a food business to say who supplied it and
  whom it supplied. No text read names a lot number or a retention period;
  lots are the practical way to answer a recall. The labelling order says
  food past its date "should not be regarded as marketable".
- In PostgreSQL a running sum ordered by date alone took 2 of 5 from lots
  of 2, 5 and 5; a window function cannot be combined with a row lock.

Alternatives considered:

- Lots possible for any tracked product, with no switch. Nothing could
  then insist on a lot when goods arrive, so the trace would have holes.
- A stored "no lot" row per level. Turning lots on would need a backfill,
  and a release that knows no lots would break the sum.
- Refusing the switch until every unit is in a lot. People give up.
- A person picks the lot at delivery. Delivering is one tap today.
- Blocking delivery when only expired goods are left. The goods have left.
- Judging "expired" by the order's delivery date. More exact, harder to
  explain; left for when a wholesaler asks.

## Decision

### 1. What a lot is

- Lot tracking is a switch on the **product**, `product.lots_tracked`,
  meaningful only while its stock is tracked. Stock tracking cannot stop
  while it is on.
- A lot is a row under a variant's `stock_level`: a **code** typed from the
  pack, an **expiry date**, or both, never neither, with its own on hand.
  The same level, code (case ignored) and date is the same lot. Nothing is
  generated and no other date is kept.
- This replaces "no lots" in ADR 0023 Decision 1. `on_hand` stays the
  variant's total.
- The goods **without a lot** are the total less the lots. That figure is
  worked out, never stored, and may be negative.
- A movement names one lot or none, and changes the level by the same
  amount. A level is the sum of its movements, a lot the sum of those that
  name it. A lot's on hand is never below zero.
- A lot is never deleted. At most 50 lots of a variant hold stock.

### 2. How each action moves lots

- **Turning lots on** writes nothing: all goods start without a lot.
  **Turning them off** empties every lot onto "without a lot", expired
  ones too, so expired goods count as available again. The screen says
  how many before the owner confirms.
- **Goods in by hand** (`received`, `returned`) name a code or a date once
  lots are on, and go to that lot, made if new. The variant-level
  adjustment then refuses to add.
- **Sorting** moves goods from "without a lot" into a lot; the total does
  not change. Its two movements have the reason `lotted`.
- **Writing off and sorting** name one bucket, a lot or the goods without
  one, and are refused above what that bucket holds. A delivery and a
  count of the variant are the two actions that can leave "without a lot"
  below zero: the first because the goods have left, the second because
  the difference of a total count lands there. This replaces the below-zero rule
  of ADR 0023 Decision 3 for a product with lots on; with lots off the two
  are the same rule.
- **Counting a lot** sends the counted figure and the lot's on hand the
  screen showed, and is refused when that is stale. A lot not counted is
  left alone. Counting the variant keeps ADR 0023's meaning: the total,
  with the difference on "without a lot".
- **Delivering** takes lots first-expiry-first-out: lots that are not
  expired, by date, undated after dated, then by id; what they do not cover
  comes off "without a lot". It writes one `delivered` movement per bucket,
  so the unique index becomes order, variant and lot. It is still never
  refused. Nobody chooses a lot.
- **Placing, accepting, confirming and cancelling** move nothing and
  reserve no lot. ADR 0012 holds; committed stays per variant.
- The owner may **correct** a lot's code or date, whatever the lot holds
  and whether lots are still tracked: it moves no stock. Onto another
  lot's code and date it is refused; nothing merges.
- The limit of 50 lots with stock is held by the one writer: no action,
  a count of an emptied lot included, takes a lot from zero to above zero
  past it.

### 3. Expiry

- A lot is **expired** when its date is before today's date in Manila, by
  the injected clock. The day itself is good. One function decides it
  everywhere.
- An expired lot is never taken by a delivery.
- **Available is on hand less expired less committed.** This replaces the
  sentence of PD6 and of ADR 0023 Decision 2. Placement, acceptance, the
  stock list and the low flag use it. A reseller's refusal keeps the four
  sentences of ADR 0023 Decision 6 and never mentions expiry.
- An expired lot stays on the books until a person writes it off. Nothing
  is written off or sent by the system.
- The expiring list shows lots with stock that expire within 7, 30, 60 or
  90 days, expired ones first, and the variants with goods without a lot.
  The period is chosen on the screen; none is stored.

### 4. Who may do what, and what is shown

| Member (owner and staff) | Owner only |
|---|---|
| Read lots, a lot's movements, the expiring list and the lots a delivered order took; receive into, write off from, count and sort into a lot | Turn lot tracking on or off; correct a lot |

- Owner-only changes are in the audit log. A movement names its user.
- The entry of a correction holds the lot's code and date before and
  after, changed or not: the entry refers to the variant, and those two
  values are what says which of its lots was corrected.
- A lot's page lists how it came and every delivery that took from it,
  with the order and the reseller: the answer to a recall.
- Nothing under `/api/order/{token}` gains an operation or a field.

### 5. Locks

No new lock target. A lot is read and written only under its level's lock
(ADR 0023 Decision 9), in a statement after the lock, and the pick is
computed in the application from the rows read.

## Consequences

- ADR 0023 stands except for the lines listed in Context.
- ADR 0009 holds. The migration adds a defaulted column, a table, a
  nullable column, and relaxes one check and one unique index. The previous
  release ignores lots: its deliveries, counts and receipts land on
  "without a lot", every sum stays true, and after rolling forward each lot
  of a lot-tracked product is due a count, and then the variant: each lot
  first, the total last.
- The reason `lotted` is first written one release after the release that
  can read a history holding it. The two pull requests are two releases.
- Midnight in Manila can lower "available" with no write. It may go
  negative, as it already may after a count below committed.
- A delivery that ships goods the lots do not explain, or a count of the
  variant below what its lots hold, leaves "without a lot" negative. That
  is a prompt to count each lot and then the variant, not an error. A count
  of a lot alone cannot clear it: it moves the lot and the total by as
  much. Only the variant's count moves the goods without a lot.
- Expired goods become sellable again in two ways, both the owner's and
  both recorded: a corrected date, and stopping lot tracking.
- For later increments: production puts its output into one lot and takes
  ingredients first-expiry-first-out; a purchase receipt line names a lot;
  a transfer carries a lot's code and date to the other branch's level.
- Not decided here: refusing to stop lot tracking while an expired lot
  holds stock, delivering an expired lot after a warning, choosing a
  lot by hand, expiry notices (increment 19), how long lot records are
  kept, and any wording about what the law forbids.

## Security

**Assets.** Lot codes, expiry dates and per-lot quantities; the record of
which lot went to which reseller; "available", which must not promise
expired goods.

**Actors.** Owner; staff member; removed staff member; reseller holding a
link; anonymous caller; owner or staff of another tenant.

**Entry points.** The lot operations for members and the owner; the stock
adjustment and the stock-tracking stop; delivering; placing an order and
accepting a quote through a link.

| Abuse case | Control |
|---|---|
| A reseller reads a lot, an expiry or how much is expired | No answer to a link holds one; an order's lots are a member operation of their own; a refusal never says "expired" |
| A reseller orders goods that only expired stock could fill | Expired goods are not available; the figure is read after the levels are locked |
| The system ships expired goods | The pick leaves expired lots out; one function decides |
| A staff member changes a date to make expired goods good, or turns lots off | Owner only, refused 403 before the body is read; in the audit log, where a correction names the lot by its code and date before and after |
| Stopping lot tracking makes expired goods available again | Owner only and audited; the screen says how many before it saves; the movements name each lot, which keeps its date and trace |
| A staff member receives into a later-dated lot or writes a lot off | Accepted, as ADR 0023 accepts adjusting. The ledger names who, when and which lot |
| A removed staff member, a link token or no credential | 404, 401 and 401 |
| Another tenant's caller names this tenant's lot, variant or order | Tenant from the membership; ids looked up inside it; 404; composite foreign keys |
| A request is sent twice, or a spent key again with a corrected figure or on another lot | An idempotency key read under the level's lock first; a conflict when its content differs |
| A lot count overwrites a delivery made since the screen loaded | The count carries the figure it saw and is refused when stale |
| A write-off or a sort takes more than its bucket holds | Refused: neither can overdraw its bucket. Only a delivery and a count of the variant can leave "without a lot" below zero, and the screen then says how much is short |
| A delivery races a receipt, a count, a sort or the switch | Lots live under the level's lock; the lock order is unchanged; tests on real locks |
| A request states today's date or that a lot is expired | Never read; the date is the clock's |
| One code typed in two cases, or with a space nobody sees, splits a lot | Trimmed at both ends of every unseen space, compared without case, backed by a unique index |
| Very many lots slow every delivery | At most 50 lots with stock per variant, enforced by the one writer for every action |
| A lot or movement is removed to hide where goods went | Movements are append-only; a lot is never deleted; a correction is audited |
| An unbounded or malformed code, date, quantity or period | Typed inputs with bounds, 422 with the errors map |

Nothing here weakens tenant isolation, authentication, validation or
secrets handling. There is no new secret, no new runtime dependency and no
outbound call. Rate limiting stays at the Cloudflare edge.
