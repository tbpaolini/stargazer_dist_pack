# Stargazer — Downloadable Astronomy, Cities & Language Packs

This repository hosts the compressed offline data and localization packs for **Stargazer**:
- **Combined Catalog Bundle** (`stargazer_pack.tar.gz`) — downloaded automatically on first boot or when all catalog files are missing.
- **Individual Catalogs** (`amateur_stars.tsv.gz`, `amateur_dso.tsv.gz`, `cities.tsv.gz`, `trivia.tsv.gz`) — downloaded individually if a single cached file is missing or fails integrity verification.
- **On-Demand Language Packs** (`lang_<cc>.json.gz`) — kept separate from the catalog bundle so the user's active language downloads first and on demand (English is bundled in the core app).

## Repository Contents (`v1.15.0`)

| File | Description | Format | Compressed Size | Uncompressed Size |
| :--- | :--- | :--- | ---: | ---: |
| `stargazer_pack.tar.gz` | Combined POSIX `ustar` bundle (`amateur_stars.tsv`, `amateur_dso.tsv`, `cities.tsv`, `trivia.tsv`) | `.tar.gz` | 2,717,455 bytes | 7,819,264 bytes |
| `amateur_stars.tsv.gz` | 117,896 full HYG v4.1 extended stars (`mag > 5.0`) | TSV | 1,939,316 bytes | 5,147,683 bytes |
| `amateur_dso.tsv.gz` | 3,952 extended OpenNGC deep-sky objects (`mag <= 13.5`) | TSV | 91,066 bytes | 280,480 bytes |
| `cities.tsv.gz` | 12,496 global cities (pop ≥ 50,000), national capitals & dark-sky reserves | TSV | 333,887 bytes | 970,423 bytes |
| `trivia.tsv.gz` | 1,677 expanded pop-science astronomical trivia entries (standardized `\n\n` paragraphs) | TSV | 352,885 bytes | 1,416,700 bytes |
| `lang_pt-BR.json.gz` | Português (Brasil) (`pt-BR`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 227,011 bytes | 833,214 bytes |
| `lang_es.json.gz` | Español (`es`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 223,058 bytes | 768,862 bytes |
| `lang_fr.json.gz` | Français (`fr`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 169,559 bytes | 657,383 bytes |
| `lang_de.json.gz` | Deutsch (`de`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 192,181 bytes | 651,270 bytes |
| `lang_it.json.gz` | Italiano (`it`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 194,736 bytes | 667,763 bytes |
| `lang_ru.json.gz` | Русский (`ru`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 204,606 bytes | 919,973 bytes |
| `lang_zh-Hans.json.gz` | 简体中文 (`zh-Hans`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 210,645 bytes | 586,074 bytes |
| `lang_ja.json.gz` | 日本語 (`ja`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 163,068 bytes | 565,974 bytes |
| `lang_ko.json.gz` | 한국어 (`ko`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 245,208 bytes | 811,816 bytes |
| `lang_id.json.gz` | Bahasa Indonesia (`id`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 260,540 bytes | 897,226 bytes |
| `lang_hi.json.gz` | हिन्दी (`hi`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 400,894 bytes | 2,304,340 bytes |
| `lang_ar.json.gz` | العربية (`ar`, RTL) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 329,866 bytes | 1,317,388 bytes |
| `pack_manifest.json` | Pack version (`1.15.0`), build timestamp, and 4-point integrity metadata | JSON | — | — |

## 4-Point Integrity Verification (`v1.15.0`)

Every downloaded archive is verified against `gzBytes`, `gzSha256`, bounded decompression (`maxOutputLength = rawBytes + 1`), and `rawBytes` / `rawSha256`.

### Reference Checksums (`v1.15.0`)

- **`stargazer_pack.tar.gz`**
  - `gzBytes`: `2717455`
  - `gzSha256`: `59b266480269ab73b865c01be07ad5659f58bdfad49e5ebdb50fb1c976582239`
  - `rawBytes`: `7819264`
  - `rawSha256`: `1c6652a3ae3d44aefc73be8c29f99551a87074b748a3c77f5cc9913e22e7c293`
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
  - `gzBytes`: `352885`
  - `gzSha256`: `bebcf56affb5d893db40d96c6f54ee98bdb901201c7f728ae47b6b8781738f89`
  - `rawBytes`: `1416700`
  - `rawSha256`: `985072e4ab8fb16524decf48ed18c0fd64fc7e383f0684aeeaa71f72a8e360be`
- **`lang_pt-BR.json.gz`**
  - `gzBytes`: `227011`
  - `gzSha256`: `cfc9fdf326ef10cd8ebf997b84721f9bfce266f7737729ae8e5753d6ed78abcb`
  - `rawBytes`: `833214`
  - `rawSha256`: `4e96013ffe3752767ea9c8eaa4e15031584b48a12a45a9cf4f6ff90491b850f5`
- **`lang_es.json.gz`**
  - `gzBytes`: `223058`
  - `gzSha256`: `3f77d4c181278f674f7e109d9bf28866278c6bddb391187f92644b83aee4aef6`
  - `rawBytes`: `768862`
  - `rawSha256`: `d3859d6221f3fadd69d924e4f5dbab9fe138501f54f51fa7f912f724402925ab`
- **`lang_fr.json.gz`**
  - `gzBytes`: `169559`
  - `gzSha256`: `b7b386d3f71e60d2982b7117191fb1f6003c7bc1d60da24154ea546e62037ec4`
  - `rawBytes`: `657383`
  - `rawSha256`: `e4df5c730a62642f249d85479b7093087d8b45b2eaaf8a2e88c0c3026654ccb5`
- **`lang_de.json.gz`**
  - `gzBytes`: `192181`
  - `gzSha256`: `7a49f9e6266a5738c293d7b4f6c8acfff5867663977991efbdf2ce36498ec46f`
  - `rawBytes`: `651270`
  - `rawSha256`: `4239dae3aa231c019e4dc2bcb0943a2a584ca7d29e48a2b3d4a4fe40bef30679`
- **`lang_it.json.gz`**
  - `gzBytes`: `194736`
  - `gzSha256`: `566328e19434647ceef3d0eb705327c321aa10e5f341089d3837dda233f101cd`
  - `rawBytes`: `667763`
  - `rawSha256`: `9b9a1e9496a69b7bf349f81a31368379e74bde330923a761c8584c93dbc26153`
- **`lang_ru.json.gz`**
  - `gzBytes`: `204606`
  - `gzSha256`: `2a467827c4eed6761baf104fe506bd4a483166dabf2e2332808d73b59a8e713e`
  - `rawBytes`: `919973`
  - `rawSha256`: `5b70ba31e9efcd945a756d5b85f6bdf413afc6a392f2a2566fa40568faebc4ef`
- **`lang_zh-Hans.json.gz`**
  - `gzBytes`: `210645`
  - `gzSha256`: `bc5cbbdf8bab39308100ade1028209f978a1becbfcbbf7563bc7977ea2bee6e5`
  - `rawBytes`: `586074`
  - `rawSha256`: `75be7c6ec5da2cb21afa1b4eadb48ed249448c5585cbe26e21401e142fe73778`
- **`lang_ja.json.gz`**
  - `gzBytes`: `163068`
  - `gzSha256`: `ddbbfec63c2e1c9f513309999b2fdbf5bdf827ffbafae92ff364d2c477ce60e3`
  - `rawBytes`: `565974`
  - `rawSha256`: `62b03ebdcee56061090e102f686ceb77265a076ebbe6aabd532438b5c650b13c`
- **`lang_ko.json.gz`**
  - `gzBytes`: `245208`
  - `gzSha256`: `5f6bcd6ba0167fe2d3c4742497dbc7ad7fc517cdc8295a6fb471a14d4d302abd`
  - `rawBytes`: `811816`
  - `rawSha256`: `1097d33e0f3675992604d5358b09ebee9e9bcbc7326d05cdeab381c2a224ec41`
- **`lang_id.json.gz`**
  - `gzBytes`: `260540`
  - `gzSha256`: `174c791c10476e1b8759909471d128eca681c7f59eabb48990eb807865615f87`
  - `rawBytes`: `897226`
  - `rawSha256`: `caf4bbdcaf4c3524562c830154cb1cd798e7bdb63b63d1154a7cffe69dd68649`
- **`lang_hi.json.gz`**
  - `gzBytes`: `400894`
  - `gzSha256`: `e19f0b7e3070ab5b534a7ffdd3076dc790b8f8702a2644ce852e48b3d6fd6a0e`
  - `rawBytes`: `2304340`
  - `rawSha256`: `0adf5313caf779be63aa80ad790cc8f88706b755f9523b67c49468dad5ad98d9`
- **`lang_ar.json.gz`**
  - `gzBytes`: `329866`
  - `gzSha256`: `b935bedc3d1e8c19cbf109ffb5d4e1462996523fce24b271eac453d17bfc9b9a`
  - `rawBytes`: `1317388`
  - `rawSha256`: `11694ccd7f44a71181810865006f20bcdde4796e32aea09e642e7e1bde8b6a26`

## Data Sources & Attribution

- **Star Catalog**: Compiled from **HYG Database v4.1** (Astronexus — Hipparcos, Yale Bright Star Catalog, and Gliese), [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Deep-Sky Objects**: Compiled from **OpenNGC** (Mattia Verga), [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Global Cities**: Compiled from **GeoNames**, [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/), augmented with curated international dark-sky reserves.
- **Astronomical Trivia & Localized Extracts**: Compiled from **Wikipedia** (`en`, `pt-BR`, `es`, `fr`, `de`, `it`, `ru`, `zh-Hans`, `ja`, `ko`, `id`, `hi`, `ar`; [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)), IAU constellation/star data, and OpenNGC/HYG notes.

## Language Packs (v1.15.0 — 12 Languages + Bundled English)

Downloaded individually on demand (separate from `stargazer_pack.tar.gz`) with 4-point SHA-256 verification:

| Code | Language | File | Gzipped | Uncompressed | Direction |
|------|----------|------|---------|--------------|-----------|
| `pt-BR` | Português (Brasil) | `lang_pt-BR.json.gz` | 221.7 KB | 813.7 KB | `LTR` |
| `es` | Español | `lang_es.json.gz` | 217.8 KB | 750.8 KB | `LTR` |
| `fr` | Français | `lang_fr.json.gz` | 165.6 KB | 642.0 KB | `LTR` |
| `de` | Deutsch | `lang_de.json.gz` | 187.7 KB | 636.0 KB | `LTR` |
| `it` | Italiano | `lang_it.json.gz` | 190.2 KB | 652.1 KB | `LTR` |
| `ru` | Русский | `lang_ru.json.gz` | 199.8 KB | 898.4 KB | `LTR` |
| `zh-Hans` | 简体中文 | `lang_zh-Hans.json.gz` | 205.7 KB | 572.3 KB | `LTR` |
| `ja` | 日本語 | `lang_ja.json.gz` | 159.2 KB | 552.7 KB | `LTR` |
| `ko` | 한국어 | `lang_ko.json.gz` | 239.5 KB | 792.8 KB | `LTR` |
| `id` | Bahasa Indonesia | `lang_id.json.gz` | 254.4 KB | 876.2 KB | `LTR` |
| `hi` | हिन्दी | `lang_hi.json.gz` | 391.5 KB | 2250.3 KB | `LTR` |
| `ar` | العربية | `lang_ar.json.gz` | 322.1 KB | 1286.5 KB | `RTL` |

Total compressed across all 12 language packs: **2755.2 KB (2.69 MB)**.

## Changelog

- **v1.15.0**: Standardized all multi-paragraph trivia entries across `trivia.tsv.gz` and all 12 language packs to plain-text `\n\n` breaks; added `kin.act_open_planner` / `kin.act_open_planner_for` UI keys; updated Help Chapter 7 (`kin_companion`) to document `find_visibility_windows` and in-app visibility window lookup.
