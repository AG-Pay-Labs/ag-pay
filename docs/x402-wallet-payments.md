# x402 wallet payments

## Implemented MVP

AG Pay supports supervised x402 v2 payments with a MetaMask wallet. The wallet
integration is provider-neutral: MetaMask is the first injected EVM connector,
and additional connectors can be registered without changing payment-method or
x402 domain records.

This release deliberately separates two operations:

1. **Connect a wallet** proves that the signed-in user controls an address and
   saves that address as an assignable payment method.
2. **Authorize a payment** asks MetaMask to sign the exact x402 EIP-712 payload
   for one approved request.

Connecting MetaMask does not give AG Pay a private key, custody, or permission
to sign later. Each payment therefore requires the owner to have the assigned
account available in MetaMask and explicitly approve its signature. Unattended
wallet payments require a separate, future smart-account, session-key, or
delegation design with independently bounded policy and revocation.

The MVP accepts only x402 version 2, the `exact` EVM scheme, HTTPS `GET`
resources, and the explicitly configured networks/assets below. It does not
execute arbitrary browser checkout, accept seller-supplied JavaScript, or pass
the payment signature to the requesting agent.

## Supported networks and assets

Networks use CAIP-2 identifiers so test and production chains cannot be
confused.

| Environment | Network | Asset | Transfer method | Purpose |
| --- | --- | --- | --- | --- |
| Test | Base Sepolia (`eip155:84532`) | USDC (`0x036CbD53842c5426634e7929541eC2318f3dCF7e`) | EIP-3009 | Default development and integration path |
| Mainnet | Base (`eip155:8453`) | USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) | EIP-3009 | Production-compatible configured asset |
| Mainnet | Base (`eip155:8453`) | USDT (`0xfde4C96c8593536E31F229EA8f37b2ADa2699bb2`) | Permit2 | Configured USDT path |

Wallets are not labeled generically as “USDT compatible.” Compatibility is
checked for every request from its exact network, asset contract, transfer
method, and the operator allowlist. The current SDK path supports EIP-3009 and
Permit2; AG Pay rejects other advertised transfer methods, including ERC-7710,
until an implementation is explicitly added and verified.

Permit2 requires the wallet to grant the canonical Permit2 contract an ERC-20
allowance before the typed-data authorization can be signed. The web app shows
that prerequisite and submits a bounded approval transaction through MetaMask;
it does not silently grant an unlimited allowance. Gas is paid by the wallet.

## Owner flow

### Connect MetaMask

1. Open **Payment methods**, select **Wallets**, and choose **Connect
   MetaMask**.
2. Select an enabled network. Base Sepolia is the default test path; Base is
   selectable only when mainnet and a Base asset are explicitly enabled. The UI
   labels test networks explicitly.
3. AG Pay creates a short-lived, one-use ownership challenge bound to the
   signed-in owner, address, network, and server-generated nonce.
4. MetaMask signs the human-readable challenge. FastAPI recovers and validates
   the address, consumes the challenge, and stores only safe wallet metadata.
5. Assign the wallet payment method to the intended agent.

AG Pay never receives or stores the private key. The enrollment signature is
not reusable as a payment authorization and is not retained after successful
verification.

### Request and authorize an x402 payment

1. The authenticated agent requests an x402 resource URL and explains why it
   is needed.
2. FastAPI performs a guarded, no-payment discovery request. It accepts a valid
   `402 Payment Required` response, validates the x402 v2 requirements against
   the network/asset allowlist, and stores the exact resource request and
   payment requirement. The resulting cart item remains subject to the normal
   owner policy and assignment checks.
3. Policy may select an active assigned wallet on the required network and
   approve the cart decision automatically; otherwise the owner approves it.
   Either path creates an `awaiting_signature` execution.
4. The web app fetches the server-normalized signing request. It verifies that
   MetaMask is connected to the stored address, requests a chain switch when
   needed, handles a bounded Permit2 prerequisite if advertised, and asks the
   owner to sign the exact EIP-712 data.
5. FastAPI validates that the submitted payload matches the frozen requirement
   and signer, durably crosses the one-shot submission boundary, and performs
   exactly one paid resource request with `PAYMENT-SIGNATURE`.
6. A verified `2xx` response becomes `succeeded`; the agent may read the
   bounded paid result through its authenticated result endpoint. An invalid or
   rejected signature leaves the execution in `awaiting_signature` so the
   owner can retry the interactive authorization. A definitive paid-resource
   rejection becomes `failed`. A timeout, disconnect, settlement-pending
   response, or otherwise ambiguous post-submit outcome becomes
   `outcome_unknown` for human reconciliation and is never retried
   automatically.

The server, not the browser or agent, performs resource discovery and the paid
request. This keeps the frozen request and payment proof out of the model
context and avoids turning the browser into a cross-origin fetch proxy.

## Request safety boundary

The x402 fetcher applies a narrow outbound policy:

- HTTPS on the normal TLS port only;
- public IP destinations only, with loopback, private, link-local, multicast,
  reserved, and cloud-metadata targets blocked after DNS resolution;
- no credentials in resource URLs and no caller-supplied authorization or
  cookie headers;
- redirects are rejected rather than followed;
- bounded headers, discovery bodies, paid bodies, and timeouts;
- an immutable method, URL, body, and accepted payment requirement between
  discovery, approval, signing, and submission.

The payment payload is an ephemeral bearer capability. It is validated against
the stored requirement, kept request-local, never logged or persisted (only its
hash is retained), never returned from normal cart APIs, and never exposed to
the agent. Exactly one transition to `submitted` wins under concurrency.

A process loss after the durable `submitted` transition cannot make the paid
request safe to repeat. Authenticated human or agent polling therefore moves an
overdue submission one way to `outcome_unknown` after the HTTP timeout frozen at
authorization plus a short reconciliation grace period. That transition writes
one durable terminal event and performs no HTTP request. It is read-triggered,
not a background sweep, so an unpolled request can remain `submitted` until the
next authenticated read.

When a facilitator receipt passes the frozen network, payer, and optional amount
checks, AG Pay retains its normalized transaction hash as reconciliation
evidence. The owner can see that hash and network in **Approvals** for terminal
x402 outcomes. Missing, malformed, or mismatched receipt evidence is omitted;
the UI never treats an unverified hash as proof of payment.

Tenant boundaries remain unchanged: challenges, payment methods, assignments,
cart items, and executions are owner-scoped; agent routes derive the agent from
its token; an agent cannot select a wallet or invoke the human authorization
route.

## Configuration and testing

`X402_ENABLED` gates discovery and submission. `X402_MAINNET_ENABLED` is a
separate default-false Base mainnet gate. `X402_ASSETS` is a JSON array of the
allowed network/token/domain/decimals/transfer-method records, each with a hard
`max_amount_atomic`; `WALLET_CHALLENGE_TTL_SECONDS`,
`X402_HTTP_TIMEOUT_SECONDS`, `X402_RECONCILIATION_GRACE_SECONDS`, and
`X402_MAX_RESPONSE_BYTES` provide the remaining challenge, outbound-request,
and stale-submission bounds. Removing an asset or lowering its cap also blocks
a previously discovered request at authorization time.

Use Base Sepolia and test USDC for local and integration tests. The wallet still
needs Base Sepolia ETH for gas and test USDC for payment. Keep mainnet disabled
until the deployment has reviewed its facilitator, outbound-network policy,
asset allowlist, limits, reconciliation, and incident procedures.

Tests should cover at least: missing MetaMask; rejected ownership signature;
wrong account or chain; expired/replayed challenge; disabled or unassigned
wallet; unsupported x402 version, network, asset, or transfer method; modified
typed data; Permit2 prerequisite rejection; duplicate authorization; success;
definitive failure; ambiguous post-submit outcome; stale-submission terminal
reconciliation; and suppression of unbound transaction evidence. Never use live
tokens in an automated test.

## Extending wallet support

A new wallet provider implements the browser connector contract—discovery,
connect, account/chain state, chain switching, typed-data signing, and optional
transaction submission. Payment methods and the server protocol remain keyed
by normalized address and CAIP-2 network rather than a MetaMask-specific
session. Connectors must preserve explicit user consent, account-change
handling, and the rule that signatures and private material are not cached.

WalletConnect, Coinbase Wallet, and smart-account connectors are natural later
additions, but they are not part of this MVP. Autonomous payment should be
introduced as a separate delegated-payment capability, not inferred from an
ordinary connected wallet.

## Protocol references

- [x402 v2 specification](https://github.com/x402-foundation/x402/blob/main/specs/x402-specification-v2.md)
- [x402 HTTP transport](https://github.com/x402-foundation/x402/blob/main/specs/transports-v2/http.md)
- [Exact EVM scheme](https://github.com/x402-foundation/x402/blob/main/specs/schemes/exact/scheme_exact_evm.md)
- [x402 network and token support](https://docs.x402.org/core-concepts/network-and-token-support)
- [x402 wallet compatibility](https://docs.x402.org/advanced-concepts/wallet-compatibility)
