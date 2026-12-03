# About Nawaetu

Nawaetu is a free, ad-free Muslim app that turns daily worship into a habit that starts with intention (*niat*), with religious content that shows its sources. It is live at [nawaetu.com](https://nawaetu.com), available in English and Indonesian, and open source.

## The problem

1. **Worship tools are scattered.** Prayer times, Quran, dhikr and fasting usually live in separate apps or separate corners of one app, with nothing connecting them to a daily habit.
2. **Religious content often has no source.** Hadith and quotes circulate without attribution or grade, so readers cannot check what they share.
3. **AI answers without references.** General chatbots answer religious questions confidently, without pointing to the Quran or hadith they rely on.
4. **Motivation fades.** Counters track numbers, but not *why* someone worships.

## The solution

One app that links intention, worship and learning: a morning intention and evening reflection, prayer times, Qibla, a Quran with tajweed and audio, hadith and duas with attribution and grade, Sirah in three formats, and an AI assistant designed to cite references.

## What makes Nawaetu different

| Aspect | Utility-first apps | Nawaetu |
| :--- | :--- | :--- |
| **Core focus** | Prayer times, counters, reminders | **Intention first**: the reason behind your worship |
| **Reflection** | Counters and passive reminders | **Muhasabah journal**: morning intention, evening reflection |
| **Religious content** | Varies by app | **Source shown with the text**: attribution, grade and a link, kept exactly as published |
| **Islamic Q&A** | Articles and text search | **Tanya Nawaetu**: cites Quran and hadith, says when a source cannot be confirmed |
| **Motivation** | Counters and streaks | **Seven journey stages** named after the practice, no spiritual titles, forgiving streaks, udzur mode |
| **Ads** | Varies | None |
| **Source code** | Typically closed | Open source (AGPLv3) |

## Why now

| Signal | Figure |
| :--- | :--- |
| Muslims in Indonesia | about 246 million, 87% of the population (2024) |
| Global Muslim consumer spending | $2.6 trillion in 2024, projected $3.56 trillion by 2029 |
| Demand for Muslim apps | Muslim Pro passed 150 million downloads (2023) |

Sources are listed in the [README](https://github.com/hadianr/nawaetu/blob/main/README.md#why-now).

## At a glance

Figures as of 27 November 2026 (see the [README](https://github.com/hadianr/nawaetu/blob/main/README.md#at-a-glance) for the latest). Live counters come from the public endpoint [`/api/stats/global`](https://nawaetu.com/api/stats/global).

| Area | Figure |
| :--- | :--- |
| Registered accounts | 286 (guests are not counted) |
| Active users in 2026 | 889 (Google Analytics) |
| Missions completed | 844 |
| Prayers logged | 587 |
| Intentions written | 217 |
| Quran | All 114 surahs, verse-by-verse audio, tajweed colours, Indonesian and English |
| Hadith and dua | 122 selected sahih and hasan hadith and 50 duas, each with attribution and grade |
| Sirah | 3 formats: concise book, 50-chapter complete Sirah, 13-chapter timeline |
| Delivery | 90 releases and 1,400+ commits since January 2026 |
| Quality | 1,000+ automated tests, 80% coverage gate in CI, CodeQL scanning |

## Milestones

| When | Milestone |
| :--- | :--- |
| January 2026 | First commit |
| 2026 | Web app live: intention journal, missions, Hasanah levels, prayer check-in, Quran, hadith and dua, tasbih, fasting and Ramadan tools |
| October 2026 | Content pages server-rendered for search and AI search (`llms.txt`, structured data) |
| November 2026 | Sirah in three formats, including Shaykh Haytham Sarhan's concise book with his written permission |
| November 2026 | Brand refresh: flat vector logo, light default theme, two-font system, WCAG AA contrast in every theme |
| November 2026 | Udzur mode for haid and nifas |
| November 2026 | Chrome extension on the Chrome Web Store |
| November 2026 | Stats and progression revamp: seven journey stages, a personal stats message, "Worship Together" card |
| December 2026 | Android app submitted to Google Play (closed testing) |

## Team

**Hadian Rahmat**, founder and maintainer ([@hadianr](https://github.com/hadianr)).
