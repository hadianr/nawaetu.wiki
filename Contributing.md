# Contributing

Start with [`CONTRIBUTING.md`](https://github.com/hadianr/nawaetu/blob/main/CONTRIBUTING.md). Contributions are accepted under the [Contributor License Agreement](https://github.com/hadianr/nawaetu/blob/main/CLA.md). The key rules:

- **Commits:** Conventional Commits, e.g. `fix(quran): ...`, `feat(dhikr): ...`, `docs: ...`.
- **Two languages:** every user-facing text needs English (`en`) and Indonesian (`id`) through the existing locale files in `src/data/translations/`.
- **Religious content:** preserve Arabic text and source references. Text copied from licensed sources (HadeethEnc, QuranEnc) stays unchanged.
- **Honorific:** in text Nawaetu writes itself, write "Prophet Muhammad SAW" (English) or "Nabi Muhammad SAW" (Indonesian), never "Nabi SAW" alone and never the ligature ﷺ. `src/data/honorific.test.ts` enforces this.
- **UI:** use existing theme variables and accessible primitives; check all themes, keyboard access and mobile layouts.
- **Security:** keep credentials and database access on the server; keep API auth, ownership checks, validation and rate limiting.

## Before opening a PR

```bash
npm run lint
npm run typecheck
npm run test:run
npm run build
```

CI also enforces 80% line coverage. Add or update focused tests when behaviour changes.
