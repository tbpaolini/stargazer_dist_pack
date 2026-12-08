# Stargazer — Downloadable Astronomy & Cities Pack

This repository hosts the compressed offline data packs for the **Stargazer** Kindroid app:
- **Combined Bundle** (`stargazer_pack.tar.gz`) — downloaded automatically on first boot or when all files are missing, for faster single-request setup.
- **Individual Catalogs** (`amateur_stars.tsv.gz`, `amateur_dso.tsv.gz`, `cities.tsv.gz`) — downloaded individually if a single cached file is missing or fails integrity verification on access.

## Purpose

To keep the main Stargazer Kindroid app lightweight and comfortably under Kindroid's App Library review character limit, the core app ships with bright naked-eye stars (`mag <= 5.5`), core deep-sky objects (Messier + iconic binocular targets), and a compact fallback city list.

At runtime, Stargazer fetches these compressed packs from a **pinned commit SHA** on `raw.githubusercontent.com`, validates them against the **bundled manifest** shipped inside the app (`screen/pack_manifest.json` / `screen/pack_config.js`), and caches the verified TSV files offline in Kindroid storage (`kin files`).

## Repository Contents

Only the compressed `.tar.gz` / `.tsv.gz` archives, `pack_manifest.json`, and this `README.md` are tracked in this repository (raw `.tsv` build artifacts are git-ignored):

| File | Description | Format / Columns | Compressed Size | Uncompressed Size |
| :--- | :--- | :--- | ---: | ---: |
| `stargazer_pack.tar.gz` | Combined POSIX `ustar` bundle (`amateur_stars.tsv`, `amateur_dso.tsv`, `cities.tsv`) | `.tar.gz` | 1,663,010 bytes | 4,427,776 bytes |
| `amateur_stars.tsv.gz` | 80,614 amateur & deep naked-eye stars (`5.5 < mag <= 9.0`) | TSV (`hip`, `hr`, `ra`, `dec`, `mag`, `bv`, `dist`, `spect`, `con`, `bf`, `name`) | 1,338,091 bytes | 3,549,809 bytes |
| `amateur_dso.tsv.gz` | 1,919 extended NGC/IC/Caldwell deep-sky objects | TSV (`id`, `m`, `name`, `type`, `ra`, `dec`, `mag`, `size`, `con`, `alts`) | 30,241 bytes | 89,027 bytes |
| `cities.tsv.gz` | 12,496 global cities (pop ≥ 50,000), national capitals & dark-sky reserves | TSV (`name`, `ascii`, `admin1`, `country`, `cc`, `lat`, `lon`, `bortle`, `pop`) | 294,408 bytes | 785,676 bytes |
| `pack_manifest.json` | Pack version (`1.2.1`), build timestamp, and 4-point integrity metadata | JSON | — | — |

## 4-Point Integrity Verification

Before writing any downloaded catalog to `kin files` (and again whenever cached files are accessed), Stargazer's backend (`backend/pack_manager.js`) enforces strict verification against the **app-bundled manifest** (or the cached remote `pack_manifest.json` when a custom base URL is explicitly enabled):

1. **Compressed byte size** matches `gzBytes`.
2. **Compressed SHA-256** matches `gzSha256`.
3. **Bounded decompression** (`zlib.gunzipSync` with `maxOutputLength = rawBytes + 1`) prevents oversized/malformed archives.
4. **Uncompressed byte size and SHA-256** match `rawBytes` and `rawSha256` (for `.tar.gz`, both the `.tar` archive and every extracted `.tsv` entry are verified).

### Reference Checksums (`v1.2.1`)

- **`stargazer_pack.tar.gz`**
  - `gzBytes`: `1663010`
  - `gzSha256`: `6e03e4f23bd0739fa7e9291a137f92bf865383c6bb86841709f70010b80ffb69`
  - `rawBytes`: `4427776`
  - `rawSha256`: `0c725e4dd3636e227aee331430b6d26da7303378f9fa7752ffd6da4dec46ecca`
- **`amateur_stars.tsv.gz`**
  - `gzBytes`: `1338091`
  - `gzSha256`: `4ae123a2e2afa44677510f09b902ad08a76ed5a9010c5bf96b6af6b877914543`
  - `rawBytes`: `3549809`
  - `rawSha256`: `9996ecde662280238fdc4f66dc5cc373ee41002e889337bf0c184cdadd8bc979`
- **`amateur_dso.tsv.gz`**
  - `gzBytes`: `30241`
  - `gzSha256`: `c76ce75ec224f2623701667f11b8fc00a6071c22bc44414903dd0059398f5b0f`
  - `rawBytes`: `89027`
  - `rawSha256`: `4a48245302bd7ae9293fe3db2505ff5e9b15c2e08e843cb3c3285f7432beb0d9`
- **`cities.tsv.gz`**
  - `gzBytes`: `294408`
  - `gzSha256`: `45bb9d53a4fe32f3d3e78a4a30b46c2ba197847385d69f3d87dfe4ddd7069502`
  - `rawBytes`: `785676`
  - `rawSha256`: `eb837ed8f8f38853656b0118883308aa6260fed844e2b1df1bd29a245b4882a8`

## Data Sources & Attribution

- **Star Catalog**: Compiled from **HYG Database v4.1** (Astronexus — Hipparcos, Yale Bright Star Catalog, and Gliese), licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Deep-Sky Objects**: Compiled from **OpenNGC** (Mattia Verga — Messier, NGC, and IC catalogs), licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Global Cities**: Compiled from **GeoNames** (`cities15000`, `admin1CodesASCII`, `countryInfo`), licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/), augmented with curated international dark-sky reserves and observatories.
