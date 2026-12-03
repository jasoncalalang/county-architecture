# Itemcount parity: research for decisions PD2 to PD8, PD10 and PD11

Date: 2026-12-03
Status: done. Feeds [ADR 0021](../adr/0021-parity-decisions-pd2-to-pd11.md),
which records the decisions; this note holds the evidence.

## 1. Why this exists

The [parity roadmap](../design/2026-12-01-itemcount-parity-roadmap.md) left
nine decisions open, each blocking an increment. On 2026-12-03 Jason asked
for them to be researched and decided without him. The research was done on
the live web through context.dev on 2026-12-03. Each section says what was
found, how firm it is, and what was not found.

Read the limits before relying on a figure:

- Fees and prices are what the sources showed on 2026-12-03. Providers
  change them; one source reports two Xendit fee changes in 2026 alone.
  Confirm a rate in writing before an increment depends on it.
- Nothing here is tax, legal or regulatory advice. Where the answer
  depends on a regulator (BIR, BSP, NPC, NTC), the decision in ADR 0021 is
  the cautious one. Section 11 is a second round on the three points the
  first round left for outsiders.
- "Not found" means the search did not establish it, not that it is false.

## 2. PD2: BIR invoices

Sources: BIR Revenue Memorandum Circular 77-2024 (digest and Annex A1 to
B6), BIR Revenue Regulations 11-2025 and 26-2025, RMC 98-2026, and the BIR
citizen's charter page for registering a computerized accounting system.

- Since the Ease of Paying Taxes Act, the document for a sale of goods is
  an **invoice**: a VAT invoice from a VAT-registered seller, a non-VAT
  invoice from the rest. An official receipt is now only supplementary
  proof of payment.
- The VAT threshold is 3,000,000 pesos of gross annual sales. Below it a
  seller issues a registered non-VAT invoice, which must carry "THIS
  DOCUMENT IS NOT VALID FOR CLAIM OF INPUT TAX".
- An invoice needs the seller's registered name, address and TIN with
  branch code, VAT or non-VAT status, a serial number from an approved
  series, the date, the lines, and for VAT sellers the VAT amount and the
  vatable, zero-rated and exempt split.
- A business that issues invoices from software registers that software
  as a computerized accounting system through the BIR's online
  registration system and receives an Acknowledgement Certificate. The
  application is **the taxpayer's**: each wholesaler files its own sworn
  statement, system description, sample invoices and audit trail. One
  filing by county would not cover its wholesalers.
- Mandatory electronic invoicing is not universal. RR 11-2025, as amended
  by RR 26-2025, sets 2026-12-31 for covered taxpayers, and RMC 98-2026
  excludes those classified as micro. An e-invoice must come from
  registered or accredited software in a structured format and be
  reportable to the BIR. Printing a system-generated invoice is not
  e-invoicing.
- A seller may send a non-official order summary, delivery receipt or
  statement of account. It cannot replace the invoice, and the BIR's
  wording for supplementary documents is the "not valid for claim of input
  tax" line above.

Not found: whether a software provider needs its own accreditation to
supply ordinary invoicing software (accreditation of e-invoicing service
providers is a separate framework, RMC 110-2026, not retrieved), and how
the BIR classifies one hosted system shared by many taxpayers.

## 3. PD3: payment provider

Sources: PayMongo pricing page and developer documentation (linked
accounts, webhooks), Xendit documentation (sub-accounts) and pricing page,
Maya Business pricing and its developer forum, GCash for Business help,
BSP Memorandum M-2025-002, and two 2026 fee comparisons (paymentreview.com,
venderit.com).

| | PayMongo | Xendit | Maya Business | GCash direct |
|---|---|---|---|---|
| Many merchants under one platform | Linked accounts: parent and child accounts, settlement to the child | Sub-accounts: separate balances, `for-user-id` routing | not found | not found; one account per business |
| QR Ph | 1.34% | 1.50%, minimum 15 pesos, plus 11 pesos per transaction | about 1% (third-party figure) | about 1% (third-party figure) |
| GCash | 2.23% | 3.00% to 3.20% plus 11 pesos | listed, rate not found | — |
| Maya | 1.79% | 2.00% plus 11 pesos | — | — |
| Domestic cards | 3.125% + 13.39 pesos | 3.50% plus 11 pesos | from 3.50% | — |
| Online banking | 0.71% or 13.39 pesos | direct debit 1.30%, minimum 15, plus 11 pesos | not found | — |
| Webhook proof | HMAC-SHA256 signature, one signing secret per endpoint | a static `x-callback-token` header | none; Maya advises an IP allowlist | — |
| Sole proprietor papers | DTI registration and BIR Form 2303 | DTI registration; full list not visible | not found | DTI, BIR 2303, TIN |

PayMongo's rates are from its own pricing page and exclude VAT. Xendit's
per-method rates are from the two comparisons; Xendit's own page confirmed
only the 11 peso processing fee on every transaction, refunds included.

On a 5,000 peso order paid by QR Ph: about 67 pesos at PayMongo, about 86
at Xendit. On a 1,000 peso order: about 13 against about 26, because of
Xendit's fixed fee and minimum.

BSP M-2025-002 describes merchant acquisition: receiving payments for
sellers under an agreement and passing the money on, within two business
days. A platform that collects resellers' money and forwards it is doing
that. A flow where each wholesaler is the provider's own merchant and the
provider settles to the wholesaler directly is a different flow. The
sources do not say this is an exemption, so the provider must confirm it.

## 4. PD4: paying before delivery

Sources: PayMongo's guide to credit terms for Philippine wholesalers, a
Philippine B2B payment-terms guide (wholesaledito.store), Wise Philippines.

Philippine wholesale uses all of these side by side: cash before delivery,
a down payment with the balance on delivery, cash on delivery, and credit
of 7, 15 or 30 days. Smaller buyers such as sari-sari stores get the
shorter terms; payment before shipment is standard for buyers a supplier
has not traded with before. Evidence is from trade guides, not a survey.

## 5. PD5: roles

Sources: Itemcount facts in the county playbook's Appendix A; product
pages for Shopify B2B, Zoho Inventory and BigCommerce B2B Edition.

Itemcount has six roles (`admin`, `mainAdmin`, `cashier`, `superadmin`,
`employee`, `finance`) and a per-user permission matrix. `cashier` and
`employee` serve its POS and HRIS, which are phase 5 and not accepted.
Larger products offer custom roles; the fixed sets they ship are small
(BigCommerce: administrator, senior buyer, junior buyer). Itemcount itself
signs users in with Google.

## 6. PD6: when stock is taken

Sources: Shopify help (inventory states, selling when out of stock), Zoho
Inventory (stock tracking modes), Odoo 20 documentation (reservation
methods).

All three keep **on hand** apart from **committed** and show
`available = on hand - committed`:

- Shopify commits units when the customer places the order. On hand does
  not move until the goods are fulfilled. Selling past zero is a
  per-product switch, off by default.
- Zoho commits on a sales order and lowers physical stock at shipment.
- Odoo reserves when a sales order is confirmed and only if stock is
  there; stock leaves at delivery validation; a reservation can be undone.

Not found in these pages: what each does to stock on cancellation. The
states imply it (a cancelled order's units stop being committed), and the
decision does not depend on the vendors here.

In Zoho and Odoo the sales order is created by the seller's staff, so
"confirmation" is the first moment the order exists. The buyer-placed
equivalent is Shopify's, where the commitment is made at placement.

## 7. PD7: branches

No new web research. Evidence already in the repositories: Itemcount's
`Account → BusinessGroup → Branch → InventoryLocation` (playbook Appendix
A), the gap analysis item 4.5 (a wholesaler with two warehouses cannot say
which one an order belongs to), and Shopify B2B's company locations, each
with its own delivery address and order history.

## 8. PD8: SMS

Sources: Semaphore, PhilSMS and iTexMo product and rules pages; Twilio and
Infobip Philippine guidelines; Vonage's Philippine restrictions page;
ABS-CBN (2022-09-30) and One News on link blocking; the National Privacy
Commission's 2019 compendium.

- **Texts with links are blocked.** Globe has blocked SMS containing
  clickable links since 2022-09-30, and the NTC then told all telcos to
  block texts with domains, URLs and shortened links. Providers report
  Smart blocking shorteners on Smart, Sun and DITO. No general exception
  for registered business sender names was found.
- A business sender name must be registered. PhilSMS quotes two to three
  days for telco approval; Twilio blocks unregistered sender IDs from
  2025-04-07.
- Prices per text: Semaphore 0.56 pesos before VAT, on Globe, Smart, Sun
  and DITO; PhilSMS from 0.35; iTexMo 0.25 to 0.45 by prepaid tier. Movider,
  Infobip and direct telco prices were not found.
- iTexMo's rules bar broadcasts between 21:00 and 07:00.
- Consent: NTC material describes opt-in for marketing lists. The sources
  did not establish a rule for transactional texts either way.

Consequence for county: an order link can never be sent by SMS. The link
keeps travelling the way it does today, pasted by the wholesaler into a
chat app.

## 9. PD10: live updates

Sources: write-ups on server-sent events behind Cloudflare and nginx
(stackharbor.com, objectgraph.com, devops.dev), which quote the nginx
documentation and the HTML standard.

- Cloudflare passes server-sent events on every plan but drops a
  connection that is silent for about 100 seconds. The HTML standard's own
  advice is a comment line about every 15 seconds.
- nginx in front of the API must not buffer the stream:
  `proxy_buffering off` or the `X-Accel-Buffering: no` response header,
  read and send timeouts above the heartbeat interval, and no compression
  on the stream route.
- `EventSource` reconnects by itself after a drop.

County's chart runs one API replica today (`deploy/county/values.yaml`),
so an in-process signal reaches every open stream. A second replica would
need the signal to cross processes.

## 10. PD11: account-free reseller links

No new web research beyond section 8. The facts that bear on it: links
expire after 90 days and can be blocked or reissued (ADR 0018); the
reseller page works without JavaScript inside a chat app's browser
(principle 4 of this repository); telcos block links in SMS, so a
sign-in link or code by text is not a dependable second channel; the
comparables in the
[interface reference brief](2026-10-31-ui-reference-brief.md) (Rekki,
Choco) advertise ordering with no account forms.

## 11. Second round: the three points that waited on outsiders

The first round left three points for people outside the project. On
2026-12-03 Jason asked for them to be researched and decided too.

### 11.1 BIR: one hosted system, many taxpayers (PD2)

Sources: BIR RMO 9-2021 (digest), RMC 5-2021, the BIR citizen's charter
service for system registration, RMC 98-2026 (digest), a BIR press release
of September 2026, Grant Thornton's note on RMC 110-2026.

- Each taxpayer that uses a hosted accounting system registers it with its
  own district office and gets its own Acknowledgement Certificate. For a
  third-party system the taxpayer and the provider sign a **joint sworn
  statement** with the system description. The BIR does not pre-evaluate;
  it may inspect afterwards. Related companies on the same server still
  register separately. There is no approval a provider can get once for
  all its customers.
- Electronic invoicing by 2026-12-31 covers, among others, taxpayers who
  use a computerized accounting system **or other invoicing software**,
  and e-commerce sellers. Micro taxpayers are excluded; small ones are
  not.
- RMC 110-2026: a third party that offers invoicing software must hold a
  BIR Electronic Invoicing Solutions Accreditation Certificate **before
  commercial deployment**, and the certificate is for one version, set of
  modules and deployment.
- RMO 9-2021 separates systems that generate invoices from systems that do
  not; a taxpayer whose system generates none keeps printing invoices
  under an Authority to Print.

Not found: a ruling on whether an order-management tool that prints no
invoice is itself a registrable component. The decision keeps county
clearly on the "generates no invoice" side.

### 11.2 PayMongo and the central bank (PD3)

Sources: PayMongo documentation (accounts as a service: onboarding paths,
key concepts, capabilities, fully managed accounts; linked accounts; API
keys), PayMongo's platform page, the WordPress listing of PayMongo's
hosted checkout plugin, BSP Circular 1049 and its registration FAQ, BSP
Circular 1198 and its FAQ, BSP M-2025-002.

- PayMongo's platform product lets a parent account create or invite
  child merchant accounts and transact for them. Each capability is gated:
  PayMongo reviews eligibility and "regulatory considerations" before
  enabling it. Child merchants pass identity and business checks.
- The ordinary alternative is documented by PayMongo's own WooCommerce
  plugin: the merchant enters its public key, secret key and webhook
  secret, and the software calls PayMongo with them. No platform agreement
  is involved.
- Not found: OAuth or restricted keys at PayMongo. A secret key is
  full-access as far as the documentation shows.
- BSP Circular 1049 defines an operator of a payment system by function:
  maintaining a platform that enables payments or transfers, operating a
  payment network, or processing payments on behalf of others. Holding
  money is not the test. The same FAQ separates a **service provider**
  that supplies technology to an operator from the operator itself.
  Circular 1198 requires a licence for merchant acquisition: accepting and
  processing payments for a merchant under an agreement, ending in a
  transfer to the merchant.
- No source gives a flat exemption for software. The reading is by role,
  so the narrower county's role, the stronger its position.

### 11.3 Consent for order texts (PD8)

Sources: the Data Privacy Act and its rules, NPC Circular 2023-04
(consent), NPC Circular 2023-07 (legitimate interest), NPC Advisory
Opinion 2020-041, NTC Memorandum Circulars 03-03-2005 and 04-07-2009.

- Consent is one lawful ground among several. Circular 2023-04 says it is
  unnecessary where another ground of section 12 applies; performing a
  contract with the person is section 12(b).
- A text stops being a service message when promotion is added to it.
- The NTC circulars govern **broadcast** messages that are commercial or
  promotional: prior opt-in (written, since 2009), an opt-out, sender
  identification, and none between 21:00 and 07:00. One-to-one service
  notices are not shown to fall under them.
- When a wholesaler loads its resellers' numbers into a service, the
  wholesaler is the personal information controller and the service its
  processor, and the two need a written data processing agreement.

## 12. Security

This note changes no system. It names facts that the plans for increments
5, 11, 15, 16, 17, 19 and 20 must turn into threat models. The ones this
research adds to the roadmap's section 6:

| Fact | What the increment's plan must cover |
|---|---|
| PayMongo signs webhooks with HMAC-SHA256 and a per-endpoint secret | Verify the signature before any write; one secret per tenant, stored as a secret (ADR 0011), never logged (17) |
| A platform that holds resellers' money is a merchant acquirer under BSP rules | county never receives or holds funds; the test is that no county account appears in the money flow (17) |
| A wholesaler's PayMongo secret key can act on its whole account | Encrypted at rest with a key held outside the database (ADR 0011), write-only in the API, never logged; a restricted key if PayMongo offers one (17) |
| A promotional line would turn an order text into marketing | The message builder takes order facts only; no free-text field reaches a text (19) |
| Telcos block links in SMS | No link, token or shortened URL in any text; a test that the message builder cannot emit one (19) |
| A per-tenant gateway key is a new secret | Stored as a secret, write-only in the API (never returned), never logged (19) |
| A long-lived stream sits behind Cloudflare and the ingress | Authenticated like the API, carries no data, bounded number of streams per session (20) |
