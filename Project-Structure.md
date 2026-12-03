# Project Structure

| Path | What lives there |
| :--- | :--- |
| `src/app/` | Next.js App Router pages, layouts, server actions and API routes (`src/app/api/`) |
| `src/components/` | Shared and feature UI; reuse primitives in `src/components/ui/` |
| `src/hooks/`, `src/context/` | Client behaviour and shared React state |
| `src/core/repositories/`, `src/core/infrastructure/storage/` | Persistence boundaries; trace these before changing stored data or sync |
| `src/lib/` | Shared logic: auth, validation, rate limiting, external integrations |
| `src/db/schema.ts`, `drizzle/` | Database schema and migration history |
| `src/data/`, `src/data/translations/` | Content and English/Indonesian locales |
| `public/` | Static assets |
| `android/` | Android app wrapper (Google Play) |
| `extension/` | Chrome extension |
| `scripts/`, `.github/workflows/` | Maintenance scripts and CI |
| `docs/` | Design plans and maintainer guides |

Imports from `src/` use the `@/` alias. See [`AGENTS.md`](https://github.com/hadianr/nawaetu/blob/main/AGENTS.md) for the full working conventions.
