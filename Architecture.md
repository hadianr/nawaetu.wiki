# Architecture

## Stack

| Layer | Technology |
| :--- | :--- |
| Framework | Next.js App Router, React, TypeScript (strict) |
| Database | PostgreSQL (Supabase, transaction pooler) with Drizzle ORM |
| Auth | NextAuth v5 |
| Rate limiting | Upstash Redis |
| Push | Firebase Admin SDK (FCM), scheduled by cron-job.org |
| AI | Google Gemini → Groq → OpenRouter (fallback chain) |
| External APIs | Aladhan (prayer times), Quran.com (mushaf and audio) |
| UI | Tailwind CSS v4, shadcn/ui (Radix), Framer Motion, dotLottie, Recharts |
| PWA | `@ducanh2912/next-pwa` |
| Monitoring | Sentry, Vercel Speed Insights |
| Tests | Vitest, 80% line coverage gate, CodeQL |
| Hosting | Vercel; infrastructure supported by Biznet Gio Cloud |

## How it fits together

```
Browser (PWA, localStorage, offline)
   │  sync queue / pull
   ▼
Next.js on Vercel ── API routes (auth, validation, rate limit)
   ├── PostgreSQL (Drizzle)        user data, progress, ledger
   ├── Upstash Redis               rate limits
   ├── Gemini / Groq / OpenRouter  Tanya Nawaetu
   ├── Firebase (FCM)              push notifications
   └── Aladhan, Quran.com          prayer times, Quran
cron-job.org ─▶ /api/notifications/prayer-alert, /api/notifications/streak-reminder
```

## API routes (`src/app/api/`)

| Area | Routes |
| :--- | :--- |
| Auth | `auth/[...nextauth]` |
| User and sync | `user/sync`, `user/pull`, `user/sync-guest`, `user/full-data`, `user/profile`, `user/settings` |
| Intentions | `intentions/daily`, `reflect`, `today`, `history`, `claim` |
| AI | `mentor-ai/history`, `mentor-ai/history/[id]` |
| Ramadan and fasting | `ramadhan/fasting`, `fasting/qadha`, `taraweh`, `daily-log`, `summary`, `insight` |
| Quran | `quran/sync-time` |
| Notifications | `notifications/subscribe`, `preferences`, `prayer-alert`, `streak-reminder`, `test-push` |
| Payments and rewards | `payment/create`, `payment/webhook`, `payment/sync`, `rewards/support` |
| Other | `location/reverse`, `stats/global`, `feedback`, `analytics`, `health`, `system/version`, `maintenance/cleanup` |

## Database tables (`src/db/schema.ts`)

| Group | Tables |
| :--- | :--- |
| Accounts | `user`, `session`, `transaction`, `push_subscription`, `user_feedback` |
| Worship and habits | `intention`, `daily_activities`, `user_completed_missions`, `user_excused_days` |
| Progress | `hasanah_ledger`, `user_progress_state`, `user_streak_days`, `user_streak_state` |
| Reading | `bookmark`, `user_reading_state`, `sirah_user_progress`, `sirah_bookmarks` |
| Ramadan | `ramadhan_fasting_log`, `ramadhan_taraweh_log`, `ramadhan_daily_log` |
| AI | `chat_sessions` |

Migrations are in [`drizzle/`](https://github.com/hadianr/nawaetu/tree/main/drizzle).

## Security
Server credentials and database access stay on the server. API routes keep authentication, ownership checks, input validation (`src/lib/validations`) and rate limiting (`src/lib/rate-limit.ts`). Report vulnerabilities through [`SECURITY.md`](https://github.com/hadianr/nawaetu/blob/main/SECURITY.md).

See also: [[Project Structure]] · [[Sync and Data]].
