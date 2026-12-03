# Quran

<img src="https://raw.githubusercontent.com/hadianr/nawaetu/main/public/images/readme/quran.png" width="240" alt="Quran reader showing Al-Fatihah">

The Quran reader at [/quran](https://nawaetu.com/quran) has all 114 surahs.

- **Mushaf and list mode**: Uthmani script from the Quran.com API.
- **Verse-by-verse audio**: murattal by Mishary Rashid Al-Afasy.
- **Tajweed colours** to help reading.
- **Translations**: Indonesian (Kemenag) and English, plus transliteration.
- **Bookmarks and last read**: continue where you stopped; reading position syncs to your account.
- **Reading time**: time spent reading is tracked (`/api/quran/sync-time`) and shown on [/stats](https://nawaetu.com/stats).

Each surah has its own server-rendered page (`/quran/[id]`) so it can be found through search engines. Arabic text is preserved exactly; see [[Content Sources]].
