# Sources & references — Qur'an and Hadith in Nur

This document describes the sources, licenses, and reference systems used by
**Nur v1.0.4** (`Nur.apk`, SHA-256
`a2ceed166e74411df316c02db191e11471fddca0792c912253c5a2cf3969d1f4`).
Counts below were verified against `data/json/manifest.json` inside that APK
(generated 2026-11-11): 114 surahs, 6,236 verses (Hafs), 15 scripts,
132 translations in 81 languages, 3 transliterations, 16 tafsir editions in
9 languages, 597 reciter links, 17 hadith collections with 50,884 narrations,
and 14 knowledge datasets.

Paths below are relative to the app's web root — i.e. `assets/www/` inside the APK.

> **A note on authority.** Nur is a reader and a structured dataset; it is not
> a religious authority and issues no fatwas. The Qur'an and the authentic
> Sunnah are the primary sources. Every translation, tafsir and grading is a
> human work, is labelled as such, and is shown with its references so it can
> be verified. Consult qualified scholars for rulings.

---

## 1. Dataset sources and licenses

| Dataset | Publisher / source | License / terms | Used for |
| --- | --- | --- | --- |
| Qur'an Arabic text, scripts, translations, transliterations, reciter links | quran-json (risan) — https://quran-json.risanb.com | CC BY-SA 4.0 dataset; per-edition translation terms (see §5) | 15 Arabic scripts, 132 translations, 3 transliterations, 597 reciter links |
| Uthmani text & verse metadata | Tanzil Project — https://tanzil.net | CC BY 3.0; **verbatim copying only, modification not permitted** | Uthmani text; juz, hizb, quarter, page, ruku, manzil, sajda metadata |
| Roman Hindi edition (`hi-roman`) | Derived in Nur from the QuranEnc Hindi (Omari) edition via quran-json — https://quranenc.com/en/home/translations/22/ | Same terms as the source Hindi edition | Latin-script rendering of all 6,236 verses (see below) |
| Roman Urdu edition (`ur-maududi-roman`) | Abul A'ala Maududi (d. 1979), via quranromanurdu.com / fawazahmed0/quran-api — https://quranromanurdu.com/ | Underlying translation remains under copyright of its publishers; redistributed verbatim, non-commercially, with full attribution | Default second translation in v1.0.4; all 6,236 verses |
| Hadith Arabic + English texts | AhmedBaset/hadith-json — https://github.com/AhmedBaset/hadith-json | Repository license (see upstream repository) | 17 collections, 50,884 narrations |
| Hadith extra translations & grades | fawazahmed0/hadith-api — https://github.com/fawazahmed0/hadith-api | The Unlicense | Bengali, Urdu, Indonesian, Turkish, French, Russian, Tamil translations; scholarly grades where supplied |
| Tafsir editions | spa5k/tafsir_api, sourced from Quran.com / QUL (Tarteel) — https://github.com/spa5k/tafsir_api | Per-edition terms; attribution retained in `tafsir/index.json` | 16 editions in 9 languages (see §4) |
| Recitation audio | EveryAyah, MP3Quran, Islamic Network — https://everyayah.com | Publisher terms; **streamed only, not redistributed or bundled** | Playback (needs a connection) |
| Fonts (Amiri, Amiri Quran, Scheherazade New, Lateef, Noto Naskh, Reem Kufi, Aref Ruqaa, Noto Nastaliq Urdu, Inter) | SIL / Google / Khaled Hosny / Titus Nemeth / Kaveh Aghaei-Abbas | SIL Open Font License 1.1 — https://openfontlicense.org | Arabic calligraphy styles and UI text |
| Prayer-time calculation | Batoul Apps Adhan JS — https://github.com/batoulapps/adhan-js | MIT | Offline prayer-time calculation on-device |
| Authored knowledge base | Compiled for Nur | CC BY-SA 4.0 | 14 structured knowledge datasets (§5) |
| App code | Nur contributors | MIT (see `LICENSE` in this repo) | The reader application itself |

**Derived editions, honestly labelled:**

- **`hi-roman` (Roman Hindi)** is *not* a new translation. It is a script
  transliteration of the bundled Hindi (Omari) edition, produced by a
  documented deterministic Devanagari-to-Latin conversion. The wording is
  unchanged from the Hindi edition; it exists for Hindi/Urdu speakers who
  read Roman script.
- **`ur-maududi-roman` (Roman Urdu)** is Maududi's Urdu translation in Latin
  script, used verbatim from quranromanurdu.com (via fawazahmed0's Qur'an API).

---

## 2. Qur'an references — how a verse is referenced in Nur

- **Canonical reference:** `verse_key = "<surah>:<ayah>"` using **Hafs numbering**,
  e.g. `2:255`. This key is the join between the Arabic text, every translation,
  transliteration, tafsir edition, search index and the SQLite/CSV exports.
- **Surah metadata** (`meta/chapters.json`): surah number 1–114, Arabic name,
  transliteration, English meaning, type (`meccan`/`medinan`), verse count
  (Hafs), traditional revelation order, and rukus.
- **Verse metadata** (`meta/verse_meta.json`): for every verse key, its
  juz, hizb, quarter, page, ruku, manzil and sajda marker.
- **Scripts/editions** (`quran/scripts.json`, 15): eleven Hafs-numbered
  editions plus Warsh, Qalun, Duri and Susi. The non-Hafs editions use their
  own ayah counts (Warsh and Qalun 6,214; Duri 6,218; Susi 6,217) and are
  mapped per-ayah onto Hafs numbering so translations, tafsir and audio stay
  aligned in the reader. Each script record carries its own license/attribution
  (e.g. Tanzil for the Uthmani family, Kemenag for Mushaf Standar Indonesia,
  DigitalKhatt for Indo-Pak, Quranpedia dumps for Warsh/Qalun/Duri/Susi/Shu'bah/QPC Hafs).
- **Translations** (`translations/index.json`, 132 editions): each record keeps
  its own `author`, `source` URL, `license_status`, `license_text`,
  `license_url` and `version`. Translations are interpretations by humans and
  are displayed as such — never as the Qur'an itself.
- **Tafsir** is referenced by the same verse key (see §4).

## 3. Hadith references — how a narration is referenced in Nur

- **Reference format shown in the app:** `<Collection name> <number>`,
  e.g. *Sahih al-Bukhari 1*. The number is the narration's number within its
  collection in the source dataset (`n`), with its book/chapter
  (`book_id`, chapter name in Arabic and English). Numbering follows the
  source dataset and **may differ from printed editions**.
- **Each narration record** carries: global source id, number, chapter,
  Arabic text, narrator line, English text, extra-language translations where
  available (Bengali, French, Indonesian, Russian, Tamil, Turkish, Urdu), and
  grades as supplied by the source — each grade names the scholar who gave it
  (e.g. “Sahih · Al-Albani”). Nur creates no new gradings. Where a collection
  has no supplied grade, the app shows grade-not-provided, except Bukhari and
  Muslim, which it labels “Sahih by convention”.
- **The 17 collections** in v1.0.4 (counts are narrations in this dataset;
  they sum to 50,884):

  | Collection | Author (as listed in `hadith/collections.json`) | Narrations |
  | --- | --- | --- |
  | Sahih al-Bukhari | Imam Muhammad ibn Ismail al-Bukhari | 7,277 |
  | Sahih Muslim | Imam Muslim ibn al-Hajjaj al-Naysaburi | 7,459 |
  | Sunan Abi Dawud | Imam Sulayman ibn al-Ash'ath Abu Dawud al-Sijistani | 5,276 |
  | Jami' al-Tirmidhi | Imam Abu Isa Muhammad ibn Isa al-Tirmidhi | 4,053 |
  | Sunan al-Nasa'i | Imam Ahmad ibn Shu'ayb al-Nasa'i | 5,768 |
  | Sunan Ibn Majah | Imam Muhammad ibn Yazid Ibn Majah al-Qazwini | 4,345 |
  | Muwatta Malik | Imam Malik ibn Anas | 1,985 |
  | Musnad Ahmad ibn Hanbal | Imam Ahmad ibn Hanbal | 1,374 |
  | Sunan al-Darimi | Imam Abu Muhammad Abd al-Rahman ibn Abd Allah ibn al-Darimi | 3,406 |
  | Bulugh al-Maram | Ibn Hajar al-Asqalani | 1,767 |
  | Mishkat al-Masabih | Al-Khatib Al-Tabrizi | 4,428 |
  | Riyad as-Salihin | Imam Yahya ibn Sharaf al-Nawawi | 1,896 |
  | Al-Adab Al-Mufrad | Imam Muhammad ibn Ismail al-Bukhari | 1,326 |
  | Shama'il Muhammadiyah | Imam Tirmidhi | 402 |
  | The Forty Hadith of Imam Nawawi | Imam Yahya ibn Sharaf al-Nawawi | 42 |
  | The Forty Hadith Qudsi | — (as listed in source dataset) | 40 |
  | The Forty Hadith of Shah Waliullah | Shah Waliullah Dahlawi | 40 |

- **Known dataset limits:** Sunan al-Darimi is Arabic-only in this dataset
  (`english_available: false`); Musnad Ahmad here is a partial selection
  (1,374 narrations), not the complete Musnad. The daily-hadith reminder uses
  Nawawi's Forty from this collection.

## 4. Tafsir references

16 editions in 9 languages, each referenced per verse key and catalogued in
`tafsir/index.json` with author, language, surah count and source URL:

- **Arabic (7):** Tafsir al-Qurtubi; Tafsir al-Baghawi; Tafsir al-Jalalayn
  (al-Mahalli & al-Suyuti); Tafsir al-Mukhtasar (Tafsir Center for Quranic Studies);
  Tafsir al-Wasit; Tafsir As-Saadi; Tafsir Muyassar.
- **English (2):** Ibn Kathir (Hafiz Ibn Kathir); Tafsir al-Mukhtasar.
- **Urdu:** Bayan-ul-Qur'an (Dr. Israr Ahmad). **Bengali:** Ahsanul Bayaan.
  **Indonesian:** Mokhtasar. **Turkish:** Tafsir Ibne Kathir.
  **French:** Mokhtasar. **Russian:** Tafsir Ibne Kathir. **Spanish:** Mokhtasar.

Tafsir is scholarly explanation, not revelation, and may include reports of
varying strength. Some editions are abridged or do not cover every verse —
for example Arabic Jalalayn covers 6,010 of 6,236 Hafs verses — and the reader
says so when a verse is missing.

## 5. Knowledge-base references

The 14 authored datasets (`data/json/knowledge/`) — names of Allah, pillars,
aqeedah, prophets, seerah, Qur'an sciences, hadith sciences, fiqh basics,
akhirah, daily Sunnah, calendar, glossary, du'as and adhkar — carry their own
evidence fields per entry (e.g. `quran` verse references, `evidence`,
`source` for du'as/adhkar). They are educational summaries compiled for Nur
(CC BY-SA 4.0), **not** rulings, and did not receive formal scholar review;
verify important points against the primary sources cited in each entry.

## 6. Editorial policy

1. **No generated rulings.** Nur never answers “is this halal/haram?” with new
   reasoning; it presents sourced material and directs readers to qualified scholars.
2. **No invented hadith.** Narration text and references come from the datasets
   above; grades are reported exactly as supplied, with the grading scholar named.
3. **Honest labels.** Translations are labelled translations, tafsir is labelled
   human explanation, derived editions (Roman Hindi) are labelled transliterations,
   and decorative Arabic fonts are labelled decorative.
4. **Hasanat is motivational only.** The optional estimate counts Arabic letters
   in verses marked read, based on the report that every letter carries ten
   rewards (Jami' al-Tirmidhi 2910, graded hasan). It is an estimate, can be
   disabled in Settings, and is not presented as an accounting of actual reward.
5. **No telemetry.** No accounts, ads, analytics or third-party scripts. Personal
   data stays on the device (`localStorage`) and can be exported or erased in Settings.
6. **Corrections at the source.** If a dataset, translation or summary is wrong,
   correct it at its source dataset and rebuild — primary text is never silently patched.

## 7. Known gaps

- Knowledge summaries were not formally scholar-reviewed (see §5).
- Some tafsir editions are abridged/incomplete per verse (§4).
- Prayer times are calculated estimates; users choose the method and Asr madhab,
  and local mosques may differ. Reminders remain subject to OS permissions and
  battery/Focus settings.
- Hadith numbering follows the source dataset and may differ from printed editions;
  al-Darimi is Arabic-only here and Musnad Ahmad is partial (§3).
- The translation set is broad (81 languages) but not exhaustive; some languages
  have a single edition.
- Decorative calligraphy fonts (Reem Kufi, Aref Ruqaa, Noto Nastaliq Urdu) omit
  some Qur'anic annotation marks and are labelled decorative; Amiri Quran,
  Scheherazade New, Lateef and Noto Naskh are the reading-safe styles.
- Recitation audio is streamed from third parties and is unavailable offline.

## 8. Verifying inside the app

- **Settings → Sources & licenses** shows these attributions with live counts
  computed from the bundled indexes (scripts, translations, tafsir, reciters).
- Machine-readable copies inside the APK: `data/json/sources.json`
  (identical copy at `content/sources.json`), `data/json/translations/index.json`
  (per-edition license fields), `data/json/quran/scripts.json` (per-script license),
  `data/json/tafsir/index.json`, and `data/json/hadith/collections.json`.
- Dataset shape documentation: `docs/DATA_DICTIONARY.md` inside the APK
  (note the drift item below).

## 9. Known documentation drift in the v1.0.4 APK (to fix at next rebuild)

The bundled in-APK documents predate the final v1.0.4 dataset counts; this
repo file supersedes them:

- `docs/SOURCES.md` (bundled) lists **131** translations and has no Roman Urdu
  (Maududi) row — the bundled `sources.json` is correct at **132** including
  `ur-maududi-roman`.
- `docs/DATA_DICTIONARY.md` (bundled) examples say **130** translations/editions.
- `data/json/sources.json` (bundled) still carries `"version": "1.0.3"`.
- `README.md` (bundled) is v1.0.2-era.

Correcting the bundled files requires rebuilding the APK; the GitHub repo
documentation does not change the already-released v1.0.4 binary.

## 10. Reporting a source or reference error

Open a GitHub issue on this repository with: the dataset/edition name, the
reference (`verse_key` for Qur'an/tafsir, or collection + number for hadith),
what the app currently shows, and the correct source. Attribution and license
terms above always prevail for their respective datasets.
