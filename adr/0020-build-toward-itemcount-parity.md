# ADR 0020: Build toward Itemcount parity, wholesale back office first

Date: 2026-12-01
Status: accepted

## Context

[ADR 0014](0014-begin-beyond-v1-build.md) lifted the v1 scope freeze for
exactly five features and kept everything else in the functional spec's
§12 *Beyond v1* out until a named customer asked. On 2026-12-01 Jason asked
for county to have the same features as Itemcount, whose shipped client
shows inventory, variants, staff roles, branches, payments, BIR reports,
notifications, exports and integrations, as well as POS and HRIS.

Asked how far parity reaches, Jason chose the wholesale back office first
(phases 0 to 4 of the
[parity roadmap](../design/2026-12-01-itemcount-parity-roadmap.md)), and to
decide POS, HRIS, marketplace and accounting sync, and franchise groups
after the payments phase ships.

## Decision

- county builds the 20 increments of phases 0 to 4 of the parity roadmap,
  in the order it gives. This supersedes the scope of ADR 0014: its five
  features stay accepted (price tiers, quotes and discrepancy reports are
  built; MOQ and order windows are increment 2; payment links are
  increment 17), and the rest of ADR 0014 stands.
- Phase 5 (POS, HRIS, marketplace and accounting integrations, per-channel
  prices, franchise groups) is not accepted. It is decided after phase 3
  ships.
- Itemcount is evidence of product shape, not a specification. county keeps
  its own design where the two differ: REST with an OpenAPI contract, the
  HttpOnly session, server-side permissions, the HTML-first reseller page,
  immutable orders (ADR 0012) and rate limiting at the Cloudflare edge.
- Decisions PD2 to PD11 of the roadmap are open. An increment that depends on
  one does not start until Jason answers it. Increments that change
  authentication, payments, receipts, live updates or personal-data
  handling (5, 11, 15, 16, 18, 19, 20 as listed in the roadmap) each get
  their own ADR before their code merges.

## Consequences

- ADRs 0003, 0004 and 0019 stand until a later ADR supersedes them; the
  roadmap names which increments would.
- The county playbook's status board and decision register follow the
  roadmap; the functional spec §12 rows move to in-progress as each
  increment lands.
- Every increment still runs the plan-build-review loop with a threat model,
  so the roadmap is months of work. Its order can change if a pilot's needs
  invert it; the dependencies in the roadmap are the hard constraints.
