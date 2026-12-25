# Stargazer — Downloadable Astronomy, Cities & Language Packs

This repository hosts the compressed offline data and localization packs for **Stargazer**:
- **Combined Catalog Bundle** (`stargazer_pack.tar.gz`) — downloaded automatically on first boot or when all catalog files are missing.
- **Individual Catalogs** (`amateur_stars.tsv.gz`, `amateur_dso.tsv.gz`, `cities.tsv.gz`, `trivia.tsv.gz`) — downloaded individually if a single cached file is missing or fails integrity verification.
- **On-Demand Language Packs** (`lang_<cc>.json.gz`) — kept separate from the catalog bundle so the user's active language downloads first and on demand (English is bundled in the core app).

## Repository Contents (`v1.13.0`)

| File | Description | Format | Compressed Size | Uncompressed Size |
| :--- | :--- | :--- | ---: | ---: |
| `stargazer_pack.tar.gz` | Combined POSIX `ustar` bundle (`amateur_stars.tsv`, `amateur_dso.tsv`, `cities.tsv`, `trivia.tsv`) | `.tar.gz` | 2,724,877 bytes | 7,750,144 bytes |
| `amateur_stars.tsv.gz` | 117,896 full HYG v4.1 extended stars (`mag > 5.0`) | TSV | 1,939,316 bytes | 5,147,683 bytes |
| `amateur_dso.tsv.gz` | 3,952 extended OpenNGC deep-sky objects (`mag <= 13.5`) | TSV | 91,066 bytes | 280,480 bytes |
| `cities.tsv.gz` | 12,496 global cities (pop ≥ 50,000), national capitals & dark-sky reserves | TSV | 333,887 bytes | 970,423 bytes |
| `trivia.tsv.gz` | 1,389 expanded pop-science astronomical trivia entries | TSV | 345,121 bytes | 1,347,212 bytes |
| `lang_pt-BR.json.gz` | Português (Brasil) (`pt-BR`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 222,060 bytes | 806,553 bytes |
| `lang_es.json.gz` | Español (`es`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 218,588 bytes | 745,675 bytes |
| `lang_fr.json.gz` | Français (`fr`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 164,623 bytes | 633,326 bytes |
| `lang_de.json.gz` | Deutsch (`de`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 187,633 bytes | 626,980 bytes |
| `lang_it.json.gz` | Italiano (`it`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 190,246 bytes | 644,778 bytes |
| `lang_ru.json.gz` | Русский (`ru`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 199,113 bytes | 883,255 bytes |
| `lang_zh-Hans.json.gz` | 简体中文 (`zh-Hans`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 206,749 bytes | 565,908 bytes |
| `lang_ja.json.gz` | 日本語 (`ja`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 158,203 bytes | 542,559 bytes |
| `lang_ko.json.gz` | 한국어 (`ko`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 241,189 bytes | 787,308 bytes |
| `lang_id.json.gz` | Bahasa Indonesia (`id`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 256,083 bytes | 874,283 bytes |
| `lang_hi.json.gz` | हिन्दी (`hi`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 395,674 bytes | 2,256,638 bytes |
| `lang_ar.json.gz` | العربية (`ar`, RTL) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 325,231 bytes | 1,286,805 bytes |
| `pack_manifest.json` | Pack version (`1.13.0`), build timestamp, and 4-point integrity metadata | JSON | — | — |

## 4-Point Integrity Verification (`v1.13.0`)

Every downloaded archive is verified against `gzBytes`, `gzSha256`, bounded decompression (`maxOutputLength = rawBytes + 1`), and `rawBytes` / `rawSha256`.

### Reference Checksums (`v1.13.0`)

- **`stargazer_pack.tar.gz`**
  - `gzBytes`: `2724877`
  - `gzSha256`: `848cf6a497aa3be47f68bc334bf49ee526e1efa2830e0c0889f9521f61784946`
  - `rawBytes`: `7750144`
  - `rawSha256`: `d0109ecfe1b14f37edd14cc3278e1a3efc313179b06ea1c7696983a7f804905c`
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
  - `gzBytes`: `345121`
  - `gzSha256`: `3092c7f9e52dc3873e367f3d922be67d1fd5294d434f3f3b91df73307732bbc2`
  - `rawBytes`: `1347212`
  - `rawSha256`: `cb06eeb7e761451d8d039860b7ffe2ea26d3b61ede2a0693a020b169e862a99f`
- **`lang_pt-BR.json.gz`**
  - `gzBytes`: `222060`
  - `gzSha256`: `35e4827691bee80a7aa6fa15825dc778e1291f19b89d2f16155938e1d0a9c79e`
  - `rawBytes`: `806553`
  - `rawSha256`: `8978b978521a682e42da241287bec6881799be7eb68f139e56ff67ed4e18102c`
- **`lang_es.json.gz`**
  - `gzBytes`: `218588`
  - `gzSha256`: `a5ac0d39dc574fdfe5c531f67bc3248d8a173bdb4a683e8465ba83bfe535c514`
  - `rawBytes`: `745675`
  - `rawSha256`: `53917d828f81a092676cd576c3fdf47c0860c359653a06ffd60d70966bb30add`
- **`lang_fr.json.gz`**
  - `gzBytes`: `164623`
  - `gzSha256`: `cd74441fbe0f2558d1b37c60b7800c32303c6e29aa1be369640a6d4f78f896a3`
  - `rawBytes`: `633326`
  - `rawSha256`: `a4c2e160172804ce710527dacd28cae6a4f4146bb1e22472551d9f065dd65220`
- **`lang_de.json.gz`**
  - `gzBytes`: `187633`
  - `gzSha256`: `950d5920cca505ee33e12d5ac5f2fe4d5ec8e3a7b5e6e98cd631afdc999f669d`
  - `rawBytes`: `626980`
  - `rawSha256`: `ce752c56506dce29ba089559a6702cfe08d0a702a267f7759ce912ac60258a74`
- **`lang_it.json.gz`**
  - `gzBytes`: `190246`
  - `gzSha256`: `e6b993d424b2ed86a795b40d6062a490d6e4c15abb0a559865a6b08cc813ef3a`
  - `rawBytes`: `644778`
  - `rawSha256`: `f54609df0f2c81bc3137c6bdfb619a3cf93ffe47a788aae93a42570a6b7e47ad`
- **`lang_ru.json.gz`**
  - `gzBytes`: `199113`
  - `gzSha256`: `532ed70f64bbd86bf6a8ae05a1f76e9f734b70cbbb1f2501f2cb99e2e5e0ee4a`
  - `rawBytes`: `883255`
  - `rawSha256`: `40ba2cf817952f900e1701e5b2f2c97049863945d22987474f9ce13bbf909952`
- **`lang_zh-Hans.json.gz`**
  - `gzBytes`: `206749`
  - `gzSha256`: `a821d737c27aaf26f513b4b68927da8a545f1081f3d14f192c5d9ec620f824af`
  - `rawBytes`: `565908`
  - `rawSha256`: `2c966d54d6bb59c5da3113f8e0dd880cc23bf8a5811073ce38524b7cc34389a7`
- **`lang_ja.json.gz`**
  - `gzBytes`: `158203`
  - `gzSha256`: `5da3f02cc17692c3f05d679c6b9d3cb17f1f2f51d11a123d8d20d741375d49e1`
  - `rawBytes`: `542559`
  - `rawSha256`: `00b490f55fc40d1a73da73d87d33425bd207376f7b476d38d1f8511adba24865`
- **`lang_ko.json.gz`**
  - `gzBytes`: `241189`
  - `gzSha256`: `2490cd32b9ce44ac346886274d6f8ee186f6f4a0d75ad8c18bb8b073c6a1c03e`
  - `rawBytes`: `787308`
  - `rawSha256`: `cb3345f689aae2b8b69be9d21f5f6104061a3dd5022d1677a748b42267981efc`
- **`lang_id.json.gz`**
  - `gzBytes`: `256083`
  - `gzSha256`: `7b51bb2e55bca996c44b1dac759714d53310cad65425c088c10f28a0e21b869e`
  - `rawBytes`: `874283`
  - `rawSha256`: `07ff86d390a38d5614f176378128ff83b6ba51f75c1956717ddbca6be7d46da0`
- **`lang_hi.json.gz`**
  - `gzBytes`: `395674`
  - `gzSha256`: `a78c290b8c280a8863d2d61cebb1722d12e951d888a91051458d7347de512ee2`
  - `rawBytes`: `2256638`
  - `rawSha256`: `2a859cb50a682c5ba06b824a2d2d1edcb54c962447ba3a2fa791d0027d19bf04`
- **`lang_ar.json.gz`**
  - `gzBytes`: `325231`
  - `gzSha256`: `bc768aedd95afdb165da7e755dd32117706704bb5d4883b5285dd1b2e99b25e3`
  - `rawBytes`: `1286805`
  - `rawSha256`: `792de34847c084f193d8baae52abc80315678bc6b9c7b1f27421db7c46f18e90`

## Data Sources & Attribution

- **Star Catalog**: Compiled from **HYG Database v4.1** (Astronexus — Hipparcos, Yale Bright Star Catalog, and Gliese), [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Deep-Sky Objects**: Compiled from **OpenNGC** (Mattia Verga), [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Global Cities**: Compiled from **GeoNames**, [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/), augmented with curated international dark-sky reserves.
- **Astronomical Trivia & Localized Extracts**: Compiled from **Wikipedia** (`en`, `pt-BR`, `es`, `fr`, `de`, `it`, `ru`, `zh-Hans`, `ja`, `ko`, `id`, `hi`, `ar`; [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)), IAU constellation/star data, and OpenNGC/HYG notes.

## Language Packs (v1.13.0 — 12 Languages + Bundled English)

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
