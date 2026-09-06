# Product scope

## Product statement

AG Pay is an agent-wallet control plane for purchases initiated by AI agents. A
person connects OpenClaw-like agents, adds provider-referenced payment methods
or a feature-gated local research card with personal/business billing
information, or verifies a MetaMask address, assigns allowed payment methods to
agents, configures review, and retains an
attributable history of proposals, purchases, and subscriptions.

The first release is **supervised autonomy by default**: the agent researches
and proposes, and every new agent initially requires human approval. An owner
can opt individual agents into limited server-side automatic approval rules.
For proposals that explicitly name an operator-configured adapter and checkout
URL, approval can queue the narrow Browserbase + Stripe Issuing path or the
development-only hosted Stripe test proof. A third, disabled-by-default
`local_direct_card` rail stores an owner-scoped encrypted PAN and accepts CVC
only with human approval for an explicit direct research adapter. OpenClaw must
pass both managed fields because neither plugin nor playground supplies
defaults. Older/direct API proposals without both fields retain legacy
agent-reported sandbox completion: approval queues no payment. None of these
paths turns an arbitrary source URL into a merchant order. AG Pay is not a card
issuer, production card vault, bank, merchant of record, acquirer, or universal
payment executor.

A separate x402 v2 path accepts a guarded paid-resource request from an agent,
matches only configured EVM networks and assets, and requires an interactive
MetaMask authorization for each payment. Connecting a wallet proves address
control but never delegates signing or gives AG Pay custody.

## Problem

General-purpose agents can research products and navigate merchant sites, but purchasing introduces several unresolved questions:

- How does a person know which agent installation is connected?
- Which card or wallet payment method may each agent use?
- What exactly is the agent buying, from where, and why?
- Who authorizes the spend before it occurs?
- Which proposals may follow a user-configured rule instead of interrupting the user?
- Which agent and payment method were responsible for a completed purchase?
- Which purchases created monthly or yearly commitments?
- Which merchant login can the human use after the purchase?

AG Pay answers these with explicit pairing, payment-method assignments,
fail-safe per-agent review policies, inspectable cart states, attributable
card/wallet payments, encrypted per-purchase merchant credentials where
applicable, and purchase/subscription history.

## Actors

### Platform user

The human owner registers with username and password, creates/revokes agents,
attaches cards, verifies wallets, supplies card billing information, assigns
payment methods, configures each agent's approval policy, approves/cancels
proposed items, authorizes x402 payments in MetaMask, reveals merchant
credentials after password confirmation, and reviews proposed, approved, and
historical items.

A platform email is not required in the prototype. Merchant account email is a different concept and belongs to a purchase credential.

### Agent

An OpenClaw-like process is paired to exactly one platform user. It heartbeats,
proposes cart items with product/rationale/account details, requests supported
x402 resources, reads its proposals and successful bounded x402 results, and
receives sanitized managed-checkout outcomes. A gated legacy tool can still
record an already-confirmed sandbox result for proposals with no managed
execution. It cannot configure its policy, call a human approval or wallet
authorization endpoint, select a payment method, receive an x402 signature,
manage payment methods, reveal credentials through the human endpoint, control
the payment worker, or access another agent's data.

### Payment provider or issuer

A third party normally tokenizes/issues cards and owns the durable raw-card-data
boundary. The configured-merchant worker retrieves a Stripe Issuing card only
into transient memory; the hosted proof materializes fixed public test values
inside the trusted worker. The local research exception stores PAN only as
tenant-scoped Fernet ciphertext. Its CVC is never durable: the human provides it
at approval and the worker consumes it once from short-lived memory. Production
still requires provider-hosted onboarding.

### Wallet and x402 facilitator

MetaMask holds the owner's EVM keys and displays every enrollment or payment
signature request. AG Pay stores only the verified public address and network.
For x402, the resource server and its chosen facilitator validate and settle
the signed payment; AG Pay is the supervised client/orchestrator, not the
wallet, custodian, facilitator, or merchant of record.

### Operator

A developer/operator maintains the API, PostgreSQL, and Redis. Operator access is not a public v1 role and must not become an unaudited tenant-bypass mechanism.

## Prototype capabilities

### Account authentication

- Register and log in with a unique normalized username and password.
- Hash passwords with a memory-hard algorithm.
- Issue a short-lived typed human access token.
- Scope every human-owned resource to the authenticated user.
- Keep the web session token in a server-managed HttpOnly, same-site cookie rather than browser JavaScript storage.

The web app can sign out by clearing its local session cookie. The backend does not yet have refresh sessions, access-token revocation, recovery, verified email, or multifactor authentication.

### Web management UI

- Register, log in, and sign out through the Next.js backend-for-frontend.
- Review an overview with setup progress, connection health, pending decisions, and recent purchases.
- Create, re-pair, and revoke agents; display one-time pairing tokens and poll for a successful handshake.
- Inspect compact OpenClaw/Hermes runtime cards and open a detail sheet for health, capabilities, assignments, re-pairing, and revocation.
- Use **Payment methods** with separate **Cards** and **Wallets** tabs.
- Add safe sandbox/provider card metadata or, when explicitly
  enabled locally, enroll encrypted PAN without CVC; view only masked cards and
  manage agent/payment-method assignments.
- Connect MetaMask through an extensible injected-wallet connector, prove
  control with a short-lived one-use challenge, label test networks explicitly,
  and store no wallet secret.
- Configure each agent's review policy on `/rules`.
- Review proposed, approved, purchased, and cancelled cart items; approve or
  cancel proposals; inspect managed status timelines and active Browserbase
  sessions; receive terminal outcome toasts; and reveal a merchant credential
  after password confirmation.
- Browse attributed purchases and recurring subscriptions and maintain locally tracked subscription status.
- Adapt the management shell and entity views to desktop and mobile browser widths.

The browser-facing routes proxy an explicit allowlist of human API operations. Agent handshake, heartbeat, proposal, legacy completion, direct item read, and checkout-event routes remain agent-to-FastAPI calls and are not exposed by the human web proxy.

### Agent management and connectivity

- Create, list, inspect, re-pair, and revoke agents.
- Return a short-lived one-time pairing token only when created/rotated.
- Exchange the pairing token for a hashed-at-rest opaque agent token.
- Record instance ID, software version, and capabilities.
- Refresh a Redis presence TTL through heartbeat and retain `last_seen_at`.
- Display `pending`, `online`, `offline`, or `revoked` connection state derived from `last_seen_at` in the current serializer.
- Build, install, and verify the AG Pay plugin inside the Dockerized OpenClaw
  playground for local integration testing.

The single-step token exchange proves possession of the pairing secret. Signed challenge-response pairing is planned hardening.

### Payment methods and billing information

- Attach provider-tokenized card references through the normal endpoint.
- In development/test only, accept a validated PAN through a separate local
  direct-card endpoint and store only dedicated-key ciphertext.
- Accept CVC only with human approval of one local direct managed execution;
  keep it only in the worker's TTL-bound one-shot memory broker.
- Store safe display metadata: name, provider, brand, last four, and expiry.
- Enroll a MetaMask wallet only after verifying a short-lived, owner- and
  network-bound signature challenge; store provider, checksummed address,
  CAIP-2 network, chain ID, and testnet flag.
- Accept personal billing details: name, email/phone, and address.
- Accept business billing details: legal/contact names, VAT number, registration number, email/phone, and address.
- Disable methods without deleting historical purchase attribution.

Billing data is embedded on card payment methods in the prototype. Wallet
payment methods do not invent card fields or billing profiles. Reusable
billing-profile resources are a future normalization option.

### Agent/payment-method authorization

- Assign one or more active payment methods to an agent.
- Assign one payment method to multiple agents.
- Idempotently repeat assignment.
- Remove assignments at any time.
- Revalidate active assignment at cart approval, managed execution, and legacy completion.
- Revalidate that an x402 wallet address and network match the frozen payment
  requirement before showing or accepting a payment signature.

### x402 resource payments

- Accept authenticated agent requests for public HTTPS `GET` resources.
- Discover and freeze x402 v2 `exact` requirements on configured networks and
  assets; reject unsupported versions, schemes, and transfer methods.
- Support Base Sepolia USDC for test and configured Base USDC/USDT paths for
  mainnet, identified by exact contract and CAIP-2 network.
- Require either a policy-approved or human-approved cart decision with an
  assigned wallet, plus an explicit MetaMask EIP-712 signature for every current
  payment.
- Keep payment payloads out of normal APIs, logs, durable agent events, and
  model context.
- Submit the frozen paid request once; persist an ambiguous post-submit result
  as `outcome_unknown` without an automatic retry.
- On authenticated polling, close a stale `submitted` execution one way as
  `outcome_unknown` after its frozen request deadline plus grace, without an
  outbound call or retry.
- Show the owner only a normalized transaction hash and network from an exact-
  bound terminal receipt; suppress malformed or mismatched receipt evidence.
- Return a bounded paid response to only the authenticated originating agent
  after verified success.

### Per-agent payment policy

Every new agent receives an `always` policy. A missing legacy policy also fails safe as `always`, and listing policies backfills the default record. The owner can select one of five modes:

| Mode | Human review behavior |
| --- | --- |
| `always` | Every proposal requires review. This is the default. |
| `subscriptions_only` | Monthly/yearly proposals require review; one-time proposals are eligible for automatic approval. |
| `above_amount` | A proposal requires review only when its total is strictly greater than the configured threshold. Recurrence alone does not change the result. |
| `subscriptions_or_above_amount` | Monthly/yearly proposals or totals strictly greater than the threshold require review. |
| `never` | The policy does not request human review for any proposal. |

These mode descriptions apply to legacy, managed-card, and x402 proposals. A
policy-eligible managed-card proposal is queued only when a compatible assigned
card and all execution safety checks pass. An x402 proposal always requires
human interaction in the current MVP because MetaMask must sign the exact
payment even if the cart decision is otherwise eligible for automatic approval.

Thresholds contain a non-negative fixed-precision amount and uppercase three-letter currency. The comparison uses `unit_price × quantity`; a total exactly equal to the threshold does not require review. A proposal in a different currency always fails safe to human review because the prototype does not convert currencies.

Automatic approval is conditional on an active assigned compatible method.
Legacy proposals record the decision without creating an execution. Configured
card checkout is queued only after the same adapter, assignment, amount, and
payment-method checks used by human approval. For x402, a matching wallet lets
FastAPI create an `awaiting_signature` execution automatically, but it still
cannot pay until the owner signs in MetaMask.

`never` means “do not pause a policy-eligible proposal for human review.” It is
not an unlimited issuer permission; managed checkout still queues only after
all server-side compatibility and execution checks pass.

### Purchase credential

- Require ordinary merchant cart proposals to include merchant account email
  and password, plus an optional login URL. x402 resource requests carry no
  merchant-login credential.
- Encrypt the merchant password at rest.
- Hide the password from normal cart/purchase responses.
- Let the human reveal it only after supplying the current platform password.

The prototype uses a distinct credential per cart item, avoiding accidental cross-merchant password reuse.

### Cart and decision

- Let an authenticated agent propose title, description, product URL, optional merchant, reason, quantity, unit price, currency, recurrence period, merchant account, and, when managed execution is intended, an explicit configured checkout adapter/URL pair.
- Evaluate the originating agent's owner-configured payment policy when the proposal is stored.
- Present proposed, approved, purchased, and cancelled items to the user in review/history queues.
- Let only the human owner use the manual approve endpoint for a proposed item
  and select a currently assigned compatible payment method.
- For x402 items, require an assigned wallet on the requirement's network and
  transition to `awaiting_signature` rather than queueing the browser worker.
- Let only the human owner cancel a proposed item.
- Preserve decision note and timestamp.
- Atomically queue one managed checkout on approval and recheck the selected method and exact amount/currency before execution.
- Persist `queued`, `running`, `succeeded`, `failed`, `action_required`, or `outcome_unknown` without unsafe post-submit retries.
- Persist the additional x402 authorization stages `awaiting_signature`,
  `authorized`, and `submitted`; allow only one submission under concurrency.

### Purchase and subscription history

- Attribute each purchase to one source cart item, agent, user, and payment method.
- Record amount, currency, provider/order reference, optional receipt URL, and purchase time.
- Enforce at most one purchase per cart item.
- Create a subscription when the proposal is monthly or yearly.
- List subscriptions and maintain their local `active`, `paused`, or `cancelled` status and next billing time.

Changing local subscription status does not execute a merchant cancellation.

## Core journeys

### Connect an agent

1. The user creates an agent record.
2. AG Pay displays a pairing token that expires soon.
3. The user supplies that token to the intended agent runtime.
4. The runtime calls the handshake with installation metadata.
5. AG Pay consumes the pairing token, returns an agent token once, and shows the agent online.
6. Heartbeats maintain presence; a stale agent is shown offline but remains enrolled.

### Add and assign a card

1. In the normal web form, the user supplies an opaque provider reference and
   safe display metadata; PAN and CVC fields do not exist.
2. For configured-merchant managed sandbox checkout, the reference is a Stripe
   Issuing `ic_...` identifier. For the development-only `stripe-hosted` proof,
   the seeder creates safe `pm_stripe_demo_*` fixture references. Provider-hosted
   onboarding remains required before production use.
3. As a separate local research branch, the feature-gated direct-card form
   sends PAN, expiry, and billing details—but no CVC—to FastAPI. It derives safe
   metadata and stores only an opaque `ldc_...` method plus owner-scoped
   encrypted PAN.
4. The user assigns the method to one or more agents. A local direct method is
   never automatically selected and is valid only for managed checkout.
5. AG Pay prevents approval/completion after the card is disabled or unassigned.

Use provider sandbox references or a controlled local direct-card experiment
until provider onboarding, PCI, security, and compliance gates are complete.
The local rail is not production onboarding or universal merchant support.

### Connect and use MetaMask

1. The owner opens **Payment methods → Wallets** and connects MetaMask through
   the connector registry.
2. The owner selects an enabled Base network (Base Sepolia is the default test
   path) and signs a short-lived enrollment challenge. AG Pay recovers the
   address and consumes the challenge once.
3. The owner assigns the wallet payment method to an agent.
4. The agent requests a supported x402 resource; AG Pay performs safe discovery
   and presents the frozen requirement for review.
5. Policy selects a matching assigned wallet when eligible; otherwise the owner
   selects it during approval. MetaMask then switches to the required chain if
   needed, performs any disclosed bounded Permit2 approval, and the owner signs
   the exact payment authorization.
6. AG Pay validates and submits the payment once. The originating agent can
   retrieve only the bounded result after success.

See [x402 wallet payments](./x402-wallet-payments.md) for the supported assets,
security boundary, and extension contract.

### Configure an approval rule

1. The user opens `/rules` and sees every owned agent with its current mode; a missing legacy record is shown/backfilled as `always`.
2. The user chooses one of the five modes and, for an amount mode, supplies a threshold amount and currency.
3. The UI explains that “above” is strict, different currencies require review, and automatic approval still requires an active compatible assigned payment method.
4. FastAPI verifies agent ownership and stores the rule. Future proposals use it; existing proposed/approved items are not retroactively reclassified.

### Decide, execute, and record a purchase

1. A paired agent submits a cart item and unique merchant login. For managed
   execution, the same OpenClaw tool call explicitly includes
   `checkout_adapter` and `checkout_url`; the integration does not fill them
   from defaults.
2. AG Pay calculates the total and evaluates the agent's review mode, recurrence, and threshold currency/amount.
3. If review is required—or no active assigned card is available—the item remains `proposed`; the user reviews its facts and selects an assigned card to approve, or cancels it.
4. If review is not required and an active assigned card exists, AG Pay records the item as `approved` immediately. The user can still inspect it in the Approved queue.
5. For a managed proposal, approval and one durable `queued` execution commit
   together. Approval of a legacy proposal without both managed fields records
   only a decision. The worker leases the job, revalidates tenant/assignment,
   origin, exact product, quantity, and total, and opens a non-recorded
   Browserbase session.
6. On Stripe Issuing it retrieves the tenant-bound virtual card just in time
   and correlates merchant success with an exact issuer authorization. It
   persists the irreversible boundary before the first card-field fill and
   never retries automatically after that boundary.
7. AG Pay transactionally creates the one-time managed purchase and sanitized terminal agent event. Legacy confirmed recurring proposals may still create a locally tracked subscription. OpenClaw polls managed events by durable cursor and wakes the originating session with a fixed safe message.
8. A definite pre-submit failure, interactive challenge, or ambiguous post-submit result becomes `failed`, `action_required`, or `outcome_unknown`. A legacy proposal can still use the gated external sandbox result endpoint.
9. The user sees the state in approvals and purchase/subscription history and can reveal the merchant login with current-password confirmation.

The current OpenClaw tool rejects a missing or partial checkout pair before
contacting AG Pay. Existing legacy items can originate from earlier plugin
versions or direct API clients; checkout fields cannot be attached to them
after creation, so the agent must submit a new managed proposal.

For the development-only `stripe-hosted` proof, steps 5–6 substitute a
proposal-supplied, offer-specific Stripe test Checkout Session URL and built-in
fake card fixture. The worker opens that existing URL, validates the displayed
offer facts, fills Stripe's publicly hosted page through Browserbase, and
accepts success only after the allowlisted landing server verifies the paid
session with Stripe and renders a matching receipt contract. The worker does
not create or poll the session and needs no Stripe credential. The web shows
every durable status transition plus a terminal toast, and the same sanitized
terminal event wakes the originating OpenClaw session. This proves the control
and notification loop, not an order at the proposal's source URL. On this
keyless rail, every non-success result after submission is
`outcome_unknown` for manual reconciliation; only the verified landing receipt
can establish success.

For `local_direct_card`, human approval also carries a fresh three- or
four-digit CVC. FastAPI stages it through an authenticated private Unix socket
in worker-owned memory; it is bound to the execution/owner/method and consumed
once before its short TTL. CVC is never in PostgreSQL, Redis, a file, logs, or
events. Before decrypting PAN or taking CVC, Stagehand uses Browserbase
`observe` only to identify empty payment/billing/submit controls. The worker
validates and freezes those selectors, then fixed native JavaScript and
Playwright perform every fill and click. The model neither sees values nor acts
on the page. Direct success requires the configured merchant success marker and
order reference, but that merchant-observed result is not issuer authorization,
settlement, or clearing proof.

## Acceptance criteria for the prototype

- A user can register, authenticate, and read only their resources.
- A user can perform the human management journeys through the web UI without exposing the FastAPI bearer token to browser JavaScript.
- A user can pair an agent with a single-use expiring token and see online/offline heartbeat state.
- A user can add both personal and business provider-referenced methods and can
  enroll a local encrypted-PAN method only when the research feature is enabled.
- A user can connect MetaMask on Base or Base Sepolia through a one-use
  ownership challenge, and the saved wallet exposes no card-shaped fields.
- One payment method can be assigned to multiple agents and one agent to
  multiple payment methods.
- An agent can propose a complete cart item including rationale and merchant login.
- Every OpenClaw managed purchase call explicitly supplies its adapter and
  checkout URL; the plugin and playground do not inject defaults.
- An agent cannot use human approval endpoints.
- A user can configure all five review modes independently per owned agent, while another user's policy remains inaccessible.
- Missing policies and threshold-currency mismatches require human review.
- Amount modes use total price and a strict greater-than comparison, so a total equal to the threshold is eligible for automatic approval.
- A policy-eligible proposal becomes `approved` only with an active assigned
  compatible method. Managed card checkout can be queued automatically only
  after its normal safety checks; policy-eligible x402 can advance only to
  `awaiting_signature` with an active matching assigned wallet and still needs
  an owner signature.
- Approval rejects a payment method not assigned to the proposal's agent or
  incompatible with its execution rail.
- Disabling or unassigning the method before x402 submission or managed-card
  execution prevents use. A change after the one-shot submission boundary does
  not rewrite the observed terminal outcome.
- An agent can request a guarded public-HTTPS x402 v2 resource using an
  allowlisted network and asset, but cannot select the
  wallet, obtain the payment proof, or authorize payment through an agent route.
- An approved x402 request requires the stored MetaMask address on the exact
  chain, rejects modified/unsupported requirements, and performs at most one
  paid resource request.
- Base Sepolia USDC works as the test path; mainnet and testnet remain explicit,
  separate CAIP-2 network choices.
- Purchase completion requires the exact proposed amount/currency and can create only one purchase.
- Managed approval creates only one durable execution; concurrent workers claim it once.
- Approval of a legacy item creates no checkout execution, and an existing
  legacy proposal or approval cannot be upgraded without a new proposal.
- The hosted test proof uses the approved offer's complete pre-existing Stripe
  Checkout Session URL, preserves its fragment, requires a matching
  server-verified paid-session receipt, and never represents that result as an
  order from the source product URL. A single fixed URL cannot represent
  multiple offers, and a submitted non-success result is always
  `outcome_unknown` rather than an inferred decline or challenge.
- Configured Issuing and local direct Browserbase sessions disable recording,
  logging, CAPTCHA solving, and persistent context. The hosted public-fixture
  proof intentionally records/logs its test-only session for replay.
- Local direct form analysis is observe-only, occurs before secrets are loaded,
  persists selectors only, and leaves every mutation/click to deterministic
  JavaScript/Playwright.
- Managed execution never automatically retries after `submitted_at`; ambiguous outcomes are visible to the user and agent.
- OpenClaw receives a sanitized terminal event routed to the originating session without any Browserbase/provider/card secret.
- Completed one-time purchases and monthly/yearly subscriptions can be listed with agent/payment-method attribution.
- Merchant passwords are encrypted and excluded from ordinary responses.
- Cross-user/agent negative tests demonstrate tenant isolation.
- The normal provider endpoint rejects PAN/CVC-shaped input. The local direct
  endpoint stores PAN only as owner-scoped ciphertext and never returns or logs
  it. CVC is accepted only at direct approval and is never persisted, logged,
  published to Redis, or supplied to the model.
- Local direct success is explicitly merchant-observed research evidence, not
  issuer authorization; any ambiguous post-submit outcome is
  `outcome_unknown` with no automatic retry.

## Explicit non-goals for the managed-checkout prototype

- Card issuance, money custody, balances, transfers, acquiring, or settlement.
- Giving a language model raw PAN, CVC, PIN, or 3-D Secure secrets.
- Provider webhook ingestion, refunds, disputes, chargebacks, or settlement reconciliation.
- Automatic retry or automatic resolution of an ambiguous post-submit checkout.
- Universal arbitrary-site checkout, LLM page actions, unvalidated selector
  execution, or treating a review threshold as a real issuer spend cap. The
  local experiment permits observe-only selector proposals before secrets,
  followed by validation and deterministic execution.
- Issuer-enforced per-purchase limits, cumulative budgets, risk scoring, or organization-wide policy inheritance.
- Immutable merchant SKU/variant binding for catalogs where title and price are
  not unique.
- Team accounts, roles, delegated approval, enterprise SSO, or recovery.
- Durable event/audit pipeline; Redis Stream events are best effort.
- Mobile application and a broader public SDK beyond the initial `ag-plugin-openclaw` integration.
- Unattended payments from an ordinary MetaMask connection. Smart-account,
  session-key, or delegated authorization is a separate future capability.

## Production gates and next phases

The delivery sequence is:

1. Retain the implemented Stripe Playground (`stripe-hosted`) as the visual,
   end-to-end development proof.
2. Retain `local_direct_card` only as the implemented, feature-gated research
   proof of encrypted PAN, approval-time ephemeral CVC, observe-only mapping,
   and deterministic injection. Do not present its merchant-page result as
   issuer proof or enable it outside development/test.
3. Broaden and harden the current narrow configured-merchant/Stripe Issuing
   path so reviewed adapters can inject provider-issued, short-lived payment
   credentials directly into allowlisted merchant forms without exposing them
   to the model or control plane.
4. Add provider adapters for Visa and Mastercard agent-commerce capabilities,
   subject to access, onboarding, certification, regional availability, and
   compliance review. These adapters should use provider-hosted enrollment,
   authenticated bounded instructions, network controls, and outcome signals;
   AG Pay must continue to store only opaque references and safe metadata.
5. Extend the same provider-neutral boundary to additional issuers, wallets,
   PSPs, merchant APIs, and agent ecosystems.

Steps 3–5 are roadmap work. The implemented research rail in step 2 is not a
claim of universal merchant coverage, network approval/endorsement, or
production availability.

Before real autonomous purchasing:

- choose a PSP/issuer and complete its security/compliance onboarding;
- use hosted card collection and verify provider metadata server-side;
- issue per-agent or preferably per-approved-purchase virtual cards/authorizations;
- replace review-only policy thresholds with bounded execution grants containing an issuer-enforced amount ceiling, merchant origin, recurrence, expiry, and attempt count;
- add idempotency, execution leases, `unknown` reconciliation state, durable outbox/audit events, and verified webhooks;
- move merchant secrets to managed storage and add durable reveal/usage audit;
- shorten/rotate agent credentials and add signed proof-of-possession pairing;
- add user recovery, session revocation, step-up authentication, notifications, monitoring, and incident procedures.

Later product work can add organizations and approval chains, merchant/category and cumulative-budget policies, refunds/disputes, accounting integrations, receipt capture, merchant-confirmed subscription cancellation, a mobile client, the developer SDK, and further payment ecosystems after their individual security and compliance gates are satisfied.
