# Oscila — development docs

*El Niño & La Niña, made clear · El Niño e La Niña, de forma clara*

This folder holds the plan for building Oscila, broken into **features**. Each feature has its own file, its own branch, and its own commits, so the work stays organised and easy to review.

## Folder map

```
development/
├── README.md                  ← you are here (how to use these docs)
├── 00-vision-and-decisions.md ← why Oscila exists, who it is for, decisions taken
├── roadmap.md                 ← phases and the order to build features
├── features/                  ← one file per feature (F01 … F17)
├── reference/                 ← shared material used by many features
│   ├── data-sources.md        ← every dataset: what, where, how, API key or not
│   ├── public-dashboards.md   ← official dashboards to link or embed
│   ├── papers.md              ← scientific papers with links
│   ├── glossary.md            ← EN / PT‑BR glossary
│   └── design-references.md   ← style direction from the reference images
└── archive/
    └── full-plan-v0.3.md      ← the original single-file plan (read-only history)
```

## Feature index

| ID | Feature | Phase | Status |
|---|---|---|---|
| [F01](features/F01-project-setup.md) | Project setup (monorepo, Next.js, CI, hosting) | 0 | ⬜ Not started |
| [F02](features/F02-data-pipeline.md) | Data pipeline (ETL, storage, scheduling) | 0–1 | ⬜ |
| [F03](features/F03-design-system.md) | Design system & brand | 0–1 | ⬜ |
| [F04](features/F04-i18n-and-global.md) | Bilingual (EN + PT‑BR) & global-from-day-1 | 0 | ⬜ |
| [F05](features/F05-enso-now-home.md) | ENSO Now home page + Quick Answer | 1 | ⬜ |
| [F06](features/F06-ocean-surface.md) | Ocean Surface (SST maps) | 1 | ⬜ |
| [F07](features/F07-subsurface.md) | Under the Surface (TAO, heat content) | 2 | ⬜ |
| [F08](features/F08-atmosphere.md) | Atmosphere (SOI, winds, OLR) | 2 | ⬜ |
| [F09](features/F09-forecasts.md) | Forecasts | 2–5 | ⬜ |
| [F10](features/F10-history-compare.md) | History & Compare | 2 | ⬜ |
| [F11](features/F11-learn.md) | Learn (articles, papers, glossary) | 2 | ⬜ |
| [F12](features/F12-ai-assistant.md) | "Ask Oscila" AI assistant (Claude) + feedback | 2–5 | ⬜ |
| [F13](features/F13-my-region.md) | My Region analysis lab | 3–5 | ⬜ |
| [F14](features/F14-accounts-and-alerts.md) | Accounts, saved places & alerts | 3–5 | ⬜ |
| [F15](features/F15-rivers-and-reservoirs.md) | Rivers & Reservoirs | 4 | ⬜ |
| [F16](features/F16-other-climate-drivers.md) | Other climate drivers (IOD, Atlantic, MJO…) | 6 | ⬜ |
| [F17](features/F17-open-source-and-partnerships.md) | Open source, credits & partnerships | 0 → ongoing | ⬜ |

Status legend: ⬜ not started · 🟨 in progress · ✅ done · ⏸ paused

## How to work with these files

1. **Pick a feature** from the roadmap. Read its file: goal, scope, tasks, acceptance criteria.
2. **Create a branch** with the name suggested in the file, e.g. `feature/f05-enso-now`.
3. **Work through the task checklist** (`- [ ]` → `- [x]`). Tick tasks in the same commit that completes them, so the docs always match the code.
4. **Commit with the feature ID in the scope** (Conventional Commits):
   ```
   feat(f05): add RONI status card
   fix(f02): handle missing TAO buoy days
   docs(f13): update analysis menu
   chore(f01): add GitHub Actions cache
   ```
5. **Open a pull request** that links the feature file. Merge when the acceptance criteria are met.
6. **Update the status** in this README and in the feature file.
7. If a decision changes, add a line to `00-vision-and-decisions.md` (decision log) instead of silently editing old text.

## Conventions

- **One feature = one branch = one or more PRs.** Big features can be split into smaller PRs (e.g., `feature/f13-my-region-eda`, `feature/f13-my-region-trends`).
- **IDs never change.** If a feature is dropped, mark it ⏸ or "dropped" and keep the file.
- **Cross-links:** features say which others they depend on ("Depends on: F02, F04").
- **Data details live in `reference/data-sources.md`**. Features link to it instead of repeating endpoints.
- **Language:** docs in English. All user-facing text must exist in EN and PT‑BR (see F04).
