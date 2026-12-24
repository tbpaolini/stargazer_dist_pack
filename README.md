# Stargazer — Downloadable Astronomy, Cities & Language Packs

This repository hosts the compressed offline data and localization packs for **Stargazer**:
- **Combined Catalog Bundle** (`stargazer_pack.tar.gz`) — downloaded automatically on first boot or when all catalog files are missing, for faster single-request setup.
- **Individual Catalogs** (`amateur_stars.tsv.gz`, `amateur_dso.tsv.gz`, `cities.tsv.gz`, `trivia.tsv.gz`) — downloaded individually if a single cached file is missing or fails integrity verification on access.
- **On-Demand Language Packs** (`lang_<cc>.json.gz`) — kept separate from the catalog bundle so the user's active language downloads first and on demand (English is bundled in the core app).

## Purpose

To keep the main Stargazer Kindroid app lightweight and protect Kindroid's App Library review character budget, the core app ships with bright naked-eye stars (`mag <= 5.0` plus constellation vertex stars), core deep-sky objects (Messier + iconic binocular targets), a compact fallback city list, and bundled English UI/help strings.

At runtime, Stargazer fetches these compressed packs from a **pinned commit SHA** on `raw.githubusercontent.com`, validates them against the **bundled manifest** shipped inside the app (`screen/pack_config.js`), and caches the verified files offline in Kindroid storage (`kin files`) or browser IndexedDB (standalone builds).

## Repository Contents

Only the compressed `.tar.gz` / `.tsv.gz` / `.json.gz` archives, `pack_manifest.json`, and this `README.md` are tracked in this repository (raw `.tsv` build artifacts are git-ignored):

| File | Description | Format / Columns | Compressed Size | Uncompressed Size |
| :--- | :--- | :--- | ---: | ---: |
| `stargazer_pack.tar.gz` | Combined POSIX `ustar` bundle (`amateur_stars.tsv`, `amateur_dso.tsv`, `cities.tsv`, `trivia.tsv`) | `.tar.gz` | 2,724,877 bytes | 7,750,144 bytes |
| `amateur_stars.tsv.gz` | 117,896 full HYG v4.1 extended stars (`mag > 5.0`) | TSV (`hip`, `hr`, `ra`, `dec`, `mag`, `bv`, `dist`, `spect`, `con`, `bf`, `name`) | 1,939,316 bytes | 5,147,683 bytes |
| `amateur_dso.tsv.gz` | 3,952 extended OpenNGC deep-sky objects (`mag <= 13.5`) | TSV (`id`, `m`, `name`, `type`, `ra`, `dec`, `mag`, `size`, `con`, `alts`, `minAx`, `pa`, `hubble`, `surfBr`, `pax`, `z`, `distLy`) | 91,066 bytes | 280,480 bytes |
| `cities.tsv.gz` | 12,496 global cities (pop ≥ 50,000), national capitals & dark-sky reserves | TSV (`name`, `ascii`, `admin1`, `country`, `cc`, `lat`, `lon`, `bortle`, `pop`, `tz`) | 333,887 bytes | 970,423 bytes |
| `trivia.tsv.gz` | 1,389 expanded pop-science astronomical trivia entries (named stars, Messier/NGC/IC DSOs, 88 constellations & celestial events) | TSV (`key`, `trivia`, `kin_trivia`, `wiki`, `simbad`) | 345,121 bytes | 1,347,212 bytes |
| `lang_pt-BR.json.gz` | Brazilian Portuguese (`pt-BR`, LTR) full UI, 88 constellations, objects, events, Help/Glossary & 784 trivia entries | `.json.gz` | 140,957 bytes | 536,162 bytes |
| `lang_ar.json.gz` | Arabic (`ar`, RTL) full UI (6-form plurals), 88 constellations, historic star names, objects, events, Help/Glossary & 580 trivia entries | `.json.gz` | 164,924 bytes | 642,697 bytes |
| `pack_manifest.json` | Pack version (`1.9.0`), build timestamp, and 4-point integrity metadata | JSON | — | — |

## 4-Point Integrity Verification

Before writing any downloaded catalog or language pack to `kin files` (and again whenever cached files are accessed), Stargazer's backend (`backend/pack_manager.js`) enforces strict verification against the **app-bundled manifest** (or the cached remote `pack_manifest.json` when a custom base URL is explicitly enabled):

1. **Compressed byte size** matches `gzBytes`.
2. **Compressed SHA-256** matches `gzSha256`.
3. **Bounded decompression** (`zlib.gunzipSync` with `maxOutputLength = rawBytes + 1`) prevents oversized/malformed archives.
4. **Uncompressed byte size and SHA-256** match `rawBytes` and `rawSha256` (for `.tar.gz`, both the `.tar` archive and every extracted `.tsv` entry are verified).

### Reference Checksums (`v1.9.0`)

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
  - `gzBytes`: `140957`
  - `gzSha256`: `3c474aac9594954bd2693b373b52e258b39ed1e41727cb0a281d8bc8970a3b3d`
  - `rawBytes`: `536162`
  - `rawSha256`: `5faebdcef4cb404cc3e0cb203acab6b27e84eba9ba6699771b6f0483a2f80abc`
- **`lang_ar.json.gz`**
  - `gzBytes`: `164924`
  - `gzSha256`: `b536b270e00b75a5ea50a05d0e7c081ab3c78ea175edbdc2f51bf3dd915e4516`
  - `rawBytes`: `642697`
  - `rawSha256`: `04e04fbfb53255042e3ffbdc3f5109b3057c1a148a3d779a4d526beb06a92315`

## Data Sources & Attribution

- **Star Catalog**: Compiled from **HYG Database v4.1** (Astronexus — Hipparcos, Yale Bright Star Catalog, and Gliese), licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Deep-Sky Objects**: Compiled from **OpenNGC** (Mattia Verga — Messier, NGC, and IC catalogs), licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Global Cities**: Compiled from **GeoNames** (`cities15000`, `admin1CodesASCII`, `countryInfo`), licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/), augmented with curated international dark-sky reserves and observatories.
- **Astronomical Trivia & Localized Extracts**: Compiled from **Wikipedia** (`en`, `pt`, `ar`; [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)), IAU constellation/star data, and OpenNGC/HYG astronomical notes.
