# Nur — Quran & Sunnah

Complete offline Qur'an and Sunnah app for Android. No accounts, no ads,
no analytics, no backend.

## Download — v1.0.4 (latest)

- **Latest APK:** https://github.com/ashraf0786-alt/Nur.apk/releases/latest/download/Nur.apk
- **v1.0.4:** https://github.com/ashraf0786-alt/Nur.apk/releases/download/1.0.4/Nur.apk

- File: **Nur.apk** — 435,556,311 bytes (**415.4 MiB**)
- SHA-256: `a2ceed166e74411df316c02db191e11471fddca0792c912253c5a2cf3969d1f4`
- Package: `org.nur.quran` · versionName **1.0.4** · versionCode **6**
- Minimum Android: **6.0 (API 23)** · target/compile: **Android 14 (API 34)**
- Self-signed APK: enable install from unknown sources, then open the downloaded file.

![Home](https://github.com/ashraf0786-alt/Nur.apk/releases/download/1.0.4/01-home.png)
![Surah reader](https://github.com/ashraf0786-alt/Nur.apk/releases/download/1.0.4/02-surah-reader.png)
![Hadith](https://github.com/ashraf0786-alt/Nur.apk/releases/download/1.0.4/03-hadith.png)
![Settings & translations](https://github.com/ashraf0786-alt/Nur.apk/releases/download/1.0.4/04-settings-translations.png)

## What's new in 1.0.4

- Roman Urdu (Maududi) is now the default second translation
- Translation picker: searchable, grouped alphabetically (132 editions, 81 languages)
- Font customization: Arabic, translation/contents (translations, transliteration,
  tafsir, hadith, du'as), and app UI text size
- RTL translation editions render right-aligned

## Contents

The app contains the Qur'an in **15 scripts** (6,236 verses, 114 surahs),
**132 translations** across **81 languages**, **3 transliterations**,
**16 tafsir editions** (9 languages), **17 hadith collections**
(50,884 narrations), the 14-part knowledge library, CSV exports and the
SQLite database (`quran_sunnah.db`). Reading works fully offline.
Recitation audio is streamed (597 reciter links) and requires a network
connection; in the Android app it keeps playing in the background / with
the screen off.

Older releases: [1.0.3](https://github.com/ashraf0786-alt/Nur.apk/releases/tag/1.0.3)
(SHA-256 `ad9f8ab1d4465d764d12ee16de7511beaf4ad62df8dc806285d03e437067c581`),
[1.0.1](https://github.com/ashraf0786-alt/Nur.apk/releases/tag/1.0.1).

## ⚠️ Upgrading from 1.0.3 or earlier — read this first

v1.0.4 is signed with a **new signing key** (the v1.0.3 key/password was
lost), so Android will **not** install it over an older version — you will
get a signature-conflict / "app not installed" error if you try.

Correct upgrade order:

1. **Export your data in the old app first** (see "Backup & restore" below).
2. Uninstall the old version.
3. Install v1.0.4 fresh.
4. Import your backup, then re-grant permissions and re-download offline cache.

> If you uninstall the old version *before* exporting, your bookmarks,
> settings, last-read position and tracker history are deleted with the
> app's WebView storage and cannot be recovered from inside the app.

## Backup & restore (from any previous version)

Nur stores your personal data on the device (WebView `localStorage`, keys
`nur.settings`, `nur.bookmarks`, `nur.lastRead`, `nur.tracker`). The only
supported backup is the in-app export.

### Back up — on the previous version (e.g. 1.0.3), before uninstalling

1. Open the **old** Nur app.
2. Go to **Settings → Offline & data → Export my data**.
3. A file named `nur-backup-YYYY-MM-DD.json` is downloaded
   (usually in your `Download` folder). This is a JSON file (format
   version 1) containing:
   - **settings** — theme, Arabic/translation/UI fonts and sizes,
     script, primary/secondary translation, transliteration, tafsir,
     reciter, prayer calculation method/madhab, prayer location,
     reminder toggles and times, daily goal
   - **bookmarks** — verse and hadith bookmarks
   - **lastRead** — where you stopped reading
   - **tracker** — reading history: days, verses read, minutes,
     sessions, streaks
4. Copy that file somewhere safe *outside* the app — e.g. keep a second
   copy in cloud storage, on a computer, or send it to yourself.
   Verify it is not empty and opens as text containing `"app": "Nur"`.

### Restore — on v1.0.4, after a fresh install

1. Install v1.0.4 (uninstall the old version first — see above).
2. Open Nur and go to **Settings → Offline & data → Import**.
3. Choose your `nur-backup-….json` file and wait for
   **"Backup imported — reloading"**. Import *replaces* your current
   settings/bookmarks/last-read/tracker with the file's contents
   (there is no merge), then the app reloads automatically.
4. Check: your bookmarks, last-read position, settings and tracker
   history/streak are back.

### What the backup does *not* carry — redo these after restoring

- **Offline cache** — "Download core" and "Download all hadith"
  (~260 MB) content is not in the backup. Re-download it under
  **Settings → Offline & data** if you want it offline again.
  (The Qur'an/hadith/tafsir library itself is bundled in the APK.)
- **Android permissions** — notifications, location, exact alarms
  (Android 12+) and any battery exemption must be granted again.
  Reminder *alarms* are rebuilt automatically from your restored
  settings when the app loads, once notification permission exists.
- **Recitation downloads** — audio is streamed, not stored in the backup.

### Troubleshooting

- *"Could not read that backup file"* — the file was edited, renamed to
  something else, or is not a Nur export. Re-export from the old app and
  import the untouched `nur-backup-….json`; do not edit it.
- *Already uninstalled the old version without exporting?* — check
  whether you previously copied a `nur-backup-*.json` file to
  Downloads/cloud/another folder; that is the only copy that can be
  imported. Otherwise the old app data is gone.
- The same backup file also works for future same-signature updates:
  export before updating, import after, using the same two buttons.


## Sources & references

Full documentation of the Qur'an and Hadith sources, licenses, and reference
systems (verse keys, hadith numbering, grades, tafsir and knowledge-base
references) is in **[SOURCES.md](SOURCES.md)**. Inside the app it is also
available at **Settings → Sources & licenses**. The datasets keep their own
licenses and attribution — see SOURCES.md §1 and §9 for a known drift note
about the documents bundled inside the v1.0.4 APK.

## License

App code: MIT — see `LICENSE`. Bundled Qur'an, translation, hadith and
tafsir datasets retain their own terms; see **Sources & licenses** in the
app and `data/json/sources.json` in the APK.
