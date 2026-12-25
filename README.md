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
| `lang_pt-BR.json.gz` | Português (Brasil) (`pt-BR`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 220,826 bytes | 792,702 bytes |
| `lang_es.json.gz` | Español (`es`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 216,830 bytes | 732,033 bytes |
| `lang_fr.json.gz` | Français (`fr`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 162,627 bytes | 619,594 bytes |
| `lang_de.json.gz` | Deutsch (`de`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 185,718 bytes | 614,277 bytes |
| `lang_it.json.gz` | Italiano (`it`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 188,638 bytes | 631,891 bytes |
| `lang_ru.json.gz` | Русский (`ru`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 197,429 bytes | 864,015 bytes |
| `lang_zh-Hans.json.gz` | 简体中文 (`zh-Hans`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 202,852 bytes | 554,970 bytes |
| `lang_ja.json.gz` | 日本語 (`ja`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 155,729 bytes | 529,313 bytes |
| `lang_ko.json.gz` | 한국어 (`ko`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 238,563 bytes | 775,088 bytes |
| `lang_id.json.gz` | Bahasa Indonesia (`id`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 254,831 bytes | 862,165 bytes |
| `lang_hi.json.gz` | हिन्दी (`hi`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 393,354 bytes | 2,232,508 bytes |
| `lang_ar.json.gz` | العربية (`ar`, RTL) full UI, 88 constellations, objects, events, Help/Glossary & 963 localized trivia entries | `.json.gz` | 323,752 bytes | 1,269,939 bytes |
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
  - `gzBytes`: `220826`
  - `gzSha256`: `23ef04b7ec5cda9aa5f995b6fa0f1548e010cebf98d45a8423e17f9afa4893d5`
  - `rawBytes`: `792702`
  - `rawSha256`: `662a887c1e770d47d22a4bff5433b09073584a59cace3bd50cc8b7d93e162efe`
- **`lang_es.json.gz`**
  - `gzBytes`: `216830`
  - `gzSha256`: `dc9c27a6cfa3772f835887754ba8ac4c9ee7fe84d868603eb68ddea5c782293d`
  - `rawBytes`: `732033`
  - `rawSha256`: `8b647dd983b2acd216d2c21f53ae9187616ae21b20a2becfcf4fcd342b2c33cd`
- **`lang_fr.json.gz`**
  - `gzBytes`: `162627`
  - `gzSha256`: `dca5af8377ddd2b3fa04ba26f6fefeb3ed87fe49acbb44ae0a725287c769cab2`
  - `rawBytes`: `619594`
  - `rawSha256`: `96fa940125dd7e105eba17166a06a6e26ef247d208c9f0609ee130ff9d16bafd`
- **`lang_de.json.gz`**
  - `gzBytes`: `185718`
  - `gzSha256`: `e0759c34959bcb498cbe66f54388e58225234f56c55c622a8353d0d6c3605b3a`
  - `rawBytes`: `614277`
  - `rawSha256`: `c4cf8dfd34047454e05dbd356fddf6a78fae29411749243b5ca12acd3d651627`
- **`lang_it.json.gz`**
  - `gzBytes`: `188638`
  - `gzSha256`: `547be0859db6703ffc4c7318429d2c0b0c539bc6be7046adb5e99c63f0969796`
  - `rawBytes`: `631891`
  - `rawSha256`: `7647fee3c87b906d43b6ac5ad13f4343c604bdf3dbd7d3406ee3eae80647f73a`
- **`lang_ru.json.gz`**
  - `gzBytes`: `197429`
  - `gzSha256`: `633281727834c94bd24cf74054ecd99c89dc9b61b2ceabfa1da588242c4740ab`
  - `rawBytes`: `864015`
  - `rawSha256`: `3f7492096d9b26e31163e756153ab5f62c0fa2a25cb685ba6a398763c34d7a43`
- **`lang_zh-Hans.json.gz`**
  - `gzBytes`: `202852`
  - `gzSha256`: `c1b379c26e62091ad60d7ad17fa2badf69f163ac81082034bf06bfb93589f0a6`
  - `rawBytes`: `554970`
  - `rawSha256`: `18171b5b66c175b6c01a5a28fda08b4166a06bf307a0775dd6d551ca99d797ca`
- **`lang_ja.json.gz`**
  - `gzBytes`: `155729`
  - `gzSha256`: `8ecfc76dc5496a1fac889eca8615b4d320710fee9605db4c249c989ef7fc5dfe`
  - `rawBytes`: `529313`
  - `rawSha256`: `bec94ef0203160a476db6c9e65838ad3a7ed1fd08d6b6f7a454aa6f8deda788f`
- **`lang_ko.json.gz`**
  - `gzBytes`: `238563`
  - `gzSha256`: `7f0f9c5c5108acc5f56e058740ee2f5da49f40b651b678ee0e384d7d92de691c`
  - `rawBytes`: `775088`
  - `rawSha256`: `8a8a9e573b5f14cf463426314c69d55f8f92fe91c7c6bb042773d160f893bd12`
- **`lang_id.json.gz`**
  - `gzBytes`: `254831`
  - `gzSha256`: `2cc57298d20d7fd44f69db7bad1f67c5941537527c83f49663a0e8b9e6e26fe0`
  - `rawBytes`: `862165`
  - `rawSha256`: `ca0bf38ed0b589ac1d16a8e3a5a07049f6cd13152d883f3da48a57b6a6327eb2`
- **`lang_hi.json.gz`**
  - `gzBytes`: `393354`
  - `gzSha256`: `fa9cedafa8c8079a03d0b3069ea050d192477c394148c2b11d88d5c0dc94303a`
  - `rawBytes`: `2232508`
  - `rawSha256`: `f7c42f733520dfd634b831542912ca0addceac65c38397b4127d84ada4bb60f7`
- **`lang_ar.json.gz`**
  - `gzBytes`: `323752`
  - `gzSha256`: `ef4c4f26a8eabd7ed19ee426817b4a81aee0a59351d35461c271fd90d8fec641`
  - `rawBytes`: `1269939`
  - `rawSha256`: `f0c11505477ef1cc153efc7c6229e277c54769c21fdb5c8e68b77595c88da5af`

## Data Sources & Attribution

- **Star Catalog**: Compiled from **HYG Database v4.1** (Astronexus — Hipparcos, Yale Bright Star Catalog, and Gliese), [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Deep-Sky Objects**: Compiled from **OpenNGC** (Mattia Verga), [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Global Cities**: Compiled from **GeoNames**, [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/), augmented with curated international dark-sky reserves.
- **Astronomical Trivia & Localized Extracts**: Compiled from **Wikipedia** (`en`, `pt-BR`, `es`, `fr`, `de`, `it`, `ru`, `zh-Hans`, `ja`, `ko`, `id`, `hi`, `ar`; [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)), IAU constellation/star data, and OpenNGC/HYG notes.

## Language Packs (v1.13.0 — 12 Languages + Bundled English)

Downloaded individually on demand (separate from `stargazer_pack.tar.gz`) with 4-point SHA-256 verification:

| Code | Language | File | Gzipped | Uncompressed | Direction |
|------|----------|------|---------|--------------|-----------|
| `pt-BR` | Português (Brasil) | `lang_pt-BR.json.gz` | 215.7 KB | 774.1 KB | `LTR` |
| `es` | Español | `lang_es.json.gz` | 211.7 KB | 714.9 KB | `LTR` |
| `fr` | Français | `lang_fr.json.gz` | 158.8 KB | 605.1 KB | `LTR` |
| `de` | Deutsch | `lang_de.json.gz` | 181.4 KB | 599.9 KB | `LTR` |
| `it` | Italiano | `lang_it.json.gz` | 184.2 KB | 617.1 KB | `LTR` |
| `ru` | Русский | `lang_ru.json.gz` | 192.8 KB | 843.8 KB | `LTR` |
| `zh-Hans` | 简体中文 | `lang_zh-Hans.json.gz` | 198.1 KB | 542.0 KB | `LTR` |
| `ja` | 日本語 | `lang_ja.json.gz` | 152.1 KB | 516.9 KB | `LTR` |
| `ko` | 한국어 | `lang_ko.json.gz` | 233.0 KB | 756.9 KB | `LTR` |
| `id` | Bahasa Indonesia | `lang_id.json.gz` | 248.9 KB | 842.0 KB | `LTR` |
| `hi` | हिन्दी | `lang_hi.json.gz` | 384.1 KB | 2180.2 KB | `LTR` |
| `ar` | العربية | `lang_ar.json.gz` | 316.2 KB | 1240.2 KB | `RTL` |

Total compressed across all 12 language packs: **2676.9 KB (2.61 MB)**.
