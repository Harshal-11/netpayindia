# NetPayIndia — India Salary & Tax Calculator (FY 2026-27)

A fast, privacy-first, client-side **In-Hand Salary & Income Tax Calculator** for India **FY 2026-27 (Tax Year 2026-27 / AY 2027-28)** built as a single HTML file with no backend and no tracking.

**Live App:** [NetPayIndia Website](https://netpayindia.corebench-lab.workers.dev/)

## Features

- **New vs. Old Tax Regime Comparison:** Compares annual tax and monthly take-home pay side by side under the **Income-tax Act, 2025**:
  - Section 202 New Regime tax slabs
  - Section 156 rebate (formerly Section 87A) and marginal relief above ₹12,00,000
  - Surcharge with marginal relief across income thresholds and 4% Health & Education Cess
  - Section 19 standard deduction (capped at gross salary: ₹75,000 New / ₹50,000 Old) and Professional Tax cap (₹2,500/year)
- **Two Input Modes:**
  - **Annual CTC:** Supports variable/bonus split, Basic Salary in `₹` or `%` of Fixed CTC, EPF contribution options (`₹1,800/mo` capped, `12%` of Basic, or opted out), and employer PF toggle
  - **Monthly Payslip:** Enter monthly gross earnings, employee PF, optional annual bonus, and monthly PT
- **Old Regime Deductions:** Section 80C / 123 (up to ₹1.5L), 80D, HRA exemption, NPS 80CCD(1B) (up to ₹50k), and Home Loan Interest 24(b) (up to ₹2L)
- **Clean UI & Breakdown:** Visual stacked bar showing In-Hand vs. EPF + PT vs. Income Tax, expandable annual slab-by-slab comparison table, Light/Dark theme toggle (respects system preference), CSS ambient background animations (`prefers-reduced-motion` safe), and an animated calculation interstitial

## Privacy & Security

- Runs entirely in the browser using pure HTML5, CSS3, and vanilla JavaScript
- No backend server, no cookies, no `localStorage`, and no external scripts, fonts, or analytics trackers (1 network request on page load)
- - Deployed on **Cloudflare Workers** static assets with hardened HTTP headers via `_headers`:
  - Strict `Content-Security-Policy` (`default-src 'none'`, `connect-src 'none'`, `form-action 'none'`, `base-uri 'none'`, `frame-ancestors 'none'`, with `'unsafe-inline'` for single-file CSS/JS)
  - `Strict-Transport-Security`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, and `Permissions-Policy`

## Project Structure

- `index.html` — Complete single-file calculator (markup, styles, tax logic)
- `_headers` — Cloudflare Workers security response headers
- `robots.txt` — Search crawler rules and sitemap pointer
- `sitemap.xml` — XML sitemap submitted to Google Search Console and Bing Webmaster Tools
- `google183c128b2e74ff7a.html` — Google Search Console ownership verification file

## Run Locally

Open `index.html` directly in any modern browser — no build step, package manager, or server is required.

## Disclaimer

Designed for resident salaried individuals under 60 for FY 2026-27 (Tax Year 2026-27 / AY 2027-28). Excludes capital gains, gratuity, and other special-rate income. Always verify final tax filings on `incometax.gov.in`.

---

Built by **Harshal Srivastava** · [GitHub](https://github.com/Harshal-11)
