# Sync and Data

The app works fully offline from `localStorage`. A signed-in user's changes are queued and sent to `POST /api/user/sync`; changes from other devices are pulled back through `GET /api/user/pull` and merged. Guests never sync; their data is imported once when they sign up (`/api/user/sync-guest`).

```
screen edits storage ─▶ tracker ─▶ queue (localStorage) ─▶ drain ─▶ POST /api/user/sync ─▶ database + ledger
screens read storage ◀─ merge ◀─ pull ◀─ GET /api/user/pull ◀──────────────────────── other devices
```

When changing persistence:
- Preserve guest data, offline behaviour and sync.
- Handle retries and duplicate requests without losing user data.
- Review schema changes and migration SQL together. Applying migrations or `db:push` against a shared database needs explicit maintainer approval.

Full detail, the safety rules, how to add something that syncs, and known gaps: [`docs/SYNC_ARCHITECTURE.md`](https://github.com/hadianr/nawaetu/blob/main/docs/SYNC_ARCHITECTURE.md).
