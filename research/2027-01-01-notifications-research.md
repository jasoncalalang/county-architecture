# Research for increment 19, notifications (read 2027-01-01)

Facts with their source, then what follows. Nothing was tried against a provider.

## Semaphore (SMS), https://semaphore.co/docs and https://www.semaphore.co/faq

- `POST https://api.semaphore.co/api/v4/messages`, form body: `apikey`, `number` (one, or up to 1,000 with commas), `message`, `sendername` (optional; the account's default when left out; an account with no registered name gets an error). 120 calls a minute for each account.
- Number formats taken: 9998887777, 09998887777, 639998887777.
- Answer: a JSON array, one object for each number: `message_id`, `recipient`, `message`, `sender_name`, `network`, `status` (Queued, Pending, Sent, Failed, Refunded; letter case differs in their own examples), `created_at`. It also carries the account's user email, which must not be logged or kept.
- "Sent" means delivered to the network, not to the phone.
- **The docs give no HTTP status and no error body** for a wrong key, no credit or an unknown sender name. Others who integrated it say the same (github.com/teesofttech/SMSBridge pull 230: a 2xx with a usable message_id is the only sign of acceptance). Treat anything else as "not known to be sent".
- **No idempotency key, no webhook, no test mode, no signed callback are documented.** A status is read with `GET /api/v4/messages/{id}?apikey=` (30 a minute). The key goes in the query there, so that address must never be logged.
- `GET /api/v4/account?apikey=`: `account_id`, `account_name`, `status`, `credit_balance`. 2 a minute. Usable to check a key when it is typed. `GET /api/v4/account/sendernames`: `name`, `status`; 2 a minute.
- A message that starts with "TEST" is silently dropped.
- 1 credit = 1 SMS of 160 characters, PHP 0.56 with VAT; longer: ceil(length/153) credits. (Characters outside GSM 7 are not described; "₱" is not in GSM 7 and turns a text into 70-character parts in the standard: write "P1,200.00" or "PHP".)
- A sender name is up to 11 letters and digits, registered by the account's owner, up to 5 business days.
- There is a priority queue at 2 credits. Not needed.
- Links in texts are blocked by telcos on NTC orders (2022, tightened by the memo of 2023-09-27; globe.com.ph newsroom 2023-10-18). ADR 0021 PD8 already forbids them. A business, product or reseller name typed with a dot could look like a domain ("rosa.ph"): the message builder must not let one through.
- ADR 0021 PD8 fixes: the wholesaler's own account, off by default, a switch for each reseller (off by default, who and when recorded), order facts only, 07:00 to 21:00 Manila.

## Email

- county has never sent an email. Resellers have no email address in the schema. Members do (`app_user.email`, from Google), and suppliers may.
- Any provider offers SMTP with STARTTLS on 587. Free tiers in December 2026 (sender.net comparison): SMTP2GO 1,000 a month, Brevo 300 a day, Mailgun 100 a day, Postmark 100 a month. Opening one is Jason's (an account, and DNS records on a domain of his). So: generic SMTP settings of the deployment, no provider chosen in code, and without them everything else works and the screens say that email is not set up. The same pattern as `secrets.payments` in PI17.
- Gmail's rules for every sender (support.google.com/mail/answer/81126): SPF or DKIM on the sending domain, TLS, valid PTR, a correct RFC 5322 message, no Gmail address in From. One-click unsubscribe is for marketing and subscribed mail above 5,000 a day, but "always give recipients an easy way to unsubscribe".
- Quarkus: `io.quarkus:quarkus-mailer` in the same platform BOM (3.40.1.2); `quarkus.mailer.host`, `port`, `start-tls=REQUIRED`, `login`, `username`, `password`, `from`; mock is the default in dev and test, with `MockMailbox`. The mock prints mails to stdout, which the no-personal-data-in-logs rule may not want. The JDK has no SMTP client, so a dependency (or a provider's HTTP API, which binds county to one) is needed: the reason CLAUDE.md asks for.

## Sending from a database

- The common pattern (dev.to/poojang 2026-07, codemwangi.substack.com 2026-12, volanea.com 2026-11): write the message in the same transaction as the event (outbox), send after commit, claim rows with `FOR UPDATE SKIP LOCKED`, handlers that bear at-least-once delivery. Neither SMTP nor Semaphore takes an idempotency key, so a crash between sending and recording is either a duplicate or a loss: choose for each channel and say why (a text costs the wholesaler money; an email does not).

## What the other side does

`docs/gap-analysis-vs-itemcount.md` row "Notifications" and item 4.7: in-app feeds for a new order and new group order, SMS credits. 4.7 says the smallest next step is one outbound channel for new, confirmed and cancelled orders.
