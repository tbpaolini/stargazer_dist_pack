# Stargazer — Downloadable Astronomy & Cities Pack

This repository hosts the compressed offline data packs for the **Stargazer** Kindroid app:
- **Combined Bundle** (`stargazer_pack.tar.gz`) — downloaded automatically on first boot or when all files are missing, for faster single-request setup.
- **Individual Catalogs** (`amateur_stars.tsv.gz`, `amateur_dso.tsv.gz`, `cities.tsv.gz`, `trivia.tsv.gz`) — downloaded individually if a single cached file is missing or fails integrity verification on access.

## Purpose

To keep the main Stargazer Kindroid app lightweight and comfortably under Kindroid's App Library review character limit, the core app ships with bright naked-eye stars (`mag <= 5.5`), core deep-sky objects (Messier + iconic binocular targets), and a compact fallback city list.

At runtime, Stargazer fetches these compressed packs from a **pinned commit SHA** on `raw.githubusercontent.com`, validates them against the **bundled manifest** shipped inside the app (`screen/pack_manifest.json` / `screen/pack_config.js`), and caches the verified TSV files offline in Kindroid storage (`kin files`).

## Repository Contents

Only the compressed `.tar.gz` / `.tsv.gz` archives, `pack_manifest.json`, and this `README.md` are tracked in this repository (raw `.tsv` build artifacts are git-ignored):

| File | Description | Format / Columns | Compressed Size | Uncompressed Size |
| :--- | :--- | :--- | ---: | ---: |
| `stargazer_pack.tar.gz` | Combined POSIX `ustar` bundle (`amateur_stars.tsv`, `amateur_dso.tsv`, `cities.tsv`, `trivia.tsv`) | `.tar.gz` | 2,383,977 bytes | 6,563,840 bytes |
| `amateur_stars.tsv.gz` | 116,760 full HYG v4.1 extended stars (`mag > 5.5`) | TSV (`hip`, `hr`, `ra`, `dec`, `mag`, `bv`, `dist`, `spect`, `con`, `bf`, `name`) | 1,913,700 bytes | 5,087,757 bytes |
| `amateur_dso.tsv.gz` | 3,952 extended OpenNGC deep-sky objects (`mag <= 13.5`) | TSV (`id`, `m`, `name`, `type`, `ra`, `dec`, `mag`, `size`, `con`, `alts`, `minAx`, `pa`, `hubble`, `surfBr`, `pax`, `z`, `distLy`) | 91,066 bytes | 280,480 bytes |
| `cities.tsv.gz` | 12,496 global cities (pop ≥ 50,000), national capitals & dark-sky reserves | TSV (`name`, `ascii`, `admin1`, `country`, `cc`, `lat`, `lon`, `bortle`, `pop`, `tz`) | 333,887 bytes | 970,423 bytes |
| `trivia.tsv.gz` | 1,389 astronomical trivia entries (named stars, Messier/NGC/IC DSOs, 88 constellations & celestial events) | TSV (`key`, `trivia`, `wiki`, `simbad`) | 45,114 bytes | 220,908 bytes |
| `pack_manifest.json` | Pack version (`1.5.0`), build timestamp, and 4-point integrity metadata | JSON | — | — |

## 4-Point Integrity Verification

Before writing any downloaded catalog to `kin files` (and again whenever cached files are accessed), Stargazer's backend (`backend/pack_manager.js`) enforces strict verification against the **app-bundled manifest** (or the cached remote `pack_manifest.json` when a custom base URL is explicitly enabled):

1. **Compressed byte size** matches `gzBytes`.
2. **Compressed SHA-256** matches `gzSha256`.
3. **Bounded decompression** (`zlib.gunzipSync` with `maxOutputLength = rawBytes + 1`) prevents oversized/malformed archives.
4. **Uncompressed byte size and SHA-256** match `rawBytes` and `rawSha256` (for `.tar.gz`, both the `.tar` archive and every extracted `.tsv` entry are verified).

### Reference Checksums (`v1.5.0`)

- **`stargazer_pack.tar.gz`**
  - `gzBytes`: `2383977`
  - `gzSha256`: `074c8dbc3bca709ea9a6433f55ab4660b7133a5f7c585f543cc008b01125e81a`
  - `rawBytes`: `6563840`
  - `rawSha256`: `6a84cf522a0f52c0ab91d73f72b383affb5dd1fbbf17ff3301298bb307e68fce`
- **`amateur_stars.tsv.gz`**
  - `gzBytes`: `1913700`
  - `gzSha256`: `7fdd2149cb1fde0a8edbc5171e5e793ff57849b279204b95d70f2703f2ae7471`
  - `rawBytes`: `5087757`
  - `rawSha256`: `8609f77ebe6b2d3d630c561c08bce2f26e923872fd770199864f81641ff1894c`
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
  - `gzBytes`: `45114`
  - `gzSha256`: `0bafd8ad4362e796599a77153852d5e57fd2095a76662a7191f1387fff69272c`
  - `rawBytes`: `220908`
  - `rawSha256`: `278d711dab996fd8c5af24b4b645a4e7e3960a7217ef662ea1b5c43799b243aa`

## Data Sources & Attribution

- **Star Catalog**: Compiled from **HYG Database v4.1** (Astronexus — Hipparcos, Yale Bright Star Catalog, and Gliese), licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Deep-Sky Objects**: Compiled from **OpenNGC** (Mattia Verga — Messier, NGC, and IC catalogs), licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Global Cities**: Compiled from **GeoNames** (`cities15000`, `admin1CodesASCII`, `countryInfo`), licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/), augmented with curated international dark-sky reserves and observatories.
- **Astronomical Trivia**: Compiled from **Wikipedia** ([CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)), IAU constellation/star data, and OpenNGC/HYG astronomical notes.
