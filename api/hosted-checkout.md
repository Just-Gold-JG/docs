# Hosted checkout (card payments)

Use hosted checkout when your product does not collect payment itself. For a **Buy** order, your backend asks JustGold for a card payment page; your customer pays on it, and JustGold confirms the payment with the payment gateway and completes the order.

- You never handle card details and never move money.
- The amount is always the order's own total. You do not send an amount.
- JustGold completes or fails the order from its payment. Your organization cannot set the status of its Buy orders: `POST /v1/buy` with a `status` other than `Pending`, and `PATCH /v1/transactions/:transactionId`, answer `409`.

The payment page is a secure card page (with 3-D Secure) run by JustGold's payment gateway, on a payment channel JustGold sets up for your organization.

**Supported:** Buy orders (gold and silver), paid by card.

### Authentication

`POST /v1/payments/checkout` and `POST /v1/payments/checkout/:transactionId/confirm` are called **from your backend** and require:

- `X-Client-Id`
- `X-Timestamp`
- `X-Signature`

See [Authentication](api/authentication.md) and [Request Signing](api/request-signing.md). Never open a payment page from your app directly: the call needs your client secret.

## How it works

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant App as Partner App
    participant Backend as Partner Backend
    participant JG as JustGold API
    participant Page as Payment page

    Backend->>JG: POST /v1/buy/preview, then POST /v1/buy
    JG-->>Backend: Transaction, status Pending
    Backend->>JG: POST /v1/payments/checkout {transactionId, returnUrl}
    JG-->>Backend: {checkoutUrl, amount, currency, expiresAt}
    Backend-->>App: checkoutUrl
    App->>Page: Open checkoutUrl in an in-app browser
    Customer->>Page: Card details and 3-D Secure
    Page-->>JG: Payment notification
    JG->>JG: Read the payment from the gateway and complete the order
    JG->>Backend: Webhook transaction.status_changed (Completed or Failed)
    Page-->>JG: Customer leaves the payment page
    JG-->>App: Redirect to returnUrl?transactionId=…&status=…&result=…
    App->>Backend: Show the result
    Backend->>JG: GET /v1/transactions/:transactionId (or use the webhook)
```

1. Your backend places the Buy as usual ([Buy](api/buy.md)): `POST /v1/buy/preview`, then `POST /v1/buy`. The order is created **`Pending`**. Leave out `status` (or send `Pending`); any other status is refused with `409`.
2. Your backend calls **`POST /v1/payments/checkout`** for that order and gets a `checkoutUrl`.
3. Your app opens `checkoutUrl` in an in-app browser: `SFSafariViewController` on iOS, a Chrome Custom Tab on Android, or a WebView.
4. The customer pays by card on the payment page.
5. JustGold reads the payment from the gateway and completes or fails the order **once**, on whichever comes first:
   - the gateway's notification to JustGold;
   - the customer returning from the page;
   - your call to `confirm`;
   - JustGold's own periodic check.

   You receive the usual [`transaction.status_changed`](webhooks.md) webhook.
6. When the customer leaves the payment page, JustGold redirects them to your **`returnUrl`** with the outcome added.
7. Show the result from **JustGold's order status** (the webhook or `GET /v1/transactions/:transactionId`), never from the redirect alone.

## Before you start

Hosted checkout is switched on per organization by JustGold. Share these with your JustGold contact:

| Item | Detail |
| --- | --- |
| Return links | The start of every `returnUrl` you will use, for example `https://partner.example/gold/payment/` and `partnerapp://gold/payment`. Any other `returnUrl` is refused. Custom app schemes are allowed. |
| Webhook URL | Where you receive `transaction.created` and `transaction.status_changed` ([Webhooks](webhooks.md)). |
| Environments | Test first, then production. Each environment has its own payment channel. Test cards come from JustGold for the test channel, and no real money moves there. |

JustGold then:

1. sets up a payment channel for your organization (sub-organizations use their root organization's channel);
2. adds your return links;
3. tells you when it is live.

**Check that it is on:** a signed `GET /v1/customers/organizations/me` returns `"hostedCheckout": true` (see [Customers](api/customers.md)).

## Open a payment page

Opens a card payment page for a `Pending` Buy order.

#### Endpoint

```http
POST /v1/payments/checkout
```

#### Request body

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionId` | string | Yes | The `id` returned by `POST /v1/buy`. Must be a `Pending` Buy of your organization. |
| `returnUrl` | string | No | Where the customer is sent after the payment page. Must start with one of your agreed return links; at most 2,048 characters. Your own query parameters are kept. Without it, the customer sees a JustGold page telling them they can return to the app (in English or Arabic, from the browser's language). |

#### Sample request

```json
{
  "transactionId": "6b2079bb5584d7e4ffb51de9",
  "returnUrl": "https://partner.example/gold/payment/done?ref=abc123"
}
```

#### Response body

| Field | Type | Description |
| --- | --- | --- |
| `transactionId` | string | The order. |
| `checkoutUrl` | string | The payment page to open for the customer. |
| `amount` | string | What the customer is charged: the order's grand total, two decimals. |
| `currency` | string | The order currency. |
| `expiresAt` | string | ISO 8601 (UTC) end of the payment window, **20 minutes** after the page was opened. The order stays `Pending` at least until then. |

#### Sample response

```json
{
  "transactionId": "6b2079bb5584d7e4ffb51de9",
  "checkoutUrl": "https://<payment-page-host>/…",
  "amount": "563.95",
  "currency": "AED",
  "expiresAt": "2026-12-16T09:20:00.000Z"
}
```

#### Behaviour

- **Declines.** After a declined card, the payment page lets the customer **try again on the same page** (another card, or 3-D Secure again). A decline therefore does not end the order at once. It becomes `Failed` only when:
  - the customer leaves the page (cancel, error or expiry); or
  - the 20-minute window ends.
- **Open a new page.** Call this endpoint again for the same order while it is still `Pending`, for example after the customer closed the page or the link expired.
  - JustGold first reads every earlier attempt from the gateway. If any attempt was **paid**, you get `409` and the order completes. The customer is never charged twice for one order.
  - If two attempts were ever both paid, the order completes once and the extra payment is flagged for JustGold operations to refund.

#### Responses

| Status | Meaning |
| --- | --- |
| `201 Created` | Payment page opened. |
| `400 Bad Request` | Invalid request, not a Buy order, `returnUrl` not allowed, or nothing to pay. |
| `401 Unauthorized` | Signature or headers invalid. |
| `404 Not Found` | No such order for your organization. |
| `409 Conflict` | The order is no longer `Pending` (paid, failed, cancelled or expired). |
| `502 Bad Gateway` | The payment gateway did not open the page. Retry shortly. |
| `503 Service Unavailable` | Hosted checkout is not set up for your organization. |

## Customer return

After the payment page, JustGold reads the payment and redirects the customer's browser to your `returnUrl` with three parameters added:

```text
https://partner.example/gold/payment/done?ref=abc123&transactionId=6b2079bb5584d7e4ffb51de9&status=Completed&result=success
```

| Parameter | Values |
| --- | --- |
| `transactionId` | The order. |
| `status` | JustGold order status at that moment: `Completed`, `Failed`, or `Pending` (payment still being confirmed). |
| `result` | How the customer left the payment page: `success`, `cancel`, `error`, `expiry`, or `unknown`. |

The redirect is for **navigation only**. Anyone can type a URL, so never credit the customer or show success from it alone. Confirm with the webhook or `GET /v1/transactions/:transactionId`.

## Check the payment now

Optional. Use it when the customer is back but you have no final status yet. JustGold reads the payment from the gateway immediately and completes or fails the order if the gateway has a final answer.

#### Endpoint

```http
POST /v1/payments/checkout/:transactionId/confirm
```

No request body.

#### Path parameters

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionId` | string | Yes | The order you opened a payment page for. |

#### Sample response

```json
{ "transactionId": "6b2079bb5584d7e4ffb51de9", "status": "Completed" }
```

`status` can still be `Pending` while the gateway finishes. Try again after a few seconds, or wait for the webhook.

#### Responses

| Status | Meaning |
| --- | --- |
| `200 OK` | Current status returned. |
| `400 Bad Request` | `transactionId` is not a valid ID. |
| `401 Unauthorized` | Signature or headers invalid. |
| `404 Not Found` | No such order for your organization. |
| `409 Conflict` | No payment page was opened for this order. |

## Webhook and order status

Nothing new to integrate:

- **Webhook:** you receive [`transaction.status_changed`](webhooks.md) once, when the order becomes `Completed` or `Failed`.
- **Order status:** [`GET /v1/transactions/:transactionId`](api/transactions.md). For a paid hosted checkout:
  - `status` is `Completed`;
  - `paymentMethod` is the card method;
  - `paymentReference` is the gateway's payment ID. Keep it for support and reconciliation.

## Order statuses

| Status | Meaning | What to do |
| --- | --- | --- |
| `Pending` | Waiting for payment: the page is open, or the customer has not paid yet. | Show "waiting for payment". You may open a new page within the window. |
| `Completed` | The gateway confirmed the card payment. The metal is in the customer's holdings. | Show success. |
| `Failed` | The payment was declined and the customer left the page, or the window ended. | Show failure. Start again with a new quote and order. |
| `Stale` | No payment arrived in time. | Start again with a new quote and order. |

While a payment page is within its 20-minute window, the order is not marked `Stale`. If the gateway confirms a payment **after** the order expired, JustGold still completes the order, so the customer never pays without getting their metal.

## Rules

1. JustGold sets the status of your Buy orders, from the payment. `POST /v1/buy` accepts only `Pending`, and `PATCH /v1/transactions/:transactionId` refuses any status for them, with `409 errors.payment.hostedCheckoutStatusLocked`. An order nobody pays for goes `Stale` on its own. Your Sell and Delivery orders are updated as usual.
2. Open payment pages **only from your backend**, and pass `checkoutUrl` to your app.
3. Treat the webhook or `GET /v1/transactions/:transactionId` as the truth, never the redirect.
4. Retrying is safe:
   - each order completes once, however many notifications, returns or `confirm` calls happen;
   - calling `checkout` again never charges an order that was already paid.

## Errors

Error responses use the standard body:

```json
{
  "error": "returnUrl is not allowed for this organization",
  "code": "errors.payment.returnUrlNotAllowed",
  "requestId": "4f1c2b7e-0a9d-4b8e-9c55-2f3d1e6a7b80"
}
```

| HTTP | `code` | Meaning |
| --- | --- | --- |
| `400` | `errors.payment.hostedCheckoutUnsupported` | Not a Buy order. Only Buy is supported. |
| `400` | `errors.payment.returnUrlNotAllowed` | `returnUrl` does not start with one of your agreed return links. |
| `400` | `errors.transaction.invalidId` | `transactionId` is not a valid ID. |
| `400` | `errors.payment.nothingToPay` | The order has no amount to pay. |
| `401` | `errors.hmac.*` | Signature or headers invalid. |
| `404` | `errors.transaction.notFound` | No such order for your organization. |
| `409` | `errors.app.paymentNotPending` | The order is no longer `Pending`. |
| `409` | `errors.payment.hostedCheckoutNotStarted` | `confirm` was called for an order without a payment page. |
| `409` | `errors.payment.hostedCheckoutStatusLocked` | `POST /v1/buy` with a `status` other than `Pending`, or `PATCH /v1/transactions/:transactionId` on one of your Buy orders. JustGold sets their status. |
| `502` | `errors.app.paymentProviderUnavailable` | The gateway did not open the page. Retry shortly. |
| `503` | `errors.payment.hostedCheckoutUnavailable` | Hosted checkout is not set up for your organization. |

## Test checklist

Run these in the test environment before going live:

| # | Test | Expected |
| --- | --- | --- |
| 1 | Buy, open checkout, pay with a test card | Redirect with `status=Completed`; webhook `Completed`; holdings credited. |
| 2 | Pay with a test card that is declined, then cancel on the page | Redirect with `result=cancel`; order `Failed`; webhook `Failed`. |
| 3 | Decline once, then pay on the **same page** | Order stays `Pending` after the decline, then `Completed`. |
| 4 | Open the page and close it without paying | Order stays `Pending`; a second `checkout` call opens a new page. |
| 5 | Pay, then call `checkout` again for the same order | `409`; the order completes once. |
| 6 | `returnUrl` outside your return links | `400 errors.payment.returnUrlNotAllowed`. |
| 7 | `checkout` for a Sell order | `400 errors.payment.hostedCheckoutUnsupported`. |
| 8 | Customer returns, then call `confirm` | `200` with the final status. |
