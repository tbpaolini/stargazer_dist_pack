# Stargazer — Amateur Astronomy Pack

This repository hosts the optional, compressed **Amateur Astronomy Pack** for the **Stargazer** Kindroid app.

## Purpose

To keep the main Stargazer Kindroid app lightweight and comfortably under Kindroid's App Library review character limit, the core app ships with naked-eye stars (`mag <= 6.0`) and core deep-sky objects (Messier + bright southern/binocular targets).

When a user switches to **Amateur** equipment mode and chooses to install the extended catalog, Stargazer downloads these `.tsv.gz` files from a **pinned commit SHA** on `raw.githubusercontent.com`, performs strict 4-point integrity verification, and caches the decompressed TSV files offline in Kindroid storage (`kin files`).

## Repository Contents

Only the compressed `.tsv.gz` files, `pack_manifest.json`, and this `README.md` need to be pushed to the public GitHub data repository (any uncompressed `.tsv` files in `dist_pack/` are local build outputs and do not need to be uploaded):

| File | Description | Format / Columns | Compressed Size | Uncompressed Size |
| :--- | :--- | :--- | ---: | ---: |
| `amateur_stars.tsv.gz` | 78,409 telescopic stars (`6.0 < mag <= 9.0`) | TSV (`hip`, `hr`, `ra`, `dec`, `mag`, `bv`, `dist`, `spect`, `con`, `bf`, `name`) | 1,291,455 bytes | 3,438,535 bytes |
| `amateur_dso.tsv.gz` | 1,919 extended NGC/IC/Caldwell deep-sky objects | TSV (`id`, `m`, `name`, `type`, `ra`, `dec`, `mag`, `size`, `con`) | 30,063 bytes | 87,000 bytes |
| `pack_manifest.json` | Pack version (`1.0.0`), build timestamp, and 4-point integrity metadata | JSON | 668 bytes | — |

## 4-Point Integrity Verification

Before writing any downloaded catalog to `kin files`, Stargazer's backend (`verifyAndUnpackGz`) enforces four checks against the hardcoded values in `screen/pack_config.js`:

1. **Compressed byte size** matches `gzBytes`.
2. **Compressed SHA-256** matches `gzSha256`.
3. **Bounded decompression** (`zlib.gunzipSync` with `maxOutputLength = rawBytes + 1`) prevents oversized/malformed archives.
4. **Uncompressed byte size and SHA-256** match `rawBytes` and `rawSha256`.

### Reference Checksums (`v1.0.0`)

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

## Connecting to Stargazer

1. Push `amateur_stars.tsv.gz`, `amateur_dso.tsv.gz`, `pack_manifest.json`, and `README.md` to a public GitHub repository.
2. Copy the pinned commit SHA from GitHub.
3. Set `PACK_CONFIG.baseUrl` in `screen/pack_config.js` to:
   ```text
   https://raw.githubusercontent.com/<username>/<repo>/<commit-sha>
   ```
   (Alternatively, paste that pinned raw URL into the **Amateur Astronomy Pack** section inside Stargazer's Settings drawer.)

## Data Sources & Attribution

- **Star Catalog**: Compiled from **HYG Database v4.1** (Astronexus — Hipparcos, Yale Bright Star Catalog, and Gliese), licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Deep-Sky Objects**: Compiled from **OpenNGC** (Mattia Verga — Messier, NGC, and IC catalogs), licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
