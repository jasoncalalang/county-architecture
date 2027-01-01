# ADR 0027: Online payment links

Date: 2027-01-01
Status: proposed. Decided by Claude under Jason's delegation of 2026-12-30
("take over, decide for me from this point moving forward. use context.dev
to help decide in case you need me."). It is not Jason's own decision. It
follows PD3 and PD4 of ADR 0021, which are accepted, and changes one
sentence of PD3 and three lines of ADR 0026, each named below. It becomes
accepted when it is merged, and Jason can overturn any line before or
after. Not delegated, and not done here: opening an account with PayMongo,
accepting its terms, spending money and deploying.

## Context

[ADR 0020](0020-build-toward-itemcount-parity.md) accepts increment 17 of
the [parity roadmap](../design/2026-12-01-itemcount-parity-roadmap.md),
"Online payment links: ADR 0014 feature 5".
[ADR 0014](0014-begin-beyond-v1-build.md) accepted that feature when
payment was a flag and the provider was to be Xendit.
[ADR 0021](0021-parity-decisions-pd2-to-pd11.md) PD3 then chose PayMongo,
each wholesaler's own account, fees on the wholesaler and QR Ph first, and
asked this increment to "encrypt it, never return or log it, and use a
restricted key if PayMongo offers one by then". PD4 says nothing waits on
a payment. [ADR 0026](0026-payments-ledger-and-receivables.md) built the
ledger and, in its Decision 15, said how a provider's payment enters it.

What the code has when this increment starts: the ledger (`payment`, its
lines and its voids, append-only, written under the reseller's lock); a
reseller's order page that is rendered on the server, works without
JavaScript, sends no referrer and is reached only by the link of
[ADR 0003](0003-resellers-order-from-a-token-link.md); three deployment
Secrets made outside the chart
([ADR 0011](0011-secrets-created-outside-the-chart.md)); no secret of a
tenant, no outbound call but the fetch of Google's keys, no public
endpoint but the link's, and no network policy for egress.

Research, read on PayMongo's own pages on 2027-01-01
([note](../research/2027-01-01-online-payment-links-research.md)).
Nothing was tried: county has no account.

- A secret key has full access to the account. There is no restricted
  key. An account of the type "Individual" has test keys only.
- A Checkout Session returns the payer to an address, yields at most one
  payment, never expires by itself, and refuses to be expired while a
  payment is going on. A Payment Link is made for PayMongo's dashboard.
- An endpoint can be registered with the key; the answer holds its
  signing secret. Events are signed with HMAC-SHA256 over the timestamp
  and the raw body, separately for test and live. Delivery is at least
  once; after 3 events in a row that fail for good the endpoint is
  switched off. PayMongo's pages show two shapes for the event, one with
  no event id, and tell users to be able to read the state by id.
- The event carries the payer's name, email and phone.
- Not established: whether a retry is signed again, whether `/v2`
  honours an idempotency key, which shape is sent, how soon a read shows
  a payment.

Alternatives considered:

- A Payment Link made by the owner. county could not tie it to an order.
- A payment page and token of county's own, as feature 5 drew it. A
  second bearer credential, for what the order's page can do.
- The owner typing the webhook's secret too, as PD3 had it. See
  Decision 5.
- Returning the payer to their order's page. See Decision 4.
- Reading PayMongo for every event instead of trusting the signed body.
  A call inside the 10 seconds PayMongo allows, and a state that may not
  show the payment yet.
- A scheduler that reads open sessions. See Decision 9.
- Expiring a session when its order is cancelled or paid. See Decision 3.
- A new payment method, or a payment with no user. Both break the
  release before ([ADR 0009](0009-flyway-migrates-at-api-start.md)). See
  Decision 10.
- Keeping the events. They hold the payer's personal data.
- A library for PayMongo or for encryption. The JDK has an HTTP client,
  AES-GCM and HMAC.

## Decision

### 1. A Checkout Session for one order

- An online payment is a PayMongo Checkout Session for one order, made
  with the wholesaler's own key, for all that the order still owes. It is
  never for a part and never for several orders.
- It offers QR Ph alone (PD3). No fee is passed on and no surcharge is
  added. county asks PayMongo to mail no receipt
  ([ADR 0019](0019-no-official-receipts-while-payment-is-a-flag.md), PD2).
- PayMongo is sent the order's number, the amount and a return address.
  It is sent no name, no mobile number and no link.
- An order can be paid online when it is placed, confirmed or delivered,
  is not marked paid, and owes at least 1.00 peso, which is PayMongo's
  least. Nothing waits on it (PD4).

### 2. Who starts it

- The reseller, on their order's page, with a button that is a plain
  form. The owner shares nothing new: the order link is the way in.
- Three operations are added under the link: what can be paid, start,
  and check (Decision 9). Each is for the link's own reseller's order.

### 3. A session's life

- An order has at most one session that is being made or is open. Pay
  hands back the open one while it is for what the order owes now:
  PayMongo says that is safe.
- When the order owes another amount, Pay first expires the old session
  and makes a new one only when PayMongo confirms, or reads the old
  one as expired already. If PayMongo refuses because a payment is
  going on, no second session is made.
- A session is released only on positive evidence: PayMongo confirmed
  the expiry, or a read says in so many words that it is expired and
  holds no payment. The expiry is confirmed when PayMongo's answer to it
  reads expired; an answer without that is no confirmation. Any other
  status, a paid payment whose amount or
  currency cannot be used, and an answer that PayMongo does not know
  the session or refuses the read, are "not understood": nothing is
  changed, no second session is made, and one line in the log names
  county's session. Pay and a member's check answer an error; a link's
  check answers the offer as before (Decision 9). A payer charged twice
  is worse than a button that waits for a person. This holds for every
  session that can carry money; Decision 5 says which sessions, none
  of them live, are given up unread.
- An expiry of a session is begun at most once in 30 seconds. The wait
  is written before the call, so neither presses one after another nor
  presses at the same moment can each hold a worker. It is started only
  by Pay, never by a check.
- Nothing in an order's life calls PayMongo. A cancel, a recorded
  payment and a use of credit go through whatever PayMongo does. The
  next check (Decision 9) expires an open session whose order can no
  longer be paid online, so a member can close one. When PayMongo
  refuses that expiry, the session stays open, the member is shown the
  order as it is, and the next check asks again.
- Until then money can still come for an order that was cancelled,
  marked, paid another way or part paid. It is never lost (ADR 0026,
  Decision 15): it is a payment with a line for what the order still
  owes, and the rest, or all of it, is the reseller's credit.
- A lost answer is repeated with the same key of county's and the same
  amount, so PayMongo makes one session; if the order owes another
  amount by then, that session is expired as any other. A session whose
  making was never answered is given up after 23 hours; nobody holds
  its address.
- While a session is being made, and after PayMongo refused to make
  one, Pay calls PayMongo at most once in 30 seconds for the order and
  adds no row. After a refusal no session exists, so the next attempt
  carries a new key of county's: a refusal PayMongo stored is not
  answered again once the account is mended. Only a lost answer keeps
  its key.

### 4. What a reseller sees, and where the payer returns

- **ADR 0026, Decision 10, is changed this far:** a link shows, for one
  order, the amount an online payment would pay, which is what the order
  still owes, and whether a payment is awaited. The amount is shown only
  while the order can be paid online. Whether a payment is awaited is
  shown for as long as a session is open, so that the page goes on
  asking for the check that closes it. It still shows no amount paid, no
  balance, no payment, no reference and no name. `paid` on the order
  stays as it was, and the page now says so.
- The payer returns to a page of county's that holds no link and no
  data, and says to open the supplier's link again. The order pages send
  no referrer so that a link does not reach other sites; a return
  address with the link in it would hand PayMongo the link of every
  reseller who pays. This costs the payer one tap.

### 5. Connecting an account

- **PD3 is changed in one sentence:** the owner enters one secret, the
  secret key, not two. county registers its own endpoint with that key
  and keeps the signing secret PayMongo answers. PayMongo has no
  restricted key, so the key county holds can act on the whole account.
- Registering is the check of the key: a key PayMongo rejects is not
  kept. A key that is not a secret key by its form is refused before any
  call.
- A test key is accepted. Both sides then say "test mode", and a test
  payment writes no money: the session is marked paid and the ledger is
  not touched. The settings say that an Individual account has test keys
  only.
- Replacing a key ends the connection and makes a new one, with a new
  endpoint. Disconnecting ends it. Either erases the stored key at once
  and keeps the signing secret, so that money on its way into a session
  already open is still verified and recorded. county does not remove
  the old endpoint.
- A session of an ended connection is still read by the checks, and
  read or expired by Pay before another is made, with the current key
  when the mode is the same: a regenerated key is the same account.
  A live session that PayMongo then does not know is not given up
  either: county cannot tell another account's key from a read that is
  at fault, so the answer is not understood (Decision 3), and
  disconnecting and connecting again releases nothing. After a true
  change of account, an order with a session still open is paid another
  way, and money that still comes into that session is recorded. Only a
  test session is given up unread: one of an ended connection that
  PayMongo does not know under the current key, and any when the key is
  now a live one. A live session is never given up for a test key.
- county deletes no endpoint at PayMongo. A lost answer while
  connecting, and every replaced key, leaves one there that county does
  not use; PayMongo switches it off after 3 events and mails the owner.
  The one in use is the one registered by the last connecting that
  succeeded. After a connecting that failed, the one registered last
  may be one that is not in use. So the settings and the deploy note
  say to connect again with the new key before an older one is deleted
  there, and that an owner who deleted the one in use disconnects and
  connects again; the checks then read what was missed with the current
  key.
- Sending the key already in use again changes and registers nothing,
  unless a stored value no longer opens (Decision 6). Then it connects
  anew and registers a new endpoint, because an owner told to connect
  again may have that key only.
- Only the owner connects, replaces, disconnects and reads the
  connection ([ADR 0022](0022-staff-accounts-and-roles.md)). It is the
  business's, not a branch's ([ADR 0024](0024-branches.md)). Each change
  is in the audit log, with the mode and no secret.
- After connecting, the screen shows the mode and the day. The key is
  never shown again, not in part.

### 6. Keeping the secrets

- The key and the signing secret are sealed with AES-256-GCM before they
  are stored, under a key of the deployment that is made outside the
  chart and named in its values (ADR 0011). The business, the connection
  and the purpose are authenticated with each value, so one copied to
  another row does not open.
- A deployment without that key starts and works; online payment is
  then off for everyone, and says so to the owner. A malformed key,
  current or previous, stops the start; it is read at start even when
  nothing is stored.
- The key is changed by giving the new one and the old one together:
  at start every value is sealed again under the new one. During a
  rolling update the pod before can still seal under the old one, so
  the old one is removed only after a further start that found nothing
  left to seal again.
- No secret is in an answer, an error, a log, an audit entry or a
  printed form of any object.
- The API writes its first log lines: how many values were sealed again
  at start, and that an event or a session was not understood. One
  class writes them, and it can be given only county's own ids, counts
  and a kind from a fixed list: no text, no secret, no body, no
  exception. No other source names a logger.
- A backup holds sealed values only. Losing the deployment's key means
  that each wholesaler connects again. Events of sessions started before
  that can no longer be verified; only a check records what was paid
  into them.

### 7. The endpoint PayMongo calls

- It is public. The business is found by a random part of the address,
  made for each connection, never by anything in the body.
- The signature is checked over the raw bytes, with that connection's
  secret, in constant time, against the live value for a live
  connection and the test value for a test one. Nothing is written,
  locked or logged before it holds, with one exception: when the
  connection's own signing secret no longer opens, nobody can check the
  signature. The answer is then 503, with one log line that holds the
  connection's id, and nothing is written.
- An unknown address and a signature that does not hold answer the same
  404.
- A timestamp more than 5 minutes ahead is refused. An old one is
  accepted: whether PayMongo signs a retry again is not established,
  refusing could lose money, and a replay can write nothing (Decision
  10).
- Both shapes of the event are read. Every signed event county has no
  use for is answered 2xx: another type, a session that is not county's,
  one already recorded. So the endpoint is not switched off by what
  county ignores. A signed event for a session of county's that cannot
  be understood is answered 503 and leaves one line in the log without
  its content, so that it is sent again and somebody is told.
- A signed event that names no type or no session is answered 2xx and
  leaves one such line: which shape PayMongo sends is unproven, and a
  third must not pass unseen.
- A body above 256 KiB is refused before anything is computed. A flood
  is the edge's to limit, as everywhere.

### 8. Calls to PayMongo

- The host comes from configuration with a fixed default, never from a
  request, a row or an answer. No redirect is followed. Each call has a
  limit on the whole exchange, not only on its headers, and on the size
  of the answer.
- No lock and no transaction is held during a call.
- The address a payer is sent to must be of PayMongo's checkout host.
- When PayMongo does not answer, paying online says so and everything
  else works; the order page waits 2 seconds for a check and is shown
  without it.
- A key PayMongo stops accepting, as one regenerated there, is learnt
  only by a call. Paying online then says it is not available and a
  member's check says the key must be replaced. No state is stored for
  it, and the settings go on saying connected.
- No egress policy is added: a network policy cannot name a host, and
  the API already reaches Google.

### 9. When an event never comes

- No scheduler. An open session is read from PayMongo when its reseller
  opens the order again and when a member of the business presses "Check
  now", at most once a minute for each session. What the read says is
  recorded as an event would be.
- A member's "Check now" succeeds only when PayMongo was asked and its
  answer was read. Otherwise it says why: asked less than a minute ago,
  not connected in the session's mode, not known to PayMongo under the
  stored key, no answer, a refused key, or an answer not understood. A
  link's check says nothing.
- When the order page's check recorded the payment, the page reads the
  order again and says "Paid" at once.
- An endpoint PayMongo switched off is switched on at PayMongo, and the
  check then records what was missed. Connecting again does not mend
  it.

### 10. Writing the payment

- **ADR 0026, Decision 15, is changed in one line:** a provider's
  payment is found again by its session, not by the event's id. One of
  the two shapes has no event id, and a session yields one payment.
- It is written under the locks of ADR 0026, Decision 12: the reseller
  for writing, then the order, shared. Sessions are rows written under
  the reseller's lock, and connections under the business's; neither is
  a lock target ([ADR 0015](0015-added-lock-targets-follow-the-canonical-four.md)).
- Its amount is what the payer paid. PayMongo's fee is the wholesaler's
  cost and is not stored.
- **ADR 0026, Decision 5, is changed for these payments:** PayMongo does
  not say which wallet or bank a QR Ph payment came from, so the method
  is "other" and the channel is kept beside the payment. The reference
  is PayMongo's id of the payment.
- Its day is the day county recorded it.
- The ledger's actor is the business's owner, on whose account the
  money came. The screens say "Paid online" and name no recorder, by
  the session the payment belongs to, whether or not PayMongo named a
  channel. The column stays not null, so the release before reads the
  row.
- The reseller is found by the session, not by the link: money for a
  reseller since blocked, or whose link was replaced, is recorded.
- The owner can void it, as any payment. A void refunds nothing at
  PayMongo. A refund or a dispute made there is recorded by hand, as a
  void with its reason, until refunds exist (ADR 0026, Decision 6).

### 11. Personal data

- Of an event county reads its type, the session's id and, of the
  session's payment, the status, the id, the amount, the currency and
  the channel. The body is then
  dropped. The payer's name, email and phone are never stored or logged.

### 12. Schema and releases

- Two migrations that only add: a table of connections and a table of
  sessions. The ledger's tables do not change. The release before works
  on them, and after a rollback reads an online payment as any other.
- Released in the order: this ADR, connecting, paying, the screens. The
  screens never go out before the API that pays. A deployment is given
  its sealing key only with the release that pays: connecting registers
  an endpoint that the release before that one does not answer, and
  PayMongo would switch it off.

## Consequences

- Feature 5 of ADR 0014 is built on the ledger instead of the flag, with
  PayMongo instead of Xendit, without a payment page of county's own,
  without `manual` rows and without a table of events.
- PD3 holds but for the second secret. Its "restricted key" cannot be
  had: PayMongo offers none.
- ADR 0026 holds with Decisions 5, 10 and 15 changed as said. Its
  Decision 12 holds with no new target.
- ADR 0003 and ADR 0018 hold: the order page keeps no cookie and no
  session, and the link is still the only credential.
- ADR 0011 holds, with a fourth Secret that is optional. A tenant's
  secret in the database is new, and Decision 6 is its rule.
- The API has its first public endpoint outside a link and its first
  calls to a service of a tenant.
- An old endpoint stays at PayMongo after a key is replaced or an
  answer was lost while connecting, until the wholesaler removes it
  there.
- If PayMongo's read does not know a session made by `/v2`, or names
  its states in other words, paying a changed amount and a member's
  check answer an error until county is mended, and a link's check
  answers the offer as before. No live session is released, also not
  when the owner disconnects and connects again, so county makes no
  second session for an order and nothing is charged twice.
- After a wholesaler changes to another PayMongo account, an order
  whose live session was still open cannot be paid online; it is paid
  another way.
- Until a check has expired it, a payer can pay into a session whose
  order no longer owes; it ends as credit, which a person then uses or
  hands back.
- Not decided here: refunds and disputes; other methods; a part
  payment online; the owner sending a payment link; a payer landing on
  their order again; an egress policy; what a lawyer says of PD3.
- Unproven until someone with an account tries it in test mode: the
  list in the county plan, section 6.3.

## Security

**Assets.** A wholesaler's PayMongo secret key and the signing secret of
its endpoint; the deployment's sealing key; the ledger; a reseller's
link; the payer's personal data.

**Actors.** Owner; staff member; removed staff member; reseller holding a
link; anonymous caller, who may send events; owner or staff of another
tenant, with a PayMongo account of their own; PayMongo.

**Entry points.** The owner's three operations on the connection; the
link's three on an order's online payment; a member's check; the public
endpoint; county's calls to PayMongo; the deployment's key.

| Abuse case | Control |
|---|---|
| Another tenant reads or changes a connection, or checks an order | The tenant is the credential's; the connection has no id in a request; 404 |
| A link acts on another reseller's order, or is unknown, blocked or expired | The same 404 as everywhere on a link |
| Staff connect or read the connection; a removed member, a link's token or no credential | Owner only, 403 before the body is read; 404, 401, 401 |
| A forged event, a changed body, the wrong mode, a timestamp ahead | The signature, checked before anything else; the same 404 as an unknown address |
| One tenant, with a true secret of its own, sends an event for another | The other's address fails its signature; its own address finds only its own sessions |
| An event delivered twice, at once, or replayed later | The reseller's lock; a session has one payment; unique keys behind it |
| An event too large, not JSON, of another type, or in either shape | Refused by size; otherwise 2xx and nothing written to the database. A signed body that is no JSON leaves one log line with the connection's id, as one that names no type does (Decision 7) |
| A signed event that cannot be understood | 503 and a line in the log without its content |
| A secret in an answer, an error, a log, an audit entry or a printed form | It has no readable form and is in no view; sealed before it is stored; the one class that logs takes numbers and a kind, never text |
| A sealed value moved to another row, or altered | Authenticated with the business, the connection and the purpose |
| A bad or rejected key | Refused on its field; nothing stored; nothing repeated |
| No sealing key, or a malformed one | Off for everyone, and said so; no start, checked at start even with nothing stored |
| county made to call another host, or sending a payer to one | A fixed host, no redirects, the checkout host checked |
| PayMongo slow or down, or stalling after its headers | A limit on the whole exchange and on the answer's size; no lock or transaction during a call; only paying online is affected |
| Pay or reload without end, also while PayMongo refuses | One session for an order; an open one handed back without a call; one read a minute; one attempt to make a session in 30 seconds and no new row; one attempt in 30 seconds to expire a session, the wait written before the call, so also for presses at the same moment |
| A session given up on weak evidence, and a second one paid too | Released only on a confirmed expiry or a read that says expired with no payment; anything else changes nothing, leaves a line in the log, and is an error to Pay and to a member's check |
| A lost answer, or Pay pressed twice | The same key and amount again; one session; an answer is written only to a session still being made, so no unique key has to refuse |
| A key replaced or regenerated, or the endpoint off, with an event missed: the payer is sent to pay again | An old session of the same mode is read, or expired, with the current key before another is made. A live session PayMongo does not know is never given up, whichever account the key is of, so connecting again releases nothing; only a test session is |
| "Check now" does nothing and looks done | It succeeds only when PayMongo was asked and read; otherwise it says why |
| Money for an order that no longer owes it | A line for what is owed, the rest credit; nothing refused, nothing lost |
| A reseller reads a balance, a payment, a reference or a name | The link gains the amount to pay online and nothing else |
| The payer's name, email or phone kept or logged | Only what Decision 11 names is read, and the body is dropped; the one class that logs can be given no text |
| A test key writes money | A test payment writes no payment |
| An owner signs events for their own orders | Accepted: an owner can record a payment anyway (ADR 0026, Decision 7) |
| A flood on the endpoint | The edge; before a signature holds the API reads one row and computes one hash, or writes one log line when the signing secret no longer opens |
| The endpoint is switched off after failures | 2xx for what is ignored; the check reads what no event told; the settings say to switch it on at PayMongo and then check |
| A key that works after Disconnect | Erased in the transaction that ends the connection |
| The link, a name or a mobile number reaches PayMongo | A session holds the order's number, the amount and a return address without a link |
| Markup in what PayMongo names | Kept only in a fixed form; shown as text; a payment is online by its session, not by what was kept |
| A payment record passed off as a receipt | No such word; no receipt asked of PayMongo |
| The release before on the new schema | The migrations only add; the ledger's rows are as before |

What this changes in the rules: the API gains an endpoint that is not
authenticated by a Google token or a link, a tenant's secret is
stored, and the API's own code writes log lines, which it never did:
earlier threat models rest on "no source names a logger". The first is
authenticated by the signature and decided in Decision 7; the second
is sealed and decided in Decision 6. For the third, exactly one class
may name a logger; its lines hold county's own ids of a connection or
a session, counts and a kind from a fixed list, and it accepts no
text, secret, body or exception, which a test pins. Every other source
stays without a logger, so no token, link, mobile number, email or
body of PayMongo's can reach a log from county's code. Tenant
isolation and validation are not weakened. There is no new runtime
dependency. Rate limiting stays at the Cloudflare edge.
