← [Back to Wiki Home](Home)

---

## Contents

1. [Step 1 — Update](#step-1--update)
2. [Step 2 — Build](#step-2--build)
3. [Step 3 — Stage](#step-3--stage)
4. [Step 4 — Report](#step-4--report)
5. [Step 5 — Backup](#step-5--backup)
6. [Step 6 — Restore](#step-6--restore)
7. [Step 7 — Configure](#step-7--configure)

---

## Step 1 — Update

Downloads platform YAML files from Abdess/retrobios and produces a combined manifest — a single JSON/CSV describing every BIOS file expected by every supported platform, with declared hashes, sizes, and staging paths.

Run Update when you want to pick up newly supported systems or corrected hashes from upstream. It does not modify your database.

**Outputs** (written to `update/`):
- `combined_platform_manifest.json`
- `combined_platform_manifest.csv`

---

## Step 2 — Build

Scans your source locations, verifies files against the manifest, and stores them in the database. This is the main ingestion step.

**Configuring sources:** At the start of each Build run, an interactive screen manages scan sources. Sources are saved to your user config automatically.

```
============================================================
  BUILD — Source Configuration
============================================================
  Current sources:
    1. C:/Users/you/bios_collection
    2. C:/Users/you/Downloads/bios_pack.zip
  [A] Add a source (path, URL, or archive)
  [E] Edit / remove a source
  [C] Continue with current sources
────────────────────────────────────────────────────────────
  Enter choice [A/E/C]:
```

Sources may be local directories, local archive files (zip, 7z, rar, tar, tar.gz, tar.bz2, tar.xz), or HTTP/HTTPS URLs. Directories are scanned recursively up to 6 levels deep. Archives are opened and scanned recursively up to 6 nesting levels.

**Dual-pass scanning:** Every directory source runs two passes automatically:

- **Pass 1 — filename + hash matching:** Matches by declared filename first, then by any declared hash. Covers well-organised collections where filenames are correct.
- **Pass 2 — MD5-only matching:** Hashes every file and looks it up purely by MD5, ignoring filenames. Catches renamed or arbitrarily named files.

**Post-scan passes:** After all sources are scanned, two reconciliation passes run automatically:

- **Alias reconciliation** — finds canonicals whose bytes are already stored under a different canonical name and registers them in the alias table. Removes stale wrong-version blobs that are superseded by a verified alias.
- **Verify pass** — runs when `verify_pass = true` in config (default). Processes every unverifiable and mismatch_accepted blob: (1) if the blob's SHA256/SHA1/CRC32 matches a verified blob under a different canonical name, it is removed and registered as an alias to the verified target; (2) otherwise, the blob is annotated with a confidence level — **high** if two or more platforms declare the file, **low** if exactly one platform declares it.

**Multi-variant storage:** When a canonical has multiple valid MD5 hashes declared across platforms (regional versions of the same BIOS), all distinct verified variants are stored as separate blobs. When staging, the variant whose MD5 matches what the target platform declares is used; if no match exists, the first verified variant is used.

**Build summary example:**

```
[build] Collection summary — 2740 canonical(s) across all platforms:
  Present  :   2740  (at least one blob stored)
    verified          :   2606
    unverifiable      :    132
      high confidence :     16  (2+ platforms corroborate)
      low  confidence :    116  (1 platform)
      unresolved      :      0
    hash mismatch     :      2
      high confidence :      2  (2+ platforms corroborate)
      low  confidence :      0  (1 platform)
      unresolved      :      0
  Missing  :      0  (not yet found in any source, across all platforms)

  Blobs stored : 2407 total  (2273 verified, 137 canonical(s) with multiple verified variants)
```

**Outputs** (written to `build/`):
- `bios_database.sqlar` — the database
- `combined_platform_build.json` — manifest with actual stored filenames filled in
- `combined_platform_build.csv` — flat CSV version of the build manifest

---

## Step 3 — Stage

Reads the database and writes a correctly named, platform-ready BIOS directory (or zip) for each selected platform.

At the start of each Stage run, a toggleable checklist lets you choose which platforms to stage. Selections apply to that run only and are not saved.

When a canonical has multiple verified variants stored, Stage selects the variant whose MD5 matches what the target platform declares. If the platform declares no MD5, or none of the declared MD5s are stored, the first verified variant is used.

**Outputs** (written to `stage/`):
- `stage/<platform>/` — one subfolder per platform (directory mode)
- `stage/<platform>_bios.zip` — one zip per platform (zip mode)

---

## Step 4 — Report

Generates one CSV status report per enabled platform and a global shopping list.

At the start of each Report run, a toggleable checklist selects which platforms to report on.

**Per-platform reports** (`report/<platform>_report.csv`):

Each CSV has three summary lines at the top:

```
# PHYSICAL FILES (matches build): total=437  present=437  verified=418  unverifiable=17  hash_mismatch=2  missing=0
# MANIFEST ENTRIES:               total=437  present=437  missing=0  hash_mismatch=5
# STAGING PATHS:                  total=441  present=441  missing=0  (counts reflect unique staging paths; ...)
```

Always use the **PHYSICAL FILES** line as the authoritative measure of your collection for that platform.

Report columns:

| Column | Description |
|--------|-------------|
| `filename` | Filename portion of the staging path (case-preserved) |
| `present` | `yes` / `no` |
| `staging_path` | Full relative staging path (e.g. `np2kai/bios.rom`) |
| `actual size` | Size in bytes from the database, blank if not present |
| `expected size` | `not present` / `match` / declared value if different |
| `actual sha1` | From the database, blank if not present |
| `expected sha1` | `not present` / `match` / declared value(s) if mismatch |
| `actual md5` | From the database, blank if not present |
| `expected md5` | `not present` / `match` / single declared MD5 (one row per variant when mismatched) |
| `actual sha256` | From the database, blank if not present |
| `expected sha256` | `not present` / `match` / declared value(s) if mismatch |
| `actual crc32` | From the database, blank if not present |
| `expected crc32` | `not present` / `match` / declared value(s) if mismatch |

**Global shopping list** (`report/global_shopping_list.csv`):

One row per declared MD5 value across all platforms combined, for files that need attention. Three filtered subsets are also written:

- `shopping_missing.csv` — files not found in any source
- `shopping_hash_mismatch.csv` — files present but hash doesn't match any declared value
- `shopping_unverifiable.csv` — files present but no declared hash to verify against

Columns:
- **Known Aliases** — all filenames this file is known by
- **Expected MD5** — the MD5 to search for (`unknown` if no MD5 is declared anywhere)
- **Status** — `missing` / `hash_mismatch` / `unverifiable`
- **Confidence** — `high` (2+ platforms declare this file/version), `low` (1 platform), or `unresolved`
- **Platforms** — which platforms need this file or version
- **Actual MD5** — what is currently stored (`not present` for missing files)

Console summary at end of Report:
```
Global shopping list → .../global_shopping_list.csv  (0 missing, 34 hash_mismatch  [high: 3  low: 31  unresolved: 0], 157 unverifiable  [high: 19  low: 138  unresolved: 0])
```

---

## Step 5 — Backup

Exports every blob stored in the database into a dated zip archive. Files are written into three status-named subfolders:

| Subfolder | Contents | Naming |
|-----------|----------|--------|
| `verified/` | Hash-confirmed files | `{md5}.{ext}` |
| `unverifiable/` | Files with no declared hashes | Full staging path, e.g. `np2kai/bios.rom` |
| `mismatch_accepted/` | Files whose hash didn't match | Full staging path |

Using full staging paths (rather than bare filenames) for `unverifiable/` and `mismatch_accepted/` prevents collisions between files that share a basename across different systems (e.g. `np2kai/bios.rom` vs `keropi/bios.rom`).

The backup zip also contains two sidecars:

- `.blob_map.json` — maps every blob's storage key to its canonical name and status. Used by Restore to identify blobs without relying on the current manifest.
- `.aliases.json` — records every entry in the `canonical_aliases` table. Used by Restore to re-establish alias relationships.

**Output naming:** `backup/20_mar_2026_backup.zip`, `backup/20_mar_2026_backup(2).zip`, …

---

## Step 6 — Restore

Restores the database from a backup zip produced by the Backup step. Presents a numbered list of available backups in the `backup/` folder, or accepts a custom path.

For each blob in the backup:

- **Canonical still in current manifest** — stored normally into the database
- **Canonical no longer in manifest** — written to `orphans/` as `{md5}.{ext}` alongside `_orphans.json`

Alias relationships are restored from `.aliases.json`. The Restore step always starts with a fresh database (existing database is deleted after confirmation).

If orphans are produced, run Update then add the `orphans/` folder as a Build source. Files will be re-ingested if the updated manifest declares their MD5.

**Output:** `build/bios_database.sqlar`

**Orphans (if any):** `orphans/` — blobs whose canonical is no longer in the manifest, plus `_orphans.json` index.

---

## Step 7 — Configure

Interactive configuration editor. Walks through every setting in `bios_preservation.conf` and writes your choices to `configure/bios_preservation_user.conf`. User config values take precedence over defaults.

**First prompt:**
```
  1. Edit user configuration
  2. Restore defaults  (deletes user.conf)
```

- **Option 1** — walks through all sections and keys, showing current and default values. Confirm with Enter or Y, or type a new value. A summary of all changes is shown before writing.
- **Option 2** — deletes `bios_preservation_user.conf`, restoring all defaults immediately.

Changes take effect for the next menu selection without restarting.

**Not managed through Configure:**
- Source paths — managed at the start of each Build run
- Platform toggles — managed interactively at the start of each Stage and Report run
- UnRAR path — saved automatically when entered at the dependency check prompt

---

> Documentation © monster-penguin, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
