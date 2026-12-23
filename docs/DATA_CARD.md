# DATA CARD — Refund / Reputation Agent (Day 8)
**Sponsored by CREIGNIFICENT LLC** · Autonomous AI Commerce (CREIGNIFICENT AI OS)

## Inputs
- **From Day 7 Customer Support Agent:** `support-output.json` (reads `forRefund[]` and enriches with matching `tickets[]` fields like `customerName`, `orderTotal`, `orderDate`, `category`) or a bare `forRefund` JSON array via paste, file upload (≤ 500 KB), or one-click built-in sample.
- **Manual entry:** Ticket ID, Order ID, Customer name, SKU, Qty, Order total ($), Amount requested ($), Order date, and Reason.
- **Operator evaluation fields:** Item condition, customer sentiment, review/chargeback status, resolution choice, optional custom refund override (≤ order total), tone, and days since order.

## Outputs
- **`refund-output.json`** — `{ module, generatedAt, sponsor, summary, cases[], forKpi }`:
  - `cases[]`: case ID, linked ticket/order/SKU, eligibility (`in-window` / `out-of-window`), restocking fee, recommended refund, net retained, approval tier, reputation risk score (0–100) & band, status (`pending-approval` / `approved-manual` / `declined` / `resolved`), `resolutionDraft` and `recoveryDraft` (both marked `DRAFT — never auto-issued / never auto-sent`), and `policyFlags[]`.
  - `forKpi`: `{ refundCases, pendingApproval, approvedManual, declined, resolved, totalAmountRequested, totalRefundRecommended, totalRestockingFees, highRiskReputationCount, avgReputationRisk }` for Day 9 Analytics / KPI Agent.
- **CSV export:** one row per case, formula-neutralized against `=`, `+`, `-`, `@`, tab, and CR.
- **Markdown export:** human-readable summary, refund ledger table, and resolution + recovery drafts.

## Method
Deterministic integer-cent policy math, rule-based eligibility and reputation risk scoring, template interpolation, and regex compliance scanning. No AI model, no network requests, no randomness.

## Source
Built-in sample data comes from Day 7 `sample-support-output.json` (synthetic support escalations and fictional customers). No scraped, purchased, or real personal data.

## Privacy
Case details and customer names stay strictly in your browser's `localStorage` (key `aic-refund-reputation-v1`, last 20 cases) and in files you explicitly download. Nothing is transmitted over the network. Use **Clear saved** to erase all stored data.

## Known limits / bias
Single-browser storage (no multi-agent sync); English templates; regex-based policy/FTC scanning catches common mistakes but is not a substitute for human legal/policy review; single currency (USD); no payment or messaging execution. Not legal advice.

## License
MIT (see `LICENSE`). Refund decisions and customer communications remain the operator's responsibility.
