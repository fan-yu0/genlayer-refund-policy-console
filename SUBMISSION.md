# Portal submission draft

## Category

Builder -> Projects

## Contribution date

2026-11-24

## Title

Refund Policy Console

## One-line summary

Evidence-backed merchant refund console with wallet-signed policy registration, claims, and live GenLayer adjudication.

## Description

Refund Policy Console is a complete GenLayer application for consumer returns. Merchants register a public refund policy and fallback rules; buyers open a claim with their order reference, delivery age, and item condition. Anyone can trigger adjudication. Validators independently fetch the merchant's policy and compare the nested rules that determine the result, then deterministic contract code returns FULL_REFUND, PARTIAL_REFUND, DENIED, or REVIEW_REQUIRED. An all-goods final-sale rule denies; a scoped final-sale rule is recorded as information. The console handles wallet connection, StudioNet switching, transaction finalization, execution-result checks, and fresh public reads. It exposes the extracted policy rules, the reason for the verdict, and a live refund_amount quote for any purchase amount. The policy publisher can withdraw claims. The submitted repository is self-contained: it includes the adjudicator contract source, its policy example, 17 direct-mode contract tests, the responsive console, and GitHub Pages deployment.

## Usage step 1

Open the live console and inspect the sample without connecting a wallet.

## Expected verification result

The sample `ord-2026-114` loads as FULL_REFUND with 10000 basis points, 8 days after delivery, and the Northwind return rules (`final_sale = partial`). A refund quote for 100.000000 returns 100.000000. A reviewer can connect any EIP-1193 wallet, register a unique policy, open a unique claim, and run a new finalized adjudication on gasless StudioNet.

## Links

- Website: https://fan-yu0.github.io/genlayer-refund-policy-console/
- Repository: https://github.com/Fan-Yu0/genlayer-refund-policy-console
- Contract: https://explorer-studio.genlayer.com/address/0xCF25aBF93Bb45a72974B41078981F06bE94c5CF3
- Contract source: https://github.com/Fan-Yu0/genlayer-refund-policy-console/blob/master/contracts/refund_policy_adjudicator.py
- Contract tests: https://github.com/Fan-Yu0/genlayer-refund-policy-console/tree/master/tests/direct
- Required evidence: https://github.com/Fan-Yu0/genlayer-refund-policy-console

## Submission status

- Live site verified on 2026-12-03 against `0xCF25aBF93Bb45a72974B41078981F06bE94c5CF3`:
  `ord-2026-114` returns FULL_REFUND and an on-chain quote of `100.000000` for a
  `100.000000` purchase amount. The extracted rule set records
  `final_sale = partial`, so the gift-card/clearance scope does not deny this claim.
- `npm run check`: lint clean, 19 tests passed, production build successful.
- Portal Projects form filled and validated on 2026-11-24. Screenshot:
  `../artifacts/refund_project_form_ready.png`.
- Remaining: interactive reCAPTCHA and final submission confirmation in the Portal.
- Submitted successfully on 2026-11-24 and visible in **My submissions** as
  **Refund Policy Console**, category **Projects**, status **Pending review**,
  with two validated evidence links.
- Resubmission prepared on 2026-11-30 after Steward review: the repository now
  includes the full adjudicator contract source and its direct-mode tests, so the
  policy fetch, validator agreement, and console calls can be reviewed in one repo.
- Steward follow-up on 2026-12-03: validators now compare the nested rules that
  determine the refund result (window, fee, condition flags, final-sale state),
  the all-goods final-sale rule is applied to the decision, and the direct suite
  adds divergent-nested-rule and final-sale claim tests. Redeployed and re-ran the
  live sample on the new contract address.
