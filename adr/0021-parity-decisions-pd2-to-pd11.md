# ADR 0021: Parity decisions PD2 to PD8, PD10 and PD11

Date: 2026-12-03
Status: accepted. These are not Jason's own answers. On 2026-12-03 Jason
was asked for the open decisions and replied "continue, use context.dev to
help research to decide on your own"; Claude researched and decided them.
Shown the result the same day, Jason replied "merge them, lets not place a
paywall for now". That reply is his acceptance, and its second half is
recorded under PD4. Told that three points waited on people outside the
project, he replied "use context.dev to research and help decide to
resolve blockers on your own"; a second round of research settled them,
and PD2, PD3 and PD8 below are the results. He can overturn any line
before its increment starts.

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

- ADR 0019 stands. county is order management, not invoicing software:
  it generates no invoice and no receipt, and wholesalers keep issuing
  their own BIR-registered invoices, from a printed booklet or their own
  registered system.
- Every county document that shows money (an order, a statement of
  account in increment 8, a payment record in increment 16) is a
  supplementary document. It is never called an invoice or a receipt and
  carries the line "THIS DOCUMENT IS NOT VALID FOR CLAIM OF INPUT TAX".
- Increment 18 is parked. It is not waiting on an accountant any more: the
  rule is known. To issue invoices county would have to be accredited by
  the BIR as an electronic invoicing service provider, for a named version
  and configuration, before any wholesaler could use it, and each
  wholesaler would still file its own registration with a sworn statement
  signed jointly with county. That is a business decision for Jason to
  open, not a step of this roadmap. No other increment depends on 18.

Why: issuing invoices would make every wholesaler on county a user of
invoicing software, which the electronic invoicing rules cover from
2026-12-31 unless the wholesaler is a micro taxpayer, and would make
county a provider that needs accreditation first. Staying out keeps the
wholesaler's tax position exactly what it is without county.

### PD3: PayMongo, each wholesaler's own account, fees on the wholesaler

The roadmap proposed Xendit. This picks PayMongo.

- The provider for increment 17 is PayMongo.
- Each wholesaler is PayMongo's own merchant and is paid by PayMongo
  directly. county never receives, holds or forwards money.
- The wholesaler pays the provider's fee. county adds no charge of its own
  and adds no surcharge to the reseller's amount. county itself stays free
  to use: the same "no paywall" answer covers it.
- QR Ph is the method offered first: it is the cheapest and a reseller can
  pay it from GCash, Maya or a bank app.
- The wholesaler opens an ordinary PayMongo account and enters its own
  API key and webhook secret in county's settings, the way PayMongo's
  WooCommerce plugin is set up. county asks PayMongo, with that key, for a
  payment link for one order, and records what the signed webhook reports.
  This needs no agreement between county and PayMongo, so nothing waits
  on PayMongo.
- county does not use PayMongo's platform product (parent and child
  accounts) and does not open, verify or manage merchant accounts. That is
  revisited only with a lawyer's advice, because it is where the central
  bank's rules for payment operators start to apply.

Why: on the published rates PayMongo is cheaper on every method a reseller
would use (QR Ph 1.34% against 1.50% with a 15 peso minimum plus 11 pesos
per transaction; GCash 2.23% against about 3%), it signs webhooks with
HMAC-SHA256 and a secret per endpoint where Xendit sends a static token,
and a sole proprietor needs only DTI registration and BIR Form 2303. Both
support many merchants under one platform. The central bank defines a
payment operator by what it does (running a platform that enables
payments, or processing them for others), not only by holding money, so
county takes the narrowest role there is: software a merchant points at
its own payment account. The cost is that county stores a secret that can
act on the wholesaler's PayMongo account; increment 17's plan must
encrypt it, never return or log it, and use a restricted key if PayMongo
offers one by then.

### PD4: a reseller may pay before delivery, and is never made to (as proposed)

- No paywall (Jason, 2026-12-03: "lets not place a paywall for now").
  Nothing waits on a payment: a reseller places an order, and the owner
  confirms and delivers it, whether or not anything has been paid. county
  has no setting that requires payment first, and builds none until Jason
  asks for one.
- The payments ledger of increment 16 accepts a payment on an order in any
  status except cancelled: placed, confirmed or delivered. Paying early is
  a choice, recorded when it happens.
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
- Texts are about that reseller's own orders and nothing else: no
  promotion, ever. That keeps them service messages, which need no consent
  under the Data Privacy Act because they carry out the order the reseller
  placed, and keeps them outside the telecom rules for promotional
  broadcasts.
- Each reseller has an on/off switch, off until the wholesaler turns it
  on, and a reseller who asks for texts to stop is switched off. county
  records who changed it and when. It is a courtesy and a record, not a
  legal consent form.
- Texts go out only between 07:00 and 21:00 Manila time.
- The wholesaler decides why resellers' numbers are used, so the
  wholesaler is the controller of that data and county its processor.
  county's terms of use need a data processing clause before the first
  real wholesaler signs up; that is a document, not code.
- The SMS part gets its own ADR, as ADR 0020 requires.

Why: Philippine telcos block texts that contain links, so the one thing a
wholesaler would most want to text, the order link, cannot be sent.
county has no billing, so it cannot resell credits; the wholesaler's own
account is the same choice as PD3. Semaphore publishes its price (0.56
pesos a text), reaches all four networks and registers sender names. The
privacy commission's 2023 guidelines on consent say consent is not needed
where another lawful ground applies, and carrying out a contract with the
person is one.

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
- Nothing waits on anyone outside the project. What is left is ordinary
  setup by each wholesaler (a PayMongo account, a Semaphore account with a
  registered sender name) and one document of county's own, the data
  processing clause in its terms of use.
- Increment 18 is parked, so phases 0 to 4 are 19 increments to build.
- This is research, not legal advice. Before county takes its first
  paying wholesaler, a Philippine lawyer or accountant should read PD2,
  PD3 and PD8 once; none of the build order depends on that reading.
- Fees and prices were read on 2026-12-03 and change. An increment's plan
  re-reads the ones it depends on.
- The roadmap's section 4 and the county playbook's decision register
  record these answers and who made them.
- Security: nothing here weakens tenant isolation, authentication,
  validation or secrets handling. PD3 and PD8 add one secret per tenant
  each; they follow ADR 0011 and are write-only in the API. The research
  note's section 11 lists the abuse cases each increment's plan must test.
