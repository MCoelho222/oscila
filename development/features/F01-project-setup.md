# F01 — Project setup

| | |
|---|---|
| **Phase** | 0 |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f01-project-setup` |
| **Depends on** | — |
| **Used by** | everything |

## Goal

A clean, free-to-run monorepo with the Next.js web app, the Python data and analysis services, CI, and deployment, so every later feature has a home.

## Repository layout (proposal)

```
oscila/
├── apps/
│   └── web/                 # Next.js (TypeScript, App Router)
├── services/
│   ├── etl/                 # Python: download, check, compute, publish data (F02)
│   └── analysis-api/        # Python FastAPI: on-demand regional analysis (F13, F15)
├── packages/
│   └── shared/              # shared types / JSON schemas between web and services
├── development/             # these planning docs
├── .github/
│   ├── workflows/           # CI + scheduled ETL jobs
│   └── ISSUE_TEMPLATE/
├── LICENSE                  # MIT
├── README.md                # EN + PT‑BR
└── CONTRIBUTING.md
```

## Tech choices

| Area | Choice | Notes |
|---|---|---|
| Web | **Next.js** + TypeScript, App Router | Server route handlers for auth and the AI assistant (keys never in the browser) |
| Styling | Tailwind CSS + CSS variables from F03 tokens | Dark-first theme |
| Charts | Plotly.js or Apache ECharts | Decide in F05; ECharts is lighter for dashboards |
| Maps | MapLibre GL JS | Free and open; vector or raster tiles |
| Python | 3.12, `uv` or `poetry` for dependencies | `xarray`, `pandas`, `erddapy`, `duckdb`, `pymannkendall`, `geopandas`, `regionmask` |
| Analysis API | FastAPI | Deployed on a free tier (Render / Hugging Face Spaces) |
| Package manager (JS) | pnpm workspaces | |
| Lint/format | ESLint + Prettier; Ruff + Black (or Ruff format) | Run in CI |
| Tests | Vitest + Playwright (web); pytest (Python) | |

## Free-tier hosting (check limits before launch)

| Part | Option |
|---|---|
| Code + scheduled jobs | GitHub + GitHub Actions (free for public repos) |
| Data files (Parquet, JSON, Zarr, tiles) | Cloudflare R2 (free tier ~10 GB, no download fees) |
| Next.js app | Vercel Hobby, Cloudflare Workers (OpenNext), or Netlify. Check the non-commercial terms |
| Analysis API | Render free web service (sleeps after ~15 idle minutes) or Hugging Face Spaces |
| User DB + auth | Supabase free or Neon + Auth.js (see F14) |
| Email | Resend free tier (~100/day) |
| Bot protection | Cloudflare Turnstile |

## Tasks

- [x] Create the GitHub repo `oscila` (public), add MIT `LICENSE`
- [ ] pnpm workspace + `apps/web` with `create-next-app` (TypeScript, App Router, ESLint, Tailwind)
- [ ] `services/etl` and `services/analysis-api` Python projects with `pyproject.toml`
- [ ] Pre-commit hooks (Prettier, ESLint, Ruff)
- [ ] CI workflow: lint + test for web and Python on every PR
- [ ] Environment variables: `.env.example` files, secrets in GitHub / host settings (never committed)
- [ ] Deploy `apps/web` to the chosen free host (preview deploys per PR)
- [ ] Deploy a "hello" FastAPI to the free API host; health-check endpoint `/health`
- [ ] Cloudflare R2 bucket + read-only public URL for data files
- [ ] Issue templates: bug, data problem, translation, idea
- [ ] Copy `development/` into the repo

## Acceptance criteria

- `pnpm dev` runs the web app locally; `uv run` (or poetry) runs the ETL and API locally.
- A PR shows green CI and a preview URL.
- The live site shows a placeholder page in EN and PT‑BR (with F04).

## Open questions

- Vercel vs Cloudflare for Next.js (Cloudflare is friendlier for commercial use later; Vercel is simpler)
- `uv` vs `poetry`
