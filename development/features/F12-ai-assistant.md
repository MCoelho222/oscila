# F12 — "Ask Oscila" AI assistant (Claude) + feedback

| | |
|---|---|
| **Phase** | 2 (help + explanations) → 3 (data tools) → 5 (feedback summaries, "explain this alert") |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f12-ai-assistant` |
| **Depends on** | F01 (server routes), F04, F11 (knowledge base); later F02/F13/F15 (data tools), F14 (signed-in limits) |

## Goal

An assistant on every page that:

1. **Helps people use Oscila** ("How do I save my basin?", "Where do I download this?").
2. **Explains and interprets** ("What does RONI +2.4 mean?", "Is this reservoir level unusual?"), in plain language and in the user's language, using the data on the current page.
3. **Collects feedback** (what is confusing or missing) into the `feedback` table.

## How it is built

- **Claude API**, called only from Next.js server-side route handlers (official TypeScript SDK, streaming). The API key never reaches the browser.
- **Default model: Claude Haiku 5.5** (fast, very cheap). Optionally hand hard interpretation questions to **Claude Sonnet 5.5**.
- **Prompt caching** for the fixed part (system prompt, tool definitions, glossary).

### Tools (function calling)

| Tool | Returns | Phase |
|---|---|---|
| `search_learn(query)` | Passages from Learn articles, glossary, docs (bilingual) | 2 |
| `get_page_context()` | Current page, chart, selected place, date | 2 |
| `save_feedback(text, rating)` | Stores feedback | 2 |
| `get_enso_status()` | Latest RONI/ONI, weekly Niño, official alert, update time | 2–3 |
| `get_place_summary(lat, lon)` | Quick Answer data: composites, outlook, anomalies | 3 |
| `get_river_reservoir(id)` | Flow / level, percentile, ENSO-conditioned stats | 4 |

### Grounding rules (system prompt)

- Answer only from tool results and Learn content; name the source and date of every number.
- Say clearly when something is uncertain or outside Oscila's scope.
- Never present ENSO tendencies as guarantees. For decisions with real consequences (reservoir operation, emergencies), point to official agencies.
- Reply in the user's language (EN or PT‑BR).

## Cost: the one part that is not free

The Claude API has **no free tier**; new accounts don't include free credits (prepaid credits, minimum US$5).

- Claude Haiku 5.5: **$0.10 per million input tokens and $0.50 per million output tokens** (prompts up to 100k tokens); cache hits $0.01 per million.
- Estimate: a typical question (about 6k input tokens, mostly cached, plus about 500 output tokens) ≈ **US$0.0005–0.001**, so **10,000 questions ≈ US$5–10**. Check this against real usage.
- Weekly feedback summaries can use the **Batch API** (50% discount).
- Ask Anthropic about academic/research discounts if a university partner joins.
- Source: https://platform.claude.com/docs/en/about-claude/pricing

## Guardrails

- Monthly **spend limit** in the Claude Console; graceful "assistant resting until next month" message.
- Daily limits: e.g., 5 questions/day anonymous, 30/day signed in (`assistant_usage` table).
- Cloudflare Turnstile; maximum message and conversation length.
- No personal data sent beyond the question and page context; conversations not stored by default (opt-in only).

## Tasks

- [ ] Chat UI: floating "Ask Oscila" button + side panel (F03), streaming, EN/PT‑BR
- [ ] Route handler `/api/assistant` with the Claude SDK, streaming, tool loop
- [ ] System prompt (versioned file) + prompt caching
- [ ] `search_learn`: chunk Learn content; simple keyword/BM25 search first (embeddings later if needed)
- [ ] `get_page_context`, `save_feedback`
- [ ] Rate limiting + usage counters + Turnstile
- [ ] Spend monitoring (Console limit + weekly usage report)
- [ ] Evaluation set: ~50 typical questions (EN + PT‑BR) with expected key points; run before each prompt change
- [ ] Phase 3: data tools; Phase 5: feedback summary job (Batch API), "explain this alert"

## Acceptance criteria

- Answers cite source and date for every number.
- At least 90% of evaluation questions are answered correctly and in the right language.
- Hitting the daily limit or the budget shows a friendly message; the rest of the site is unaffected.
