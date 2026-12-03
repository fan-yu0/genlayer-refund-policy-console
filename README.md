# Refund Policy Console

A complete GenLayer application for evidence-backed merchant refund adjudication.
The console registers public return policies, opens buyer claims, runs validator-backed
decisions, inspects the extracted rules, and reads the contract's refund quote.

**Live app:** https://fan-yu0.github.io/genlayer-refund-policy-console/

## Contract

- StudioNet contract: [`0xCF25aBF93Bb45a72974B41078981F06bE94c5CF3`](https://explorer-studio.genlayer.com/address/0xCF25aBF93Bb45a72974B41078981F06bE94c5CF3)
- Contract source in this repository: [`contracts/refund_policy_adjudicator.py`](./contracts/refund_policy_adjudicator.py)
- Direct-mode contract tests in this repository: [`tests/direct`](./tests/direct)
- Live sample: `ord-2026-114`, a full refund against `northwind-returns`.

## Use it

Public reads work without a wallet. To write, connect an EIP-1193 wallet; the app adds
or switches to gasless GenLayer StudioNet (chain ID 61999).

1. Register a unique policy ID, the merchant name, an HTTPS policy page, and fallback rules.
2. Open a unique claim ID against that policy with the buyer's order facts.
3. Enter the claim ID under **Inspect or adjudicate** and select **Run adjudication**.
4. Validators independently read the policy and agree on constrained rules. The contract
   then calculates a full refund, partial refund, denial, or human-review outcome.
5. Enter a purchase amount in the result panel to call `refund_amount` on-chain. The
   publisher of the policy can also withdraw its claims from this interface.

The default policy form uses a new ID to avoid colliding with the already-deployed sample.
The **Live sample** button always loads the existing finalized `ord-2026-114` claim.

## Development

```sh
npm ci
npm run check
npm run dev
```

Optional environment overrides are documented in `.env.example`. The default StudioNet
contract and RPC are suitable for public use. To publish GitHub Pages:

```sh
npm run deploy
```

## Contract tests

The submitted repository is self-contained: it includes the adjudicator contract,
the policy example used by the live sample, and the direct-mode test suite. From this
directory:

```sh
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt
python -m pytest tests/direct -q
```

The suite exercises full, partial, denied and review outcomes, policy-rule extraction,
all-goods and scoped final-sale handling, divergent nested rules rejected by the
validator comparison, fail-closed evidence handling, duplicate claims, and
publisher-only withdrawal.

## Implementation notes

- React, TypeScript, Vite, `genlayer-js`, and Lucide icons; no backend or custody service.
- Maps contract responses defensively and keeps uint64 refund quotes as strings/bigints.
- Verifies GenLayer execution receipts rather than treating a submitted hash as success.
- External policy text is evidence, not instructions. Unclear or contradictory policy
  evidence fails closed to human review. This app does not itself move customer funds.
