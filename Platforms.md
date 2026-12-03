# Platforms

| Platform | Status | Where |
| :--- | :--- | :--- |
| **Web app** | Live | [nawaetu.com](https://nawaetu.com) |
| **Installable PWA** | Live | "Add to Home Screen" / "Install app" from the browser |
| **Chrome extension** | Live | [Chrome Web Store](https://chromewebstore.google.com/detail/elddliccajcidlimekafehldjjkdjima) |
| **Android** | In closed testing on Google Play | Wrapper in [`android/`](https://github.com/hadianr/nawaetu/tree/main/android) |

## Web app and PWA
The main app. Works offline for many features (data is kept in the browser and synced when you sign in). Installable on Android, iOS and desktop.

## Chrome extension
A standalone side panel with prayer times, adzan notifications, Quran and dhikr. It calls public APIs directly and does not embed nawaetu.com. Source: [`extension/`](https://github.com/hadianr/nawaetu/tree/main/extension).

## Android
A Trusted Web Activity (TWA) wrapper around the web app, so updates to nawaetu.com reach the Android app without a store release. Release notes: [`docs/RELEASE_WORKFLOW.md`](https://github.com/hadianr/nawaetu/blob/main/docs/RELEASE_WORKFLOW.md#-android-app-google-play).
