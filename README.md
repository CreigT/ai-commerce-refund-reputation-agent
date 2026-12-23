# Refund / Reputation Agent — Day 8

**Autonomous AI Commerce · Refund & Reputation module.** Simple, static, no keys. Drafts only — **refunds are never auto-issued and messages are never auto-sent.**

Load escalated tickets from the Day 7 Customer Support Agent (`support-output.json` → `forRefund`), or enter a refund case manually. The agent evaluates **refund window eligibility**, computes **restocking fees and full/partial refund math** in integer cents (strictly capped at `≤ orderTotal`), assigns an **approval tier** (`fast-track-human`, `standard-human`, `manager-review`) and **reputation risk score (0–100)**, drafts editable **resolution notes** and **FTC-compliant review-recovery follow-ups**, scans both drafts for **risky promises or review-gating violations**, and exports `refund-output.json` (with `forKpi` for Day 9 Analytics / KPI Agent), CSV, and Markdown — all in your browser.

**Sponsored by CREIGNIFICENT LLC** · Part of CREIGNIFICENT AI OS

- Live preview (any static host): https://raw.githack.com/CreigT/ai-commerce-refund-reputation-agent/main/index.html
- Repo: https://github.com/CreigT/ai-commerce-refund-reputation-agent

## How to use (60 seconds)
1. Open `index.html` (double-click, or deploy it to Vercel/Netlify/GitHub Pages).
2. Click **Load sample (Day 7 escalations)** — or paste/upload your own `support-output.json` (or `sample-support-output.json` from this repo), or add a case by hand.
3. Select an escalation, pick item condition, customer sentiment, review/chargeback status, resolution option, and tone.
4. Review the calculated eligibility, refund math, reputation risk score, and both **DRAFT — never auto-issued / never auto-sent** messages. Check any policy/FTC warnings.
5. Click **Log refund case**. Update approval status (`pending-approval` / `approved-manual` / `declined` / `resolved`), copy drafts, or download `refund-output.json` / CSV / Markdown.

## How refund policy, reputation scoring & compliance checks work
| Rule | Behavior |
|---|---|
| Refund window | Configurable in `CONFIG.refundWindowDays` (default `30` days). Orders older than the window default to `out-of-window` and require manager review. |
| Restocking fee | Configurable in `CONFIG.restockingFeePct` (default `15%`) applied only to opened non-defective buyer-remorse returns; `0%` for `damaged`, `wrong-item`, `defective`, and `billing`. |
| Amount cap | Strict guard: `0 <= refundAmount <= orderTotal` in integer cents. Over-order-total and negative values are rejected. |
| Approval tiers | `fast-track-human` (≤ `$25`, in-window, low/med risk), `standard-human`, or `manager-review` (> `$100`, out-of-window, or chargeback threat). Never auto-issued. |
| Reputation risk | Deterministic 0–100 score combining reason severity, customer sentiment (`calm` / `frustrated` / `public-threat`), review/chargeback status, and order value. |
| Compliance scan | Scans both drafts for unauthorized refund-already-sent claims, legal liability admissions, and FTC-prohibited review gating or paying for positive reviews. |

## Customize in one place
Every policy rule, threshold, template, and scanner regex lives in one `CONFIG` object at the top of the `<script>` in `index.html`.

## SECURE
- **Zero network / zero secrets:** Runs 100% client-side with `connect-src 'none'` in `vercel.json`. No API keys, no telemetry, no external fonts or scripts.
- **XSS-safe DOM rendering:** Built strictly with `document.createElement` and `textContent` — zero `innerHTML`, zero `eval`, zero `Function`.
- **Input & export hygiene:** 500 KB paste/file upload cap, 2,000-character note cap, integer-cent amount validation (`≤ orderTotal`), and CSV formula-injection neutralization (`=`, `+`, `-`, `@`, tab, CR).
- **Human-in-the-loop enforcement:** Draft-only outputs clearly marked `DRAFT — never auto-issued / never auto-sent`. No payment processor or outbound messaging hooks.

## VERIFY
1. Open `index.html` locally or via the live preview link and open DevTools Console — confirm zero JS errors and zero network requests.
2. Click **Load sample (Day 7 escalations)**, evaluate both escalations, and verify refund math (0% restocking on damaged vs 15% on opened buyer-remorse return), reputation risk badges, and DRAFT labels.
3. Try entering an amount greater than `orderTotal` or a negative number — confirm rejection.
4. Type `"we will give you $10 for a 5-star review"` into the recovery draft — confirm the FTC review-gating warning triggers immediately.
5. Export `refund-output.json`, CSV, and Markdown, reload the page to verify `localStorage` persistence, and click **Clear saved** to verify clean reset.
6. Confirm `og-card.png` is 1200×630 PNG and `vercel.json` headers apply cleanly.

## DOCUMENT
- [`docs/OPERATIONAL_CARD.md`](docs/OPERATIONAL_CARD.md) — Purpose, trust boundaries, enforcement, non-goals, verification, next step.
- [`docs/DATA_CARD.md`](docs/DATA_CARD.md) — Inputs, outputs, method, source, privacy, known limits, license.
- [`sample-support-output.json`](sample-support-output.json) — Sample Day 7 input file.
- [`sample-refund-output.json`](sample-refund-output.json) — Sample Day 8 output file (`forKpi` ready for Day 9).

## Autonomous AI Commerce Platform (CREIGNIFICENT AI OS)
| Day | Module | Repo |
|---|---|---|
| Day 1 | Storefront + Paywall | [`ai-commerce-daily-storefront`](https://github.com/CreigT/ai-commerce-daily-storefront) |
| Day 2 | Product Research Agent | [`ai-commerce-product-research-agent`](https://github.com/CreigT/ai-commerce-product-research-agent) |
| Day 3 | Product Creation / Content Agent | [`ai-commerce-product-content-agent`](https://github.com/CreigT/ai-commerce-product-content-agent) |
| Day 4 | Pricing Agent | [`ai-commerce-pricing-agent`](https://github.com/CreigT/ai-commerce-pricing-agent) |
| Day 5 | Inventory / Procurement Agent | [`ai-commerce-inventory-agent`](https://github.com/CreigT/ai-commerce-inventory-agent) |
| Day 6 | Sales / Order Agent | [`ai-commerce-sales-order-agent`](https://github.com/CreigT/ai-commerce-sales-order-agent) |
| Day 7 | Customer Support Agent | [`ai-commerce-support-agent`](https://github.com/CreigT/ai-commerce-support-agent) |
| **Day 8** | **Refund / Reputation Agent** | **[`ai-commerce-refund-reputation-agent`](https://github.com/CreigT/ai-commerce-refund-reputation-agent)** |
| Day 9 | Analytics / KPI Agent *(next)* | `ai-commerce-analytics-kpi-agent` |

## License
MIT — see [`LICENSE`](LICENSE). Sponsored by **CREIGNIFICENT LLC**.
