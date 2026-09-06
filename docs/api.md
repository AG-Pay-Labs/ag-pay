# HTTP API overview

## Contract status

This document describes the implemented `0.1.0` prototype API. The running FastAPI OpenAPI document at `/docs` is authoritative for exact validation constraints. Production hardening that is intentionally not part of the current contract is called out separately rather than presented as shipped behavior.

All application routes are JSON over HTTP(S) under `/api/v1`; health routes are at the service root. In any non-local environment, TLS is mandatory.

## Conventions

### Authentication

- Human endpoints accept `Authorization: Bearer <user-access-token>`. User access tokens are short-lived JWTs with `type=user`.
- Agent endpoints under `/api/v1/agent/*` accept an opaque `agt_...` bearer token returned once by the pairing handshake. Only its keyed hash is stored.
- `/auth/register`, `/auth/login`, and `/agent/handshake` are unauthenticated entry points.
- A human token cannot authenticate as an agent, and an agent token cannot authenticate as a human.

The Next.js web app does not place the human bearer token in browser JavaScript storage. Its same-origin auth routes establish an HttpOnly cookie, and its `/api/backend/*` BFF route adds the bearer header server-side for an explicit allowlist of human endpoints. The FastAPI paths and authentication rules in this document remain authoritative; the BFF is a browser transport/session boundary, not a second business API.

The BFF does not proxy `/api/v1/agent/*`. Agent pairing exchange, heartbeat,
cart proposal/status, legacy sandbox completion, and checkout-event reads are
calls from the agent runtime directly to FastAPI.

The BFF allowlist includes the human payment-rule-set list/create/update routes. Policy authorization and evaluation remain in FastAPI.

### Response shapes

Collection endpoints currently return plain JSON arrays. Public identifiers are UUIDs. Timestamps are RFC 3339 values. Monetary values are fixed-precision decimal amounts plus uppercase three-letter currency codes.

FastAPI validation errors use its standard `422` representation. Domain errors currently use:

```json
{
  "detail": "Payment method is not assigned to this agent"
}
```

Expected status codes include `400`/`422` for invalid input, `401` for missing or invalid authentication, `403` for an authenticated but disallowed action, `404` for absent or out-of-tenant resources, and `409` for duplicates or invalid state transitions.

Owner-scoped lookups generally return `404` for another user's resource to limit identifier probing.

### Idempotency and checkout ambiguity

The CORS configuration reserves the `Idempotency-Key` header, but `0.1.0` does
not persist or enforce general request idempotency keys. Managed checkout does
persist a unique execution per cart item, uses database row locks and a worker
lease, serializes execution per selected provider/local card reference with a
PostgreSQL advisory lock,
and records an irreversible `submitted_at` boundary. A stale execution can be
claimed again only before card disclosure. Any ambiguous condition after that
boundary becomes `outcome_unknown` and is never automatically retried.

## Authentication

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/v1/auth/register` | None | Create a user from `username` and `password`; return an access token |
| `POST` | `/api/v1/auth/login` | None | Exchange username/password for an access token |
| `GET` | `/api/v1/auth/me` | User | Return the authenticated user |

Registration normalizes the username to lowercase and requires a password of at least ten characters. The prototype has no refresh token, logout/revocation endpoint, email verification, or password recovery.

Example registration:

```json
{
  "username": "alex",
  "password": "a-long-unique-passphrase"
}
```

## Human agent management

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/v1/agents` | User | Create an agent and return its initial pairing token once |
| `GET` | `/api/v1/agents` | User | List the user's agents and connection state |
| `GET` | `/api/v1/agents/{agent_id}` | User | Read one owned agent |
| `POST` | `/api/v1/agents/{agent_id}/pairing-token` | User | Rotate the one-time pairing token and invalidate an existing agent token |
| `DELETE` | `/api/v1/agents/{agent_id}` | User | Revoke the agent and its authentication material |

Creating an agent accepts `name` and optional `description`. In the same workflow, the backend creates its default `always` payment policy. The response includes `pairing_token` and `pairing_expires_at`; those fields do not appear on subsequent reads. Rotating the pairing token intentionally disconnects the current installation so it can be paired again.

An agent has a persisted enrollment status of `pending`, `active`, or `revoked`. The response also has `connection_state`: `pending`, `online`, `offline`, or `revoked`. In `0.1.0`, this display value is derived from the persisted `last_seen_at` and configured online window. Heartbeats also write a Redis presence TTL, but current response serialization does not read it.

## Agent pairing and heartbeat

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/v1/agent/handshake` | Pairing token in body | Exchange a valid one-time pairing token for an agent bearer token |
| `POST` | `/api/v1/agent/heartbeat` | Agent | Refresh online presence and `last_seen_at` |

Handshake request:

```json
{
  "pairing_token": "pair_...",
  "instance_id": "openclaw-laptop-01",
  "software_version": "0.1.0",
  "capabilities": ["cart-items.v1", "heartbeat.v1", "checkout-events.v1"]
}
```

Handshake response:

```json
{
  "agent_id": "d715517a-9c49-4a4a-9230-f7a533f14628",
  "agent_access_token": "agt_...",
  "token_type": "bearer",
  "expires_at": "2027-08-04T12:00:00Z"
}
```

The access token is returned once and must be stored by the agent runtime as a secret. See [Agent pairing and security](./agent-pairing-and-security.md) for the implemented handshake and its hardening path.

## Payment methods and billing details

The prototype exposes a discriminated `card | wallet` payment-method union.
Personal or business billing details belong only to cards; wallets contain safe
verified public-address/network metadata.

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/v1/payment-methods` | User | Attach provider-tokenized card metadata and billing details |
| `POST` | `/api/v1/payment-methods/direct-card` | User | Development/test only: encrypt a PAN for the local direct-card research rail |
| `GET` | `/api/v1/payment-methods/wallet-config` | User | List supported wallet connectors and Base networks |
| `POST` | `/api/v1/payment-methods/wallet/challenge` | User | Create a short-lived, one-use MetaMask ownership challenge |
| `POST` | `/api/v1/payment-methods/wallet` | User | Verify the challenge signature and enroll the wallet address |
| `GET` | `/api/v1/payment-methods` | User | List owned card and wallet methods as a discriminated union |
| `DELETE` | `/api/v1/payment-methods/{payment_method_id}` | User | Disable the method and remove current agent assignments |

The normal create route accepts an opaque `provider_payment_method_id`, never a
PAN or CVC. The
prototype fails closed to `provider=prototype-vault` with a `pm_...` reference
for legacy and development-only Stripe-hosted test flows, or
`provider=stripe_issuing` with an `ic_...` reference for configured-merchant
managed checkout. Common card fields are `display_name`,
`provider`, `card_brand`, `card_last4`, `expiry_month`, and `expiry_year`.
Every response has `kind`. A `kind=card` response contains the safe card and
billing fields above. A `kind=wallet` response instead contains `provider`,
checksummed `address`, CAIP-2 `network`, numeric `chain_id`, and `is_testnet`;
it has no null-filled card fields.
`wallet-config` also returns `x402_enabled` per network, allowing the UI to show
Base mainnet support without enabling it implicitly; Base Sepolia is the first
development option.

The separate direct-card route is disabled by default and unavailable outside
`development` or `test`. Its body contains `display_name`, `card_number`,
`expiry_month`, `expiry_year`, and `billing_details`; there is no CVC field. The
API normalizes spaces/hyphens, requires a 12–19 digit Luhn-valid number and a
non-expired date, derives best-effort brand/last four, and creates
`provider=local_direct_card` with an opaque `ldc_...` reference. The PAN is
Fernet-encrypted in a one-to-one, owner-scoped credential row. Its response is
the ordinary safe `PaymentMethodRead`; an unfamiliar IIN is labeled `unknown`
rather than rejected, and PAN/ciphertext is never serialized.

`billing_details` is a discriminated union.

Personal example:

```json
{
  "display_name": "Personal Visa",
  "provider": "prototype-vault",
  "provider_payment_method_id": "pm_sandbox_card123",
  "card_brand": "visa",
  "card_last4": "4242",
  "expiry_month": 12,
  "expiry_year": 2030,
  "billing_details": {
    "type": "personal",
    "full_name": "Alex Example",
    "email": "alex@example.test",
    "phone": null,
    "address": {
      "line1": "1 Example Street",
      "line2": null,
      "city": "Madrid",
      "region": "Madrid",
      "postal_code": "28001",
      "country": "ES"
    }
  }
}
```

Business details replace `full_name` with `legal_name`, `vat_number`, optional `registration_number`, and `contact_name`; contact email/phone and address remain present.

The normal create endpoint accepts safe display metadata without contacting a provider.
For managed Stripe Issuing checkout, the worker retrieves the virtual card and
requires its brand/last-four/expiry to match plus provider-owned
`agpay_owner_id` metadata to match the execution owner before using it. Legacy
references remain presentation/test data. Provider-hosted onboarding is still
required before production; local encrypted PAN storage is a research-only
exception, not production onboarding.

Wallet enrollment starts with:

```json
{
  "provider": "metamask",
  "address": "0x1111111111111111111111111111111111111111",
  "network": "eip155:84532"
}
```

The challenge response contains `challenge_id`, a human-readable `message`, and
`expires_at`. MetaMask signs that message. The create call then sends
`challenge_id`, the `0x`-prefixed signature, and `display_name`. FastAPI
recovers the signer, verifies owner/address/network binding, consumes the
challenge once, and returns `kind=wallet`. Neither endpoint accepts a private
key, and the signature is not a reusable payment authorization.

## Agent/payment-method assignments

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `PUT` | `/api/v1/agents/{agent_id}/payment-methods/{payment_method_id}` | User | Idempotently assign an active owned method to an owned agent |
| `GET` | `/api/v1/agents/{agent_id}/payment-methods` | User | List methods assigned to the agent |
| `DELETE` | `/api/v1/agents/{agent_id}/payment-methods/{payment_method_id}` | User | Remove the assignment |

One method may be assigned to multiple agents and one agent may have multiple methods. The backend verifies common ownership for both resources.

## Reusable payment rule sets

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/v1/payment-rule-sets` | User | List owner-scoped rule sets and their assigned agent IDs |
| `POST` | `/api/v1/payment-rule-sets` | User | Create a named rule set and assign owned agents |
| `PATCH` | `/api/v1/payment-rule-sets/{rule_set_id}` | User | Update a rule set and replace its owned-agent assignments |

An agent with no assigned rule set uses the safe `always` behavior. Modes are:

| `mode` | Requires human review when… |
| --- | --- |
| `always` | Every cart item is proposed. |
| `subscriptions_only` | `billing_period` is monthly or yearly. |
| `above_amount` | `unit_price × quantity` is strictly greater than the configured threshold. |
| `subscriptions_or_above_amount` | The item is recurring or its total is strictly greater than the threshold. |
| `never` | Never because of the policy alone. |

The table applies to managed and unmanaged proposals. A managed proposal that
qualifies for automatic approval is queued only when a compatible active method
is assigned and all managed-checkout safety checks pass; otherwise it remains
proposed for human review.

An amount equal to the threshold is eligible for automatic approval. Both `threshold_amount` and `threshold_currency` are required for the two amount modes and prohibited for the other modes. The amount is non-negative with at most two decimal places; currency is an uppercase three-letter code. If proposal currency differs from threshold currency, evaluation fails safe and requires review rather than converting money.

Example threshold update:

```json
{
  "mode": "subscriptions_or_above_amount",
  "threshold_amount": "20.00",
  "threshold_currency": "USD"
}
```

For `always`, `subscriptions_only`, or `never`, send both threshold fields as `null` or omit them. Policy updates affect proposals created after the update; they do not reclassify existing cart items. A policy affects only the `proposed` versus `approved` control-plane transition. It does not charge a card, create a provider authorization, or give the agent raw credentials. In particular, `never` is not an unlimited real issuer permission. A policy-eligible managed request is queued only when the server can select an active assigned compatible payment method and all normal queue checks pass; otherwise it remains `proposed` for the human approval endpoint.

## Agent cart API

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/v1/agent/cart-items` | Agent | Propose an item, purchase credential, and an explicit managed-checkout specification when payment execution is intended |
| `GET` | `/api/v1/agent/cart-items` | Agent | List the authenticated agent's own items; optional `status` query |
| `GET` | `/api/v1/agent/cart-items/{cart_item_id}` | Agent | Read one owned proposal and sanitized execution state |
| `GET` | `/api/v1/agent/checkout-events` | Agent | Read durable terminal checkout events after an integer cursor |
| `POST` | `/api/v1/agent/cart-items/{cart_item_id}/purchase` | Agent | Record a legacy external/sandbox result only when no managed execution exists |
| `POST` | `/api/v1/agent/x402-payment-requests` | Agent | Discover and propose one supported x402 v2 paid HTTPS resource |
| `GET` | `/api/v1/agent/cart-items/{cart_item_id}/x402/result` | Agent | Read the bounded paid body after the originating request succeeds |

The backend derives `agent_id` and owner from the agent token. A proposal includes the product facts, the agent's reason, recurrence, and the merchant account the human can later use:

```json
{
  "title": "Noise-cancelling headphones",
  "description": "Black, over-ear model selected from the approved shortlist.",
  "product_url": "https://merchant.example/products/headphones",
  "merchant": "Example Merchant",
  "reason": "Best match under the user's stated travel budget.",
  "quantity": 1,
  "unit_price": "199.00",
  "currency": "EUR",
  "billing_period": null,
  "account": {
    "email": "alex+merchant@example.test",
    "password": "a-unique-merchant-password",
    "login_url": "https://merchant.example/login"
  },
  "checkout": {
    "adapter": "example_merchant",
    "checkout_url": "https://merchant.example/checkout/cart-123"
  }
}
```

`billing_period` is `monthly`, `yearly`, or `null`. The merchant password is
encrypted at rest and never returned in normal cart or purchase responses.
Managed checkout currently requires `billing_period=null`; recurring proposals
remain eligible only for the legacy sandbox/external completion path until an
adapter can verify renewal amount and interval.

For OpenClaw, the `agpay_request_purchase` tool call itself must include both
`checkout_adapter` and `checkout_url` whenever managed execution is intended.
The plugin and playground do not infer, inject, or merge a configured checkout
pair after the call. For the built-in hosted proof, those arguments must be
`stripe-hosted` and the complete offer-specific
`https://checkout.stripe.com/c/pay/cs_test_...#...` URL, including its
fragment.

For `local_direct_card`, the managed adapter must be explicitly configured with
`checkout_mode=direct`, `payment_form_strategy=browserbase_ai`, exact allowed
origins, operator-owned product/quantity/total/result selectors, and an order
reference selector. It must omit payment and submit selectors. Before loading
PAN or CVC, the worker lets Stagehand observe the empty form, validates each
returned control against the current allowed DOM/origin, and persists the safe
resolved selector map on the execution. Stagehand never receives field values
and never acts. Fixed native JavaScript/Playwright code performs all fills and
the final click. A visible merchant result and order reference are not issuer
authorization or settlement proof.

On creation, FastAPI evaluates the owner-configured policy against total amount,
currency, and recurrence. An eligible legacy proposal can return `approved`
with a server-selected active assigned card. An eligible proposal containing
`checkout` can also return `approved` with a queued execution when a compatible
assigned card and every managed-checkout safety check are available; otherwise
it remains `proposed` for human selection and approval.

The x402 request body is intentionally narrower than a merchant cart proposal:

```json
{
  "resource_url": "https://api.example.test/paid-report",
  "reason": "Retrieve the report requested by the owner.",
  "merchant": "Example API"
}
```

FastAPI makes a guarded, unpaid `GET` and requires a valid x402 v2
`PAYMENT-REQUIRED` envelope with an allowlisted `exact` EVM option. It freezes
the resource URL and selected requirement, converts the configured stable-token
amount into the cart's display amount, and creates no purchase credential. The
ordinary payment policy is then evaluated: a request that needs review remains
`proposed`; an eligible request with an active assigned wallet on the exact
network becomes `approved` with an `awaiting_signature` execution. Submitted URL credentials,
fragments, non-HTTPS or private destinations, unsafe redirects, unsupported
networks/assets/methods, malformed responses, and oversized data are rejected.

The result endpoint is scoped to the authenticated originating agent. Before an
x402 request has an approved execution it returns `409`. After approval it
returns `200` with `cart_item_id`, current status, optional transaction
reference, network, and asset, including while the execution is
`awaiting_signature`, `authorized`, `submitted`, `failed`, or
`outcome_unknown`. MIME type, base64 `body`, and
`body_encoding="base64"` are present only after `succeeded`; earlier or failed
states contain no paid body. It never returns `PAYMENT-SIGNATURE`, the MetaMask
signature, the wallet address, or a server credential. The OpenClaw tool first
checks for `succeeded`, then decodes the body only within its own bounded result.

At the FastAPI endpoint, omitting the managed pair creates a legacy item, even
if the human later clicks **Approve**. The narrower OpenClaw tool rejects such
an omission before making that API call. Approval of a legacy item can select a
card and change the item to `approved`, but it creates no `CheckoutExecution`,
queues no worker job, and charges nothing. The separately gated legacy
completion endpoint only records an external/sandbox result; it does not
process a card. Cart items have no endpoint for adding checkout fields later,
so an existing legacy proposal or approval cannot be upgraded in place. The
agent must submit a new proposal containing the explicit checkout pair.

`checkout` is optional and both fields are required together. It cannot be
combined with a non-null `billing_period`. The adapter key
must exist in operator-owned platform configuration and the checkout URL origin
must be one of its exact HTTPS origins. The amount must also map exactly to the
minor-unit exponent of a currency in the worker's explicit Stripe presentment
set. The configured merchant total element must show that explicit ISO code;
bare currency symbols are not accepted. When the human approves an item with
this complete managed specification, FastAPI creates one `queued` execution in
the same transaction. The cart response includes a sanitized `execution` summary with
status, approved amount/currency, attempt count, safe error code/message, and
timestamps. Human cart responses additionally include ordered
`status_history` entries (`status`, `attempt_count`, safe error code/message,
and `occurred_at`) plus the safe merchant order reference and Browserbase
session ID needed for operator inspection. Agent cart responses omit that
history and those human-only fields. Neither response contains a provider card
reference, Browserbase connect URL, card data, or provider secret.

When the development-only built-in adapter is enabled, its key is
`stripe-hosted`. Its request URL must be the exact offer-specific full Stripe
test Checkout Session URL, for example
`https://checkout.stripe.com/c/pay/cs_test_...#...`; the fragment is part of
the frozen target, and `https://checkout.stripe.com/` alone is rejected as
non-executable. The API freezes the agent-supplied product facts and requires
human approval. The worker opens that existing session rather than creating or
replacing it, and it needs no Stripe credential. One fixed URL represents only
one fixed offer. The original `product_url` is retained on the proposal but is
not treated as a cart/order integration with that merchant.

After submission, the worker accepts success only from the allowlisted
`letyouragentspay.com` origin when the visible
`#agpay-payment-verification[data-agpay-payment-status="verified"]` contract
reports the same `cs_test_...` session/order reference. That contract exposes
the checked offer, amount, and currency as data attributes and is rendered only
after the landing server verifies all of those facts with its own Stripe test
credential; arbitrary page text or a redirect alone cannot create a purchase.
If that verified success contract does not appear after submission, the fixed
hosted rail records `outcome_unknown`; it does not infer `payment_declined` or
`action_required` from the Stripe page and does not retry.

An authenticated owner can reconcile that development-only hosted outcome
without resubmitting payment:

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/v1/cart-items/{cart_item_id}/checkout/reconcile` | User | Verify and record an existing paid `stripe-hosted` sandbox checkout |

The request has no payment facts or card data in its body. FastAPI derives the
frozen `cs_test_...` reference and sends it only to the pinned
`letyouragentspay.com` verification endpoint. Success requires exact
session/order reference, canonical offer name, minor-unit amount, and currency
matching. The database transition is idempotent and owner scoped: it creates
one purchase, changes the cart/execution to purchased/succeeded, appends a
human status transition and a second durable agent event, and thereby releases
the quarantined test method. A missing item returns `404`; ineligible or
unverified state returns `409`; unavailable trusted verification returns `503`.
No path from this endpoint invokes the worker, Browserbase, or card submission.

Successful human purchase responses can include a sanitized
`merchant_order_reference` for reconciliation. The agent checkout-event feed
does not include it, an issuer reference, or any browser identifier.

For a managed item, only the trusted worker can create the purchase. The legacy
completion endpoint returns `409` if an execution exists. For an unmanaged
item, completion is still accepted only for the originating agent, only from
`approved`, and only when the payment method remains active and assigned. Its
submitted amount and currency must exactly match the proposal.

Completion body:

```json
{
  "amount": "199.00",
  "currency": "EUR",
  "provider_reference": "sandbox-order-123",
  "receipt_url": "https://merchant.example/orders/123",
  "next_billing_at": null
}
```

This legacy endpoint records a result; it does not charge a card. Managed
checkout instead uses the dedicated Browserbase/Stripe Issuing worker described
in [Managed checkout](./managed-checkout.md).

The checkout-event endpoint accepts `after_cursor` (default `0`) and `limit`
(`1` to `500`). It returns ordered, agent-scoped terminal events plus
`next_cursor`. Event fields are limited to an event ID, request ID, status,
optional purchase ID, amount, currency, fixed error code, and occurrence time.

## Human cart API

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/v1/cart-items` | User | List owned cart items; optional `status` query |
| `GET` | `/api/v1/cart-items/{cart_item_id}` | User | Inspect one owned item |
| `POST` | `/api/v1/cart-items/{cart_item_id}/approve` | User | Approve a proposed item with an assigned payment method |
| `POST` | `/api/v1/cart-items/{cart_item_id}/cancel` | User | Cancel a proposed item |
| `POST` | `/api/v1/cart-items/{cart_item_id}/credential/reveal` | User + current password | Reveal the merchant email/password and login URL |
| `GET` | `/api/v1/cart-items/{cart_item_id}/x402/signing-request` | User | Read the frozen requirement and selected wallet after approval |
| `POST` | `/api/v1/cart-items/{cart_item_id}/x402/authorize` | User | Validate a MetaMask payment payload and submit the paid request once |

Approve body:

```json
{
  "payment_method_id": "f233b42a-f735-4d85-9479-746f9f70571e",
  "note": "Approved for the quoted price."
}
```

When the selected method has `provider=local_direct_card`, the same body must
also include a three- or four-digit `cvc`. CVC is rejected for every other
provider. FastAPI transfers the accepted value through the authenticated
worker-owned Unix socket; it is held only in the worker's in-memory, short-TTL,
one-shot broker and is bound to the execution, owner, and payment method. It is
never written to PostgreSQL, Redis, a file, an event, or a selector map. Worker
restart or expiry makes it unavailable. Local direct methods are excluded from
automatic selection, so this approval is always a human action.

For an x402 item, approval accepts the same `payment_method_id` and optional
note but requires a `kind=wallet` method assigned to the agent on the frozen
network. It creates the execution in `awaiting_signature`; CVC is prohibited.
The signing-request response contains the original normalized
`payment_required` object and safe selected `wallet` metadata. The browser
builds the x402 v2 exact-EVM payload, switches MetaMask to the required chain,
and signs it; Permit2 requirements may first require a disclosed bounded token
allowance transaction.

Authorization body:

```json
{
  "payment_payload": {
    "x402Version": 2,
    "resource": {"url": "https://api.example.test/paid-report"},
    "accepted": {"scheme": "exact", "network": "eip155:84532"},
    "payload": {"authorization": {}, "signature": "0x..."}
  }
}
```

The shown nested fields are illustrative; the server validates the complete
current x402 envelope against the frozen requirement rather than trusting
browser-provided payment facts. It recovers the signer, prevents replay and
concurrent submission, records `authorized` then the durable `submitted`
boundary, and performs exactly one paid `GET`. A verified result becomes
`succeeded`; a definite failure becomes `failed`; ambiguity after submission
becomes `outcome_unknown`. The payload is never exposed through cart reads or
to the agent.

Human cart reads include the frozen x402 metadata. Their
`x402.transaction` field is `null` unless the execution is terminal and the
stored receipt transaction is a normalized hash bound to the frozen network,
payer, and optional amount. Authenticated human and agent read endpoints also
close an overdue `submitted` execution as `outcome_unknown` after the HTTP
timeout recorded at authorization plus `X402_RECONCILIATION_GRACE_SECONDS`.
This reconciliation writes one terminal event and never repeats the paid
request.

Cancel accepts an optional `note`. Only `proposed` items can currently be
manually approved or cancelled. Policy-approved items may be legacy, managed
card checkout, or x402; they appear in the web Approved queue but cannot be
cancelled through the current state machine. Credential reveal requires the platform user's current
password in the body and should be treated as highly sensitive; the response
must not be cached or logged.

The cart decision lifecycle remains:

```text
proposed -> approved -> purchased
    |
    +-----> cancelled

eligible policy + compatible active assignment -> approved -> execution or legacy completion
```

For items with `checkout`, approval additionally creates:

```text
queued -> running -> succeeded
                  -> failed
                  -> action_required
                  -> outcome_unknown
outcome_unknown -> succeeded  (verified hosted-sandbox reconciliation only)
```

For x402 items, approval and authorization create:

```text
awaiting_signature -> authorized -> submitted -> succeeded
                                             -> failed
                                             -> outcome_unknown
```

Only `succeeded` transitions the cart item to `purchased`. The other terminal
execution states retain the approved cart record for inspection and
reconciliation; there is no automatic retry from `outcome_unknown`.

For local direct checkout, a configured decline or action-required marker can
produce the corresponding terminal state. Success requires both the configured
merchant success marker and order reference. Any error or ambiguity after the
pre-fill `submitted_at` boundary becomes `outcome_unknown` and is never
automatically resubmitted. Even `succeeded` records only merchant-observed
research evidence, not a matched issuer authorization.

## Purchases and subscriptions

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/v1/purchases` | User | List the user's successful purchase records |
| `GET` | `/api/v1/purchases/{purchase_id}` | User | Read one owned purchase and source-item snapshot |
| `GET` | `/api/v1/subscriptions` | User | List recurring commitments |
| `PATCH` | `/api/v1/subscriptions/{subscription_id}` | User | Update known status and next billing time |

Subscription status is `active`, `paused`, or `cancelled`; period is `monthly` or `yearly`. Updating this record tracks local knowledge only—it does not claim to cancel or modify a subscription at the merchant.

Purchase status values are `completed`, `failed`, and `refunded`, although both
the worker and legacy completion path currently create only verified/completed
purchase rows. Failed and ambiguous managed attempts live on the execution and
event records; refund processing is not implemented.

## Health

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/health/live` | None | Process liveness |
| `GET` | `/health/ready` | None | PostgreSQL and Redis readiness |

Health responses contain only a simple message.

## Known contract gaps before production payments

- Persistent request-wide idempotency keys and request fingerprinting.
- Explicit approval expiry and an all-in ceiling/quote for tax and shipping,
  rather than the current exact proposal-only approval.
- One-execution virtual cards or issuer-enforced authorization bounds; a review
  threshold is not a real spend limit.
- Signed/proof-of-possession pairing and agent credential rotation.
- Provider-hosted card onboarding/metadata verification, signed webhooks, and
  general production reconciliation. The implemented owner action is narrowly
  limited to the pinned Stripe-hosted sandbox proof.
- Production treatment of the local direct-card research rail. Its encrypted
  PAN store, approval-time in-memory CVC broker, and observe-only AI form mapper
  are development/test-only and do not provide issuer reconciliation or
  universal merchant support.
- A general durable outbox and audit log. Checkout terminal events are durable,
  while Redis publication and other business events remain best effort.
- More reviewed merchant adapters; the implemented executor rejects arbitrary
  merchants and interactive challenges.
- Delegated/smart-account wallet authority for unattended payments. The
  implemented MetaMask connector requires one explicit signature per x402
  payment.
- Facilitator/chain reconciliation and durable payment-identifier workflows for
  x402 `outcome_unknown` results; the current safety behavior is no retry.
- Cursor pagination and bounded page sizes.
- Refresh-session management, logout, recovery, and step-up token semantics.
- Request-wide safe error envelope and correlation ID.

These are architecture roadmap items, not optional polish for production financial activity.
