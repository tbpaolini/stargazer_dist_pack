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
| `lang_pt-BR.json.gz` | Português (Brasil) (`pt-BR`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 226,835 bytes | 831,545 bytes |
| `lang_es.json.gz` | Español (`es`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 222,917 bytes | 768,358 bytes |
| `lang_fr.json.gz` | Français (`fr`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 169,421 bytes | 656,855 bytes |
| `lang_de.json.gz` | Deutsch (`de`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 192,055 bytes | 650,778 bytes |
| `lang_it.json.gz` | Italiano (`it`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 194,629 bytes | 667,252 bytes |
| `lang_ru.json.gz` | Русский (`ru`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 204,354 bytes | 919,055 bytes |
| `lang_zh-Hans.json.gz` | 简体中文 (`zh-Hans`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 210,504 bytes | 585,645 bytes |
| `lang_ja.json.gz` | 日本語 (`ja`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 162,938 bytes | 565,489 bytes |
| `lang_ko.json.gz` | 한국어 (`ko`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 245,101 bytes | 811,357 bytes |
| `lang_id.json.gz` | Bahasa Indonesia (`id`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 260,373 bytes | 896,751 bytes |
| `lang_hi.json.gz` | हिन्दी (`hi`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 400,752 bytes | 2,303,433 bytes |
| `lang_ar.json.gz` | العربية (`ar`, RTL) full UI, 88 constellations, objects, events, Help/Glossary & 1062 localized trivia entries | `.json.gz` | 329,746 bytes | 1,315,435 bytes |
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
  - `gzBytes`: `226835`
  - `gzSha256`: `60d72f5496e64db435ec18fe254aea09e73929521cd6473a5e4bb939158ba83d`
  - `rawBytes`: `831545`
  - `rawSha256`: `3f93cd003ba4724bc00ab7ba6811047c940bbd74467603869cca918283078674`
- **`lang_es.json.gz`**
  - `gzBytes`: `222917`
  - `gzSha256`: `4ead803c67f23c297ea3df72457cb400d65464dbe1238cd4b26ce1e946663939`
  - `rawBytes`: `768358`
  - `rawSha256`: `3bdab3a70b9e76b092c7a36ffc9234403fd434aecd9c71bcd626d32357bcb556`
- **`lang_fr.json.gz`**
  - `gzBytes`: `169421`
  - `gzSha256`: `fdc55cf200dc0313ed11f8dd73100e6e156607e90fd4195c34142cf6cddaa39c`
  - `rawBytes`: `656855`
  - `rawSha256`: `b249ae5da43455015e8c1b1c710f8741e18aebdda8bb2e996dd0a65b3db3d4b4`
- **`lang_de.json.gz`**
  - `gzBytes`: `192055`
  - `gzSha256`: `4efe0ac01c2ea6feae1b8f480caa7e7b74940a0dd503ae07b5c88ed873846f8f`
  - `rawBytes`: `650778`
  - `rawSha256`: `9093f68a4b2f1227e0e2d5dea019d0596d1409b859c7c49a0c2bd19daf2ecece`
- **`lang_it.json.gz`**
  - `gzBytes`: `194629`
  - `gzSha256`: `2332a79c94e9c7a6cda9ebff77f76ec6078e9f310e68a316369c7f0946e2283f`
  - `rawBytes`: `667252`
  - `rawSha256`: `b7d772d8a62bb74705e966da34309f7b12b855666ca5360e6c42a18285ca0537`
- **`lang_ru.json.gz`**
  - `gzBytes`: `204354`
  - `gzSha256`: `95f9c5a1b8d25300f2889854561cb80af8e10cc42907f42be4fb32168a59ffab`
  - `rawBytes`: `919055`
  - `rawSha256`: `a6a97759009b69476909f1760ca88510fbc0dde6a96025ecdb7a98a0be199338`
- **`lang_zh-Hans.json.gz`**
  - `gzBytes`: `210504`
  - `gzSha256`: `bb3d58e0c27bb588a20b37fe2c82c5bba2860adb38f17b94ae965c1219e28b16`
  - `rawBytes`: `585645`
  - `rawSha256`: `68e782cc27a4ee3a2b6b5430f84e38c424d3e84826aa3e4e1dbc46af9e85578f`
- **`lang_ja.json.gz`**
  - `gzBytes`: `162938`
  - `gzSha256`: `cb24dd2407174c085a17dd5bf58bad9f59f2ea80483f4904742cdd9da24c6c0f`
  - `rawBytes`: `565489`
  - `rawSha256`: `b403321bfa0f01a07d95ed903294ba0d365d6e4f440cb68fe2876d211d2f53d5`
- **`lang_ko.json.gz`**
  - `gzBytes`: `245101`
  - `gzSha256`: `41b7ed51fecbbab302ed89a89fb66cfc75000d25e7a41c3cc08494421c4ae757`
  - `rawBytes`: `811357`
  - `rawSha256`: `a65657bbc151587fc2826a7cf7bcfef53b0826c7b92849a2f094d6ca898e90a4`
- **`lang_id.json.gz`**
  - `gzBytes`: `260373`
  - `gzSha256`: `3b0b3110092054029de4d5b0de0eaa358b483e8c65c78defeb26da8fc91e3b22`
  - `rawBytes`: `896751`
  - `rawSha256`: `8c8e9fde1dd5bc1698d52e0d64c0050b28c56e12446a70a849eccd08226cd330`
- **`lang_hi.json.gz`**
  - `gzBytes`: `400752`
  - `gzSha256`: `8bc45479c1c95061379324e0fded89ef1bdd0bbff47e155662da8fbd7a0f0505`
  - `rawBytes`: `2303433`
  - `rawSha256`: `3e70da431bf7e2ce13c02530dbd32ad77cff43177206b85b115d3830d6792c94`
- **`lang_ar.json.gz`**
  - `gzBytes`: `329746`
  - `gzSha256`: `256c902e1b74f88a6166634117f9d37c0e7d0c56efc054cf42e2243e9a960d8d`
  - `rawBytes`: `1315435`
  - `rawSha256`: `7ea996623b08fc678a127d26e63d2d04103daa8d9690350e98043f00105bebd8`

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
