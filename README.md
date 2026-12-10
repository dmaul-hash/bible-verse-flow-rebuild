# Growth Audit — #Bible (Verse of the Day)

**Live:** https://dmaul-hash.github.io/bible-verse-flow-rebuild/
**Prototype (opens straight to the phone):** https://dmaul-hash.github.io/bible-verse-flow-rebuild/?open=proto

A Growth Audit for [#Bible — Verse of the Day](https://apps.apple.com/us/app/bible-verse-of-the-day/id1255711035) (Godward LLC): an overview with five ranked ideas, plus a clickable prototype of its onboarding and paywall rebuilt in the app's own design — same cream-to-mountain backdrop, blue verse card, pill buttons and testimonial carousel, only the sequence changes.

## The five ideas

| # | Idea | Potential outcome |
| :-- | :-- | :-- |
| 1 | Give the close button a second, cheaper ask — a no-trial $5.49/month offer on close | ARPU +10–15% |
| 2 | Put the chosen goal in the paywall headline, instead of a generic "7 Days for Free" | CR +15–20% |
| 3 | Route straight from the first verse/day-streak payoff to the paywall, cutting the 75s of extra questions that sit between them today | CR +10–15% |
| 4 | Ask for App Tracking Transparency after the first verse, not at second 1 | CR +10–15% |
| 5 | Move the App Store rating prompt off "just finished onboarding" to an actual use of the app | CR +10–15% |

*Impact ranges are Adapty's expected effect from teardowns and A/B tests across subscription apps — not measured lift for #Bible.*

## Grounding

- **App Store listing** (live, Dec 2026): 4.8★ from 14,000 ratings; no Editors' Choice / App of the Day badge; In-App Purchases include `#Bible Patron` ($2.49–$52.99 across tiers), `Godward Patron` ($6.49/$12.99) and `Godward+` ($39.99/$79.99) — the $5.49/month Patron tier is the real, store-published SKU used for the offer paywall.
- **In-app paywall** (recorded flow, ScreensDesign): 7-Day Free Trial, then $5/month ($59.99 billed annually), 2M+ users, 4.9★ rating, testimonial from "Levi" — all #Bible's own in-app claims, kept verbatim. Note the live App Store rating (4.8★/14,000) differs from the in-app claim (4.9★) — both are reported above rather than reconciled.
- **Onboarding** (recorded flow): 36-step quiz, confirmed single market (86% of revenue from the US, with the rest from GB/CA/AU/SE/DE) — the language switch is skipped for that reason.
- Dark mode is a faithful approximation; no dark-mode frames were available to extract from.

## Run locally

No build step. From this folder:

```bash
npx serve .
```

Or open `index.html` directly in a browser (the QR code and `?open=proto` deep link need it served over http to resolve correctly).
