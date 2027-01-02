# ADR 0028: Notifications: in the dashboard, by email, by text

Date: 2027-01-01
Status: proposed. Decided by Claude under Jason's delegation of 2026-12-30
("take over, decide for me from this point moving forward. use context.dev
to help decide in case you need me."). It is not Jason's own decision. It
follows PD8 of ADR 0021, which is accepted, and changes one sentence of
ADR 0022 and two of ADR 0027, each named below. It becomes accepted when it
is merged, and Jason can overturn any line before or after. Not delegated,
and not done here: opening an account with an email provider or with
Semaphore, DNS records, accepting terms, spending money and deploying.

This one ADR covers email and texts. Part C is the ADR for SMS that
[ADR 0020](0020-build-toward-itemcount-parity.md) and PD8 ask for; its
decisions stand apart from Parts A and B and can be overturned alone.

## Context

[ADR 0020](0020-build-toward-itemcount-parity.md) accepts increment 19 of
the [parity roadmap](../design/2026-12-01-itemcount-parity-roadmap.md):
"In-app and email first; SMS second, without links".
[ADR 0021](0021-parity-decisions-pd2-to-pd11.md) PD8 settles the texts: the
wholesaler's own Semaphore account, off by default, a switch for each
reseller with who changed it and when, that reseller's own orders only,
never a link, a token or a shortened address, 07:00 to 21:00 Manila.

What the code has when this increment starts: no email was ever sent; a
reseller has a mobile number and no email address; a member has the address
of their Google account, kept as a description
([ADR 0022](0022-staff-accounts-and-roles.md)); `order_event` holds changes
of an order's status and nothing of a placement, a quote, a delivery report
or a payment; no timer runs in the API
([ADR 0027](0027-online-payment-links.md), Decision 9); sealed secrets of a
tenant, one outbound client with a deadline, and one class that logs
(ADR 0027, Decisions 6 and 8); a dashboard that reads again every 30
seconds. Live updates are increment 20.

Research, read on 2027-01-01
([note](../research/2027-01-01-notifications-research.md)). Nothing was
tried: county has no account with either.

- Semaphore documents no HTTP status and no error body for a wrong key, no
  credit or an unknown sender name, no idempotency key, no webhook and no
  test mode. A 2xx with a usable message id is the only sign of acceptance.
- Its read of an account and of a message's status take the key in the
  address. A message that starts with "TEST" is dropped. One credit is 160
  characters of GSM 7, which has no "₱". Telcos block texts with links.
- SMTP takes no idempotency key either. The JDK has no SMTP client.
  `quarkus-mailer` is in the platform county already pins.
- Gmail asks every sender for SPF or DKIM, TLS and "an easy way to
  unsubscribe"; one-click unsubscribe is for marketing mail in bulk.

Alternatives considered:

- Reading the dashboard's list from `order_event`. It has no placement, no
  quote, no report and no payment, and it is append-only by trigger.
- A row for each member and notification. One mark for each member does it.
- Sending right after the commit, on the request's thread or beside it. A
  slow provider would then hold a request, and a text due at 07:00 still
  needs something that runs at 07:00.
- `quarkus-scheduler`. A timer of the JDK does the same with no dependency.
- A provider's HTTP API for email. It binds county to one provider, and
  choosing one is Jason's.
- Names, notes and amounts in the email. See Decision 7.
- Retrying a text. See Decision 14.
- Reading a text's status later. The key would go into an address with
  every read, for a fact nobody acts on.
- Mailing a staff invitation, which ADR 0022 allows this increment. It
  would mail an address whose holder has agreed to nothing. Not built.

## Decision

### Part A. In the dashboard

1. **Six events, all made by the other side.** A reseller placed an order
   from their link, cancelled one, accepted a quote, declined a quote or
   reported a delivery; money came in online (live mode only). What a
   member does makes no notification, so nobody is told of their own
   action and no actor has to be left out.
2. **One row for each event, written in the event's transaction.** It
   holds ids, a kind and a time: no name, no number, no text. What a
   screen says is read from the order, the quote and the reseller when it
   is shown. A replay writes none. The row is also the outbox of Part B.
3. **Every member of the business sees every event.** Staff are not bound
   to a branch ([ADR 0024](0024-branches.md), Decision 8); the row names
   the branch of its order or, for a declined quote, which has none, the
   branch its reseller ordered from at that moment. A screen shows it when
   there are two.
4. **Read is one mark for each member**: everything up to an id. The list
   shows 30 days, newest first, by the cursors of increment 4. Rows are
   not deleted: they hold nothing personal. An id is given before its
   transaction commits, so a row with a lower id can appear just after a
   member marked a higher one. It is then in the list as read without
   having been seen, and its email still goes. This is accepted; no lock
   is added for it. A mark never goes back and goes no further than the
   newest notification of the business.
5. **No new way in for a link.** A reseller gets no operation; they cause
   notifications only by what they could already do.

### Part B. By email

6. **A member turns email on for themself, to the address of their own
   Google account.** It is off for everyone at first. No address is typed:
   it is the one Google gave at the last sign-in. county does not ask
   whether Google calls it verified, which can matter only for an account
   on another provider's address. This is accepted: such a mail says
   nothing of the business but a number, a date and the dashboard's
   address. **ADR 0022 is changed in one sentence:** the
   stored address, a description until now, is also where that member's
   own notifications go while they have it on. It is still never used to
   decide who someone is.
7. **The message has no text anybody typed.** Plain text, no HTML: what
   happened, the order's or quote's number, a delivery date, and the
   address of the dashboard, which asks for sign-in. No reseller's name,
   no note, no amount, no mobile number, no order link. Nothing typed can
   therefore reach a header or be read as markup, and a mailbox outside
   county holds no reseller's data.
8. **Turning it off** is the same switch; every message says where it is.
   No one-click unsubscribe: it would be a second credential, for mail
   that is not bulk.
9. **SMTP is a setting of the deployment**
   ([ADR 0011](0011-secrets-created-outside-the-chart.md)), a fifth Secret,
   optional. Without it everything else works, the switch cannot be turned
   on and says why. TLS is required, by STARTTLS, with a certificate of the
   server's own name; without it the server is told neither the login nor
   an address. No provider is named in code. `quarkus-mailer` is the one
   new runtime dependency. county sends with the Vert.x mail client it
   brings, which county configures itself, because Quarkus has no setting
   for a deadline on the exchange: each email has a connection of its own,
   closed when it was taken or after 10 seconds.
10. **Who gets a message is decided when it is sent**, not when the event
    happened: a member now, with the switch on since they last joined. A
    removed staff member gets nothing more, and one who joins again has to
    turn it on again.
11. **The first 10 events of one reseller in a Manila day make email.**
    The rest are in the dashboard only. They are counted among the rows
    committed when the timer looks, so one more can go out.
    All businesses share the 20 emails of a round, oldest first, so one
    link's emails can go before a later one of another business: in a day
    10 events times the members with email on, which is minutes.
    The 10 are for each reseller and not for each business, so a business
    with many links is not bounded by them. A ceiling for each business is
    to be built before email is set up on a deployment that is open to
    sign-up.
12. **An email may arrive twice and, for a day, is not lost on purpose.**
    It is tried again, further apart each time, for 24 hours after its
    event, and then it is dropped. One whose sending was begun and never
    recorded is begun again after 10 minutes. An event older than 24 hours
    makes no email, and without a mail server an event is closed unsent. A
    try that was given up after 10 seconds is hung up on, so it goes to
    nobody later, unless the server had all of it and only its answer was
    late.

### Part C. By text (the ADR for SMS)

13. **Two texts: an order was confirmed, with its delivery date and total;
    an order was cancelled by the business.** Both follow a member's
    action, so a reseller cannot make the wholesaler pay for a text by
    anything they do with their link. Placing, delivering and paying make
    none: the reseller was there.
14. **A text is tried once, ever.** It is marked as being sent before
    Semaphore is called, and nothing sends one so marked. A crash or an
    unclear answer leaves it "not known", which the owner sees; a text
    costs money, and one lost courtesy text costs less than two sent. Only
    a 2xx with a message id and the status queued, pending or sent counts
    as sent, and only the status failed or refunded counts as failed.
    Everything else, every answer that is not 2xx included, is not known.
15. **A text due outside 07:00 to 21:00 Manila waits for 07:00.** One not
    sent within 18 hours of its event is dropped. So is one whose order is
    no longer in the state it tells of, whose reseller was switched off or
    blocked since, or whose account was disconnected or its key no longer
    opens, and one that has no number or no words that may go.
16. **At most 6 texts for one reseller in a Manila day**: the first 6 made
    for the events of that day, whether they were then sent or not. Three
    orders confirmed and cancelled in one night use them up. They are
    counted among the rows committed when the timer looks, so one more can
    go out.
17. **The words.** They begin with "Order", never with the business's name,
    so never with "TEST". The business's name is cut to the letters of the
    GSM 7 alphabet, accented ones such as ñ included, digits, spaces and `&
    ' -`, without "www", and to 30 characters: nothing in it can read as a
    domain. A letter GSM 7 has not is left out. The amount is written
    "P1,200.00". No name or note of a reseller is in a text. A finished text
    that is not GSM 7, is above 160 characters or holds anything shaped like
    an address is not sent. Every text is one credit.
18. **Connecting.** The owner types the API key and may type a sender name.
    county reads the account once with the key: a key that read does not
    accept is not kept, and when Semaphore does not say, nothing changes and
    the owner is told to try again. It is sealed as ADR 0027, Decision 6,
    says, under the same key of the deployment, and is the business's, not a
    branch's. Disconnecting erases it at once. A business whose stored key
    no longer opens reads as not connected, and its owner connects again.
    Only the owner connects, disconnects and reads the connection.
19. **The switch of a reseller.** Off at first. Only the owner turns it
    on, because it spends the wholesaler's money; any member turns it off,
    because a reseller asks whoever they reach. Both are in the audit log:
    that is PD8's "who changed it and when".
20. **What the owner sees**: each text's order, reseller, kind, time and
    whether it is waiting, sent, failed, not known or not sent and why.
    Not the number and not the words. A wrong key or no credit shows as
    texts that failed or are not known, because Semaphore does not document
    what it then answers; county keeps no state for it and reads no balance.
21. **The key in an address.** Only the read at connecting carries it.
    No failure of a call holds an address, a body or an exception, and
    Semaphore's answer is dropped once its id and status are read: it
    names the account's email.

### Part D. Sending

22. **A timer in the API, and nothing on a request.** A round starts 30
    seconds after the one before ended.
    An event's transaction writes a row and is done; no provider can slow
    or fail an order. **ADR 0027, Decision 9, is changed this far:** "no
    scheduler" stands for payments; messages have one, of the JDK. It has
    two threads, one for email and one for texts, so neither waits for the
    other. A stop of the API waits for a message that is being sent, as
    long as its deadline.

    A round of texts sends 20 at most, one of each business in turn: the
    business whose last turn is longest ago is first, and before it one
    that never had any. A text that is closed unsent is a turn and not one
    of the 20; a round sees to 1,000 of both. The 20 are for each pod, and
    Semaphore takes 120 calls a minute of one account, so a deployment
    keeps to 3 pods or fewer while texts are on.
23. **Two replicas.** A row is taken with `FOR UPDATE SKIP LOCKED` in a
    short transaction that marks it, the provider is called with no
    transaction and no lock, and the result is written in another.
24. **A second class that logs.** **ADR 0027's rule "exactly one class
    may name a logger" becomes two**, under the same rule: numbers and a
    kind from a fixed list, never text or an exception. It writes how many
    messages of a round were not sent, and that a round broke off.
25. **Schema and releases.** Six migrations that only add, each naming
    one busy table. Released in the order: this ADR, the dashboard's API,
    email, texts, the screens. Each is safe alone.

## Consequences

- PD8 holds in every line. "SMS second" is the third pull request.
- ADR 0022 holds but for the sentence in Decision 6. ADR 0027 holds but
  for Decisions 22 and 24. [ADR 0004](0004-no-realtime-in-v1.md) holds:
  the dashboard learns of a notification by its 30 second read.
- ADR 0013 and 0015 hold. An event's transaction inserts its row and
  locks nothing more. The rows that are sent are taken by the timer alone,
  last and with `SKIP LOCKED`, so nothing ever waits for one; county's
  lock note lists them so.
- The API has its first timer, its first SMTP connection and its second
  outbound host.
- A lost text is possible and is shown. A doubled email is possible.
- Not decided here: a digest; a switch for each kind; texts to members;
  email to resellers or suppliers; mailing an invitation; push; reading a
  text's status or a balance; whether a changed mobile number switches
  texts off; what a lawyer says of PD8.
- Unproven until someone with an account tries it: the list in the county
  plan, section 6.3.

## Security

**Assets.** A member's email address; a reseller's mobile number and
order link; the wholesaler's Semaphore key and credit; the deployment's
SMTP password and sealing key; the events of a business.

**Actors.** Owner; staff member; removed staff member; reseller holding a
link; anonymous caller; owner or staff of another tenant; the two
providers.

**Entry points.** A member's list, count, mark and email switch; the
owner's connection, list of texts and a reseller's switch; the timer;
county's calls to SMTP and to Semaphore; the deployment's settings.

| Abuse case | Control |
|---|---|
| Another tenant reads, marks or causes notifications, or reads texts | The tenant is the credential's and no operation takes one; a caller of no business gets 404; an id of another business in a mark or a cursor is only a number and shows or marks nothing of that business |
| A reseller makes email without end by placing and cancelling | The first 10 events of a reseller in a day make email; the edge limits requests |
| A business with many links uses up the mail provider's quota, or keeps other businesses' email waiting | Open: 10 events times its links times its members. A daily ceiling for each business comes before email is set up with open sign-up |
| A server that is not the mail server is told the login or an address | STARTTLS and a certificate of the server's own name are required first |
| A reseller makes the wholesaler pay for texts | No act of a link makes a text; 6 a day for a reseller |
| A typed name or note in a header, as markup, or as a link in a text | No typed text in an email; a text holds only the business's name, cut down, and is refused when it is shaped like an address |
| A mobile number, an address of a member or a link in a log, an error or an answer | Rows hold ids; the two classes that log take numbers and kinds; no answer has the number of a text |
| One link's events hold up the email of other businesses | A round sees to every waiting event, 1,000 at most; only the sending is bounded, at 20, and a link's share of a day is Decision 11's |
| One business's texts, or those of many, hold up the texts of others | The businesses take turns. What is left: new ones go first, once each, and all share 20 texts a round of each pod |
| The sealing key is lost or changed in the day | Texts that fall due meanwhile are closed as not connected and are not sent later; the key is changed between 21:00 and 07:00, as county's deploy notes say |
| A removed staff member keeps getting mail | Who is a member is read when the message is sent |
| Staff connect, read the key's state, turn texts on or read the list | Owner only, 403 before the body is read |
| The Semaphore key is returned or logged | Sealed; in no view; failures carry a kind only; one call has it in its address and that address is in no failure |
| A message for an event that was rolled back | The row is written in the event's transaction and sent only by the timer |
| A replay, a retry, two replicas, a crash in between | A replay writes no row; rows are claimed and marked first; a text is tried once; an email may double |
| A slow or dead provider | Nothing is sent on a request; a deadline on every call; no lock or transaction during one |
| A text at night, late, or for an order that changed | Waits for 07:00; dropped after 18 hours or when overtaken |
| The release before on the new schema | The migrations only add |

What this changes in the rules: a member's stored address is used to send
them mail they asked for; the API's own code has a second class that logs
and a timer; there is one new runtime dependency, for SMTP. Tenant
isolation, authentication and validation are not weakened. Rate limiting
stays at the Cloudflare edge.
