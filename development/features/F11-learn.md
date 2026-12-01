# F11 — Learn

| | |
|---|---|
| **Phase** | 2 (first articles) → ongoing |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f11-learn` |
| **Depends on** | F03, F04 |
| **Used by** | F12 (the assistant searches Learn content), every page ("Why?" links) |

## Goal

A friendly, visual place to understand El Niño and La Niña, **in EN and PT‑BR**, for students and the curious public. It also serves as the knowledge base for the AI assistant.

## First articles (MDX, one per locale)

1. What is ENSO? El Niño, La Niña, neutral
2. The Walker circulation and the trade winds (diagram)
3. The thermocline: the ocean's "water table" (diagram)
4. Bjerknes feedback: the engine of El Niño
5. Kelvin waves and the recharge–discharge "tank"
6. The Southern Oscillation (SOI)
7. How we measure ENSO: Niño boxes, ONI vs RONI, why RONI now
8. Teleconnections: how the Pacific changes weather far away (animated arcs map)
9. Impacts around the world, with a section on Brazil and South America
10. ENSO, rivers and reservoirs (for water managers)
11. ENSO and climate change: what we know and what is uncertain
12. How to read Oscila's charts (anomaly, percentile, composite, probability)

## Also on Learn

- **Glossary** (EN/PT‑BR) from `../reference/glossary.md`
- **Key papers** with links from `../reference/papers.md`
- **Public dashboards** from `../reference/public-dashboards.md`
- **Data sources & credits** page (shared with F17)

## Tasks

- [ ] MDX setup per locale; article layout with diagrams and "try it live" links
- [ ] Diagrams (SVG, brand style): Walker circulation normal vs El Niño, thermocline tilt, recharge–discharge
- [ ] Articles 1–7 (Phase 2), 8–12 (later)
- [ ] Glossary page with search
- [ ] Papers and dashboards pages
- [ ] Export Learn content as plain text chunks for assistant search (F12)

## Acceptance criteria

- Each article exists in both languages, is reviewed by at least one person, and has a "last reviewed" date.
- Every data page has at least one "Why?" link into Learn.
