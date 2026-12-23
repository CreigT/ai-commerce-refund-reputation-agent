# OPERATIONAL CARD — Refund / Reputation Agent (Day 8)
**Sponsored by CREIGNIFICENT LLC** · Autonomous AI Commerce (CREIGNIFICENT AI OS)

## Purpose
Evaluate escalated support tickets from Day 7 (`support-output.json` → `forRefund`) or manually entered refund cases against transparent, operator-configurable refund and reputation rules in `CONFIG`. Calculate eligibility, restocking fees, recommended refund amounts, approval tiers, and reputation risk scores; draft editable resolution notes and FTC-compliant review-recovery follow-ups; and export `refund-output.json` (including `forKpi` for Day 9 Analytics / KPI Agent), CSV, and Markdown.

## Trust boundaries
- **100% client-side, offline-first:** Runs entirely in the user's browser with zero backend, zero network calls (`connect-src 'none'`), zero API keys, and zero third-party scripts or fonts.
- **Untrusted input handling:** All pasted/uploaded JSON and manually typed strings are rendered exclusively via `document.createElement` and `textContent` (zero `innerHTML`, zero `eval`). Paste and file uploads are capped at 500 KB; free-text notes are capped at 2,000 characters; CSV exports neutralize spreadsheet formula prefixes (`=`, `+`, `-`, `@`, tab, CR).
- **Local persistence only:** Saved cases live only in browser `localStorage` (`aic-refund-reputation-v1`, capped at 20 cases) and in files the operator explicitly downloads.

## Enforcement
- **Human-in-the-loop gate:** Every resolution note and review-recovery message is explicitly labeled `DRAFT — never auto-issued / never auto-sent`. The app cannot trigger payment processor refunds, issue store credit, or send customer messages.
- **Amount & math guardrails:** Refund amounts are strictly validated `0 <= amount <= orderTotal` using integer-cent arithmetic so floating-point drift or over-refunds cannot occur.
- **Policy & FTC compliance scanner:** Scans both resolution notes and review-recovery drafts for unauthorized promises (false confirmation that money was already sent, legal admissions of liability, or FTC-prohibited review gating / paying for positive reviews) and surfaces visible warnings before the operator copies or exports.
- **CSP & security headers:** `vercel.json` enforces `default-src 'none'`, `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and `Referrer-Policy: no-referrer`.

## Non-goals
- Does **not** connect to Stripe, PayPal, Shopify, or any payment gateway.
- Does **not** send emails, SMS, or review-platform replies.
- Does **not** provide legal, tax, or chargeback-arbitration advice.
- Does **not** replace human approval for refunds or customer communications.

## Verification
- Automated test suite (`tests/test_day8.mjs`) verifies clean script parse, zero `innerHTML` / `eval` / network calls, required branding/OG/Data card/DRAFT markers, `vercel.json` CSP compatibility, 1200×630 `og-card.png`, schema of `sample-refund-output.json`, Day 7 `support-output.json` and bare `forRefund` ingestion, refund math (restocking fees, out-of-window denials, over-order-total rejection), reputation risk scoring, FTC/policy risky-promise scanning, XSS inertness, CSV formula neutralization, and `localStorage` 20-case cap & clear.

## Next step
**Day 9 — Analytics / KPI Agent (`ai-commerce-analytics-kpi-agent`):** ingest `forKpi` payloads from Day 6 (Sales/Orders), Day 7 (Support), and Day 8 (Refund/Reputation) alongside pricing/inventory metrics to compute unified store KPIs, margin impact, refund rate, SLA compliance, and anomaly flags.
