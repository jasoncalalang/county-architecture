# ADR 0021: Parity decisions PD2 to PD8, PD10 and PD11

Date: 2026-12-03
Status: accepted on merge. These are not Jason's own answers. On
2026-12-03 Jason was asked for the open decisions and replied "continue,
use context.dev to help research to decide on your own"; Claude researched
and decided them. Jason merging this pull request is his acceptance, and
he can overturn any line before its increment starts.

## Context

[ADR 0020](0020-build-toward-itemcount-parity.md) accepted 20 increments
and left decisions PD2 to PD11 of the
[parity roadmap](../design/2026-12-01-itemcount-parity-roadmap.md) open,
saying an increment that depends on one does not start until Jason answers
it. Jason answered PD9 on 2026-12-02 and delegated the rest on 2026-12-03.

The evidence is in the
[research note](../research/2026-12-03-parity-decisions-research.md),
gathered from the live web on 2026-12-03. Two decisions differ from what
the roadmap proposed (PD3 and PD6); the reasons are given with each.

## Decision

### PD2: county does not issue BIR invoices (as the roadmap proposed)

- ADR 0019 stands. Increment 18 stays last in phase 3 and does not start
  on a decision of Jason's alone: it starts when a named wholesaler asks
  for it and that wholesaler's accountant or revenue district office has
  confirmed how a hosted system shared by many taxpayers is registered.
- Until then, every county document that shows money (an order, a
  statement of account in increment 8, a payment record in increment 16)
  is a supplementary document. It is never called an invoice or a receipt
  and carries the line "THIS DOCUMENT IS NOT VALID FOR CLAIM OF INPUT TAX".

Why: registering invoicing software with the BIR is each taxpayer's own
application, so county cannot do it once for its wholesalers; the
electronic invoicing deadline of 2026-12-31 does not cover micro
taxpayers, and for those it covers it needs accredited software, which is
a different product from a printed invoice.

### PD3: PayMongo, each wholesaler's own account, fees on the wholesaler

The roadmap proposed Xendit. This picks PayMongo.

- The provider for increment 17 is PayMongo.
- Each wholesaler is PayMongo's own merchant and is paid by PayMongo
  directly. county never receives, holds or forwards money.
- The wholesaler pays the provider's fee. county adds no charge of its own
  and adds no surcharge to the reseller's amount.
- QR Ph is the method offered first: it is the cheapest and a reseller can
  pay it from GCash, Maya or a bank app.
- Whether county connects wholesalers through PayMongo's linked accounts
  or through each wholesaler's own keys is for increment 17's plan, after
  PayMongo confirms terms for a platform. Either way the first point holds.

Why: on the published rates PayMongo is cheaper on every method a reseller
would use (QR Ph 1.34% against 1.50% with a 15 peso minimum plus 11 pesos
per transaction; GCash 2.23% against about 3%), it signs webhooks with
HMAC-SHA256 and a secret per endpoint where Xendit sends a static token,
and a sole proprietor needs only DTI registration and BIR Form 2303. Both
support many merchants under one platform. Keeping county out of the money
flow keeps it from acting as a merchant acquirer under BSP rules; the
provider must confirm that in writing before increment 17 ships.

### PD4: a reseller may pay before delivery (as proposed)

- The payments ledger of increment 16 accepts a payment on an order in any
  status except cancelled: placed, confirmed or delivered.
- A payment is a record beside the order (ADR 0012). Cancelling an order
  that has payments does not delete them: the amount stays as a credit on
  that reseller's balance until a refund is recorded.
- This is the relaxation of the `mark-paid` guard that ADR 0014's build
  plan flagged for sign-off; increment 16's ADR records the final rule.

Why: cash before delivery and down payments are standard Philippine
wholesale terms beside cash on delivery and 7 to 30 day credit, and a
wholesaler who cannot record an advance payment has to keep it on paper.

### PD5: two roles, owner and staff; Google sign-in only (as proposed)

- Staff do the daily work: orders, quotes, the production run, delivery
  reports, adding resellers and sharing their links.
- Only the owner changes what costs money or grants access: prices and
  price tiers, settings, staff, and the audit log of increment 6.
- Staff sign in with Google, invited by email address (ADR 0002 stands).
  Membership and role are read on every request.
- A third role is added only when an increment shows a need the two
  cannot meet. The first candidate is a finance role in increment 16.
- The exact endpoint-by-role table is in increment 5's ADR.

Why: Itemcount's six roles include four that serve its POS, HRIS and
platform staff, none of which county has; a micro wholesaler has an owner
and helpers. Two roles keep "a test per endpoint for the staff caller"
(roadmap section 6) to one extra caller.

### PD6: stock is committed when the order is placed, and leaves at delivery

The roadmap proposed taking stock at confirmation. This moves it to
placement.

- Stock tracking is switched on per product. A product without it behaves
  as today, which is right for made-to-order goods.
- A tracked product has stock **on hand** and stock **committed**;
  **available** is the difference.
- Placing an order commits its quantities. An order line above what is
  available is refused at placement, with the available quantity in the
  refusal. Accepting a quote is a placement and is checked the same way.
- Confirming changes no stock. Marking an order delivered lowers on hand
  and committed together. Cancelling releases what the order committed.
- There is no switch to sell past zero until a wholesaler asks for one.

Why: orders are immutable (ADR 0012), so an order refused at confirmation
cannot be cut down to what is left; the owner would have to cancel it and
ask the reseller to order again. Refusing at placement tells the reseller
at once and needs no new lock, because placement already locks its
products (ADR 0013). On hand, committed and available are the states
Shopify, Zoho and Odoo all keep, and Shopify, the one of them where the
buyer creates the order, commits at placement.

### PD7: branches own cut-off, delivery days and stock; one branch per reseller (as proposed)

- Each branch has its own cut-off, delivery days and stock.
- A reseller belongs to exactly one branch, and their link orders from it.
- Every business gets one branch when increment 15 migrates. A business
  with one branch sees no branch screens.

Why: the reseller's page has no account and no steps before the price
list, so the branch has to come from the link; one branch per reseller
also keeps the minimum order tally of PD9 (per reseller per delivery date)
a single sum.

### PD8: SMS second, without links, on the wholesaler's own gateway account

- Increment 19 builds in-app and email notifications first, as planned.
- SMS is off by default. A wholesaler turns it on by connecting their own
  Semaphore account; they buy credits from Semaphore, and county sells no
  credits and sends no bill.
- A text never contains a link, a token or a shortened URL. It says who it
  is from and what changed, for example that an order is confirmed for a
  date. Order links keep going out the way they do now.
- Texts go only to a reseller whose consent the wholesaler has recorded
  (who and when), only about that reseller's own orders, never marketing,
  and only between 07:00 and 21:00 Manila time.
- The SMS part gets its own ADR, as ADR 0020 requires.

Why: Philippine telcos block texts that contain links, so the one thing a
wholesaler would most want to text, the order link, cannot be sent.
county has no billing, so it cannot resell credits; the wholesaler's own
account is the same choice as PD3. Semaphore publishes its price (0.56
pesos a text), reaches all four networks and registers sender names. The
research did not settle whether order-status texts need consent, so
consent is recorded for all of them.

### PD10: live updates are a refresh signal over server-sent events (as proposed)

- The dashboard opens one event stream. An event says only that something
  changed; the data still comes from the existing endpoints.
- The 30 second poll stays as the fallback when the stream is down.
- The reseller's page gets no stream: it stays usable without JavaScript.
- The stream sends a comment line about every 15 seconds, and the route is
  served unbuffered and uncompressed.
- It adds no infrastructure beyond Postgres. One API replica signals in
  process; increment 20's ADR, which supersedes ADR 0004, says how a
  second replica would.

Why: a signal cannot leak another tenant's data, which a second data
channel could. The heartbeat and buffering rules are what Cloudflare and
nginx need to keep a quiet stream open.

### PD11: resellers keep account-free links (as proposed)

- ADR 0003 stands. Increment 5 adds accounts for a wholesaler's staff
  only.

Why: links now expire, and can be blocked and reissued (ADR 0018); the
reseller's page has to work on a cheap phone inside a chat app; and with
links blocked in SMS there is no dependable second channel to sign a
reseller in.

## Consequences

- No increment waits on a decision of Jason's any more. Increments 5, 11,
  15, 16, 18, 19 and 20 still each need their own ADR before their code
  merges (ADR 0020), and those ADRs follow the lines above.
- Three lines wait on someone outside the project: PayMongo's terms for a
  platform and its confirmation of the money flow (increment 17), an
  accountant's or the BIR's answer (increment 18), and a registered sender
  name on each wholesaler's Semaphore account (SMS in increment 19).
- Fees and prices were read on 2026-12-03 and change. An increment's plan
  re-reads the ones it depends on.
- The roadmap's section 4 and the county playbook's decision register
  record these answers and who made them.
- Security: nothing here weakens tenant isolation, authentication,
  validation or secrets handling. PD3 and PD8 add one secret per tenant
  each; they follow ADR 0011 and are write-only in the API. The research
  note's section 11 lists the abuse cases each increment's plan must test.
