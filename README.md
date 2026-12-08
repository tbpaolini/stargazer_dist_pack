# Stargazer — Downloadable Astronomy & Cities Pack

This repository hosts the compressed offline data packs for the **Stargazer** Kindroid app:
- **Combined Bundle** (`stargazer_pack.tar.gz`) — downloaded automatically on first boot or when all files are missing, for faster single-request setup.
- **Individual Catalogs** (`amateur_stars.tsv.gz`, `amateur_dso.tsv.gz`, `cities.tsv.gz`) — downloaded individually if a single cached file is missing or fails integrity verification on access.

## Purpose

To keep the main Stargazer Kindroid app lightweight and comfortably under Kindroid's App Library review character limit, the core app ships with naked-eye stars (`mag <= 6.0`), core deep-sky objects (Messier + iconic binocular targets), and a compact fallback city list.

At runtime, Stargazer fetches these compressed packs from a **pinned commit SHA** on `raw.githubusercontent.com`, validates them against the **bundled manifest** shipped inside the app (`screen/pack_manifest.json` / `screen/pack_config.js`), and caches the verified TSV files offline in Kindroid storage (`kin files`).

## Repository Contents

Only the compressed `.tar.gz` / `.tsv.gz` archives, `pack_manifest.json`, and this `README.md` are tracked in this repository (raw `.tsv` build artifacts are git-ignored):

| File | Description | Format / Columns | Compressed Size | Uncompressed Size |
| :--- | :--- | :--- | ---: | ---: |
| `stargazer_pack.tar.gz` | Combined POSIX `ustar` bundle (`amateur_stars.tsv`, `amateur_dso.tsv`, `cities.tsv`) | `.tar.gz` | 1,616,532 bytes | 4,314,112 bytes |
| `amateur_stars.tsv.gz` | 78,409 telescopic stars (`6.0 < mag <= 9.0`) | TSV (`hip`, `hr`, `ra`, `dec`, `mag`, `bv`, `dist`, `spect`, `con`, `bf`, `name`) | 1,291,455 bytes | 3,438,535 bytes |
| `amateur_dso.tsv.gz` | 1,919 extended NGC/IC/Caldwell deep-sky objects | TSV (`id`, `m`, `name`, `type`, `ra`, `dec`, `mag`, `size`, `con`) | 30,063 bytes | 87,000 bytes |
| `cities.tsv.gz` | 12,496 global cities (pop ≥ 50,000), national capitals & dark-sky reserves | TSV (`name`, `ascii`, `admin1`, `country`, `cc`, `lat`, `lon`, `bortle`, `pop`) | 294,408 bytes | 785,676 bytes |
| `pack_manifest.json` | Pack version (`1.1.0`), build timestamp, and 4-point integrity metadata | JSON | — | — |

## 4-Point Integrity Verification

Before writing any downloaded catalog to `kin files` (and again whenever cached files are accessed), Stargazer's backend (`backend/pack_manager.js`) enforces strict verification against the **app-bundled manifest**:

1. **Compressed byte size** matches `gzBytes`.
2. **Compressed SHA-256** matches `gzSha256`.
3. **Bounded decompression** (`zlib.gunzipSync` with `maxOutputLength = rawBytes + 1`) prevents oversized/malformed archives.
4. **Uncompressed byte size and SHA-256** match `rawBytes` and `rawSha256` (for `.tar.gz`, both the `.tar` archive and every extracted `.tsv` entry are verified).

### Reference Checksums (`v1.1.0`)

- **`stargazer_pack.tar.gz`**
  - `gzBytes`: `1616532`
  - `gzSha256`: `f9d59a6838b3dcf71e647b16aa1eb5ae79a12bb41ce7ac23185069e67a690648`
  - `rawBytes`: `4314112`
  - `rawSha256`: `e47fa840c2d36c2dca06c7e7978c90301418cf8891bcf294f340db568a2b0542`
- **`amateur_stars.tsv.gz`**
  - `gzBytes`: `1291455`
  - `gzSha256`: `4ce4d49eff99bbfac7396d2f0b6da5c9887f83d318d0e259b20a6656a0c84a25`
  - `rawBytes`: `3438535`
  - `rawSha256`: `e9d6049437086519f2b8c76d749b09b9c9966f916df7a42c67a58f465ff56e1b`
- **`amateur_dso.tsv.gz`**
  - `gzBytes`: `30063`
  - `gzSha256`: `f0ce33275f76bff9d3095dbac31b5ff46ff0c450ccaf93111221cea562f885d6`
  - `rawBytes`: `87000`
  - `rawSha256`: `9150a3198cfcd22c44d66276937323c4a4ffaca1fd1a9261a41df9c23d501faa`
- **`cities.tsv.gz`**
  - `gzBytes`: `294408`
  - `gzSha256`: `45bb9d53a4fe32f3d3e78a4a30b46c2ba197847385d69f3d87dfe4ddd7069502`
  - `rawBytes`: `785676`
  - `rawSha256`: `eb837ed8f8f38853656b0118883308aa6260fed844e2b1df1bd29a245b4882a8`

## Data Sources & Attribution

- **Star Catalog**: Compiled from **HYG Database v4.1** (Astronexus — Hipparcos, Yale Bright Star Catalog, and Gliese), licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Deep-Sky Objects**: Compiled from **OpenNGC** (Mattia Verga — Messier, NGC, and IC catalogs), licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Global Cities**: Compiled from **GeoNames** (`cities15000`, `admin1CodesASCII`, `countryInfo`), licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/), augmented with curated international dark-sky reserves and observatories.
