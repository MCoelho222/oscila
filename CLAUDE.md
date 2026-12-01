# CLAUDE.md

Guidance for Claude Code (and humans) working in this repository.

## What this project is

**Oscila** ("El Niño & La Niña, made clear" / "El Niño e La Niña, de forma clara") is a free, open-source (MIT), bilingual (EN + PT‑BR), global dashboard. It shows the state of El Niño / La Niña (ENSO), explains why it is happening, shows forecasts, and lets anyone analyse what ENSO means for their own place, including rain, temperature, rivers and reservoirs.

Audience: the general public (including students) and water managers. Write user-facing text in plain, everyday language.

## Where the plan lives

All planning is in `development/`. **Read the relevant files before starting any work.**

- `development/README.md`: feature index (F01–F17), status, conventions
- `development/00-vision-and-decisions.md`: vision, audiences, brand, decision log
- `development/roadmap.md`: phases and build order
- `development/features/FNN-*.md`: one file per feature (goal, scope, tasks, acceptance criteria)
- `development/reference/`: data sources (endpoints, API keys), dashboards, papers, EN/PT‑BR glossary, design references
- `development/archive/`: old plan versions (read-only, do not edit)

When a task says "work on F05", open `development/features/F05-enso-now-home.md` and follow it.

## Repository layout (planned, see F01)

```
apps/web/              Next.js (TypeScript, App Router): website, auth, AI assistant routes
services/etl/          Python: scheduled data download, checks, computations → files in Cloudflare R2
services/analysis-api/ Python FastAPI: on-demand regional analysis
packages/shared/       Shared types / JSON schemas
development/           Planning docs
.github/workflows/     CI and scheduled ETL jobs
```

This layout does not exist yet. It is created in F01. Update this section and add the real commands below once it does.

## Commands

_To be filled in during F01 (e.g. `pnpm dev`, `pnpm test`, `uv run …`, `pytest`)._

## Workflow conventions

- **One feature = one branch:** `feature/fNN-short-name` (e.g. `feature/f05-enso-now`). Big features can use sub-branches (`feature/f13-my-region-trends`). Docs-only changes may use `docs/<topic>`.
- **Commits:** Conventional Commits with the feature ID as scope:
  - `feat(f05): add RONI status card`
  - `fix(f02): handle missing TAO buoy days`
  - `docs(f13): update analysis menu`
  - `chore(f01): add CI cache`
- **Tick tasks** (`- [ ]` → `- [x]`) in the feature file **in the same commit** that completes them. Update the status in the feature file and in `development/README.md` when a feature starts (🟨) or finishes (✅).
- **Decisions:** when a decision changes, add a dated row to the decision log in `development/00-vision-and-decisions.md` rather than silently rewriting old text.
- Open a pull request per branch that links the feature file. Never push directly to `main`.

## Product rules (apply to all code)

- **Bilingual:** every user-facing string exists in **both** `en` and `pt-BR` (next-intl message files; MDX per locale for Learn articles). No hard-coded UI text.
- **Global:** use global datasets in core features. National data (ANA, INMET, USGS…) only as optional add-ons. Seasons are hemisphere-aware (never just "winter").
- **Traceable numbers:** every number shown on screen includes its **data source** and **update time**. Show a "delayed" badge when data is late.
- **Honesty:** ENSO-based tendencies are labelled "tendency, not a forecast" and shown next to official seasonal forecasts. Oscila is not an official warning service.
- **Main ENSO index:** RONI (NOAA's official index since Feb 2026), with ONI shown alongside.
- **Free tier first:** heavy work runs in scheduled jobs that write pre-computed files; the website mostly reads files. Avoid designs that need an always-on server.
- **Accessibility:** text contrast ≥ 4.5:1, real buttons and links, keyboard navigation, respect reduced-motion. Colour scales are colour-blind safe (blue/orange, not red/green).
- **Design:** use the design tokens from F03 (dark-first theme). No hard-coded colours.

## Secrets and data

- Never commit secrets or API keys. Use `.env.example` with placeholder values; real values go in GitHub/host secrets.
- The Claude API key (F12) is used **only** in server-side code.
- Respect each data provider's usage policy and citation requirements. Add every new dataset to `development/reference/data-sources.md` and the site's credits page.
