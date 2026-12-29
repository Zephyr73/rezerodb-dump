# rezerodb-dump

Archival snapshot of **ReZeroDB** (`rezerodb.com`) Strapi/Pinia database records and the **Witch Cult Translations (WCT)** Table of Contents index captured before both sites shut down in December 2026.

> **Disclaimer:** This repository contains **metadata, relational records, reading-order pointers, and link indexes only**. No light novels, EPUBs, PDFs, or translated chapter text are included.

---

## Interactive Audit Dashboard

Open [`index.html`](index.html) locally in any browser (zero external CDN dependencies, works offline) or enable GitHub Pages on this repository to browse:

- All **13 captured Strapi tables** (`2,859` total records: `2,454` non-media + `405` cover metadata rows)
- Per-attribute field fill percentages and representative sample records
- Arc-by-Arc record density matrix (`Arc 0`–`Arc 10`)
- `wn_translations` translator and domain breakdown
- All **15 preserved foreign-key edge sets** (`6,418` links)
- Missing schema tables (`0%`), unscraped site sections, and the Jun–Dec 2026 pre-shutdown delta

---

## Files Included

| File | Size | Snapshot / Latest Date | Description |
| :--- | ---: | :--- | :--- |
| [`data/rezerodb_raw_data.json`](data/rezerodb_raw_data.json) | 6.05 MB | Captured `2026-06-25` | Raw Pinia/Strapi store from `rezerodb.com/web_novel` (`rzArcs`, `rzLightNovelVolumes`, `rzWebNovelChapters`, plus embedded `wn_translations`, `anime_episodes`, `ln_mistranslations`, `rz_collections`, `lnCover`). |
| [`data/ss_raw_data.json`](data/ss_raw_data.json) | 4.59 MB | Captured `2026-06-22`<br>Latest SS `2026-03-25` | Raw Pinia/Strapi store for Side Stories (`rzSideStories`, `rzLightNovelVolumes`, plus embedded `rz_ss_series_name`, `rz_characters`, `tags`, `ss_translations`, `ssCover`). |
| [`data/volume_mapping.json`](data/volume_mapping.json) | 190 KB | Derived `2026-06-25` | Processed WN-chapter-to-LN-volume mapping for main LN Vols 1–45. |
| [`data/ss_volume_mapping.json`](data/ss_volume_mapping.json) | 155 KB | Derived `2026-06-22` | Processed side-story volume mapping for 67 EX / Shouhenshuu / Tanpenshuu collections. |
| [`data/volume_metadata.json`](data/volume_metadata.json) | 20 KB | Derived `2026-06-25` | Supplement from the Re:Zero Wiki: ISBNs and external cover URLs across 65 volumes (includes a stub entry `TA_14` for Tanpenshuu Vol. 14 with ISBN `978-4-04-660314-2`). |
| [`data/toc_cache.json`](data/toc_cache.json) | 88 KB | Captured `2026-08-13` | WCT Table of Contents title + URL index (`462` entries across Arc 5–10 up to **Ch. 26** + 7 IF Stories). |
| [`index.html`](index.html) | 81 KB | Generated `2026-12-28` | Self-contained offline HTML dashboard auditing every table, relation, and gap. |

---

## What Is Covered (13 Captured Strapi Tables)

Total: **2,859 deduplicated records** (`2,454` core non-media records + `405` cover metadata rows) and **6,418 preserved foreign-key links** with original Strapi UUIDs intact.

| Strapi Table / Entity | Records | Date Range / Cutoff | Coverage & Notes |
| :--- | ---: | :--- | :--- |
| **`rzArcs`** | **11** | Arc 0 – Arc 10 | 100% EN titles, UUIDs, LN/SS links; 90.9% JP titles & WN links (Arc 0 has no WN); 81.8% `ss_read_after`; 63.6% `anime_episodes`. |
| **`rzLightNovelVolumes`** | **67** | `2014-01-24` – `2026-06-25` | Main LN **1–45**, EX **1–6**, Tanpenshuu **1–13**, Shouhenshuu **1–3**. 100% titles (EN/JP/Romaji), `publicationDate`, `readOrder`, `wikiLink`, `rz_collection`, `lnCover`. Partial: `character_count` (62/67), `associated_rz_side_stories` (61/67), `lnChapters` (55/67, 419 entries), `en_official_tl_available` (38/67), `description` (4/67). |
| **`rzWebNovelChapters`** | **783** | `2012-04-20` – `2026-06-24` | 768 main-arc chapters (Arc 1 – Arc 10 Ch. 24) + 15 WN IF/EX chapters. 100% `narou_uid`, `narou_link`, `publication_timestamp`, `character_count`, `chapterTitleJP`, `rz_collections`; 98.3% `chapterOrder`; 98.1% `ln_volume` & `rz_arc`; 84.8% `chapterTitleEN`. |
| **`wn_translations`** *(embedded)* | **708** | Through `2026-06-24` | **90.4%** of WN chapters have `translationURL`, `publishedAt`, `uuid`, and `translators` (WCT 435, SummaryAnon 153, Moonblue 26, SocialNetworkUser 24, Eminent 24, etc.). |
| **`rzSideStories`** | **357** | `2012-07-14` – `2026-03-25` | 100% `ssTitleEN`, `datePublished`, `slug`, `uuid`, `rz_ss_series_name`; 99.4% JP/Romaji titles; 97.8% `readafter_arc`; 97.2% `wikiLink`; 96.4% `rz_characters` (1,888 appearances); 95.8% `rz_arc`; 89.1% `readafter_ln`; 66.7% `tags`. |
| **`rz_ss_series_name`** *(embedded)* | **136** | Through `2026-03-25` | 100% EN series titles & UUIDs; 97.1% JP titles. |
| **`anime_episodes`** *(embedded)* | **79** | `2016-04-03` – `2026-06-17` | S1E01–S4E11 + 2 OVAs. 100% `episodeCode`, `episodeRank`, EN/JP/Romaji titles, `airDate`, `wikiLink`. Partial: `ln_start`/`ln_end`/`wn_start`/`wn_end` (57/79), `adaptationNotes` (35/79). |
| **`ln_mistranslations`** *(embedded)* | **94** | Across 29 LN volumes | 100% `title`, `description`, `severity`, `rank`, `slug`, `uuid`. Partial: `chapter` (22/94), `non_tl_credits` (15/94), `pageNumber` (9/94). |
| **`rz_characters`** *(embedded)* | **187** | Via `rzSideStories` | Stubs only: `characterNameEN` + `uuid`. |
| **`tags`** *(embedded)* | **13** | Via `rzSideStories` | `tagName` taxonomy (311 assignments across 238/357 side stories). |
| **`rz_collections`** *(embedded)* | **7** | `LN`, `LNEX`, `LNTPS`, `LNSH`, `WN`, `WNIF`, `WNEX` | Print collections include `CollectionName` + Kadokawa/Yen Press `officialLinks`; WN collections have `CollectionCode` only. |
| **`ss_translations`** *(embedded)* | **12** | 8 IF stories only | **Critical gap (2.2%):** Only populated for Pride, Lust, Rem (Apocrypha), Greed, Wrath, Gluttony, Mimagau, and School IF. |
| **`lnCover` + `ssCover`** *(media)* | **405** | 67 LN + 338 SS | Strapi media metadata and relative `/uploads/...` filenames only; no image binaries. |

---

## Reading Order Coverage

**Yes — the core reading order is preserved across volumes, side stories, web novel chapters, and anime episodes:**

- **Print Volumes (`readOrder`):** **67 / 67 (100%)** unique decimal values from `1` to `45`, interleaving side volumes directly into the main series (e.g., `3.1` Tanpenshuu 1, `3.2` Tanpenshuu 2, `3.3` Shouhenshuu 1, `6.1` EX 1, `7.1` EX 2, …, `42.1` Tanpenshuu 13).
  - Explicit relational links are also intact: `read_after_ln_volume` (20 side volumes), `volumes_to_read_after` (13 parent volumes), `readafter_arc` (16 volumes), and `ss_readafter` (318 links across 44 volumes).
- **Side Stories:**
  - `readafter_arc`: **349 / 357 (97.8%)**
  - `readafter_ln`: **318 / 357 (89.1%)**
  - Only **7 / 357** have neither pointer (5 of those 7 are crossover collaborations such as *Konosuba* and *Mushoku Tensei*).
  - `chrono_notes` (fine-grained chronological prose notes) is sparse: **8 / 357 (2.2%)**.
- **Web Novel Chapters (`chapterOrder`):** **770 / 783 (98.3%)**
- **Anime Episodes (`episodeRank`):** **79 / 79 (100%)**

---

## What Is Missing

### 1. Critical Translation-Link Gap
- **`ss_translations`:** Missing on **349 / 357 (97.8%)** side stories. Only the 8 IF stories listed above have fan-translation links, credits, quality ratings, and notes.

### 2. Empty (`0%`) Strapi Schema Relations
These foreign keys exist inside the JSON snapshots (confirming the tables existed on ReZeroDB), but were empty in the scraped Pinia state:
- `ss_compilations` (`0/357`)
- `wn_volume_compilations` (`0/11` arcs, `0/67` vols, `0/783` chapters)
- `wn_arc_compilation` (`0/11` arcs)
- `ln_translations` (`0/67` vols)
- `ln_exclusive_tls` (`0/67` vols)

### 3. Sparse Prose & Minor Field Gaps
- Prose fields: `rzLightNovelVolumes.description` (`4/67`), `rzSideStories.ssDescription` (`10/357`), `chrono_notes` (`8/357`), `misc_notes` (`1/357`), `official_tl_available` (`2/357`).
- `rzLightNovelVolumes.lnChapters`: missing on **12/67** (LN 45, EX 6, Tanpenshuu 1–10; note EX 6 and TPS 1–10 still link constituent stories via `rz_side_stories`).
- `rzLightNovelVolumes.character_count`: missing on **5/67** (LN 45, Tanpenshuu 13, Shouhenshuu 1–3).
- `rzWebNovelChapters.chapterTitleEN`: missing on **119/783** (Arc 2: 33, Arc 3: 86).
- `anime_episodes` adaptation ranges (`ln_start`/`ln_end`/`wn_start`/`wn_end`): missing on **22/79** (2 OVAs, S3E08–16, S4E01–11).

### 4. Unscraped Sections & Binary Assets
- Dedicated Cut Content / Adaptation Guides (only the 35 short `adaptationNotes` strings on `anime_episodes` are preserved).
- Full Character & Translator profile tables (only `characterNameEN` + `uuid` and `translatorName` strings survived via relations).
- Any separate Manga, Guidebook (*Re:zeropedia*), Artbook (*Art Works Re:BOX*), Game, or Break Time tables (`rz_collections` only contains `LN`, `LNEX`, `LNTPS`, `LNSH`, `WN`, `WNIF`, `WNEX`).
- All **405** hosted cover image binaries referenced under `rezerodb.com/uploads/...` (external Wikia cover URLs remain for 64/67 print volumes in `data/volume_metadata.json`).

### 5. Pre-Shutdown Delta (Jun–Dec 2026)
- **Side Stories (`2026-03-26` – Dec 2026):** ~9 months missing (including LN Vol. 45/46/47 store bonuses and Apr–Dec 2026 magazine/promo shorts).
- **Web Novel (`2026-06-25` – Dec 2026):** Missing Arc 10 chapters after Ch. 24 (`data/toc_cache.json` from `2026-08-13` adds WCT titles/URLs up to Ch. 26).
- **Light Novels (`2026-06-26` – Dec 2026):** Missing LN Vol. 46 (`2026-09-25`), LN Vol. 47 (`2026-12-25`), Tanpenshuu Vol. 14 (`2026-07-24`; ISBN stub `TA_14` is in `data/volume_metadata.json`), post-release fields on LN Vol. 45, and updated Yen Press EN flags (Tanpenshuu 5 released `2026-06-09`, LN 29 `2026-07-14`, LN 30 `2026-12-08`).
- **Anime (`2026-06-18` – Dec 2026):** Missing any Season 4 episodes aired after S4E11 (`2026-06-17`).
