# county architecture

Design documents and architecture decision records for **county**, an ordering
platform for Philippine SMEs. Version one lets a food wholesaler take orders
from independent resellers through a link sent to their mobile number, with
no login on the reseller side.

This repository holds the *why* and the *shape*. The code lives in the
`county` repository.

## Contents

- [`design/`](design/) — design documents, one per version or slice.
  - [2026-10-16 v1 design](design/2026-10-16-v1-design.md): wholesaler ordering for resellers. Approved.
  - [2026-10-31 v1 Kubernetes deployment](design/2026-10-31-v1-kubernetes-deployment.md): how v1 runs on the xeon cluster and how a commit becomes a release. Proposed.
  - [2026-10-31 v1 features and functionality](design/2026-10-31-v1-functional-spec.md): what each role can do, screen by screen, with acceptance criteria and the demo script. Proposed.
  - [2026-10-31 v1 interface design](design/2026-10-31-v1-ui-design.md): visual rules, components, every dashboard and order-page screen, states, responsive and accessibility rules. Proposed.
  - [2026-11-23 Beyond-v1 build plan](design/2026-11-23-beyond-v1-itemcount-build-plan.md): five deferred features worked through to migrations, endpoints, locks and tests, accepted by ADR 0014. Accepted.
  - [2026-12-01 Itemcount parity roadmap](design/2026-12-01-itemcount-parity-roadmap.md): the wholesale back office in 20 increments, phases 0 to 4, with its decisions. Accepted (ADR 0020, ADR 0021).
- [`adr/`](adr/) — architecture decision records, numbered, never edited after
  acceptance; a later ADR supersedes an earlier one.
- [`research/`](research/) — working notes that feed a design; superseded once the design records the outcome.
  - [2026-10-31 interface reference brief](research/2026-10-31-ui-reference-brief.md): comparables, Mobbin searches per screen, adoption rule, Superdesign order, and the findings of the Mobbin pass.
  - [2026-12-03 parity decisions research](research/2026-12-03-parity-decisions-research.md): BIR invoicing, payment providers and fees, payment terms, stock states, SMS rules and server-sent events, with sources. Feeds ADR 0021.
  - [2026-12-24 stock on hand research](research/2026-12-24-stock-on-hand-research.md): how stock tools count, hold and correct goods, with a local locking test. Feeds ADR 0023.
  - [2026-12-30 lots and expiry research](research/2026-12-30-lots-and-expiry-research.md): lots, picking by expiry, expired goods and Philippine food rules, with a local PostgreSQL test. Feeds ADR 0025.
  - [2026-12-30 branches research](research/2026-12-30-branches-research.md): how five systems add a second location, transfer goods and close a location, with a local PostgreSQL test. Feeds ADR 0024.
  - [2026-12-31 payments research](research/2026-12-31-payments-research.md): how four accounting products record, split, void and credit customer payments, Philippine supplementary documents, and the methods wholesalers are paid by. Feeds ADR 0026.
  - [2027-01-01 online payment links research](research/2027-01-01-online-payment-links-research.md): PayMongo's keys, Checkout Sessions, webhooks and their signature, repeated requests and amounts, read on its own pages, with what they do not say. Feeds ADR 0027.
  - [2027-01-01 notifications research](research/2027-01-01-notifications-research.md): what Semaphore documents of sending, keys, statuses and limits and what it leaves out, and what SMTP, `quarkus-mailer` and Gmail's sender rules ask. Feeds ADR 0028.
  - [0001](adr/0001-quarkus-api-nextjs-web.md) Quarkus API and Next.js web in one repository
  - [0002](adr/0002-google-sign-in-for-wholesalers.md) Google sign-in for wholesaler accounts
  - [0003](adr/0003-resellers-order-from-a-token-link.md) Resellers order from a per-reseller token link, no account
  - [0004](adr/0004-no-realtime-in-v1.md) No realtime transport in v1
  - [0005](adr/0005-tests-run-without-docker.md) The test suite must run without Docker
  - [0006](adr/0006-jenkins-deploys-with-helm.md) Jenkins deploys with Helm on every push to main
  - [0007](adr/0007-kaniko-images-tagged-by-commit.md) Images are built by Kaniko from Dockerfiles and tagged by commit SHA
  - [0008](adr/0008-postgres-statefulset-on-longhorn.md) Postgres runs in-cluster as one StatefulSet on Longhorn
  - [0009](adr/0009-flyway-migrates-at-api-start.md) Flyway migrates at API start; migrations stay compatible with the previous release
  - [0010](adr/0010-one-hostname-api-under-api-path.md) One public hostname, the API under `/api`, Auth.js under `/auth`
  - [0011](adr/0011-secrets-created-outside-the-chart.md) Secrets are created outside the chart and referenced by name
  - [0012](adr/0012-orders-are-immutable-after-placement.md) Orders are immutable after placement; a change is cancel and reorder
  - [0013](adr/0013-ordering-persistence-uses-panache.md) Ordering persistence uses Panache with pessimistic locks
  - [0014](adr/0014-begin-beyond-v1-build.md) Begin the Beyond-v1 build, pricing first
  - [0015](adr/0015-added-lock-targets-follow-the-canonical-four.md) Added lock targets follow the canonical four
  - [0016](adr/0016-reseller-orders-are-sales-orders.md) A reseller's order is a sales order
  - [0017](adr/0017-fractional-quantities-round-half-up-per-line.md) Fractional quantities round half up per line
  - [0018](adr/0018-reseller-links-expire-after-90-days.md) Reseller order links expire after 90 days
  - [0019](adr/0019-no-official-receipts-while-payment-is-a-flag.md) No official receipts while payment is a flag
  - [0020](adr/0020-build-toward-itemcount-parity.md) Build toward Itemcount parity, wholesale back office first
  - [0021](adr/0021-parity-decisions-pd2-to-pd11.md) Parity decisions PD2 to PD8, PD10 and PD11 (decided by Claude on Jason's delegation)
  - [0022](adr/0022-staff-accounts-and-roles.md) Staff accounts and roles: owner and staff, invited by Google address (proposed; decided by Claude on Jason's delegation)
  - [0023](adr/0023-stock-on-hand.md) Stock on hand: counted per variant, committed at placement (proposed; decided by Claude on Jason's delegation)
  - [0024](adr/0024-branches.md) Branches: stock, cut-off and delivery days per branch; one-step transfers; over two releases (proposed; decided by Claude on Jason's delegation)
  - [0025](adr/0025-lots-and-expiry.md) Lots and expiry: a lot is a code, a date or both; first expiry first out; expired goods are not available (proposed; decided by Claude on Jason's delegation)
  - [0026](adr/0026-payments-ledger-and-receivables.md) Payments ledger and receivables: a payment is written once and split over orders; what is owed and credit are worked out; the `paid` mark stays (proposed; decided by Claude on Jason's delegation)
  - [0027](adr/0027-online-payment-links.md) Online payment links: a PayMongo Checkout Session for what an order owes, started from the reseller's order page; one sealed key for each wholesaler; the signed event writes the ledger (proposed; decided by Claude on Jason's delegation)
  - [0028](adr/0028-notifications.md) Notifications: a list in the dashboard, email a member turns on for themself, and two texts to resellers through each wholesaler's own Semaphore account, all sent by a timer in the API (proposed; decided by Claude on Jason's delegation)

## Principles

1. **Ship the smallest loop that a customer would pay for**, then grow. v1 is
   invite reseller → reseller orders → confirm → production run → deliver.
2. **The tenant comes from the credential, never from the request.** No
   endpoint accepts a tenant id. Cross-tenant access is a 404.
3. **Rules live on the server.** Delivery dates, totals and status transitions
   are computed and enforced by the API; the web client only displays them.
4. **The reseller side must work on a cheap phone inside a chat app's
   browser.** Server-rendered, minimal JavaScript, stateless links.
5. **Tests first.** Every rule has a failing test before it has code, and the
   test suite must run on a machine without Docker.
6. **Boring errors.** HTTP status codes and Problem Details, nothing custom.

## Status

| Version | Status |
|---|---|
| v1: wholesaler ordering | Design approved, implementation planning |
| v1: Kubernetes deployment | Design proposed, awaiting review |
| v1: features and functionality | Spec proposed, awaiting review |
| v1: interface design | Design proposed, awaiting review |
| Beyond v1: build plan | Accepted (ADR 0014, ADR 0015); price tiers, quotes and discrepancy reports built |
| Itemcount parity roadmap | Accepted (ADR 0020); decisions answered (ADR 0021); phase 0 in progress |
