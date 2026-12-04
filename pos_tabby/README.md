# POS Tabby

Tabby Pay Later as a payment terminal in Odoo Point of Sale.

## Setup

1. Point of Sale > Configuration > Payment Methods: a method with "Integrate with" = Tabby and the
   secret key from the Tabby merchant dashboard (`sk_test_` for test payments). The company currency
   must be AED (UAE) or SAR (KSA).
2. Point of Sale > Configuration > Settings > Tabby, per till: merchant code, terminal id,
   terminal latitude and longitude (all required), and how long the till waits for the customer
   (180 to 900 s, default 300 s). Only a POS manager can change these.
3. Merchant codes: every till sends its own code, so a merchant with many branches can use one code
   per branch (MID), not only `AE`/`SA`. Each code must exist in Tabby under the same secret key
   before the till goes live; an unknown code is refused with a message to the cashier.

## How it works

- Payment: the till creates a session (`POST /api/v2/checkout`) and shows its QR to the cashier and
  on the customer display. It reads `GET /api/v2/payments/{id}` every 5 s. An AUTHORIZED payment is
  captured for the full amount (reference `<payment id>-pos`); the line is paid only when the full
  amount is captured.
- Payment link by SMS (optional): before the Tabby line is sent, the cashier can enter the
  customer's mobile in "Mobile for SMS link (optional)". Empty means the QR only. With a number,
  the till shows the QR as usual and Tabby also texts the checkout link to the customer, who can pay
  from either. The number must be a mobile of the till's country (UAE or KSA: 5 and 8 digits, with
  or without the country code; Arabic and Persian digits are accepted); it is sent as
  `payment.buyer.phone`, and any other number is refused. Once the QR is ready the till calls
  `POST /api/v2/checkout/{id}/send_hpp_link` a single time (Tabby answers 429 to a second send for
  the same session, and a resumed line never sends again). If the send fails, the cashier sees a
  warning and the QR payment goes on. Refund lines have no mobile field.
- Cancel (button, removing the line, timeout) calls `POST /api/v2/checkout/{id}/cancel`. A session
  the customer already finalized is read again, so a paid purchase is never dropped.
- Refund: a POS return paid back with Tabby calls `POST /api/v2/payments/{id}/refunds` on the
  original order's Tabby payment, with a reference fixed per payment line, capped by the value of
  the returned items and by what Tabby has left to refund.
- Every payment and refund is recorded on the server (Point of Sale > Orders > Tabby Payments). The
  till only names its own order and payment line; the Tabby ids come from that record. After a
  reload of the till, the payment screen resumes the open payment of its order.
- When the order is synced, every Tabby line must match a Tabby payment captured in full (or a
  confirmed refund) of the same amount, used once. An open session of the order without a line is
  cancelled; a payment the customer made whose line was removed blocks the order until it is put
  back or refunded in the Tabby merchant dashboard.
- A payment that needs a decision in the dashboard (closed after a partial capture, authorized but
  not captured, or a cancel Tabby did not confirm) stays on its line: the QR closes, the till keeps
  checking every 30 s and releases or completes the line once Tabby shows the outcome.

- An order is set paid only when its Tabby lines are confirmed, whichever path sets it paid. A draft
  order that holds Tabby money cannot be deleted or cancelled. Closing a POS session never waits for
  Tabby: open sessions are cancelled, and money Tabby holds without an order (a lost or unsynced
  order) is written to the session and listed in Tabby Payments. Refund it in the Tabby merchant
  dashboard, or mark it reconciled (Tabby Payments > Mark reconciled) once it is recorded elsewhere.
- Refunds made outside the POS (merchant dashboard, disputes) are accepted: a sale refunded there no
  longer blocks its draft, and before every POS refund the plugin reads the payment from Tabby, so
  the cap is what Tabby still holds, whoever refunded the rest.

## Limits

- One open Tabby request per till at a time (Odoo allows one electronic payment in progress).
- An order paid with several Tabby payments is refunded from the Tabby merchant dashboard.
- Rate limit: a live key allows 100 requests per 10 s per IP and key. Each pending QR polls every
  5 s, so one Odoo server supports about 50 pending QRs at once per live key; a test key allows
  about 5.
