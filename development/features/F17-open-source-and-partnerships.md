# F17 — Open source, credits & partnerships

| | |
|---|---|
| **Phase** | 0 (license, repo basics) → ongoing |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f17-open-source` |
| **Depends on** | F01 |

## Goal

Run Oscila as a trustworthy open project: clear license, honest credits for every dataset, a clear disclaimer, and partners who help it grow.

## License and repo practice

- **Code:** MIT License.
- **Data:** stays under each provider's terms. NOAA data is public domain in the US; others (GEOGloWS, G-REALM, CHIRPS, …) ask for citation.
- **Repository basics:** README (EN + PT‑BR), CONTRIBUTING (incl. translations), CODE_OF_CONDUCT, issue templates (bug / data problem / translation / idea), public roadmap (`development/roadmap.md`).
- **"Data sources & credits" page** listing every dataset with citation and link (from `../reference/data-sources.md` and `../reference/papers.md`).
- **Disclaimer page:** Oscila is an information and education tool, not an official warning service. For warnings, follow national meteorological and water agencies.

## Partnerships (welcome)

| Type | Examples | What they could bring |
|---|---|---|
| Climate & ocean science | NOAA CPC / Climate.gov ENSO team, IRI (Columbia), CIIFEN (Ecuador), WMO regional climate centres | Scientific review, visibility |
| Brazilian institutions | INPE/CPTEC, CEMADEN, INMET, ANA, universities | Local data, validation, outreach |
| Water management | River basin committees, water utilities, hydropower operators | Real user feedback, reservoir data, case studies |
| Hydrology community | GEOGloWS, Hydroweb/Theia, GRDC | Data access, gauge-based bias correction |
| Education | Universities, schools, science museums, communicators | Learn content, translations, classroom use |
| Tech & funding | Cloud/AI nonprofit or research credit programs, open-source foundations, research grants (FAPESP, CNPq, CAPES) | Credits and funding to keep the service free |

## Tasks

- [ ] LICENSE (MIT), README (EN/PT‑BR), CONTRIBUTING, CODE_OF_CONDUCT
- [ ] Data sources & credits page
- [ ] Disclaimer + privacy + terms pages (with F14)
- [ ] One-page bilingual project summary (PDF) for partners
- [ ] Live demo link + short video/GIF
- [ ] Partner contact list and outreach tracker (outside the repo or in a private doc)

## Acceptance criteria

- Every dataset used on the site appears on the credits page with its citation.
- A first conversation is held with at least two potential partners after the MVP is live.
