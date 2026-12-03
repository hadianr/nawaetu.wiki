# Getting Started

## Prerequisites
- Node.js 24.x
- npm (the repository uses `package-lock.json`)

## Install and run

```bash
git clone https://github.com/hadianr/nawaetu.git
cd nawaetu
npm ci
cp .env.example .env.local   # fill in the values you need; never commit secrets
npm run dev
```

Open http://localhost:3000.

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Local development server |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript validation |
| `npm run test:run -- <test-file>` | Focused Vitest tests |
| `npm run test:run` | Full test suite |
| `npm run build` | Production build (webpack) |

Database integration tests need a disposable PostgreSQL database; see [`.github/workflows/integration.yml`](https://github.com/hadianr/nawaetu/blob/main/.github/workflows/integration.yml). Never point tests at production.

## Tech stack (short)
Next.js App Router, React, TypeScript (strict), Drizzle ORM on PostgreSQL (Supabase), NextAuth v5, Upstash Redis rate limiting, Firebase push, Tailwind CSS v4 with shadcn/Radix UI, Vitest, Sentry. Full list in the [README](https://github.com/hadianr/nawaetu/blob/main/README.md#%EF%B8%8F-tech-stack); versions are pinned in [`package.json`](https://github.com/hadianr/nawaetu/blob/main/package.json).
