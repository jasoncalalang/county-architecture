# ADR 0026: Payments ledger and receivables

Date: 2026-12-31
Status: proposed. Decided by Claude under Jason's delegation of 2026-12-30
("take over, decide for me from this point moving forward. use context.dev
to help decide in case you need me."). It is not Jason's own decision. It
follows PD4 of ADR 0021, which is accepted. It becomes accepted when it is
merged, and Jason can overturn any line before or after.

## Context

[ADR 0020](0020-build-toward-itemcount-parity.md) accepts increment 16 of
the [parity roadmap](../design/2026-12-01-itemcount-parity-roadmap.md),
"Payments ledger and receivables: payments with method and reference,
partial payments, balance per reseller; replaces the `paid` flag", and
requires an ADR before its code merges.
[ADR 0021](0021-parity-decisions-pd2-to-pd11.md) PD4 settles the shape: a
payment can be recorded on any order that is not cancelled, nothing waits
on one (Jason: "lets not place a paywall for now"), a payment is a record
beside the order, and a cancelled order's payments stay as the reseller's
credit until a refund is recorded. PD4 leaves "the final rule" to this
ADR. PD2 says county issues no receipt or invoice and that a payment
record is a supplementary document. PD5 names a finance role as the first
candidate for a third role. PD3 makes increment 17 write a provider's
payments into this ledger.

What the code has when this increment starts:

- `sales_order.paid` and `paid_at`. A delivery sets the flag from the
  answer to "Was it paid?", and "Mark paid" sets it on a delivered order.
  Each order event records the flag as it then was. Nothing else is known
  of money: no amount, no method, no reference.
- The statement of account, the sales files and the order list read the
  flag: an order is paid in full or not at all.
- An order is immutable ([ADR 0012](0012-orders-are-immutable-after-placement.md));
  the lock order is reseller, business, products, order
  ([ADR 0013](0013-ordering-persistence-uses-panache.md),
  [ADR 0015](0015-added-lock-targets-follow-the-canonical-four.md)); the
  previous release must work on the new schema
  ([ADR 0009](0009-flyway-migrates-at-api-start.md)); two roles, with the
  level declared per operation
  ([ADR 0022](0022-staff-accounts-and-roles.md)); a statement and a
  reseller's link are the business's, not a branch's
  ([ADR 0024](0024-branches.md)).

Research, gathered on 2026-12-31
([note](../research/2026-12-31-payments-research.md)). These are
synthesised answers with one source page for each product, and the pages
were not opened: what several products share is taken as sound, a single
detail as unverified.

- QuickBooks Online, Xero, Zoho Books and Odoo let one payment cover
  several invoices, start from the oldest open one and let a person
  change the split. More than is owed stays as the customer's credit. A
  wrong payment is voided and its invoices open again; a void leaves a
  record. A refund is an entry of its own.
- Under RR 7-2024 and RR 11-2024 the invoice is the primary document;
  receipts and statements of account are supplementary and carry "THIS
  DOCUMENT IS NOT VALID FOR CLAIM OF INPUT TAX". Not established: that
  software without BIR accreditation may issue numbered receipts.
- Philippine wholesale is paid in cash, GCash, Maya, bank transfer, QR Ph
  and post-dated cheques. Reference formats come from one weak source.

Alternatives considered:

- Editing a payment. The trace of what was first typed would be lost.
- Deleting a wrong payment. See Decision 6.
- One payment for one order. A reseller who pays three deliveries with one
  transfer would be three records sharing a reference.
- The server choosing the split. The person at the till knows what the
  money was for; the dashboard proposes and the person decides.
- Credit applied by itself to the next order. See Decision 4.
- A stored balance. See Decision 3.
- Turning every order marked paid into a payment. See Decision 9.
- A finance role. See Decision 7.
- A numbered payment slip. See Decision 13.

## Decision

### 1. What a payment is

- A payment is money a reseller gave the business: an amount above zero
  with at most two decimals and at most the money ceiling, a method, a
  reference, the day it was paid, a note, who recorded it and when.
- It is written once. No field of it is edited, and it is never deleted.
  A wrong payment is voided (Decision 6) and recorded again.
- It belongs to one reseller and to the business. It names no branch:
  one payment may cover orders of two branches.
- It is a record beside the orders it pays (ADR 0012). No order is
  changed by a payment.

### 2. One payment, several orders

- A payment is applied to none, one or up to 50 of its reseller's orders.
  Each line names an order and an amount. The request names the lines;
  the API does not choose them.
- A line is accepted on a placed, a confirmed or a delivered order, for
  no more than the order still owes. It is refused on a cancelled order,
  on an order of another reseller, and on an order marked paid
  (Decision 9).
- The lines add up to no more than the payment. What is left over is
  credit (Decision 3). A payment with no line is a deposit, and is
  allowed.
- A line is written once, like its payment. Money is not moved from one
  order to another.
- The dashboard proposes the reseller's delivered orders, oldest delivery
  date first, and every line can be changed before saving.

### 3. What is owed, and credit

- An order is unpaid, part paid or paid: its total, less the lines on it
  whose payment is not voided. A cancelled order owes nothing and reads
  as unpaid.
- A reseller **owes** what their delivered orders still owe. An order
  that is placed or confirmed can be paid early and is not yet a debt.
- A reseller's **credit** is what they paid, in payments that are not
  voided, less what of it is applied to orders that are not cancelled.
  So the money on an order that is cancelled becomes credit at that
  moment, by this rule and without anything being written, and
  cancelling is never refused because of a payment (PD4).
- The balance shown is what is owed less the credit.
- All of these are worked out from the payments, their lines, their voids
  and the orders when they are read. No balance and no paid amount is
  stored. What a reseller owes and their credit are read in one
  statement: read apart, a payment that commits between them could make
  credit read below zero.
- Nothing waits on a payment (PD4): placing, confirming, delivering and
  cancelling an order read none of this.
- An approved short-delivery report does not lower what an order owes
  ([ADR 0014](0014-begin-beyond-v1-build.md): a report has no money
  effect).

### 4. Using credit

- Credit is put on an order by a person, for one order at a time: as much
  as the order owes, or all the credit if that is less. It is never
  applied by itself.
- It is taken from the reseller's payments that have money left, the
  earliest day paid first, as new lines of those payments. No payment is
  written and none is changed.
- It is refused for an order that is cancelled, marked paid or owes
  nothing, and for a reseller with no credit.

### 5. Methods and the reference

- The methods are cash, GCash, Maya, bank transfer, cheque and other.
  Money sent by QR Ph is recorded as where it came from.
- The reference is free text of at most 60 characters. It may be empty,
  and no format is checked. The note is at most 200 characters.

### 6. A void

- A void marks a payment as never having counted. It has a reason, which
  is required, who voided and when. The payment and its lines stay and
  stay visible; their money is no longer paid on any order and is no
  credit.
- A void is not undone. The payment is recorded again.
- Voiding a payment that is already voided changes nothing and answers
  the payment as it is.
- Refunds are not built. Money handed back whole is recorded as a void
  whose reason says so. A part handed back cannot be recorded until a
  refund record exists; that needs a later decision.

### 7. Who may do what

| Member (owner and staff) | Owner only |
|---|---|
| Record a payment; read a reseller's payments and what they owe; use credit | Void a payment |

- No third role is added. Recording is daily work; taking money off the
  books is the owner's, as PD5 keeps what costs money. Look again when a
  wholesaler asks for staff who may void, or for a finance role.
- Staff can record a payment that was never made, or record nothing and
  keep the cash. This is accepted: every payment names who recorded it
  and when, staff cannot void, and the owner reads every payment.

### 8. The day of a payment

- A payment is dated by the person who records it: a day in Manila, from
  365 days back to the day it is recorded, never later. A statement
  counts a payment by that day.
- When it was recorded is stored beside it and shown, so a payment dated
  back can be told from one recorded on its day.

### 9. The `paid` flag and the release before

- The migration only adds: three tables, and a unique key on the orders
  that the lines point to. It writes no payment: an order marked paid
  stays marked, and county does not make up how, when or how much.
- A marked order reads as paid in full and owes nothing. It takes no
  payment. If it has payments from before it was marked, the mark wins
  and they stay applied; they are not credit.
- Everything that read the flag reads what is owed instead: the order
  list, the opened order, the statement and the sales files. `paid` stays
  on the wire and means "owes nothing"; on a cancelled order it is false.
- The screens stop setting the flag: "Mark paid" becomes "Record
  payment", and delivering asks nothing about money.
- The two operations that set the flag stay in the API until a later
  cleanup, so that the release before, an open tab of it and a rollback
  keep working (ADR 0009). The columns stay for good, as the record of
  what was marked.
- After a rollback to the release before, an order paid through the
  ledger shows as unpaid there. Nothing is lost, and rolling forward
  shows it right.

### 10. What a reseller sees

- Nothing new. A reseller's link gains no operation and no field: no
  amount paid or owed, no balance, no payment, no reference, no name of
  who recorded one. `paid` on their order stays and is true when the
  order owes nothing and is not cancelled.

### 11. Sending a request again

- Recording a payment and using credit each take an idempotency key,
  read under the reseller's lock before anything is refused. The same
  key with the same content answers what was written; with other
  content, or for another reseller or order, it is refused and nothing
  is written. The note is not part of the content compared; the first
  note stands.
- One key sent for two resellers at the same moment passes both locks.
  The unique key of the business's payments then refuses the second.
- A void takes no key: it answers the same the second time.

### 12. Locks

No new lock target. Payments, their lines and their voids are rows a
workflow inserts; they are written only under their reseller's lock and
are never locked themselves (ADR 0015). A payment has no foreign key to
the business of its own: such a key made the migration deadlock with a
first sign-in, and the composite key to the reseller already ties the
tenant.

| Workflow | Locks, in order |
|---|---|
| Record a payment | the reseller (for writing), then the orders of its lines (shared, ascending) |
| Use credit | the reseller (for writing), then the order (shared) |
| Void a payment | the reseller (for writing) |

- None takes the business, a product or a stock level. The reseller is
  the first of the canonical four and the order the last, so a payment
  cannot form a cycle with a placement, a delivery, which holds the
  order and then stock levels, or a cancel.
- Two payments for one order, and two uses of one credit, are of one
  reseller and so wait for each other; what the order owes and what
  credit is left are read under that lock.
- An order held shared cannot be cancelled until the payment commits. A
  cancel that comes first makes the line refused.

### 13. No paper

- [ADR 0019](0019-no-official-receipts-while-payment-is-a-flag.md) asked
  to be looked at again before county records receivables and partial
  payments. PD2 did, and it stands: county issues no receipt and no
  invoice.
- A payment has no number that is shown, and no slip to print. No
  screen, file or message calls a payment record a receipt, an invoice
  or official.
- The statement of account is the one money document. It lists the
  period's payments under its line "THIS DOCUMENT IS NOT VALID FOR CLAIM
  OF INPUT TAX".
- There is no list and no file of all payments of a day or a period.

### 14. The audit log and the order's history

- Payments are not written to the audit log. The ledger is its own
  record: each payment, line and void names its user and its time, and
  the three tables refuse to be changed or emptied, as stock movements
  do.
- The order's status history gains no event. The opened order lists the
  payments on it, voided ones too: the newest 50, and whether there are
  more.

### 15. Increment 17

- A payment a provider reports is one more payment of the order's
  reseller with one line on its order, written under the locks of
  Decision 12 after the signature is verified, and found again by the
  provider's event id.
- Money that arrives for an order that is cancelled, marked or already
  paid is a payment with no line: credit.
- Nothing is built for it now: no column, no method and no setting.
  Increment 17's plan adds what it needs.

## Consequences

- PD4 is carried out as written, with one part left: "until a refund is
  recorded" waits for a refund record, which this ADR does not add.
- ADR 0012 holds: no order is edited. Its "only its status and paid flag
  do" still describes the flag, which the screens no longer set.
- ADR 0013 and ADR 0015 hold with no new target. ADR 0009 holds in one
  release: the migration only adds.
- ADR 0019 and PD2 hold.
- The meaning of `paid` in the sales files changes without a new column:
  part payments now count as paid money, where an order used to count
  whole or not at all.
- A wholesaler who marked orders paid sees them as paid with no payment
  under them. The two ways of being paid stay side by side for those
  orders for good.
- An order's money on a short delivery is settled outside county, or by
  a payment and a note, until an allowance exists.
- Lists read sums on every load. If that is slow at some size, a stored
  figure needs its own ADR.
- Not decided here: refunds; allowances and write-offs; credit terms, due
  dates and ageing; a reseller seeing a balance; a finance role or staff
  who void; a list of a day's payments; post-dated cheques as a state;
  what an accountant says of payments listed on the statement.

## Security

**Assets.** A tenant's record of money received and owed; who paid what
and with which reference; the trace of who recorded and who voided.

**Actors.** Owner; staff member; removed staff member; reseller holding a
link; anonymous caller; owner or staff of another tenant.

**Entry points.** Recording, listing and voiding a payment; a reseller's
receivable; using credit; the amounts on orders, resellers, the statement
and the sales files. The two operations that set the flag stay open.

| Abuse case | Control |
|---|---|
| A caller names another tenant's reseller, payment or order, in a path or in a line | Every id is looked up inside the caller's business; 404 otherwise, with nothing written and no figure; composite foreign keys make such a row unstorable |
| Another tenant's payments change a business's figures | Every sum filters by the tenant of the credential |
| One reseller's payment is applied to another reseller's order | Refused on that line; the line's keys hold the reseller, so the row is unstorable |
| Two payments race for what an order still owes, or one credit is used twice | The reseller's lock; the second is refused or takes what is left |
| A payment is sent again, or its key is sent with other content or for another reseller | The key is read under the lock before anything else; a replay or a refusal, never a second payment |
| A payment or a void crosses a cancellation, or a void crosses a use of credit | One lock order; cancelled money is credit by rule; credit is never below zero |
| A payment on a cancelled or a marked order, or for more than an order owes | Refused, nothing written |
| A payment, a line or a void is changed or removed to hide it | The tables refuse `UPDATE`, `DELETE` and `TRUNCATE`; no operation does either |
| Staff void a payment | Owner only, refused 403 before the body is read |
| Staff record a payment never made, or keep the cash | Accepted (Decision 7): the row names who and when, and only the owner voids |
| A removed staff member, a link token or no credential on a payment operation | 404, 401 and 401, as on every member operation |
| A reseller reads amounts, references, a balance or staff names through the link | The link gains no field and no operation |
| A payment is dated to move it into or out of a statement | The day is bounded, and when it was recorded is stored and shown |
| An unbounded or malformed amount, method, reference, note, reason, day, key or line | Typed inputs with bounds; 422 with the errors map; no answer repeats the input |
| A reference, a note, a reason or a mobile number reaches a log or an address | Nothing is logged; payments are addressed by id |
| Markup or a formula in a reference, note or reason | Shown as text only; in no file |
| A list without bounds | Pages, and caps on a receivable's orders, an opened order's payments and a statement's payments |
| The migration invents payments, or the release before marks an order that has payments | It only adds; a mark wins and is defined (Decision 9) |
| A payment record is passed off as a BIR receipt | No number, no slip, no such word (Decision 13) |

Nothing here weakens tenant isolation, authentication, validation or
secrets handling. There is no new secret, no new runtime dependency and no
outbound call. Rate limiting stays at the Cloudflare edge.
