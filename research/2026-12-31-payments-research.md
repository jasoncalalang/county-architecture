# Payments ledger: research, 2026-12-31 (context.dev answers; no project names in the queries)

How far to trust it: these are synthesised answers with one source page per product. Only the cited pages'
subjects were given; I did not open them. Treat behaviour that several products share as sound, and single details
as unverified.

## How products record customer payments
Sources: QuickBooks Online help (change how a payment is applied), Xero Central (batch deposit), Zoho Books
knowledge base (one payment, several invoices), Odoo 19 documentation (payments).
- One payment can cover several invoices. The usual default is the oldest open one first, and a person can change the split.
- More than is owed stays as the customer's credit, for a later invoice or a refund.
- A wrong payment is voided or deleted, and invoices open again; a void leaves a record. All keep some history.
- A refund of credit is its own entry, not a change to the payment.

## Philippine documents (RR 7-2024 Sec. 8, RR 11-2024)
- The invoice is the primary document. Official, collection and acknowledgement receipts and statements of account
  are supplementary, only proof of payment, and carry "THIS DOCUMENT IS NOT VALID FOR CLAIM OF INPUT TAX."
- NOT established: that software without BIR accreditation may issue numbered receipts. The answer inferred it from
  silence. ADR 0019 and PD2 already say that county issues no BIR document, so the safe course is no receipt document
  and no serial number at all in this increment. A list of payments on the existing statement is enough.

## Methods used in Philippine wholesale
Source: one payments-provider country page (kaadxpay.com); weak, but agrees with research/2026-12-03 section 4.
- Cash, GCash, Maya, bank transfer (InstaPay, PESONet), QR Ph, post-dated cheques for larger credit.
- Reference numbers: GCash 13 digits and InstaPay 14 digits by one weak source, Maya unknown. Do not validate a
  format; take free text of bounded length.
