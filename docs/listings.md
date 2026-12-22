# x402 Facilitator & Stellar Infra Listings

Tracks the work to get Nodal AI listed by x402 and Stellar infrastructure partners, and the testnet interop checks each listing depends on. Tracking issue: [#1191](https://github.com/Nodal-stellar/Nodal-AI/issues/1191).

> 🔒 = needs a maintainer (repo admin, secrets, or an account on a partner's platform). Contributors can prepare everything else.

---

## Interop status

**Summary:** Nodal currently implements a **Stellar-native x402 variant**. It's tested end to end on testnet against itself, but it is **not yet wire-compatible** with the upstream x402 spec, so no facilitator integration exists. Don't request listings that claim facilitator compatibility until the gaps below are closed.

| Aspect | Nodal today (`backend/tools/X402PaymentTool.ts`) | Upstream x402 (verify against current spec) | Gap |
|---|---|---|---|
| Challenge shape | Flat JSON: `resource, amount, assetCode, assetIssuer, payTo, nonce (UUID), expiresAt` | `402` body with an `accepts` array of `PaymentRequirements` (`scheme`, `network`, `maxAmountRequired`, `payTo`, `asset`, …) | Adapter needed to parse `accepts[]` and select a Stellar entry |
| Payment transport | Agent submits the payment itself via Horizon, then returns a proof object | Client sends a signed payment payload in an `X-PAYMENT` header; server/facilitator verifies and settles | Need to emit the upstream payload/header for the Stellar scheme |
| Verification | `X402PaymentTool.verify()` checks the settled tx on Horizon (destination, amount, asset, memo, payer) | Facilitator `/verify` and `/settle` endpoints | Need a facilitator client, or a facilitator implementation for Stellar |
| Memo / nonce binding | memo = `SHA-256(nonce)` hex, first 28 chars | Scheme-specific | Must match the Stellar scheme the facilitator implements |
| Network identifiers | `STELLAR_NETWORK` = `testnet` / `mainnet` | Scheme-specific network IDs | Mapping table |

> Note: the "Nonce → memo derivation" section of `README.md` still describes `nonce.slice(0, 28)`. The code uses the SHA-256 derivation above. That's a separate docs fix.

---

## Testnet interop checks

### What exists today

| Check | Where | Runs in CI? |
|---|---|---|
| x402 round trip: fund accounts → issue asset → trustlines → `x402_respond` → `verify()` on Horizon | `tests/e2e/x402_roundtrip.test.ts` | ❌ Manual (`npm run test:e2e`) |
| Escrow contract flow on testnet | `tests/e2e/escrow_flow.test.ts` | ❌ Manual |
| x402 schema fuzzing | `tests/fuzz/x402_schema.test.ts` | ✅ (part of `test:all`) |
| x402 unit tests (mocked network) | `tests/x402.test.ts` | ✅ |

`.github/workflows/ci.yml` runs no e2e or scheduled jobs, and no workflow uses testnet secrets.

### Per-partner interop checklist

Run each item on testnet and record the result in the [outcome tracker](#outcome-tracker) with the date, commit SHA, and tx hashes.

**OpenZeppelin Relayer: x402 plugin (Stellar)**

- [ ] Confirm the plugin's current Stellar support and which x402 scheme/version it implements (read the plugin README and source)
- [ ] Run a Relayer + x402 plugin locally against testnet (Docker), following its docs
- [ ] Point Nodal (via the adapter, once built) at a plugin-protected resource; confirm `402` → pay → `200`
- [ ] Confirm fee-sponsorship / relayed submission works with Nodal's signer (may need a `fee_bump` path; `FeeBumpTool` exists)
- [ ] Negative cases: expired challenge, wrong asset, replayed payment. The plugin should reject them, and Nodal should surface clean errors

**Coinbase x402 facilitator**

- [ ] Confirm whether the hosted facilitator supports any Stellar network. **If it doesn't, this row becomes "listed as an x402 client implementation" rather than "facilitator integration"**
- [ ] If supported: hit `/verify` and `/settle` with a testnet payment produced by Nodal
- [ ] 🔒 If an API key is required, a maintainer creates it and stores it as a repo secret. Never commit it

**Stellar infra docs (developers.stellar.org, ecosystem pages)**

- [ ] Run the quickstart in `README.md` from a clean clone on testnet and fix any drift first (e.g. the clone URL still points at `your-username/nodal-ai`)
- [ ] Confirm the x402 example (`scripts/examples/respond_x402.ts`) runs against testnet with documented env vars
- [ ] Prepare a one-paragraph description plus links (see templates)

### Nightly e2e: proposed workflow

The proposal is a scheduled GitHub Actions job that runs `npm run test:e2e` nightly against testnet, so drift in Horizon, Soroban RPC, the SDK, or partner endpoints is caught before a listing breaks. **Not added in this PR**, because it needs secrets and admin settings.

Requirements:

- 🔒 Repo secret `E2E_AGENT_SECRET_KEY`: a **testnet-only** key, funded via Friendbot, never reused on mainnet
- 🔒 Repo variables: `HORIZON_URL`, `SOROBAN_RPC_URL`, `X402_ASSET_ISSUER` (testnet values)
- 🔒 Optional partner secrets (e.g. facilitator API key) once integrations exist
- Run on `schedule` (nightly) plus `workflow_dispatch`, **never on `pull_request`** from forks (secrets must not reach untrusted code)
- Re-fund the agent via Friendbot at job start. Testnet resets wipe accounts
- Retry once on Friendbot/Horizon 5xx before failing. On failure, open or append to a single tracking issue rather than spamming
- `STELLAR_NETWORK=testnet` hardcoded in the job; fail fast if it isn't testnet

Sketch for the maintainer who adds it:

```yaml
# .github/workflows/e2e-nightly.yml (proposal, not committed)
on:
  schedule: [{ cron: "0 3 * * *" }]
  workflow_dispatch:
jobs:
  e2e:
    runs-on: ubuntu-latest
    environment: testnet-e2e        # 🔒 protected environment holding the secrets
    env:
      STELLAR_NETWORK: testnet
      AGENT_SECRET_KEY: ${{ secrets.E2E_AGENT_SECRET_KEY }}
      HORIZON_URL: ${{ vars.HORIZON_URL }}
      SOROBAN_RPC_URL: ${{ vars.SOROBAN_RPC_URL }}
      X402_ASSET_ISSUER: ${{ vars.X402_ASSET_ISSUER }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm run test:e2e
```

---

## Integration notes

### OpenZeppelin Relayer x402 plugin

- **Relevance:** A relayer handles submission, fee sponsorship, and retries, which pairs naturally with an agent that shouldn't hold much XLM for fees.
- **Likely shape:** Nodal is the **client** (pays). The plugin protects a resource and handles verification/settlement on the server side.
- **Work needed:** the upstream-challenge adapter (see [Interop status](#interop-status)), plus possibly a "sign but don't submit" mode so the relayer submits. Today `StellarPaymentTool` always submits itself.

### Coinbase x402 facilitator

- **Relevance:** The reference facilitator. Being listed in the x402 ecosystem gives the most visibility with x402 developers.
- **Work needed:** depends on Stellar support (see checklist). If it isn't supported, aim for an **x402 ecosystem client listing**, which needs the adapter and a public demo, not a facilitator integration.

### Stellar infra docs

- **Relevance:** Stellar developer docs and ecosystem pages are where Stellar builders look for agent tooling.
- **Work needed:** a clean quickstart, a working testnet example, and a short description. No code changes needed beyond the README drift fixes.

---

## Templates

### Listing request (issue / form / email)

```text
Project: Nodal AI
Repo: https://github.com/Nodal-stellar/Nodal-AI
Category: AI agent kit / x402 client (Stellar)
One-liner: Open-source TypeScript kit that lets AI agents pay on Stellar, with
deterministic spending policies (per-tx and rolling limits, origin allowlist, nonce
replay protection, rate limits) and x402 challenge handling.
Status: <testnet-verified on YYYY-MM-DD at commit SHA> / <mainnet: not yet>
Interop: <what was verified with your product, with tx hashes>
Contact: <maintainer handle>
```

### Listing PR (for partners whose ecosystem page is a repo)

```markdown
### Add Nodal AI (Stellar agent kit, x402 client)

- **What:** Open-source TypeScript agent kit for Stellar with x402 support and spending-policy guards.
- **Link:** https://github.com/Nodal-stellar/Nodal-AI
- **Verified:** <checks run, date, commit SHA, testnet tx hashes>
- **License:** <repo license once a LICENSE file is added>
- **Maintainer contact:** <handle>
```

> 🔒 The repo has no `LICENSE` file (the README says MIT). Most listing processes require one. A maintainer should add it before any listing PR.

---

## Outcome tracker

| Partner | Listing type | Interop verified (date · SHA) | Request sent (date · link) | Status | Listed URL | Owner | Notes |
|---|---|---|---|---|---|---|---|
| OpenZeppelin Relayer x402 plugin | Integration / docs mention | — | — | Blocked: adapter | — | _TBD_ | Needs upstream-challenge adapter |
| Coinbase x402 facilitator / x402 ecosystem | Client listing | — | — | Blocked: confirm Stellar support | — | _TBD_ | |
| Stellar developer docs / ecosystem | Tooling listing | — | — | Ready to prep | — | _TBD_ | Fix README drift + add LICENSE first |

**Status values:** `Blocked: <reason>` → `Ready to prep` → `Verified on testnet` → `Requested` → `In review` → `Listed` / `Declined`.

---

## Maintainer-only steps 🔒

1. Add a `LICENSE` file matching the README's stated MIT license.
2. Create the `testnet-e2e` protected environment and its secrets/variables, then add the nightly workflow.
3. Create any partner accounts or API keys and store them only as repo secrets.
4. Send listing requests from a maintainer account and record them in the tracker above.
