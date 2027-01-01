# Online payment links: research, 2027-01-01

Gathered with context.dev for increment 17 of the parity roadmap. Every fact
below was read on PayMongo's own pages on that day, unless it says otherwise.
Nothing was tried against PayMongo: county has no account there, and opening
one needs Jason. What a page does not say is listed at the end.

## Keys and accounts
Source: [API keys](https://docs.paymongo.com/docs/account-settings-api-keys),
[Protect keys](https://docs.paymongo.com/docs/security-keys-and-webhooks).

- An account has a public and a secret key, for test and for live:
  `pk_test_`, `sk_test_`, `pk_live_`, `sk_live_`. Requests use HTTP Basic
  with the secret key as the user name and no password.
- **There is no restricted key.** A secret key has full access to the account
  and its transaction data.
- **An account of the business type "Individual" gets test keys only.** Live
  keys need a registered business: sole proprietor, partnership or
  corporation.
- A key is replaced by "Regenerate", which needs an OTP. The old key stops at
  once. There is no revoking without replacing.

## Hosted Checkout
Source: [Hosted Checkout](https://docs.paymongo.com/docs/payment-channels-hosted-checkout),
[quick start](https://docs.paymongo.com/docs/payment-channels-hosted-checkout-quick-start),
[key concepts](https://docs.paymongo.com/docs/payment-channels-key-concepts).

- `POST /v2/checkout_sessions` is recommended for new work. It takes
  `line_items` (name, amount in centavos, currency, quantity),
  `payment_method_types`, `success_url`, `cancel_url`, `reference_number`,
  `metadata`, `send_email_receipt` and `pass_on_fees` (off by default). The
  answer has the session's id (`cs_...`) and `checkout_url` on
  `checkout.paymongo.com`.
- `GET /v1/checkout_sessions/{id}` reads one.
  `POST /v1/checkout_sessions/{id}/expire` closes one.
- **A session yields at most one successful payment.** Two tabs are one
  attempt. It is safe to send a person back to an active session.
- **A session never expires by itself.** It is `active` until it is expired by
  a call. The call answers 400 when the session is already expired, has a paid
  payment, or has one `pending` or `processing`. PayMongo says not to make a
  replacement session for an order until the first is confirmed expired.
- No payment can be recorded on an expired session, and no event tells of an
  expiry.
- Payment Links (`/v1/payment_links`) are made for the dashboard: sharing by
  chat, no address to return to, and an event of their own,
  `link.payment.paid`.

## Webhooks
Source: [key concepts](https://docs.paymongo.com/docs/developer-tools-webhooks-key-concepts),
[setup](https://docs.paymongo.com/docs/developer-tools-webhook-setup-management),
[delivery rules](https://docs.paymongo.com/docs/developer-tools-webhooks-delivery-rules),
[events](https://docs.paymongo.com/docs/developer-tools-webhooks-events),
[retries](https://docs.paymongo.com/docs/developer-tools-retry-logic),
[resource](https://docs.paymongo.com/reference/webhook-resource).

- `POST /v1/webhooks` with `url` and `events` registers an endpoint, with the
  account's secret key. The answer carries the endpoint's id and its
  `secret_key`. So county can register its own endpoint, and the wholesaler
  need not copy a second secret. It can also be done by hand in PayMongo's
  dashboard.
- Header `Paymongo-Signature: t=<seconds>,te=<test>,li=<live>`. The signature
  is HMAC-SHA256 of `t + "." + raw body` with the endpoint's secret; compare
  with `li` for live and `te` for test. Checking the age of `t` is
  recommended.
- The event for a session is `checkout_session.payment.paid`. It carries the
  whole session and its `payments`, of which at most one is `paid`, with
  `amount`, `fee`, `net_amount`, `currency`, `source.type` and the payer's
  billing name, email and phone.
- **PayMongo's pages show two shapes for that event.** The Events page has the
  common envelope, `data.attributes.type` and `data.attributes.data`, with an
  event id at `data.id`. The Hosted Checkout page and its quick start have
  `data.type` and `data.data`, with no event id.
- Delivery is at least once. 10 seconds to answer, 5 to connect, no redirects,
  HTTPS with a domain name that resolves to public addresses only. A failed
  delivery is tried again up to 12 times; after 3 events in a row that fail
  all 12, PayMongo switches the endpoint off and emails the account's owner.
  Events of that time are not sent later unless someone asks for them.
- PayMongo tells its users to have a fallback that reads the state by id.

## Repeating a request
Source: [Idempotent requests](https://docs.paymongo.com/reference/idempotent-requests).

- A header `Idempotency-Key` on a creation gives the first answer again for 24
  hours. The same key with other parameters is refused. Nothing is stored for
  a request that fails validation.

## Amounts
Source: [Payment acceptance key concepts](https://docs.paymongo.com/docs/payment-acceptance-key-concepts),
[QR Ph](https://docs.paymongo.com/docs/payment-acceptance-qr-ph).

- At least 1.00 peso for every method county would offer.
- At most: 100,000.00 for GCash, Maya, GrabPay and ShopeePay; less than
  10,000,000.00 for cards; for QR Ph, whatever the payer's bank allows.
- A QR Ph code lasts 30 minutes; the session outlives it, and the page makes a
  new code.

## Not established
- How long the 12 retries take.
- Whether `/v2` honours `Idempotency-Key`; the page speaks of all creations.
- Which of the two event shapes is sent today.
- How long after a payment a session's status shows it.
- Whether `/v1` reads and expires a session made by `/v2`, and the status
  words of a read beyond `active`.
- Whether a refusal other than a failed validation is stored under an
  `Idempotency-Key`.
- Any limit on the number of endpoints or sessions of an account.
- Today's fees in full. The pages seen name 1.5% for QR Ph and 2.5% for
  e-wallets, before VAT on the fee, where ADR 0021 had 1.34% and 2.23%. The
  wholesaler pays them (PD3), so no decision here depends on them.
