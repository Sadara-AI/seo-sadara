# seo sadara

Arabic-first product site for **Sadara SEO**: an SEO autopilot for founders who build alone.
Frontend only. No backend, no dependencies, no build step needed to serve it.

Live: https://sadara-ai.github.io/seo-sadara/

## Pages

| File | Page |
| --- | --- |
| `index.html` | landing page: the problem, the loop, plans |
| `product.html` | the six-stage loop and what gets done |
| `engines.html` | how AI engines choose what to cite, what is measured |
| `pricing.html` | plans, comparison table, billing questions |
| `demo.html` | interactive autopilot panel with sample data |
| `about.html` | who builds it, principles, limits |
| `contact.html` | trial request form (preview, not wired) |
| `blog.html` + `blog-geo-2026.html` + `blog-comparison.html` | blog index and two posts |
| `privacy.html`, `terms.html` | policy pages |
| `404.html` | not found |
| `robots.txt`, `sitemap.xml`, `llms.txt` | crawler files |

## Structure

- `styles.css`: design tokens, layout, components. Logical properties only.
- `app.js`: language switching (Arabic first, English mirrored), sticky header, reveal on scroll,
  demo interactions, contact form validation.
- `assets/mark.svg`: logo mark.
- `build.py`, `content_a.py`, `content_b.py`: optional generator for the inner pages. The shipped
  HTML is already generated; the script only keeps the header, footer and head identical when a
  page changes. Run `python3 build.py`.

## Language model

The landing page swaps strings through a dictionary (`data-i18n` in `index.html`).
Inner pages carry two full documents (`.lang-ar` and `.lang-en`) and `app.js` shows one.
The choice persists in `localStorage`.

## Rules this site follows

- Arabic first, RTL default, English a mirror.
- Latin digits only. No Arabic-Indic digits anywhere.
- Latin words inside Arabic sentences are isolated (`unicode-bidi: isolate`), so parentheses and
  terms do not reorder.
- Logical CSS (`padding-inline`, `inset-inline-start`), never left/right.
- No em dashes in any copy.
- Motion respects `prefers-reduced-motion`.

## What is deliberately fake

Every number in the product panels (visibility 68, 12.4, 1,830 clicks, 3/12 actions, the competitor
answer card). The demo page says so in plain text. The 99 / 299 / 899 SAR plans are a pricing
hypothesis, not a tested price. The contact form validates input but sends nothing.
