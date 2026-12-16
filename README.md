# GODYD STUDIO — product hub

A static one-page hub for everything the studio has shipped: two free browser apps, four pay-what-you-want packs, and six one-time kits for a one-person office.

Live: https://godyd8486-lang.github.io/godyd-studio/

## What is on the page

| Section | Items |
|---|---|
| 01 Free apps | Saju Insight (four pillars / 사주) · Cognify Snapshot (cognitive style test) |
| 02 Free packs · $0+ | AI Office Lite · Client Onboarding Lite · Short-Form Hook Lite · AI Workflow Lite Cards |
| 03 Kits · one-time | AI Office Starter $19 · Client Portal $29 · Short-Form Calendar $19 · Cognify Full Report $4.99 · Saju Workbook $4.99 · Mallow Stickers $2.99 |
| 04 한국어 맞춤 제작 | Custom work, enquiry only (no prices or dates published) |
| 05 How this is made | No income promises, no invented reviews, no accounts, no tracking |
| 06 Terms & privacy | Seller, licence, refunds, not-advice, privacy, contact, copyright |

Prices on the page were verified against each live product page on 2026-12-17. Each product row carries `data-price`; the end-to-end test fails if the page and the verified price ever disagree.

## What is in here

- `index.html` — the whole page (semantic HTML, one h1, six numbered sections)
- `styles.css` — white / light-grey editorial layout, 390px responsive
- `fonts/` — Inter subsets (Regular, SemiBold, Bold) as WOFF2, self-hosted, SIL OFL 1.1
- `og.png` — 1200x630 share card

No JavaScript, no external fonts, no analytics, no cookies: the page makes zero requests to other origins.

## Editing

GitHub Pages serves the `main` branch root. To change copy or prices, replace `index.html` / `styles.css` through **Add file → Upload files** and the site rebuilds in about a minute.

## Checks

The end-to-end suite that validates this page (12 product links, price tags, contrast, 390px layout, zero external requests) lives in the studio workspace at `work/product-hub/tests/test_e2e.py`, with a live verifier at `work/product-hub/tests/verify_live.py`.
