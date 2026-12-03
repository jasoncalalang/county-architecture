# ADR 0022: Staff accounts and roles

Date: 2026-12-03
Status: proposed. Decided by Claude under Jason's delegation of 2026-12-03
("use context.dev to research and help decide to resolve blockers on your
own"). It is not Jason's own decision. It becomes accepted when Jason
merges it, and he can overturn any line before or after.

## Context

[ADR 0020](0020-build-toward-itemcount-parity.md) accepts increment 5 of
the [parity roadmap](../design/2026-12-01-itemcount-parity-roadmap.md),
"Invite staff by Google account; roles enforced by the API; actor on every
event", and requires an ADR before its code merges because it changes
authentication. [ADR 0021](0021-parity-decisions-pd2-to-pd11.md) settles
its two decisions: PD5 (two roles, owner and staff; Google sign-in only;
invited by email address; membership and role read on every request) and
PD11 (resellers keep account-free links). PD5 leaves "the exact
endpoint-by-role table" to this ADR.

What the code does today (county `16027ba`):

- A verified Google subject resolves through
  `external_identity(provider, subject)` to an `app_user`
  ([ADR 0002](0002-google-sign-in-for-wholesalers.md)). A business has one
  owner, `business.owner_user_id`, unique: one owner per business and one
  business per user. `persistence/Tenants` is the one place a subject
  becomes a tenant.
- A signed-in user with no business gets `tenant: null` from `GET /me` and
  sees the set-up screen. Every other owner endpoint answers that user 404.
- The email claim is stored on `app_user` as a description only. county's
  `AGENTS.md` says "Never link accounts by email".
- county sends no email. Notifications are increment 19.
- `order_event` records an actor as the party (`owner` or `reseller`) and,
  for the owner, a user id that is always the business's owner.
  `discrepancy_report` records the party that filed and resolved, with no
  user. No other table records who acted.

Research, gathered with context.dev on 2026-12-03 from Google's OpenID
Connect reference (developers.google.com/identity/openid-connect/reference)
and the OWASP Email Validation and Verification cheat sheet:

- Google says to use `sub` as the user's identifier always, and never the
  email address, which can change and is not unique over time.
- `email_verified` true means Google verified that address for that token.
- Google is authoritative for `gmail.com` addresses and for Google
  Workspace accounts (the `hd` claim). Any other address is an external
  identity that Google only checked once.
- The safe invitation flow: tie the invitation to the invited address,
  make it single use and time limited; at the first sign-in verify the ID
  token, require `email_verified` true, match the canonicalised token email
  to the invited address once, bind the membership to `sub` and invalidate
  the invitation; look later sign-ins up by `sub` only.
- The attacks to design against are invited-email takeover (a reassigned
  or look-alike address claims a pending invitation) and treating the
  email as the identity.

Alternatives considered:

- A `membership` table that also holds the owner. It gives one lookup, but
  the previous release creates a business without a membership row, so a
  rollout or a rollback would lock an owner out
  ([ADR 0009](0009-flyway-migrates-at-api-start.md)), and it keeps the
  owner in two places.
- An invitation link carrying a token. The address match is needed anyway,
  so the token adds a secret to store, leak and forward and removes no
  attack.
- Joining the invited person automatically at their first sign-in. An
  owner could then capture any address: the person would land in that
  business and, with one business per user, could not set up their own.
- Stripping Gmail dots and plus tags before matching. A wrong rule for one
  provider is a takeover; no rule is only a failed match that the screen
  can explain.
- 404 for a staff caller on an owner-only endpoint. See Decision 5.
- Quarkus `@RolesAllowed` with an identity augmentor. It names roles as
  strings, where county's rule is enums, and it moves a database read
  into authentication. A declared level and one filter need nothing new
  and are checked by the HTTP tests county already has.

## Decision

### 1. Roles and the data model

- Two roles, owner and staff, as PD5 says. There is no role column and no
  role in any request, session or token.
- The owner stays where it is: `business.owner_user_id`. Staff are rows of
  a new table `staff_member(tenant_id, user_id, invited_by_user_id,
  joined_at)`. A row exists exactly while the person has access.
- One business per user, as today: `staff_member.user_id` is unique, a
  user who owns a business cannot join another, and a staff member cannot
  create one. If both ever exist for one user (only a rollback can cause
  it), ownership wins and the staff row is inert.
- A user's role in a business never changes. No endpoint changes
  `business.owner_user_id`, so the owner cannot remove or demote
  themselves and a business always has its owner. Ownership transfer,
  promotion and a third role are not built. Whichever increment makes a
  role changeable must first store the role on every event row, because
  until then "staff" is exactly "the acting user is not the business's
  owner".

### 2. Invitations

- The owner invites one email address. county stores the address, who
  invited it, when, and when it expires. It stores no token, sends no
  message and creates no user. The owner tells the person to open county
  and sign in with Google as that address.
- The address is canonicalised by trimming and lower-casing, and nothing
  else: dots and plus tags are kept. It must be plain ASCII, at most 254
  characters with at most 64 before the `@`, with one `@` and a dot in the
  domain. An address with any other character is refused, which also
  refuses look-alike letters.
- An invitation lasts 7 days and is used once. Inviting the same address
  again renews the same invitation. The owner can cancel it. A business
  has at most 50 staff and open invitations together.
- A signed-in Google user can claim an invitation only when all of these
  hold for the ID token of that request: `email_verified` is the JSON
  value true; Google is authoritative for the address (it ends in
  `@gmail.com`, or the token has an `hd` claim); and the token's email,
  canonicalised the same way, equals the invited address exactly.
- Joining is an explicit act. A signed-in user with no business sees the
  set-up screen as today, with the invitations their token can claim
  above it, each showing the inviting business's name and nothing else of
  that business. They choose to join, or set up their own business.
- Joining binds the membership to the user behind `(provider, sub)` and
  deletes the invitation, in one transaction. It records the name and
  address of the token that joined on the user, as signing in does, so
  the owner sees who joined even if that person never opens the
  dashboard. From then on the email is never read again to decide who
  someone is: a member whose address changes stays a member, and another
  account that later shows the same address is nobody.
- Cancelling deletes the invitation. An expired invitation stays listed as
  expired until the owner cancels or renews it. county keeps no record of
  an address that never joined beyond that.
- An invited address is personal data. It is never logged, never repeated
  in an error and never put in a request address.

### 3. Removal

- The owner removes a staff member by deleting the row. The next request
  of that person is answered as for any signed-in user with no business:
  404 on everything a member may call, `tenant: null` on `GET /me`. A
  request already running when the removal commits finishes.
- The same transaction deletes the business's open invitations for the
  address county last saw for that person, so an invitation the owner
  sent them after they joined cannot bring them back. An invitation to
  another address of theirs stays open; the removal dialog says to cancel
  any that are left.
- The dashboard asks `GET /me` on its 30 second poll, so an open tab
  leaves for the set-up screen within one poll. Nothing about membership
  is kept in the Auth.js session.
- What the person did stays attributed to them: events hold the user id,
  and the user row is never deleted.
- A staff member cannot leave on their own in this increment.

### 4. Who may call what

Every operation outside `/api/order/{token}` declares one of three access
levels. **Signed in**: any verified Google user. **Member**: the owner or
a staff member of the business. **Owner**: the owner only.

| Area | Signed in | Member (owner and staff) | Owner only |
|---|---|---|---|
| Identity | `GET /me`, `POST /tenants`, `GET /settings/preview` | | |
| Invitations (new) | `GET /invitations`, `POST /invitations/{id}/accept` | | |
| Orders | | `GET /orders`, `GET /orders/counts`, `GET /orders/{id}`, `POST /orders/{id}/confirm`, `/cancel`, `/deliver`, `/mark-paid` | |
| Delivery reports | | `GET /discrepancies`, `GET` and `POST /orders/{id}/discrepancy`, `POST /orders/{id}/discrepancy/approve`, `/decline` | |
| Quotes | | `GET /quotes`, `GET /quotes/counts`, `POST /quotes`, `GET /quotes/{id}`, `POST /quotes/{id}/send`, `/cancel` | |
| Production run | | `GET /production-run` | |
| Products | | `GET /products` | `POST /products`, `PUT /products/{id}` |
| Price tiers | | `GET /price-tiers` | `POST /price-tiers`, `PUT /price-tiers/{id}`, `GET /price-tiers/{id}/prices`, `PUT` and `DELETE /products/{id}/tier-prices/{tierId}`, `PUT /resellers/{id}/price-tier` |
| Resellers | | `GET /resellers`, `POST /resellers`, `POST /resellers/{id}/reissue-link` | `PUT /resellers/{id}`, `POST /resellers/{id}/block`, `/unblock` |
| Settings | | `GET /settings` | `PUT /settings`, `PUT /settings/order-window` |
| Staff (new) | | | `GET /staff`, `POST /staff/invitations`, `DELETE /staff/invitations/{id}`, `DELETE /staff/{id}` |

Of today's 41 operations, 3 are signed in, 25 member and 13 owner only.

How the table follows PD5:

- Staff do orders, quotes, the production run and delivery reports in
  full, payment flag included.
- Staff read products and their prices, because they quote and take
  orders, and read tier names, because the reseller list shows them. They
  cannot create or change a product: both carry the price. A quote takes
  no price from its request, so creating one sets no price.
- Staff add resellers and reissue links, which is PD5's "adding resellers
  and sharing their links". Editing, blocking and unblocking a reseller
  are not named by PD5, so they stay with the owner. Reissuing a link
  already stops a leaked one. This is the least certain line of the
  table; moving an operation is a one-line change with its test.
- `POST /tenants` refuses a caller who already owns or belongs to a
  business.

Rules for every later endpoint:

- Deny by default. An operation with no declared level is owner only at
  run time, and the build fails on it.
- The plan states the level and has a test for the caller who may not
  call it. A new owner-only operation is covered by the staff walk below
  as soon as it is in the contract and in the test's table.
- Nothing under `/api/order/{token}` changes: a reseller's link is its
  own credential (ADR 0003, PD11), and a link token is never a staff or
  owner credential.

### 5. What a refused caller gets

- No credential: 401, as today.
- Signed in but not a member of any business: 404 on every member and
  owner operation, as today, whatever the request body holds.
- A row of another business: 404, as today
  ([ADR 0013](0013-ordering-persistence-uses-panache.md)).
- A staff member on an owner-only operation: **403**, with the problem
  detail "Only the owner can do this". The check runs before the body is
  read and before any row is looked up, so the answer is the same for the
  caller's own ids, another business's ids and ids that do not exist.

Why 403 and not 404: 404 exists to hide whether a row exists. That an
owner-only operation exists is no secret from a member of the business,
and a truthful answer lets the dashboard tell "you may not" from "it is
gone" and from an older server. Because the 403 does not depend on the
ids, it tells nothing about any business.

### 6. Enforcement

- The level is declared on the operation itself, as an enum, and checked
  in one request filter. No resource or service repeats the check.
- The filter reads the membership from the database on every request. The
  service then resolves the tenant again inside its own transaction, so a
  removal that commits between the two is still refused.
- The role and the tenant come only from the verified subject's
  membership. No request field, header, session value or token claim
  names either.
- A build-time test fails when an operation outside `/api/order/{token}`
  has no declared level, or when a declared level differs from the table
  above. A second test calls every operation in the contract as a staff
  member and expects 403 exactly on the owner-only ones.

### 7. Actors

- An actor is stored as the `app_user` id of the person who acted, taken
  from the verified subject. A user row is never deleted, so an event
  outlives a removal. No event row holds an email address or a name.
- `order_event.actor_user_id` becomes the caller, owner or staff. Until
  now it was always the business's owner, which was the same person, so
  existing rows are already right and are not touched (the table is
  append-only).
- `discrepancy_report` gains `filed_by_user_id` and `resolved_by_user_id`,
  set when the business's side files or resolves. Existing rows keep
  null, which with the party `owner` means the owner: nobody else could
  act then.
- `actor_type` and the wire's `actorType` keep meaning the party: `owner`
  is the business, `reseller` the reseller. The owner's and staff's view
  of an order's history gains `actorRole` (`owner` or `staff`), computed
  by the rule in Decision 1. A reseller's link still sees the business's
  name and no role: who inside the business acted is not the reseller's
  to know.
- Rows that name no actor today (a quote's sent and cancelled times, a
  reseller, a product, a price, the settings) get none here. They are
  increment 6's.

### 8. Locks

Following [ADR 0015](0015-added-lock-targets-follow-the-canonical-four.md),
`staff_invitation` is an added lock target, after `quote` in the README
list. Inviting locks the business for writing, then the address's
existing invitation if there is one. Cancelling locks only the
invitation. Joining takes the per-identity advisory lock that a first
sign-in takes, then the invitation; it locks none of the canonical four.
Creating a business takes the same advisory lock, so one user cannot join
and create at once. `staff_member` is not a lock target: a row is
inserted or deleted, and nothing else waits on it.

## Consequences

- ADR 0002 stands: Google is the only sign-in, identity is
  `(provider, subject)`, nothing identity-related is hosted by county. It
  gains one bounded use of the email claim, matching a pending invitation
  once. That is not account linking: no two users are ever merged, and
  the membership is created for the subject that signed in. county's
  `AGENTS.md` line is reworded to say so.
- A staff member needs a Gmail or Google Workspace account. A Google
  account made with another provider's address cannot join. If a pilot's
  staff have such accounts, a later ADR decides whether an owner may
  accept that risk.
- The owner must type the address exactly as the person's Google account
  shows it. A mismatch fails closed, and the set-up screen shows the
  address the person is signed in as.
- ADR 0003 and PD11 stand: resellers get no account.
- ADR 0009 holds. The three migrations add a table, two nullable columns
  and a table. The previous release ignores them; rolled back, it locks
  staff out and shows them the set-up screen, where they must not create
  a business.
- A few more reads per request, each by a primary or unique key.
- What it asks of later increments:
  - 6 (audit log): record invite, cancel, join and remove; give quotes,
    resellers, products, prices and settings their actor; store the actor
    as a user id; declare its page owner only.
  - 15 (branches): decide whether a staff member is bound to a branch.
  - 16 (payments): a finance role is the first candidate for a third
    role. It adds a role to `staff_member` and to every event row first.
  - 19 (notifications): may send the invitation by email. The message
    carries no token, and the claim rule above does not change.
  - 20 (live updates): a stream outlives a request, so it must check
    membership again while it is open.
- This is research, not legal advice. Staff addresses are personal data
  that the wholesaler controls; the data processing clause PD8 asks for
  should cover them.

## Security

**Assets.** A tenant's prices, price tiers and settings; resellers' names,
mobile numbers and order links; orders, quotes and reports; who is staff
and their addresses; the record of who acted.

**Actors.** Owner; staff member; removed staff member; invited person who
has not joined; someone else who learns of an invitation or signs in with
a look-alike or reassigned address; reseller holding a link; anonymous
caller; owner or staff of another tenant.

**Entry points.** Every operation outside `/api/order/{token}` (now
reachable by staff); the four staff operations; the two invitation
operations, which are the only ones that show anything of a business to
someone outside it; the email, `email_verified` and `hd` claims of the ID
token; the set-up and Staff screens.

| Abuse case | Control |
|---|---|
| Staff member changes prices, tiers, settings or staff | Level declared per operation, checked in one filter before the body is read; 403; a staff walk over the whole contract |
| A new endpoint ships open to staff | Undeclared is owner only at run time and fails the build; the level is pinned in a test against this ADR's table |
| Removed staff member keeps access through an open tab or an unexpired Google token | Membership read from the database on every request and again in the service; nothing cached in the session; the tab leaves within one poll |
| Staff or owner of another tenant reads or changes this tenant's rows, staff or invitations | Tenant from the membership of the verified subject; 404 across tenants; an isolation case per operation |
| Staff member probes another tenant through an owner-only operation | The 403 is decided before any row is read and is the same for every id |
| Role or tenant named in a request | Never read from a request, header, session or claim |
| A look-alike address claims an invitation (case, dots, plus tag, look-alike letters, a longer domain) | ASCII only; exact match after trim and lower-case; no provider rules |
| A reassigned or unverified address claims an invitation | `email_verified` true and Google authoritative for the address, on the token of that request; 7 days; single use; the owner sees who joined and can remove them. Residual: a Workspace administrator who reassigns an address within the 7 days |
| The email is later taken for the identity | Membership bound to the user behind `sub`; the email is never read after joining |
| An owner captures a person by inviting their address | Joining is explicit; setting up one's own business stays available; only the business's name is shown |
| A signed-in user lists or guesses other people's invitations, or learns whether an address uses county | Only invitations the caller's own token can claim are listed; any other id is the same 404 as an unknown one; inviting answers the same whatever the address is |
| The owner removes or demotes themselves; a business is left with no owner | The owner is not a staff row; no endpoint changes `owner_user_id` |
| One user in two businesses, or owner and staff at once | Unique `user_id`; join and create refuse under one advisory lock; ownership wins |
| Two joins, a join racing a cancel, a join racing a new business, two invites at the limit | The locks of Decision 8; concurrency tests on real locks |
| A staff action is recorded as the owner's | The event stores the caller's user id |
| A removed staff member rejoins through an invitation still open for them | Removal deletes the business's open invitations for the address county last saw for that person, in the same transaction; the removal dialog says to cancel any others. Residual: an invitation to a second address of the same person that the owner leaves open |
| A person joins and the owner cannot tell who | Joining records the token's name and address on the user; the staff list shows them |
| A removed staff member still holds reseller links they copied | A link is a bearer credential until it expires or is reissued; the owner reissues links after a removal, and the removal dialog says so. Residual: orders placed or cancelled with a copied link before the reissue |
| A staff member reissues every reseller link, so no reseller can order until links are resent | Accepted: PD5 gives staff the sharing of links; a reissue grants nothing and the owner can reissue again. Increment 6's audit log names who did it |
| A staff member reads a tier's prices by drafting a quote | Accepted: staff see prices on orders and quotes by design. Owner only covers the tier price editor, not the prices |
| An invited address or a staff address leaks through a log, an error, a request address or a reseller's page | No logger in the API; errors never repeat input; the address travels in a body only; a link shows the business's name and no role |
| An oversized or malformed address, a NUL or a line break | Bounds and form checked at the boundary; 422 on `email` |
| Thousands of invitations | 50 per business; rate limiting stays at the Cloudflare edge |
| Markup in a business name or an address shown on a screen | Rendered as text |
| A reseller's link token, or no credential, on a staff or invitation operation | 401; the contract walk covers every new path |

Nothing here weakens tenant isolation, validation or secrets handling. It
widens who can reach a tenant, on purpose and only through an explicit
invitation and an explicit join; that widening is why this ADR exists.
There is no new secret, no new runtime dependency and no outbound call.
