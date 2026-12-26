# Stargazer — Downloadable Astronomy, Cities & Language Packs

This repository hosts the compressed offline data and localization packs for **Stargazer**:
- **Combined Catalog Bundle** (`stargazer_pack.tar.gz`) — downloaded automatically on first boot or when all catalog files are missing.
- **Individual Catalogs** (`amateur_stars.tsv.gz`, `amateur_dso.tsv.gz`, `cities.tsv.gz`, `trivia.tsv.gz`) — downloaded individually if a single cached file is missing or fails integrity verification.
- **On-Demand Language Packs** (`lang_<cc>.json.gz`) — kept separate from the catalog bundle so the user's active language downloads first and on demand (English is bundled in the core app).

## Repository Contents (`v1.14.0`)

| File | Description | Format | Compressed Size | Uncompressed Size |
| :--- | :--- | :--- | ---: | ---: |
| `stargazer_pack.tar.gz` | Combined POSIX `ustar` bundle (`amateur_stars.tsv`, `amateur_dso.tsv`, `cities.tsv`, `trivia.tsv`) | `.tar.gz` | 2,717,459 bytes | 7,819,264 bytes |
| `amateur_stars.tsv.gz` | 117,896 full HYG v4.1 extended stars (`mag > 5.0`) | TSV | 1,939,316 bytes | 5,147,683 bytes |
| `amateur_dso.tsv.gz` | 3,952 extended OpenNGC deep-sky objects (`mag <= 13.5`) | TSV | 91,066 bytes | 280,480 bytes |
| `cities.tsv.gz` | 12,496 global cities (pop ≥ 50,000), national capitals & dark-sky reserves | TSV | 333,887 bytes | 970,423 bytes |
| `trivia.tsv.gz` | 1,677 expanded pop-science astronomical trivia entries | TSV | 352,886 bytes | 1,416,694 bytes |
| `lang_pt-BR.json.gz` | Português (Brasil) (`pt-BR`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 226,870 bytes | 831,686 bytes |
| `lang_es.json.gz` | Español (`es`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 222,952 bytes | 768,511 bytes |
| `lang_fr.json.gz` | Français (`fr`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 169,483 bytes | 657,020 bytes |
| `lang_de.json.gz` | Deutsch (`de`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 192,112 bytes | 650,952 bytes |
| `lang_it.json.gz` | Italiano (`it`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 194,665 bytes | 667,406 bytes |
| `lang_ru.json.gz` | Русский (`ru`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 204,413 bytes | 919,273 bytes |
| `lang_zh-Hans.json.gz` | 简体中文 (`zh-Hans`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 210,538 bytes | 585,791 bytes |
| `lang_ja.json.gz` | 日本語 (`ja`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 162,992 bytes | 565,665 bytes |
| `lang_ko.json.gz` | 한국어 (`ko`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 245,146 bytes | 811,538 bytes |
| `lang_id.json.gz` | Bahasa Indonesia (`id`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 260,421 bytes | 896,897 bytes |
| `lang_hi.json.gz` | हिन्दी (`hi`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 400,802 bytes | 2,303,797 bytes |
| `lang_ar.json.gz` | العربية (`ar`, RTL) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 329,792 bytes | 1,315,664 bytes |
| `pack_manifest.json` | Pack version (`1.14.0`), build timestamp, and 4-point integrity metadata | JSON | — | — |

## 4-Point Integrity Verification (`v1.14.0`)

Every downloaded archive is verified against `gzBytes`, `gzSha256`, bounded decompression (`maxOutputLength = rawBytes + 1`), and `rawBytes` / `rawSha256`.

### Reference Checksums (`v1.14.0`)

- **`stargazer_pack.tar.gz`**
  - `gzBytes`: `2717459`
  - `gzSha256`: `6d171cc209c38b79bf4a3c8c7b7c3d26b6705fa02f18e399922cd886fc07a3ab`
  - `rawBytes`: `7819264`
  - `rawSha256`: `79c8317b307d2d75ce57f92704e31962566b5d7e33ea3f15aca6b52c0cdea5cb`
- **`amateur_stars.tsv.gz`**
  - `gzBytes`: `1939316`
  - `gzSha256`: `226a293ccfdea0edd63fbb984020efbbc945ccb469399b8b630e06a32437a50e`
  - `rawBytes`: `5147683`
  - `rawSha256`: `2c21643535ed568a5c74dd455a25ca135d80bf3c01f42a81e648de73c0c5603e`
- **`amateur_dso.tsv.gz`**
  - `gzBytes`: `91066`
  - `gzSha256`: `873b5c515407dffe6f7249fb99340b7853ebe88e038c3a40c2d1cfab745b344b`
  - `rawBytes`: `280480`
  - `rawSha256`: `2b035298a754d3ce5510dc8b59e94545e8ca12aef50460a568e7c8d7f7be47de`
- **`cities.tsv.gz`**
  - `gzBytes`: `333887`
  - `gzSha256`: `e83c16952cc7707efaacd0de72a36eff14d6df29b5e8ba30bd82bbcfc07b1673`
  - `rawBytes`: `970423`
  - `rawSha256`: `1aef10d71b3ef8cc3a89890873d85e09bb26ce3e3dd351db91944b1726a2d199`
- **`trivia.tsv.gz`**
  - `gzBytes`: `352886`
  - `gzSha256`: `a33b5e312a71c133f8ea086bf9261e0f1640a939cbba2ff7c4a7af9bfd4d94c1`
  - `rawBytes`: `1416694`
  - `rawSha256`: `3c7c5e0a7a26b2b885c9e409f401c060772276ee9759cb5ae9323eeb65897f9e`
- **`lang_pt-BR.json.gz`**
  - `gzBytes`: `226870`
  - `gzSha256`: `d4d810e070031689cd8073efaccab8dd87bd57ee08eed1e541183827ff8324a6`
  - `rawBytes`: `831686`
  - `rawSha256`: `a774776e68a06254da4fb4d52403d0690dfeb8245fb0030e83d5c68feed13147`
- **`lang_es.json.gz`**
  - `gzBytes`: `222952`
  - `gzSha256`: `8caedbf1361765efdb0c9430e21e15f39ff1ed77f83c148e97d5bec7a30500dd`
  - `rawBytes`: `768511`
  - `rawSha256`: `d6c71938eed0ae53e9e5b48dc14ec42916e380dd358a1f0355d11e6c038d1f56`
- **`lang_fr.json.gz`**
  - `gzBytes`: `169483`
  - `gzSha256`: `bc117fe702847ec12d68f50bd406acf311842fe2461f109e67e38f0f810ed00a`
  - `rawBytes`: `657020`
  - `rawSha256`: `1640527c12c1368b06894b812e36f88b20ced184cc4da542041d9b196fb8ca5b`
- **`lang_de.json.gz`**
  - `gzBytes`: `192112`
  - `gzSha256`: `e4f05d2f8f88d32472b75c68bc626da3cb9cd1bceeebe122250bee0d95e8c91c`
  - `rawBytes`: `650952`
  - `rawSha256`: `6c8db00863c50fe6a6a715020a3423e90df93ec79234b6830d9fb7fb0c704e6a`
- **`lang_it.json.gz`**
  - `gzBytes`: `194665`
  - `gzSha256`: `0098e858ec379b234025c9d081f8eb34d82a2a521987c9191f07b5f0ac51f63a`
  - `rawBytes`: `667406`
  - `rawSha256`: `e49470ba91d5bb6b0c561fb0c99a90dbd575f4ae9f9978e4edfbfb26e85fb09b`
- **`lang_ru.json.gz`**
  - `gzBytes`: `204413`
  - `gzSha256`: `42d219f731b6cafca0e0e577f4f3a426aaba1037e20566dd16a1121c3f0af3ec`
  - `rawBytes`: `919273`
  - `rawSha256`: `7e2f91f441659736f9d64ff9ecd45e22acd8463207fdde9dd23d66c2053dbabf`
- **`lang_zh-Hans.json.gz`**
  - `gzBytes`: `210538`
  - `gzSha256`: `1188d931d89cbe4eb1bef43e3b00c39888738a8c44cd2b69ff5eff913c4c9c8a`
  - `rawBytes`: `585791`
  - `rawSha256`: `87fa640c05351ed90f48773da5eee324e52e7613e6bc2898c74428a21446f92f`
- **`lang_ja.json.gz`**
  - `gzBytes`: `162992`
  - `gzSha256`: `3912f207e4363aaba1b7c5142c0b21d52f901a54a48d64cb52214df91e32a668`
  - `rawBytes`: `565665`
  - `rawSha256`: `a39d3da087a086d7901aadfed49693cae39cc79d05a85e4a966795a88164ff43`
- **`lang_ko.json.gz`**
  - `gzBytes`: `245146`
  - `gzSha256`: `02775bdd22d767541d2f4f8c9c1dfba4d74ff17c747dd9570c37fe199f316104`
  - `rawBytes`: `811538`
  - `rawSha256`: `aa867b0597a83d34c436f8cc69c9e962fa9cb1c30fe9ef14bd591d664edc6b0a`
- **`lang_id.json.gz`**
  - `gzBytes`: `260421`
  - `gzSha256`: `d9df639075e58dd656a4190704508590d68f3868c669dd4dceb7f4e3044e4186`
  - `rawBytes`: `896897`
  - `rawSha256`: `40656babfac1eb3d68a90cc5c04be7da1fa731b6f5aa89f34ec1f236ba5bf44a`
- **`lang_hi.json.gz`**
  - `gzBytes`: `400802`
  - `gzSha256`: `f73afd4b1e4083d4701a5199a758f788665e236bbf2c931d0414bce367d80c46`
  - `rawBytes`: `2303797`
  - `rawSha256`: `119ae06b703c8fa857cac3a56299f2dc2f1ef0bf760e099bc4187830bf1a3b7c`
- **`lang_ar.json.gz`**
  - `gzBytes`: `329792`
  - `gzSha256`: `01291775246f51ef3cb073bae72c911f3d1bef9c06af9af66ac194f436691c2b`
  - `rawBytes`: `1315664`
  - `rawSha256`: `4378be10ff2f847bb0fecb1f3ca08aa1d7569536a03a13cb5075ec632210ab9a`

## Data Sources & Attribution

- **Star Catalog**: Compiled from **HYG Database v4.1** (Astronexus — Hipparcos, Yale Bright Star Catalog, and Gliese), [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Deep-Sky Objects**: Compiled from **OpenNGC** (Mattia Verga), [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Global Cities**: Compiled from **GeoNames**, [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/), augmented with curated international dark-sky reserves.
- **Astronomical Trivia & Localized Extracts**: Compiled from **Wikipedia** (`en`, `pt-BR`, `es`, `fr`, `de`, `it`, `ru`, `zh-Hans`, `ja`, `ko`, `id`, `hi`, `ar`; [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)), IAU constellation/star data, and OpenNGC/HYG notes.

## Language Packs (v1.14.0 — 12 Languages + Bundled English)

Downloaded individually on demand (separate from `stargazer_pack.tar.gz`) with 4-point SHA-256 verification:

| Code | Language | File | Gzipped | Uncompressed | Direction |
|------|----------|------|---------|--------------|-----------|
| `pt-BR` | Português (Brasil) | `lang_pt-BR.json.gz` | 216.9 KB | 787.6 KB | `LTR` |
| `es` | Español | `lang_es.json.gz` | 213.5 KB | 728.2 KB | `LTR` |
| `fr` | Français | `lang_fr.json.gz` | 160.8 KB | 618.5 KB | `LTR` |
| `de` | Deutsch | `lang_de.json.gz` | 183.2 KB | 612.3 KB | `LTR` |
| `it` | Italiano | `lang_it.json.gz` | 185.8 KB | 629.7 KB | `LTR` |
| `ru` | Русский | `lang_ru.json.gz` | 194.4 KB | 862.6 KB | `LTR` |
| `zh-Hans` | 简体中文 | `lang_zh-Hans.json.gz` | 201.9 KB | 552.6 KB | `LTR` |
| `ja` | 日本語 | `lang_ja.json.gz` | 154.5 KB | 529.8 KB | `LTR` |
| `ko` | 한국어 | `lang_ko.json.gz` | 235.5 KB | 768.9 KB | `LTR` |
| `id` | Bahasa Indonesia | `lang_id.json.gz` | 250.1 KB | 853.8 KB | `LTR` |
| `hi` | हिन्दी | `lang_hi.json.gz` | 386.4 KB | 2203.7 KB | `LTR` |
| `ar` | العربية | `lang_ar.json.gz` | 317.6 KB | 1256.6 KB | `RTL` |

Total compressed across all 12 language packs: **2700.6 KB (2.64 MB)**.
