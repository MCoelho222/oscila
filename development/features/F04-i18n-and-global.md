# F04 — Bilingual (EN + PT‑BR) & global from day 1

| | |
|---|---|
| **Phase** | 0 (framework) → every phase (content) |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f04-i18n-global` |
| **Depends on** | F01 |
| **Used by** | all UI features, F12 (assistant answers in the user's language), F14 (alert language) |

## Goal

Everything works in **English and Brazilian Portuguese** and for **any place on Earth** from the first release.

## Bilingual rules

- i18n library: `next-intl` (App Router friendly). Locale in the URL: `/en/...`, `/pt-BR/...`.
- **No hard-coded text.** Every label, tooltip, headline template and Learn article lives in `messages/en.json` and `messages/pt-BR.json` (Learn articles as MDX per locale).
- **Sentence templates** for Quick Answers, e.g.
  `"In past El Niño years, {season} rainfall here was {pct}% {direction} normal."`
- Number and date formats follow the locale (1,234.5 vs 1.234,5; Dec vs dez).
- Default language = browser language; switch in the sidebar; remembered (cookie, and the profile when signed in).
- A bilingual glossary (`../reference/glossary.md`) keeps terms consistent.
- The structure allows more languages later (Spanish is a strong candidate).
- Python-generated text (reports, alert emails) uses the same message keys (export JSON → Jinja templates).

## Global-from-day-1 rules

- Core features use only **global datasets**.
- **Place search** worldwide: OpenStreetMap Nominatim (within its usage policy, with caching) or a self-hosted GeoNames gazetteer.
- **Boundaries:** global admin units (GADM or Natural Earth) and river basins (**HydroBASINS**).
- **Hemisphere-aware seasons:** never write "winter" alone. Write "Dec–Feb (summer in the south)" or use month names.
- Units: metric by default, imperial optional.
- National datasets (ANA, INMET, USGS…) are optional add-ons, never required.

## Tasks

- [ ] Install and configure `next-intl`; locale routing and middleware
- [ ] `messages/en.json`, `messages/pt-BR.json` with namespaces per feature
- [ ] Language switch component (F03)
- [ ] Number/date/unit formatting helpers
- [ ] Season label helper (hemisphere-aware)
- [ ] Place search API route (geocoding with caching and rate limiting)
- [ ] Boundary/basin lookup (point → admin unit, basin ID)
- [ ] CI check: fail if a key exists in one language but not the other
- [ ] Translation workflow note in CONTRIBUTING (how to add or fix translations)

## Acceptance criteria

- Switching language changes 100% of visible text, including charts, legends and errors.
- Searching "Porto Alegre", "Lima", "Jakarta" and "Nairobi" returns the right places and a Quick Answer.
- The CI translation check passes.
