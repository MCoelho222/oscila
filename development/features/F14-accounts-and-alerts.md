# F14 — Accounts, saved places & alerts

| | |
|---|---|
| **Phase** | 3 (accounts, saved places) → 5 (alerts) |
| **Status** | ⬜ Not started |
| **Branch** | `feature/f14-accounts` then `feature/f14-alerts` |
| **Depends on** | F01, F04, F13 (place definitions); F02/F15 (alert conditions) |
| **Used by** | F12 (higher limits for signed-in users) |

## Goal

Without an account everything is open. A **free account** lets users **save places**, **receive alerts**, keep their language, and ask the assistant more questions.

## Features

- **Sign-up / sign-in:** email magic link (plus Google/GitHub later); Turnstile on sign-up.
- **Saved places:** points, cities, basins or polygons, with a nickname ("Cantareira reservoir", "Home").
- **"My Oscila" page:** saved places with mini Quick Answers, alert settings, language, data export, delete account.
- **Alerts** (per place, chosen by the user):
  - ENSO status changes (Watch → El Niño → ends; strength class changes)
  - Monthly "your place this season" summary
  - River flow or reservoir level below a chosen percentile (F15)
  - Drought index (SPI/SSI) crosses a threshold (F13/F15)
  - Official seasonal outlook strongly wet or dry (F09)
- **Channels:** email, web push, Telegram (maybe WhatsApp later).

## How alerts work

After each data update, a scheduled job (GitHub Actions) evaluates every active rule, compares it with the last state, and sends only **changes**. No duplicates, at most one digest per user per day. Each message has a "why am I getting this" line and a one-click unsubscribe. From Phase 5 it can include an "explain this alert" paragraph (F12).

## Data model

| Table | Main fields |
|---|---|
| `users` | id, email, language, created_at (auth provider) |
| `places` | id, user_id, name, type (point/basin/polygon), geometry (GeoJSON), created_at |
| `alert_rules` | id, place_id, kind, threshold, channel, active |
| `alert_log` | id, rule_id, sent_at, message |
| `feedback` | id, user_id (optional), page, rating, text, created_at |
| `assistant_usage` | user_id or anonymous id, date, message_count |

Use **Row Level Security** so users can only read and write their own rows.

## Privacy (LGPD / GDPR)

- Collect the minimum: email plus places.
- Clear bilingual privacy policy; explicit consent for emails.
- One-click "delete my account and data"; data export (JSON).
- Never sell or share data.

## Free-tier options

Supabase (Auth + Postgres + RLS; free projects pause after inactivity) **or** Neon Postgres + Auth.js. Email: Resend free (~100/day); prefer web push and Telegram to save quota.

## Tasks

- [ ] Decide the auth provider (open question)
- [ ] Auth flows (magic link), session handling in Next.js
- [ ] DB schema + migrations + RLS policies
- [ ] Save place from F05/F13/F15 pages
- [ ] "My Oscila" page
- [ ] Alert rule editor
- [ ] Alert evaluation job + channel senders (email, web push, Telegram)
- [ ] Unsubscribe links, digest logic, `alert_log`
- [ ] Privacy policy + terms (EN + PT‑BR), account deletion and export

## Acceptance criteria

- A user can sign up, save 3 places, set an alert, and receive a test alert in their language.
- Deleting the account removes all their rows.
- Alerts never repeat the same message for the same event.
