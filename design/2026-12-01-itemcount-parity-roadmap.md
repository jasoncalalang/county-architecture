# Itemcount parity roadmap: the wholesale back office

Date: 2026-12-01
Status: accepted for scope and order (ADR 0020). The decisions of section 4
are all answered: PD1 and PD9 by Jason, the rest by Claude on Jason's
delegation of 2026-12-03 (ADR 0021).

## 1. Why

On 2026-12-01 Jason asked for county to have the same features as Itemcount.
Until then county was deliberately narrower: v1 was the thinnest
wholesaler-to-reseller loop, and ADR 0014 lifted the freeze for exactly five
features. Asked how far parity reaches, Jason chose the wholesale back office
first: phases 0 to 4 below. POS, HRIS, marketplace and accounting sync, and
franchise groups (phase 5) are decided after phase 3 ships.

Itemcount is evidence of product shape, not a specification. It was observed
statically from its shipped web client (county playbook Appendix A; the raw
analysis is not in either repository), so nothing here relies on how its
server behaves. Parity means matching what Itemcount does for a wholesaler,
not how Itemcount is built.

## 2. Gaps, checked against the evidence

Checked against `docs/gap-analysis-vs-itemcount.md`, the playbook's
Appendix A, the Beyond-v1 build plan and the code on main (`0f5635e`).

| Gap | county on main | Itemcount evidence | Increment |
|---|---|---|---|
| Price tier screens | API built (county #4), no dashboard screen | per-item pricing options | 1 |
| Minimum order, order windows | accepted by ADR 0014, not built | `moqTallyTotalOfSameDeliveryDate`, order start and end times | 2 |
| Search and pagination | lists return every row | typed pagination inputs, a search API | 4 |
| Staff accounts and roles | one owner per business | 6 roles, per-user permission matrix | 5 |
| Platform audit log | per-order history only | audit trails, audit-logs page | 6 |
| Delivery calendar | weekdays and one cut-off | restricted days, frequency routes | 7 |
| Exports and import | printed production run only | 10+ report exports, CSV importer | 8 |
| Units and conversions | `pack`, `kg`, `pc` labels | tenant-editable units with conversions | 9 |
| Variants | one product per size | Product, Variant, VariantOption | 10 |
| Stock | none | per-location counts, reorder points | 11 |
| Lots and expiry | none | lots with expiry | 12 |
| Recipes | production run totals only | bill of materials | 13 |
| Buying from suppliers | none | PurchaseOrder, supplier, sourcing | 14 |
| Branches, transfers | one business | Branch, InventoryLocation, transfers | 15 |
| Payments, receivables | `paid` flag | GCash, Maya, Xendit, A/R invoices | 16, 17 |
| BIR invoices | none (ADR 0019) | X and Z readings, e-journal, TIN, VAT flag | 18 |
| Notifications, SMS | manual copy and paste | Knock feeds, SMS credits | 19 |
| Live updates | 30 s polling (ADR 0004) | 58 subscriptions, invalidation bus | 20 |
| POS, HRIS, marketplaces, accounting, franchise groups, per-channel prices | none | named in the evidence | phase 5, not accepted |

## 3. Increments, in build order

One plan and one pull request per row unless marked, built with the
plan-build-review loop in county's `CLAUDE.md`. Migrations take the next free
Flyway version, starting at V10. S is days, M about a week, L several.

### Phase 0: finish what is already accepted

| # | Increment | Scope | Size | Needs first |
|---|---|---|---|---|
| 1 | Price tier screens | Dashboard for the existing tier API: create, price, assign, retire | S | — |
| 2 | Minimum order and order windows | ADR 0014 feature 4 | M | PD9 (decided) |
| 3 | Phone layout fix | Orders and Production run fit 390 px (playbook UI1) | S | — |

### Phase 1: foundations

| # | Increment | Scope | Size | Needs first |
|---|---|---|---|---|
| 4 | Search and pagination | Keyset paging and search on orders, products, resellers, quotes (playbook W6) | M | — |
| 5 | Staff accounts and roles | Invite staff by Google account; roles enforced by the API; actor on every event | L, 2 PRs | ADR (PD5, PD11 decided) |
| 6 | Audit log | Who changed prices, settings, resellers, roles; owner-only page | M | 5 |
| 7 | Delivery calendar | Holidays and blackout dates, per-day cut-off, per-reseller delivery days (W9) | M | — |
| 8 | Exports and import | CSV of orders and sales by reseller, product and period; reseller statement; CSV import of products and resellers | M, 2 PRs | 4 |

### Phase 2: catalog and stock

| # | Increment | Scope | Size | Needs first |
|---|---|---|---|---|
| 9 | Units and conversions | Tenant-editable units, conversions between them | M | — |
| 10 | Variants | Variants with their own price and tier prices; snapshot on lines; production run by variant (W8) | L | 9 |
| 11 | Stock on hand | Tracked stock, adjustments, reorder point, low-stock flag (W7) | L | 10, ADR (PD6 decided) |
| 12 | Lots and expiry | Lots with expiry, first-expiry-first-out, expiring-soon list | M | 11 |
| 13 | Recipes | Bill of materials; production run shows and consumes ingredients | L | 11 |
| 14 | Suppliers and purchase orders | Suppliers, purchase orders, receiving into stock | L | 11 |
| 15 | Branches | Per-branch stock, cut-off and delivery days; transfers | L, 2 PRs | 5, 11, ADR (PD7 decided) |

### Phase 3: money

| # | Increment | Scope | Size | Needs first |
|---|---|---|---|---|
| 16 | Payments ledger and receivables | Payments with method and reference, partial payments, balance per reseller; replaces the `paid` flag | L | ADR (PD4 decided) |
| 17 | Online payment links | ADR 0014 feature 5 | M | 16 (PD3 decided: each wholesaler's own PayMongo key) |
| 18 | BIR invoices | Registered series, TIN, VAT breakdown, sales reports | L | **Parked by PD2**: county would first need BIR accreditation as an electronic invoicing provider; Jason reopens it, with an ADR superseding 0019 |

### Phase 4: reach

| # | Increment | Scope | Size | Needs first |
|---|---|---|---|---|
| 19 | Notifications | In-app and email first; SMS second, without links | M, 2 PRs | an ADR for SMS (PD8 decided) |
| 20 | Live updates | Server-sent refresh signal, not a second data channel | M | ADR superseding 0004 (PD10 decided) |

**Why this order.** Phase 0 is accepted and small. Paging and roles change
every list and endpoint, so they come before features multiply both. Units
and variants reshape the catalog that stock counts; stock comes before
recipes, purchasing and branches, which all move it. A payments ledger needs
no provider and is what payment links and invoices both write to.
Notifications and live updates report events that earlier phases create.

## 4. Decisions

The ids are `PD` (parity decision) so they do not clash with the playbook's D1 to D4.
PD1 and PD9 are Jason's own answers. On 2026-12-03 Jason delegated the rest
("use context.dev to help research to decide on your own"); Claude decided
them in [ADR 0021](../adr/0021-parity-decisions-pd2-to-pd11.md), from the
evidence in the
[research note](../research/2026-12-03-parity-decisions-research.md). Jason
accepted them the same day ("merge them, lets not place a paywall for
now") and can overturn any of them before its increment starts. The "Was proposed"
column is what this roadmap suggested before the research.

| ID | Decision | Answer | Decided by | Was proposed | Before |
|---|---|---|---|---|---|
| PD1 | How far parity reaches | Phases 0 to 4; phase 5 after phase 3 ships | Jason, 2026-12-01 | — | — |
| PD2 | Issue BIR invoices? | No. ADR 0019 stands; county's money documents are supplementary and say "not valid for claim of input tax". Increment 18 is parked: issuing invoices needs BIR accreditation of county as an electronic invoicing provider, which Jason would have to open | Claude, 2026-12-03 | Keep ADR 0019 until an accountant answers | 18 |
| PD3 | Payment provider, whose merchant account, who pays fees | PayMongo; each wholesaler opens its own PayMongo account and enters its own key in county; county never holds money and needs no agreement with PayMongo; fees on the wholesaler; QR Ph first | Claude, 2026-12-03 | Xendit, one account per wholesaler, fees on the wholesaler | 17 |
| PD4 | Pay before delivery (loosens mark-paid, ADR 0014) | Allowed, never required: a payment can be recorded on any order that is not cancelled, and nothing waits on one (Jason: "lets not place a paywall for now"); a cancelled order's payments stay as the reseller's credit | Claude, 2026-12-03; no paywall is Jason's, 2026-12-03 | Yes | 16 |
| PD5 | Roles; Google-only sign-in for staff (ADR 0002) | Owner and staff; staff do daily work, the owner alone changes prices, settings, staff and reads the audit log; Google only | Claude, 2026-12-03 | Owner and staff; Google only | 5 |
| PD6 | When stock is taken; oversell; restore on cancel | Tracking per product; committed at placement, on hand lowered at delivery; an order above what is available is refused at placement; cancel releases | Claude, 2026-12-03 | At confirm, refuse oversell, restore on cancel | 11 |
| PD7 | Per-branch cut-off, delivery days and stock; reseller in one branch | Yes to all; every business starts with one branch | Claude, 2026-12-03 | Yes to all | 15 |
| PD8 | SMS gateway, who pays, how resellers consent | The wholesaler's own Semaphore account, paid by the wholesaler; no links and no promotion in any text; order texts need no consent, but each reseller has an on/off switch, off by default; 07:00 to 21:00 only | Claude, 2026-12-03 | Philippine gateway, wholesaler pays, consent per reseller | 19 |
| PD9 | Minimum order per order or per reseller per delivery date | Per reseller per delivery date; the day's non-cancelled orders count together | Jason, 2026-12-02 | — | — |
| PD10 | Replace polling with server-sent updates | Yes, a refresh signal only, dashboard only; the poll stays as the fallback | Claude, 2026-12-03 | Yes, refresh signal only | 20 |
| PD11 | Keep account-free reseller links (ADR 0003) | Keep them | Claude, 2026-12-03 | Keep them | 5 |

## 5. What does not change

- REST with an OpenAPI contract and drift test; no GraphQL.
- The session in an HttpOnly cookie; no tokens in browser storage.
- Permissions enforced by the API; the dashboard hides only what the API
  already refuses.
- The reseller page stays HTML-first, light, usable without JavaScript, and
  free of analytics.
- Orders stay immutable after placement (ADR 0012): payments, stock moves and
  invoices are records beside an order, never edits to it.
- Rate limiting stays at the Cloudflare edge.

## 6. Security

Each increment's plan carries its own threat model; this section names what
the roadmap as a whole puts at risk and the control each plan must test.

**Assets.** Tenant data (prices, resellers' names and mobile numbers, orders,
stock, supplier costs), staff identities and roles, payment records and
provider secrets, reseller order links.

**Actors.** Owner; staff member (new in increment 5); reseller holding a
link; anonymous caller; owner or staff of another tenant; payment provider
calling a webhook (increment 17).

**Entry points added.** Owner and staff endpoints for every increment; CSV
upload (8); payment webhook (17); outbound email and SMS (19); a long-lived
server-sent event stream (20).

| Abuse case | Control |
|---|---|
| Staff member changes prices, settings or staff | Role checked by the API on every owner-only endpoint; a test per endpoint for the staff caller (5) |
| Removed staff member keeps access | Membership checked on every request, not cached in the session (5) |
| Caller of another tenant reads or writes stock, lots, suppliers, branches, payments or audit entries | Tenant from the credential; 404 across tenants; an `IsolationApiTest` case per endpoint |
| Paging cursor forged to read another tenant's rows | Cursor carries no tenant; queries always filter by the credential's tenant (4) |
| CSV upload carries formulas or oversized files | Size and row limits; cells validated like the JSON inputs; exports prefix cells that start with `=`, `+`, `-`, `@` (8) |
| Forged or replayed payment webhook marks orders paid | Signature verified before any write; tenant taken from the stored payment link, never the body; idempotent by provider event id (17) |
| Order link or mobile number leaks through notifications or logs | Never logged; messages sent only to the reseller's stored contact; consent recorded (19) |
| Event stream leaks another tenant's changes | Stream authenticated like the API; it carries only a "refresh" signal, data still comes from the tenant-filtered endpoints (20) |
| Audit log edited to hide a change | Append-only table; no update or delete endpoint (6) |
