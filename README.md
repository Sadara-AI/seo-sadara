# seo sadara — landing page (frontend only)

Arabic-first landing page for **Sadara SEO**: an SEO autopilot for SaaS founders who have no
marketer. Same shape as the Sadara Studio prototype: frontend only, mock data, no backend,
no keys, nothing wired to a live site.

## Run it

```
python3 -m http.server 8080        # then open http://localhost:8080
```

No build step, no dependencies. `index.html` opens directly from disk too.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | the page (Arabic by default, `dir="rtl"`) |
| `styles.css` | design system + layout, logical properties throughout |
| `app.js` | AR/EN dictionaries, language toggle, sticky header, reveal-on-scroll |
| `assets/mark.svg` | logo mark |

## Content model

Every visible string is in `app.js` under `I18N.ar` / `I18N.en`, keyed by `data-i18n`.
Arabic is the source of truth; English mirrors it sentence for sentence.

## Rules this page follows

- Arabic first, RTL default, English a mirror.
- Latin digits only. No Arabic-Indic digits anywhere (checked with a grep for `[٠-٩]`).
- Latin words inside Arabic sentences are isolated (`unicode-bidi: isolate`) so they do not reorder.
- Logical CSS (`padding-inline`, `inset-inline-start`), never left/right.
- No em dashes in any copy.
- Motion respects `prefers-reduced-motion`.

## Design notes

- Paper `#F7F4EE` / ink `#14120F`, one accent `#D9642E`.
- Arabic display: Noto Kufi Arabic. Arabic text: IBM Plex Sans Arabic.
  English display: Instrument Serif. English text: Inter.
- The hero carries the product itself: a dark autopilot panel with an approval queue, so the
  first thing a founder sees is "it already did the work, approve it".

## What is deliberately fake

All numbers in the product panels (visibility 68, +9, 12.4, 4 mentions, 3/12 actions, the
competitor answer card). They are labelled as sample data on the page. Pricing figures are a
product hypothesis, not a tested price.
