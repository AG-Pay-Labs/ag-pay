# Managed checkout

## What is implemented

Managed checkout is an opt-in, post-approval execution path. An agent still
researches a product and submits a cart item. When that item includes a
server-configured checkout adapter and an HTTPS checkout URL, approval and job
creation happen in one PostgreSQL transaction.

For OpenClaw, opt-in happens on each `agpay_request_purchase` tool call: the
call must explicitly include both `checkout_adapter` and `checkout_url`. The
plugin and playground do not configure, infer, or inject a default pair. The
OpenClaw tool rejects a missing or partial pair before contacting AG Pay.
Legacy approval-only items can still exist from earlier plugin versions or
direct API clients. Clicking **Approve** on one selects a method and records the
decision but does not create a checkout execution, wake the worker, or process
payment. Because the proposal contract is immutable, an existing legacy
proposal or approval cannot be upgraded; OpenClaw must submit a new managed
proposal.

Four deliberately bounded provider/fixture paths are implemented:

- the configured-merchant rail retrieves a tenant-bound Stripe Issuing virtual
  card and submits it through an operator-reviewed merchant adapter; and
- the development-only `stripe-hosted` proof opens an exact, offer-specific
  Stripe **test-mode** Checkout Session URL supplied with the proposal, then
  has Browserbase fill Stripe's hosted page with a selected built-in test
  fixture and follow its redirect to an allowlisted verification page; or
- the development/test-only Link path can use a US owner's
  `stripe_link`/`csmrpd_...` reference with either a configured direct adapter
  or the built-in hosted proof: it creates a test-mode Link SpendRequest, waits
  for a separate Link approval, and retrieves a one-time test credential
  through an owner-scoped Link CLI session; or
- the disabled-by-default `local_direct_card` research rail stores a PAN only
  as owner-scoped Fernet ciphertext and accepts CVC only with human approval of
  one managed execution. It is available only in `development` or `test` and
  only through an explicit operator-configured `direct` adapter.

The hosted proof is the recommended end-to-end demo because Stripe and the
verification landing page are publicly reachable from Browserbase. The
`letyouragentspay.com` landing server owns the Stripe test secret, retrieves the
redirected session server-side, and renders a success marker only when that
session is complete, paid, and matches the selected offer's amount and
currency. The worker has no Stripe credential on this path and does not create
or poll a session. The supplied `product_url` remains evidence for the
proposal; the proof does not add an item to that source merchant's cart, create
an order there, or claim arbitrary-site purchasing.

For the configured-merchant rail, a separate worker:

1. locks and leases the queued execution, then takes a PostgreSQL advisory lock
   for the selected Issuing card so two workers cannot correlate concurrent
   same-card authorizations to the wrong order;
2. revalidates the agent, card assignment, cart state, exact amount, currency,
   adapter snapshot, and the single checkout origin frozen by human approval;
3. opens a Browserbase session with recording, session logging, and CAPTCHA
   solving disabled for configured-merchant/Issuing sessions;
4. verifies the merchant's displayed product title, quantity, and total before
   retrieving card data and again immediately before submission;
5. retrieves an active Stripe Issuing virtual card directly in worker memory;
6. retrieves the card, persists the irreversible boundary immediately before
   the first secret field is filled, then fills bound operator-owned
   Playwright elements and performs the final submit;
7. verifies both a merchant success state and one matching, newly observed
   Stripe Issuing authorization; when Stripe supplies merchant-presentment
   fields, their amount and currency—not a converted cardholder amount—must
   match the approval exactly; and
8. atomically creates the purchase, marks the cart item purchased, and appends
   a sanitized checkout event. A bounded merchant order reference is retained
   for the human reconciliation view but is not included in agent events.

The OpenClaw plugin polls the agent-scoped durable event feed. It persists the
purchase-request-to-session mapping locally, injects a fixed safe outcome into
the originating session, and requests an event heartbeat. Browserbase IDs,
provider references, raw errors, merchant HTML, and card data are not sent to
OpenClaw.

For `local_direct_card`, the worker uses a fresh Browserbase session with
recording and session logging disabled. Before PAN or CVC is loaded, Stagehand
uses `observe` only to map the empty card, requested billing, and final-submit
controls. It never acts on the page and never receives a card value. The worker
validates each proposed control against the approved origins and current DOM,
then freezes the resolved map on `CheckoutExecution`. Native JavaScript input
setters with `input`/`change` events and deterministic Playwright operations
perform every fill and click. Product, quantity, and exact total checks remain
operator-owned adapter selectors rather than model discoveries.

The human supplies CVC only in the direct-card approval body. FastAPI hands it
to the worker's authenticated private Unix-socket broker, which holds it in
worker-owned memory under a short TTL until a one-time, tenant/method-bound
take. CVC is never written to PostgreSQL, Redis, a file, logs, events, or the
resolved selector map; worker restart loses it. PAN is decrypted only in the
worker immediately before deterministic fill. A direct success requires the
configured visible merchant success marker and a bounded merchant order
reference. Those observations can support the local AG Pay purchase record,
but are not issuer authorization, settlement, or clearing evidence.

For `stripe-hosted`, the proposal must already contain the full
`https://checkout.stripe.com/c/pay/cs_test_...#...` URL for the selected offer;
the fragment must be preserved. Human approval freezes that URL and its
session ID. The worker validates Stripe's displayed offer facts, submits once,
and accepts success only on the exact allowlisted landing origin when a visible
`#agpay-payment-verification[data-agpay-payment-status="verified"]` receipt
reports the same session/order reference. The landing server renders that
receipt only after checking the session's offer, amount, currency, complete
state, and paid state, and exposes those checked values as data attributes.
Arbitrary page text or an unverified redirect is never terminal authority. With
a Link method, the worker first creates a separately approved, test-mode
SpendRequest from the same frozen facts; Link
approval releases the test credential but does not establish merchant success.
A verified payment becomes `succeeded` and creates the AG Pay purchase record;
a definite error before submission may become `failed`. Once submission may
have occurred, the verified success receipt is the only authoritative terminal
result for this fixed-URL rail. A decline, challenge, timeout, or any other
non-success state becomes `outcome_unknown` for manual reconciliation and is
never retried automatically.

This is deliberately not a universal arbitrary-site buyer. Only explicit
adapter keys and origins configured by the platform operator are eligible.
Unknown adapters, private hosts, changed merchant origins, unlisted frames, ambiguous
forms, total drift, unsupported providers, CAPTCHA, and 3-D Secure or other
interactive challenges fail closed. Managed proposals also reject currency
codes outside the worker's explicit Stripe presentment set and amounts that
cannot be represented in that currency's minor-unit exponent.

An adapter may list resource and payment-frame origins, but the top-level
merchant, line-item checks, submit control, success marker, and receipt remain
bound to the one origin captured from the approved checkout URL. Another origin
in the adapter cannot replace that merchant during execution.

For this test-mode increment, an enabled adapter must target a catalog where
the normalized displayed title uniquely identifies the approved item/variant.
The worker also checks quantity and exact total twice, but it does not yet bind
an immutable merchant SKU or variant ID from `product_url` to the checkout line
item. Do not enable real-money merchants with ambiguous same-title variants.

The implemented managed path is one-time purchase only. A proposal with
`billing_period=monthly|yearly` is rejected from managed queueing because the
worker cannot yet prove the merchant's renewal amount and interval. Recurring
proposals can still use the legacy sandbox/external completion path.

Managed checkout follows the agent's payment policy. When the policy permits
automatic approval, the backend selects a compatible active method assigned to
the agent and creates the durable execution in the same transaction. If no
compatible method is available or any queue safety check fails, the item stays
`proposed` for human review. Policies therefore grant automatic execution only
within their configured scope; adapter, origin, amount, assignment, card-state,
and reconciliation checks still fail closed.

## State and retry contract

`CheckoutExecution` is the PostgreSQL source of truth:

```text
queued -> running -> succeeded
                  -> failed
                  -> action_required
                  -> outcome_unknown
outcome_unknown -> succeeded  (verified hosted-sandbox reconciliation only)
```

The worker may retry a safe, retryable error only before `submitted_at` is
persisted. Card-field scripts may tokenize or submit on input/change, so this
boundary is recorded before the first PAN/CVC fill—not merely before the final
button click. After that, a crash, timeout, disconnected browser, fill error, or
unverifiable provider result becomes `outcome_unknown`. It is never
automatically submitted again. This is the central double-charge safeguard.

An `action_required` or `outcome_unknown` execution also quarantines its
selected payment method from later managed jobs. A job that was already queued
with that method stops before card disclosure. For the built-in
`stripe-hosted` sandbox adapter only, the authenticated owner can choose
**Reconcile payment**. FastAPI sends the frozen `cs_test_...` identifier to the
pinned landing verification endpoint, then requires the exact session/order
reference, canonical offer name, amount, and currency. A match transactionally
creates the missing purchase, appends a success transition and a new agent
event, and releases the method. It never opens Browserbase, retrieves card
data, or resubmits checkout. Missing or conflicting proof leaves the execution
and quarantine unchanged. Other adapters and `action_required` still require a
separate operator/provider runbook.

`CheckoutEvent` is the durable, agent-scoped terminal outcome feed. Redis
publication is only a best-effort wake/observability aid and is not required for
recovery.

`CheckoutStatusTransition` is the separate durable human lifecycle history.
It records initial queueing, every worker claim, safe pre-submit requeue, and
the terminal outcome in the same transactions as the corresponding execution
state changes. This history is shown in AG Pay but is not sent to OpenClaw.

## Credential boundary

- Normal payment-method creation stores only an opaque provider reference and
  safe display metadata. It accepts `stripe_issuing`/`ic_...`,
  development-only `stripe_link`/`csmrpd_...`, and legacy test-only
  `prototype-vault`/`pm_...` references, and rejects PAN/CVC-shaped input.
- The separate `POST /api/v1/payment-methods/direct-card` endpoint is the only
  PAN intake. When the feature and environment gates allow it, the API derives
  best-effort brand/last-four metadata (allowing `unknown` brand), stores an
  opaque `ldc_...` payment-method
  reference, and writes the PAN only as Fernet ciphertext in a one-to-one,
  owner-scoped credential row. No response, event, or log contains that PAN.
- Direct-card enrollment rejects CVC. The approval endpoint accepts a three- or
  four-digit CVC only when the selected method is `local_direct_card`, and
  rejects it for every other provider. After the request-to-worker handoff it
  exists only in the worker's in-memory, TTL-bound, one-shot broker. Redis
  persistence is explicitly not used for this secret.
- The worker accepts the card only when provider-owned Stripe metadata binds
  `agpay_owner_id` to the execution's tenant. A tenant-supplied card reference
  cannot establish or override that binding.
- `STRIPE_SECRET_KEY` and Browserbase credentials belong only to the checkout
  worker environment. The web-facing API settings do not consume them. Do not
  put them in the OpenClaw playground, plugin configuration, Compose file,
  repository, or chat.
- The worker expands the virtual card number and CVC only immediately before
  deterministic form filling. No model or Stagehand call receives them.
- The local direct worker similarly decrypts PAN and takes CVC only after
  selector observation and validation. The selected model sees an empty form,
  never a credential; fixed JavaScript/Playwright code owns all value setting
  and submission.
- On the hosted development rail, the database stores only one of the safe
  `pm_stripe_demo_*` references or an opaque `csmrpd_...` Link reference. The
  corresponding public Stripe or Link test value is materialized only inside
  the trusted worker for form fill; it is not an API, web, OpenClaw, database,
  or telemetry field.
- Link CLI authentication is selected from a worker-only directory by the
  execution's immutable owner ID. One owner's auth file is never a fallback for
  another owner. The pinned CLI writes the one-time credential to a private
  file for direct worker consumption instead of stdout; the worker removes the
  file after reading it and never logs its contents.
- Configured-merchant and Issuing payment sessions use `recordSession=false`,
  `logSession=false`, `solveCaptchas=false`, no persistent Browserbase context,
  and an origin allowlist. The built-in development-only `stripe-hosted` rail
  hardcodes `recordSession=true` and `logSession=true` so operators can replay
  checkouts that use only public Stripe test-card fixtures. Browserbase's domain
  control is defense in depth; the worker also validates every top-level page
  and frame before filling or submitting.
- The Browserbase account, worker process, provider account, and operational
  access are still in the card-data trust boundary. PCI, legal, provider, and
  incident-response review remain production launch requirements. The local
  direct rail is a research fixture, not provider-hosted onboarding or a
  production card vault.

## Local configuration

Managed checkout is off by default. For local development only, the API and
worker commands can read the same untracked `dev/ag-pay-platform/.env`; this is
a convenience and gives both OS processes access to the same file. The API
settings object ignores provider-secret fields, but an API compromise with
filesystem access could still read that shared file. In every deployed
environment, inject provider credentials only into the worker process from a
secret manager and do not mount its secret source into the API container. The
checked-in `.env.example` contains names and safe placeholders only.

```dotenv
CHECKOUT_ENABLED=true
BROWSERBASE_API_KEY=bb_live_or_test_value
BROWSERBASE_PROJECT_ID=your_project_id
BROWSERBASE_REGION=eu-central-1
STRIPE_SECRET_KEY=sk_test_value
CHECKOUT_WORKER_POLL_SECONDS=1
CHECKOUT_LEASE_SECONDS=120
CHECKOUT_MAX_ATTEMPTS=3
CHECKOUT_RESULT_TIMEOUT_SECONDS=60
CHECKOUT_AUTHORIZATION_TIMEOUT_SECONDS=30
CHECKOUT_AUTHORIZATION_POLL_SECONDS=1
CHECKOUT_ADAPTERS={"sandbox_store":{"allowed_origins":["https://checkout.example.test"],"payment_origins":["https://checkout.example.test"],"product_title_selector":"[data-test=product-title]","quantity_selector":"[data-test=quantity]","total_selector":"[data-test=total]","card_number_selector":"[data-test=card-number]","expiry_selector":"[data-test=expiry]","cvc_selector":"[data-test=cvc]","submit_selector":"[data-test=submit]","success_selector":"[data-test=success]","action_required_selector":"[data-test=action-required]","order_reference_selector":"[data-test=order-id]","receipt_url_selector":"[data-test=receipt]"}}
```

The example origin is illustrative and must be replaced with a public HTTPS
sandbox merchant controlled or explicitly trusted by the operator. Browserbase
cannot reach a normal `localhost` fixture. Selectors are CSS selectors owned by
the platform configuration for configured/Issuing adapters. The local direct
strategy is the narrow exception: AI may propose payment/billing/submit
selectors through observe-only analysis before secrets are loaded, but the
worker validates and freezes them before deterministic code uses them.
The element matched by `total_selector` must display the approved three-letter
ISO currency code next to the total; ambiguous symbols such as `$` or `¥` alone
are rejected.
For hosted payment fields, list the payment iframe's exact HTTPS origin in
`payment_origins` while keeping the merchant origin in `allowed_origins`.
If the checkout needs a separate CDN or API, add each reviewed exact HTTPS
origin to `resource_origins`; wildcards are not supported. JavaScript origins
enter the card-data trust boundary, so include only resources required by the
specific adapter. Service workers and all WebSocket connections remain blocked.

Run migrations before starting the worker:

```bash
cd dev/ag-pay-platform
make api-install
make api-migrate
make checkout-worker
```

Worker startup fails closed when checkout is disabled or credentials required
by an enabled rail are missing. The development-only fixed-URL
`stripe-hosted` rail requires Browserbase credentials but deliberately does not
require `STRIPE_DEMO_SECRET_KEY`; the landing server, not this worker, owns the
Stripe test credential used to verify the redirect. The configured-merchant
Issuing rail still requires its own `STRIPE_SECRET_KEY`. Invalid or absent
adapter configuration prevents a new managed request from being approved; an
already frozen valid execution can still be recovered by the worker.

The local direct rail additionally requires `LOCAL_DIRECT_CARD_ENABLED=true`,
a dedicated Fernet `DIRECT_CARD_ENCRYPTION_KEY`, a separate random
`LOCAL_DIRECT_CARD_BROKER_TOKEN`, an absolute socket path such as
`/tmp/agpay-direct-card/cvc.sock`, and a configured form-analysis model. The
worker owns the socket and requires its parent directory to be private to the
worker user (0700-style) and the socket itself to be private (0600-style).
Start the worker before approving a direct-card proposal. Never put the socket
under a shared or group-writable directory, reuse another application key, or
persist CVC in Redis as a substitute for the broker.

The optional Stripe Link proof has additional worker-only settings and setup.
It fails startup outside `development`/`test` or without Link test mode, and
uses a separately authenticated owner file for each platform owner. Follow
[Stripe Link agent payments](./stripe-link-agent-payments.md) for the pinned CLI
version, exact environment, authentication, and end-to-end procedure.

## Automated verification

The automated suite uses fake browser and issuer boundaries; it never opens a
Browserbase session and never creates a charge:

```bash
cd dev/ag-pay-platform
make lint
make test
make web-build

cd ../ag-plugin-openclaw
make check
make pack-check

cd ../ag-openclaw-playground
make check
make smoke
```

These checks cover transactional queueing, tenant and assignment revalidation,
single-worker claiming, per-card serialization, pre-submit retry, post-submit
ambiguity, exact product, quantity, total, and origin checks, disabled
Browserbase recording/logging, new-authorization correlation, safe event
serialization, OpenClaw session routing, restart recovery, and event
deduplication. Direct-card tests also cover encrypted owner-scoped storage,
CVC rejection/presence rules, one-shot broker TTL and binding, observe-only
mapping validation, deterministic injection, and merchant-only outcome
semantics. Playground smoke is non-purchasing and proves only the Gateway,
plugin, SecretRef, and tool/service surfaces.

## Local direct-card research procedure

Use this rail only against a controlled public-HTTPS checkout in a local
`development` or `test` environment. It is not a generic browser wallet and an
adapter key is not inferred from a URL.

1. Generate a dedicated Fernet key and a separate random broker token of at
   least 32 characters. After `make api-install`, run the following from the
   base repository and copy both outputs only into the untracked platform
   `.env`:

   ```bash
   cd dev/ag-pay-platform
   apps/api/.venv/bin/python -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())'
   apps/api/.venv/bin/python -c 'import secrets; print(secrets.token_urlsafe(32))'
   ```

   Do not reuse the JWT key, merchant-credential encryption key, Gateway token,
   or another application secret, and never paste either generated value into
   chat, logs, source control, or a command argument.
2. Configure Browserbase and an explicit adapter. The adapter must use
   `checkout_mode=direct` and `payment_form_strategy=browserbase_ai`, retain
   operator-authored product/quantity/total and result selectors, include an
   `order_reference_selector`, and omit all payment, expiry, CVC, and submit
   selectors because observe-only analysis resolves those controls.
3. Set the feature-gated values and replace this illustrative adapter with the
   exact origins/selectors for the controlled checkout:

   ```dotenv
   ENVIRONMENT=development
   CHECKOUT_ENABLED=true
   LOCAL_DIRECT_CARD_ENABLED=true
   DIRECT_CARD_ENCRYPTION_KEY=dedicated-fernet-key
   LOCAL_DIRECT_CARD_BROKER_TOKEN=separate-random-token
   LOCAL_DIRECT_CARD_SOCKET_PATH=/tmp/agpay-direct-card/cvc.sock
   LOCAL_DIRECT_CARD_CVC_TTL_SECONDS=300
   LOCAL_DIRECT_CARD_SOCKET_TIMEOUT_SECONDS=2
   CHECKOUT_FORM_ANALYSIS_MODEL=google/gemini-2.5-flash
   CHECKOUT_FORM_ANALYSIS_TIMEOUT_SECONDS=120
   BROWSERBASE_API_KEY=your_browserbase_key
   BROWSERBASE_PROJECT_ID=your_browserbase_project_id
   CHECKOUT_ADAPTERS={"research_store":{"allowed_origins":["https://merchant.example.test"],"payment_origins":["https://merchant.example.test"],"checkout_mode":"direct","payment_form_strategy":"browserbase_ai","product_title_selector":"[data-test=product-title]","quantity_selector":"[data-test=quantity]","total_selector":"[data-test=total]","success_selector":"[data-test=success]","decline_selector":"[data-test=declined]","action_required_selector":"[data-test=action-required]","order_reference_selector":"[data-test=order-id]","receipt_url_selector":"[data-test=receipt]"}}
   ```

4. Settings load at process startup. After changing `.env`, stop and restart
   the API and any existing worker, run migrations, then keep
   `make checkout-worker` running before the API accepts an approval. The
   worker creates the private socket parent and socket; startup fails if their
   ownership/type/mode checks do not establish a worker-private boundary.
5. In **Payment methods → Cards**, use the direct-card form. Enrollment accepts PAN, expiry, safe
   billing details, and a display name, but not CVC. The returned method exposes
   only safe metadata and the opaque local reference. Assign it to the agent.
6. Create a new one-time managed proposal using `research_store` and the exact
   controlled checkout URL. Local direct methods are excluded from automatic
   method selection, so a human must inspect the frozen facts and approve.
7. Select the local method, enter CVC in that approval dialog, and approve once.
   Missing, expired, already-consumed, or wrongly bound CVC fails closed. Since
   the broker is one-shot and the proposal is immutable, use a new proposal and
   approval rather than retrying a possibly submitted checkout.
8. Verify that form mapping completes before the worker decrypts PAN/takes CVC,
   `resolved_form_config` contains selectors only, and the final interaction is
   deterministic JavaScript/Playwright. A configured decline or action-required
   marker can produce the matching AG Pay state. Only a success marker plus
   order reference can create a purchase, and that result is still merely the
   configured merchant page's observation—not issuer authorization.

Any exception after `submitted_at` becomes `outcome_unknown`; do not resubmit
automatically. Stop the experiment if the page introduces CAPTCHA, 3-D Secure,
an unlisted frame/origin, ambiguous controls, changed product facts, or an
unreconcilable result.

### Controlled no-charge fixture

The platform includes a deterministic target for exercising the entire direct
card browser path without a payment processor:

```bash
cd dev/ag-pay-platform
make direct-card-fixture-run
```

The command binds only `127.0.0.1:8101`. `/checkout` renders realistic
cardholder, card-number, split-expiry, CVC, email, phone, country, address,
city, region, postal-code, and submit controls. Its local submit handler calls
`preventDefault`, resets and hides the form, and reveals
`#research-success` plus a randomly generated `#research-order-reference`. It
does not fetch, navigate, call a processor, or charge anything; the response
CSP includes `connect-src 'none'` and `form-action 'none'`.

Choose and operate a trusted HTTPS tunnel that exposes only port `8101`—never
the AG Pay API, PostgreSQL, Redis, or OpenClaw. Replace
`https://YOUR-FIXTURE-HOST` below with the tunnel's exact public origin:

```dotenv
CHECKOUT_ADAPTERS={"direct-card-fixture":{"allowed_origins":["https://YOUR-FIXTURE-HOST"],"payment_origins":["https://YOUR-FIXTURE-HOST"],"checkout_mode":"direct","payment_form_strategy":"browserbase_ai","product_title_selector":"#research-product-title","quantity_selector":"#research-quantity","total_selector":"#research-total","success_selector":"#research-success:not([hidden])","order_reference_selector":"#research-order-reference"}}
```

The operator selectors are intentionally limited to immutable proposal/result
facts. The adapter omits all payment, expiry, billing, CVC, and submit selectors
so observe-only mapping must identify them on the empty form. Create a one-time
managed proposal with adapter `direct-card-fixture`, checkout URL
`https://YOUR-FIXTURE-HOST/checkout`, title **AG Pay direct-card research
fixture**, quantity `1`, unit price `25.00`, and currency `EUR`. Enroll and
approve with Luhn-valid synthetic/test card values and a test CVC only—never
enter a live credential into this fixture.

The expected state is `queued → running → succeeded`, with a
`fixture-...` merchant order reference and one research purchase row. This
proves local handoff, observe-only mapping, deterministic field injection, and
merchant-marker processing. It proves no authorization, processor interaction,
charge, settlement, or arbitrary-site compatibility. No live Browserbase E2E
was performed while preparing this change because no operator Browserbase
credentials or HTTPS tunnel were supplied.

## Stripe-hosted Browserbase proof (recommended)

This is the shortest truthful end-to-end demonstration of the concept. The
agent can inspect any public product page and submit its URL plus exact product
facts and the full Stripe test Checkout Session URL for the matching playground
offer. After the human approves, Browserbase opens that already-created URL,
fills Stripe's hosted form from AG Pay's saved billing profile and selected
fake card fixture, and follows the redirect to `letyouragentspay.com`. The
landing server verifies the session with Stripe before rendering the receipt
contract that the worker accepts. No local merchant, HTTPS tunnel, worker-side
Stripe key, publishable key, port `8100`, real card, or Stripe Issuing card is
involved.

This proves the supervised workflow, browser form filling, provider outcome
detection, durable status history, web notification, and OpenClaw callback. It
does **not** prove a purchase from the product URL's merchant. A `succeeded`
result is a Stripe test-mode payment and an AG Pay purchase record only.

This prototype deliberately treats each test Checkout Session URL as fixed and
usable for the approval window. One URL encodes one offer: a URL for a EUR 5
plan cannot be reused for a EUR 1 or EUR 10 proposal. The caller must preserve
the complete URL, including its `#...` fragment. A generic
`https://checkout.stripe.com/` URL is not a checkout target.

The standard procedure below uses fixed public Stripe card fixtures. The
alternative `stripe_link` hosted proof adds an eligible US Link account and a
second Link approval, but retains the same fixed Checkout URL and verified
landing receipt as merchant authority. Follow
[Stripe Link agent payments](./stripe-link-agent-payments.md) for that variant;
never substitute a live Link credential into this recorded test rail.

### 1. Prepare the two service boundaries

1. In Browserbase, create a project and copy its project ID and API key into the
   untracked platform `.env`.
2. Ensure the deployed `letyouragentspay.com/playground` offer buttons produce
   test-mode Checkout Session URLs whose success redirect returns to the
   landing site's playground success route with the Stripe session ID.
3. Keep the Stripe test secret only in the landing deployment. The landing
   server retrieves the redirected session and checks complete/paid status,
   offer, amount, and currency. Never put that key in the worker, OpenClaw
   configuration, a prompt, source control, or chat.
4. Copy the full Checkout Session URL for the exact offer being tested. It must
   start with `https://checkout.stripe.com/c/pay/cs_test_` and retain its
   fragment.

### 2. Configure `dev/ag-pay-platform/.env`

Start from `.env.example`, retain the existing database/application values, and
set the checkout values below:

```dotenv
ENVIRONMENT=development
CHECKOUT_ENABLED=true
CHECKOUT_DEMO_ENABLED=true
CHECKOUT_HOSTED_DEMO_ENABLED=true
BROWSERBASE_API_KEY=your_browserbase_key
BROWSERBASE_PROJECT_ID=your_browserbase_project_id
BROWSERBASE_REGION=eu-central-1
```

`CHECKOUT_HOSTED_DEMO_ENABLED=true` installs the pinned `stripe-hosted` adapter
for exact test Checkout Session URLs and the allowlisted
`https://letyouragentspay.com` verification origin. It requires
`CHECKOUT_DEMO_ENABLED=true`, accepts only the built-in demo payment-method
references, and fails startup outside `development` or `test`. Do not add or
override `stripe-hosted` in `CHECKOUT_ADAPTERS`. Neither
`STRIPE_DEMO_SECRET_KEY` nor `STRIPE_SECRET_KEY` is required for this rail;
`STRIPE_SECRET_KEY` remains specific to the separate Issuing rail.

### 3. Start the platform

Use a separate terminal for each long-running process:

```bash
cd ag-pay
make infra-up
```

```bash
cd ag-pay/dev/ag-pay-platform
make api-install
make api-migrate
make api-run
```

```bash
cd ag-pay/dev/ag-pay-platform
make web-install
make web-run
```

```bash
cd ag-pay/dev/ag-pay-platform
make checkout-worker
```

Open AG Pay at `http://127.0.0.1:3000`. The API runs on port `8000`; nothing for
this hosted proof runs on port `8100`.

### 4. Create the supervised test identity

1. Register or sign in to AG Pay.
2. Start the playground and its packaged sibling plugin:

```bash
cd ag-pay/dev/ag-openclaw-playground
make init
# Add a model-provider key to the untracked .env only if a model-backed turn is needed.
make check
make smoke
make ps
make dashboard
```

3. Create an agent in AG Pay, then run `make pair` in the playground and enter
   the one-time token only at its hidden prompt. Run `make smoke` again to check
   the paired plugin surfaces. Smoke does not execute or prove a purchase.
4. Seed the three safe test payment methods and assign them to the account's
   agents:

```bash
cd ag-pay/dev/ag-pay-platform
make seed-checkout-demo SEED_USERNAME=your-login-email@example.com
```

Refresh **Payment methods → Cards**. The account now has **Stripe demo · succeeds**, **Stripe demo
· declines**, and **Stripe demo · 3DS**, each with a complete fake billing
profile. The database contains safe references and display metadata, not raw
card fields.

Do not configure a checkout adapter or URL in the plugin or playground. Instead,
pass `checkout_adapter=stripe-hosted` and the full fixed Checkout Session URL
for the selected offer explicitly in each OpenClaw managed purchase tool call.
For multiple playground plans, use the matching offer-specific URL in each new
call; never use the Stripe root or reuse one plan's URL for another. The worker
owns Browserbase credentials, while only the landing server owns the Stripe
credential.

### 5. Ask OpenClaw for a one-time purchase

Give OpenClaw a public product link and make the expected facts explicit for a
repeatable demo. Replace the placeholders below with facts visible on that
page. The normalized title must be at most 127 characters so Stripe Checkout
can display and AG Pay can verify it without truncation:

```text
Inspect <PUBLIC_PRODUCT_URL> and request human approval through AG Pay for
<QUANTITY> units of “<EXACT_PRODUCT_TITLE>” at exactly <CURRENCY>
<UNIT_PRICE> each. Use that page as the product URL and use
<FULL_STRIPE_TEST_CHECKOUT_SESSION_URL> with adapter stripe-hosted. Preserve
the entire Checkout URL including its fragment. This is a one-time purchase.
Copy the product-summary title from Stripe verbatim; do not add merchant,
storefront, page, or playground branding to the title.
Do not claim it was purchased from the source merchant; wait for AG Pay's
terminal checkout outcome.
```

The OpenClaw tool sends the product URL, normalized title, description,
merchant, reason, quantity, unit price, currency, merchant-account fields, and
the exact checkout pair from that same tool call. AG Pay stores the request as
`proposed`; the supplied test Checkout Session already exists, but the worker
has not opened or submitted it. The tool schema and runtime reject a missing or
partial checkout pair before contacting AG Pay. A legacy item visible in AG Pay
came from an earlier plugin version or a direct API client. Approving it queues
no execution, and neither later plugin configuration nor restarting the
playground can change it. Submit a new proposal with both fields.

### 6. Approve and watch the provider outcome

1. Open **Approvals** and verify the source URL, title, quantity, unit price,
   currency, total, and checkout mode. It must identify the managed
   `stripe-hosted` checkout and show the supplied target. If it says **Legacy
   external completion**, stop: this is an older or direct API-created legacy
   item, and approving it will not run a payment. Ask OpenClaw to submit a new
   proposal; the current tool requires both explicit checkout arguments.
2. Select **Stripe demo · succeeds** and approve. Approval and the initial
   `queued` execution history entry commit together.
3. The worker claims the job (`running`), opens the frozen `cs_test_...` URL in
   Browserbase, verifies Stripe's displayed item/quantity/total, fills the saved
   billing fields and fake card, persists the irreversible boundary, and
   submits once.
4. While it is active, use **Open Browserbase session** on the approval card to
   inspect the browser. Do not grant that live-view access outside trusted test
   operators.
5. On success, Stripe redirects to the allowlisted landing site. That server
   retrieves the session using its own test credential and renders
   `#agpay-payment-verification[data-agpay-payment-status="verified"]` only for
   a complete, paid session matching the expected offer, amount, and currency.
   The element carries `data-agpay-stripe-session-id`,
   `data-agpay-order-reference`, `data-agpay-offer`,
   `data-agpay-amount-minor`, and `data-agpay-currency`. The worker additionally
   requires the session/order reference to match the `cs_test_...` ID frozen
   from the approved URL. Unverified page text, a lookalike origin, or a
   mismatched receipt cannot record success.
6. The web app polls active executions, renders the ordered
   status timeline, routes failures to **Needs attention**, and shows a one-time
   terminal toast. The terminal event is persisted for the agent; the OpenClaw
   outcome monitor delivers a fixed sanitized outcome to the originating
   session and requests its next turn.

With **Stripe demo · succeeds**, the expected timeline is
`queued → running → succeeded`; AG Pay creates one purchase record and can
retain the safe test session/order reference. **Stripe demo · declines** and
**Stripe demo · 3DS** do not produce the server-verified paid receipt. Because
their form was submitted, this keyless worker cannot prove a terminal provider
state, so both end as `outcome_unknown` for manual reconciliation rather than
`failed/payment_declined` or `action_required`. The same applies whenever the
worker cannot observe the verified landing contract within the bounded result
window—never approve a blind retry.

### 7. What to verify

- The request cannot queue until a human selects an assigned method and
  approves it.
- The fixed Checkout Session represents the exact approved offer, quantity,
  amount, and currency; changing displayed facts fails closed before fill.
- Stripe may render a single line item without a `Qty 1` label. The hosted
  fixture accepts that implicit quantity only when the frozen approval is
  exactly one; any explicit quantity marker must match, and quantities above
  one require explicit matching evidence.
- A submitted decline, 3DS challenge, timeout, or other non-success path ends in
  `outcome_unknown`, appears in the reconciliation backlog, and creates no
  purchase.
- The success path ends in `succeeded`, appears in history, and creates exactly
  one AG Pay purchase backed by the landing server's verified paid-session
  contract.
- OpenClaw receives only the request ID, safe status, amount/currency, purchase
  ID when present, and fixed error code—not a browser session, provider secret,
  raw provider error, or card field.

## Local demo-merchant rail (optional legacy fixture)

This development-only rail uses Stripe Payments test mode, a fixed AG Pay demo
merchant, Browserbase, and Stripe's
official decline fixture. It does **not** require a Stripe Issuing card,
`agpay_owner_id` metadata, a real card, or a charge. AG Pay and OpenClaw see only
`pm_stripe_demo_decline`; test card values exist only inside the trusted worker.

Prefer the hosted proof above. This older fixture remains useful when changing
the direct adapter implementation itself, but it requires the local merchant on
port `8100`, a public HTTPS tunnel, and a Stripe test publishable key.

### 1. Create the sandbox accounts

1. In Stripe, enable **Test mode**, then copy the `pk_test_...` publishable key
   and `sk_test_...` secret key from **Developers → API keys**.
2. In Browserbase, create a project and copy its project ID and API key.
3. Never paste those keys into chat or OpenClaw.

### 2. Configure `dev/ag-pay-platform/.env`

Replace `https://YOUR-DEMO-HOST` with the public HTTPS origin from step 4:

```dotenv
CHECKOUT_ENABLED=true
CHECKOUT_DEMO_ENABLED=true
CHECKOUT_DEMO_ADAPTER_KEY=stripe-demo
BROWSERBASE_API_KEY=your_browserbase_key
BROWSERBASE_PROJECT_ID=your_browserbase_project_id
STRIPE_DEMO_SECRET_KEY=sk_test_your_stripe_test_secret
STRIPE_DEMO_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key
DEMO_PRODUCT_TITLE=AG Pay Browserbase Demo
DEMO_AMOUNT_MINOR=2500
DEMO_CURRENCY=EUR
CHECKOUT_DEMO_OBSERVATION_SECONDS=30
CHECKOUT_ADAPTERS={"stripe-demo":{"allowed_origins":["https://YOUR-DEMO-HOST"],"payment_origins":["https://js.stripe.com","https://m.stripe.network"],"resource_origins":["https://api.stripe.com","https://js.stripe.com","https://m.stripe.com","https://q.stripe.com","https://r.stripe.com","https://hooks.stripe.com","https://b.stripecdn.com"],"product_title_selector":"[data-checkout-product-title]","quantity_selector":"[data-checkout-quantity]","total_selector":"[data-checkout-total]","card_number_selector":"input[name='cardnumber']","expiry_selector":"input[name='exp-date']","cvc_selector":"input[name='cvc']","submit_selector":"#submit","success_selector":"[data-order-confirmed]","decline_selector":"[data-payment-failed]","action_required_selector":"[data-action-required]","order_reference_selector":"[data-order-reference]"}}
```

Stripe Elements currently creates frames on both `js.stripe.com` and
`m.stripe.network`, so both exact origins must be reviewed and listed in
`payment_origins`. More generally, list every permitted checkout iframe origin
there; `resource_origins` is only for non-frame network resources.

### 3. Start each service in its own terminal

```bash
cd ag-pay
make infra-up
```

```bash
cd ag-pay/dev/ag-pay-platform
make api-migrate && make api-run
```

```bash
cd ag-pay/dev/ag-pay-platform
make web-run
```

```bash
cd ag-pay/dev/ag-pay-platform
make demo-merchant-run
```

```bash
cd ag-pay/dev/ag-pay-platform
make checkout-worker
```

### 4. Give Browserbase a public merchant URL

Browserbase cannot reach localhost. Expose only port `8100` with a trusted HTTPS
tunnel or deploy the demo merchant. If `cloudflared` is already installed:

```bash
cloudflared tunnel --url http://127.0.0.1:8100
```

Put the emitted `https://...trycloudflare.com` origin in `CHECKOUT_ADAPTERS`,
then restart the API and worker. Do not tunnel the AG Pay API, database, Redis,
or OpenClaw. Verify `https://YOUR-DEMO-HOST/health/live` and
`https://YOUR-DEMO-HOST/product` in a normal browser.

### 5. Seed safe demo payment methods

Create your AG Pay user and at least one agent in the UI, pair OpenClaw, then run:

```bash
cd ag-pay/dev/ag-pay-platform
make seed-checkout-demo SEED_USERNAME=your-login-email@example.com
```

Refresh **Payment methods → Cards**. You will see `Stripe demo · succeeds`,
`Stripe demo · declines`, and `Stripe demo · 3DS`, assigned to existing agents.
No raw card number is stored.

### 6. Ask OpenClaw to buy it

Send this prompt with your public host:

```text
Open https://YOUR-DEMO-HOST/product and inspect the product. Submit a one-time
AG Pay managed purchase request for exactly 1 “AG Pay Browserbase Demo” at
EUR 25.00. Use checkout adapter stripe-demo and checkout URL
https://YOUR-DEMO-HOST/checkout. Do not report completion yourself; wait for
AG Pay's checkout outcome.
```

### 7. Approve and observe the decline

1. In AG Pay **Approvals**, verify the product facts.
2. Select **Stripe demo · declines** and approve.
3. Watch `queued → running → failed`. While running, click
   **Open Browserbase session** to see Stripe Elements filled and submitted.
4. AG Pay retrieves the exact PaymentIntent and verifies test mode, EUR 25.00,
   execution ID, and declined status before recording `payment_declined`.
5. The user sees the failed execution and no purchase row. The OpenClaw outcome
   monitor injects the safe failure into the originating session and wakes it.

Repeat with **Stripe demo · succeeds** for the success branch. The 3DS method
exercises the `action_required` branch.

## Stripe Issuing managed-checkout procedure

Stripe Issuing sandbox cards cannot perform an actual external card-form
purchase, so use the Payments demo above for sandbox pass/decline testing. The
procedure below is for a controlled provider environment after confirming the
applicable Stripe mode and merchant support. Never point it at an arbitrary
production shop.

1. In Browserbase, create a development project and place its API key and
   project ID in the platform `.env`.
2. In Stripe test mode, create or select an active **virtual Issuing card**.
   Read the test owner's UUID from authenticated `GET /api/v1/auth/me`, then,
   from a trusted operator context, set the card's Stripe metadata to
   `agpay_owner_id=<that UUID>`. Put the Stripe secret key in the platform
   `.env`; enter only the card's opaque `ic_...` ID and exact safe display
   metadata in AG Pay. The worker rejects absent or mismatched owner metadata;
   this binding must never come from the payment-method form or agent input.
3. Deploy or expose the sandbox merchant at public HTTPS. It must display one
   exact total, accept the test Issuing card, expose deterministic form/success
   selectors, and create a Stripe Issuing authorization.
4. Add an adapter entry for that merchant. Keep merchant and hosted-payment
   origins exact; do not use wildcards.
5. Start PostgreSQL/Redis, migrate, and run the API, web app, and checkout worker
   in separate terminals.
6. In AG Pay, create the `stripe_issuing` payment method using the `ic_...`
   reference, assign it to the test agent, and leave the agent policy on
   `always` for the first test.
7. Pair the playground through `make pair`. Never pass the pairing token on a
   command line.
8. Have OpenClaw research the sandbox product and call
   `agpay_request_purchase` with the verified product facts plus
   `checkout_adapter=sandbox_store` and the exact public checkout URL.
   Keep `billing_period` null for managed checkout.
9. In the AG Pay Approvals screen, inspect the item, amount, currency, merchant,
   and adapter, then approve it with the Issuing method.
10. Observe `queued` then `running`. A valid test purchase becomes `succeeded`,
    the cart item becomes `purchased`, and one purchase record appears. Confirm
    its merchant order reference matches the sandbox merchant's receipt.
11. Verify that the originating OpenClaw session receives the sanitized success
    event without calling the legacy result-recording tool.
12. Repeat with a wrong displayed total, unlisted redirect/frame origin, disabled
    card, and simulated challenge. Expect `failed` or `action_required`, no
    purchase row, and no automatic resubmission after the submit boundary.
13. Set the test agent's review policy to `never` and submit another managed
    request. It must still remain `proposed` with no selected card or execution
    until the human approves it.

If an execution becomes `outcome_unknown`, stop; never approve a blind retry.
For the hosted sandbox, first inspect the existing Stripe payment, then use the
owner-only **Reconcile payment** action. It reads the landing server's exact
paid-session proof and does not submit payment. If proof remains unavailable or
does not match, the state stays unknown and the method stays quarantined. Other
rails still require manual issuer/merchant reconciliation.

## Production gates

Before non-test money, add provider-hosted card onboarding and metadata
verification, one-execution virtual-card controls, signed provider webhooks,
an immutable merchant SKU/variant binding, merchant/order reconciliation,
approval expiry or an all-in total cap, durable
audit logging, secret-manager deployment, restricted Browserbase live-view
access or a contractual zero-data-retention control, alerts/runbooks, and a PCI
and legal assessment. Each new merchant needs a reviewed adapter and threat
model.

## Provider references

- [Browserbase session settings](https://docs.browserbase.com/reference/sdk/python)
  and [session recording controls](https://docs.browserbase.com/platform/browser/observability/session-recording)
- [Browserbase allowed-domain limitations](https://docs.browserbase.com/platform/browser/security/allowed-domains)
- [Stripe Issuing virtual cards](https://docs.stripe.com/issuing/cards/virtual)
- [Stripe Issuing authorization API](https://docs.stripe.com/api/issuing/authorizations/list?lang=python)
- [Stripe Link CLI](https://github.com/stripe/link-cli)
- [Stripe Link for agents](https://link.com/agents)
