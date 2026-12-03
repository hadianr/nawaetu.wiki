# Releases

Maintainers release from an up-to-date `main`:

```bash
./scripts/release.sh v1.x.x
```

The script updates `package.json`, `package-lock.json`, `src/config/app-config.ts`, the version badges and `CHANGELOG.md` so version metadata stays consistent.

Full steps, including the Android (Google Play) release: [`docs/RELEASE_WORKFLOW.md`](https://github.com/hadianr/nawaetu/blob/main/docs/RELEASE_WORKFLOW.md). Published versions: [Releases](https://github.com/hadianr/nawaetu/releases).
