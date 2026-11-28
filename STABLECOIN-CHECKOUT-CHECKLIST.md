# Stablecoin Checkout Integration Checklist

A wallet confirmation is not the same thing as a fulfilled order. The application server should own the payment state and only grant access after it verifies the payment against the order it created.

This checklist is for teams adding a stablecoin checkout to an existing product. It is an implementation guide, not a smart-contract audit or a claim that one confirmation policy fits every chain.

## 1. Bind every payment to an order

Create an order or invoice on the server before showing a payment request. Store the expected asset, network, destination, amount in atomic units, expiry, and a unique order ID. Do not let the browser choose the recipient or lower the amount.

When a transaction arrives, match it to that record. A transaction hash supplied by the browser is a lookup hint, not proof by itself.

## 2. Verify the exact asset and destination

For an EVM token transfer, verify the chain, token contract, successful transaction receipt, `Transfer` log, recipient, and amount. Symbols such as `USDC` are display labels; the token contract address identifies the asset on that network. Compare integer base units to avoid floating-point rounding. ERC-20 `decimals()` is optional in the standard, so use a known, network-specific token configuration rather than assuming every token has six decimals.

For native assets or non-EVM networks, use the relevant chain's transaction format and finality rules. Do not reuse EVM assumptions for Solana or Bitcoin.

## 3. Model pending separately from paid

Use explicit states such as `created`, `awaiting_payment`, `pending_confirmation`, `paid`, `expired`, and `needs_review`. A transaction that is submitted or seen in a mempool is not yet a confirmed payment. Pick a confirmation/finality policy for the network and disclose it to the product team.

Handle underpayments, overpayments, late payments, wrong-token transfers, and reorganized or failed transactions deliberately. Keep the order visible for manual review instead of silently unlocking the product.

## 4. Make fulfillment idempotent

The same chain event or webhook may be delivered more than once. Enforce uniqueness on the transaction/log identity and order transition in persistent storage. Make fulfillment safe to retry: one payment must not create two subscriptions, invite links, or entitlements.

Persist the verified payment and fulfillment intent before returning success. If fulfillment is asynchronous, use a durable queue or outbox so a process restart does not lose the work.

## 5. Sign and verify webhooks correctly

Sign the exact raw request body with a per-endpoint secret. Verify the signature in constant time before parsing or acting on the event. Add a timestamp or unique event ID and reject stale/replayed deliveries. Return success only after the event is durably recorded; process slow downstream work asynchronously and make retries harmless.

Never put webhook secrets, private keys, or recovery phrases in the browser, repository, issue tracker, or checkout form.

## 6. Keep x402 verification on the server

For x402, treat the payment-required response as the terms of the request and use the configured facilitator flow to verify and settle the payment before fulfilling the protected request. A client-side claim that it paid is not sufficient. Keep the original resource, network, asset, amount, and recipient aligned with the server's current policy.

## 7. Test the failure paths before production

Use a test network or isolated staging configuration to cover:

- exact amount and a successful payment;
- wrong network, token, recipient, and amount;
- pending, failed, expired, and late transactions;
- duplicate transaction and duplicate webhook delivery;
- webhook with an invalid signature or replayed event;
- fulfillment timeout followed by a safe retry.

Test with separate staging wallets and credentials. Confirm the production destination and asset from trusted server configuration before releasing the change.

## Release checklist

- [ ] Order terms are created server-side and immutable after checkout begins.
- [ ] Payment is matched to chain, token, destination, order, and exact amount.
- [ ] Pending and paid are separate states with a documented finality policy.
- [ ] Duplicate chain events and webhook retries cannot duplicate fulfillment.
- [ ] Webhook signatures are verified over the raw body; secrets stay server-side.
- [ ] Wrong, short, late, or ambiguous payments go to an explicit recovery path.
- [ ] Staging covers the failure cases before production credentials are enabled.

## References

- [EIP-20: Token Standard](https://eips.ethereum.org/EIPS/eip-20) — defines the ERC-20 `Transfer` event and notes that `decimals()` is optional.
- [Coinbase CDP: x402 Bazaar MCP payment flow](https://docs.cdp.coinbase.com/api-reference/v2/rest-api/x402-facilitator/bazaar-mcp-server) — documents facilitator verification and settlement in the Bazaar flow.

## Need an implementation?

I offer a fixed-scope, asynchronous [Stablecoin Checkout Integration Sprint](https://chainguard-studio-production.up.railway.app/checkout-sprint) for one existing Python or Node application, one payment path, and one supported network. The published scope is five business days and USD 1,000, with a USD 500 kickoff deposit. The intake is written; no call or video is required.
