Technical reference for contributors and anyone extending the tool. Assumes familiarity with the user-facing README.

← [Back to Wiki Home](Home)

---

## Contents

1. [Database Schema](#database-schema)
2. [File Identity Model](#file-identity-model)
3. [Manifest JSON Structure](#manifest-json-structure)
4. [Source YAML Structure](#source-yaml-structure)
5. [CSV Column Reference](#csv-column-reference)
6. [Implementation Notes](#implementation-notes)

---

## Database Schema

The database is a standard SQLite file using the [sqlar](https://sqlite.org/sqlar.html) schema for blob storage, extended with additional tables for file tracking.

### `sqlar` — blob storage

```sql
CREATE TABLE sqlar (
    name  TEXT PRIMARY KEY,   -- storage key: "{md5}.{ext}", e.g. "a5c85cf57b56a98e.bin"
    mode  INT,                -- Unix file mode (always 0)
    mtime INT,                -- modification time (always 0)
    sz    INT,                -- uncompressed size in bytes
    data  BLOB                -- raw file content (uncompressed)
);
```

### `files` — canonical file registry

```sql
CREATE TABLE files (
    sqlar_name      TEXT PRIMARY KEY,  -- references sqlar.name
    canonical_name  TEXT NOT NULL,     -- lowercase canonical identifier
    status          TEXT NOT NULL,     -- "verified" | "unverifiable" | "mismatch_accepted"
    sha1            TEXT,
    md5             TEXT,
    sha256          TEXT,
    crc32           TEXT,
    size            INTEGER,
    confidence      TEXT               -- NULL | 'high' | 'low'
);
```

A canonical may have multiple rows in `files` (one per verified regional variant). The `sqlar_name` primary key is always an MD5-based filename — two variants with different MD5s coexist naturally.

`confidence` is meaningful when `status` is `'unverifiable'` or `'mismatch_accepted'`. It is populated by `run_verify_pass()` during the build's third pass:

- `'high'` — 2+ platforms declare this canonical, or its non-MD5 hashes match a verified blob stored under a different canonical name.
- `'low'` — exactly 1 platform declares this canonical.
- `NULL` — verify pass is disabled, or the blob was not reached.

> **Note:** The shopping list's `Confidence` column is computed independently at report time from each entry's accumulated platform count — it does not read `files.confidence` directly. The DB confidence is used only by the build summary printout.

### `file_platforms` — per-blob platform declarations

```sql
CREATE TABLE file_platforms (
    sqlar_name  TEXT,
    platform    TEXT,
    system      TEXT,
    required    INTEGER,
    PRIMARY KEY (sqlar_name, platform, system)
);
```

Records which platform(s) and system(s) declared each stored blob. Populated by `_store()` during scanning. Used by `remove_sqlar_entry()` for complete cleanup and by diagnostic queries. Not read during normal report or stage operations (the manifest JSON is used instead).

### `accepted_hashes` — declared hash values per blob

```sql
CREATE TABLE accepted_hashes (
    sqlar_name   TEXT,
    hash_type    TEXT,
    hash_value   TEXT,
    declared_by  TEXT,
    PRIMARY KEY (sqlar_name, hash_type, hash_value)
);
```

Records each hash value declared for a stored blob, including which platform declared it. Populated by `_store()`. Used by `remove_sqlar_entry()` for complete cleanup.

### `missing_files` — canonicals not yet found

```sql
CREATE TABLE missing_files (
    canonical_name  TEXT,
    system          TEXT,
    platform        TEXT,
    required        INTEGER,
    expected_hashes TEXT,
    PRIMARY KEY (canonical_name, system, platform)
);
```

Populated at the end of each build run for canonicals present in the manifest but absent from `files`. Cleared and repopulated on every build. Alias canonicals are excluded by `_canonical_in_db()` — they are not in `files` but their bytes are present, so they are not missing.

**Alias accounting in the build summary.** `alias_count` is computed at summary time and rolled into `db_verified` rather than reported as its own line. Aliases always point at a verified blob; from the user's perspective, staging an aliased canonical produces a verified file. The raw `alias_count` is still computed and available for diagnostics.

### `canonical_aliases` — alias resolution

```sql
CREATE TABLE canonical_aliases (
    canonical_name  TEXT PRIMARY KEY,
    sqlar_name      TEXT NOT NULL,
    confidence      TEXT            -- NULL = MD5-based (certain); 'high' | 'low' = verify pass
);
```

> ⚠️ **Known schema limitation**: `canonical_name TEXT PRIMARY KEY` is a single-column key, so only **one alias blob per canonical** can be registered. The correct fix is a composite `PRIMARY KEY (canonical_name, sqlar_name)`, which requires a migration. Until this is fixed, Case 4 of `reconcile_aliases()` registers only the first alternate variant it encounters for any given canonical. See [Implementation Note §17](#17-reconcile_aliases----post-scan-alias-reconciliation-pass) for detail.

### `meta` — build metadata

```sql
CREATE TABLE meta (
    key   TEXT PRIMARY KEY,
    value TEXT
);
```

Stores `generated_at` (ISO 8601 timestamp of the last manifest generation) and `unrar_tool` (path to the UnRAR binary, if saved).

---

## File Identity Model

**Canonical** — the lowercase filename used as the logical identity of a BIOS file across all platforms. Derived from the first `name:` field encountered for a given hash identity in the manifest.

**Blob** — a row in `files` + the corresponding row in `sqlar`. Keyed by `{md5}.{ext}`. Multiple blobs can exist for one canonical when platforms declare different accepted MD5s (regional variants).

**Alias canonical** — a canonical whose physical bytes are already stored under a different `canonical_name`. Two sub-cases:

- **Hash-resolvable** — the canonical has declared hashes that match the stored blob. `reconcile_aliases()` finds and registers these in its post-scan pass.
- **Unverifiable** — no declared hashes. Registered only when a `.aliases.json` sidecar is present in a scanned zip, or when `_store()` detects a same-MD5 collision during scanning.

### `_get_file_rows()` lookup chain

1. Direct `canonical_name` lookup in `files`
2. Hash-based fallback — query `files` for any declared hash from the platform manifest
3. `database_filename` fallback — query `files.sqlar_name` using the manifest's stored filename field
4. `canonical_aliases` fallback — resolve via the alias table
5. **Unconditional alias expansion pass** — always runs after the above chain, appending any `canonical_aliases` blobs whose MD5 is not already in the collected rows

### Status hierarchy

```
verified  >  unverifiable  >  mismatch_accepted
```

Status only ever upgrades. When a higher-status blob supersedes a lower-status one, the lower blob is deleted. Two `verified` blobs for the same canonical (different MD5s) coexist — neither supersedes the other.

---

## Manifest JSON Structure

`combined_platform_manifest.json` (Update output) and `combined_platform_build.json` (Build output) share the same structure.

```json
{
  "generated_at": "2026-03-25T17:22:00Z",
  "files": {
    "scph5500.bin": {
      "database_filename": "8dd7d5296a650fac7319bce665a6a53c.bin",
      "size": 524288,
      "sha1": "9c0421858e217805f4abe18698afea8d5aa36ff7",
      "md5": "8dd7d5296a650fac7319bce665a6a53c",
      "sha256": null,
      "crc32": "37157331",
      "platforms": {
        "batocera": {
          "known_file": true,
          "staging_paths": ["scph5500.bin"],
          "expected_hashes": {
            "md5":    ["8dd7d5296a650fac7319bce665a6a53c"],
            "sha1":   ["9c0421858e217805f4abe18698afea8d5aa36ff7"],
            "sha256": [],
            "crc32":  ["37157331"]
          },
          "expected_size": 524288
        }
      }
    }
  },
  "platform_metadata": {
    "batocera": {
      "base_destination": "bios"
    }
  }
}
```

Key points:
- Top-level keys are lowercase canonical names
- `database_filename` is `{md5}.{ext}` after Build, or a zero-padded placeholder before
- `platforms` only contains entries for platforms that declare this file
- `expected_hashes` is always a dict of lists, even for single values

---

## Source YAML Structure

Platform YAML files from Abdess/retrobios follow this schema:

```yaml
platform:          "Batocera"
base_destination:  "bios"
hash_type:         "md5"
verification_mode: "md5"

systems:
  sony-playstation:
    files:
      - name:        scph5500.bin
        destination: scph5500.bin
        required:    true
        md5:         8dd7d5296a650fac7319bce665a6a53c
        sha1:        9c0421858e217805f4abe18698afea8d5aa36ff7
        crc32:       37157331
        size:        524288
```

Key schema details:
- `name` is what the platform calls the file (case-sensitive, preserved in output)
- `destination` is the path relative to `base_destination` (may include subdirectories)
- Multiple accepted hash values are comma-separated in a single string — `_parse_hashes()` splits these and stores them as a list
- `inherits: parent_platform` — child declarations take precedence over parent's per filename
- `includes: [group_name]` — expands shared file groups from `_shared.yml`

### Shared groups (`_shared.yml`)

Defines file groups used across multiple platforms. Groups use a bare list (no `files:` wrapper):

```yaml
shared_groups:
  np2kai:
    - name: bios.rom
      destination: np2kai/bios.rom
      required: true
      md5: cd237e16e7e77c06bb58540e9e9fca68
```

The subdirectory a BIOS goes into is determined by the libretro core, not the platform. Shared groups encode the correct destination once so platforms cannot drift.

---

## CSV Column Reference

### `combined_platform_manifest.csv` / `combined_platform_build.csv`

One row per canonical.

| Column | Description |
|--------|-------------|
| `database_filename` | `{md5}.{ext}` (build) or zero-padded placeholder (update) |
| `size` | Declared size in bytes, or `unknown` |
| `sha1` | Best known SHA1, or `unknown` |
| `md5` | Best known MD5, or `unknown` |
| `sha256` | Best known SHA256, or `unknown` |
| `crc32` | Best known CRC32, or `unknown` |
| `{platform}_known_file` | `Yes` or `not present` |
| `{platform}_aliases` | Comma-separated staging-path basenames |
| `{platform}_staging_path` | Comma-separated full staging paths |
| `{platform}_expected_hashes` | `ht:value,ht:value,...` or `unverifiable` |

### `report/<platform>_report.csv`

One row per staging path. Three comment header lines precede the data:

```
# PHYSICAL FILES (matches build): total=X present=Y verified=A unverifiable=B hash_mismatch=C missing=D
# MANIFEST ENTRIES: total=X present=Y missing=Z hash_mismatch=W
# STAGING PATHS: total=X present=Y missing=Z
```

Data columns: `filename`, `present`, `staging_path`, `actual size`, `expected size`, `actual sha1`, `expected sha1`, `actual md5`, `expected md5`, `actual sha256`, `expected sha256`, `actual crc32`, `expected crc32`.

### `report/global_shopping_list.csv`

One row per distinct declared MD5 not yet stored as verified.

| Column | Description |
|--------|-------------|
| `Known Aliases` | Comma-sorted staging-path basenames |
| `Expected MD5` | The MD5 to search for, or `unknown` |
| `Status` | `missing` / `hash_mismatch` / `unverifiable` |
| `Confidence` | `high` (2+ platforms) / `low` (1 platform) / `unresolved` (0 platforms) |
| `Platforms` | Comma-sorted platform display names |
| `Actual MD5` | MD5 of what is currently stored, or `not present` |

### `report/shopping_missing.csv` / `shopping_hash_mismatch.csv` / `shopping_unverifiable.csv`

Pre-filtered subsets of `global_shopping_list.csv`, one file per status value. Schema is identical. Intended for focused triage.

---

## Implementation Notes

### 1. Filename normalisation

All filename comparisons are performed on lowercase-normalised strings internally. All output (CSV, JSON, staged filenames) preserves original case exactly as declared in the YAML source.

### 2. Storage key convention

The `{md5}.{ext}` storage convention eliminates case-sensitivity ambiguity and duplicate-filename collisions at the storage layer. `.bin` is used as a fallback when the canonical has no extension.

### 3. Inheritance resolution

When a platform YAML uses `inherits:`, the parent is fully resolved before the child is processed. The child's declarations take precedence for the same filename (matched case-insensitively). Circular inheritance is detected and stopped with a warning.

### 4. `_data_dirs.yml` is out of scope

Asset data directories (Dolphin/PPSSPP/blueMSX game data packs) are defined in `_data_dirs.yml` upstream. This tool processes only individual BIOS files, not data directories.

### 5. Status upgrade path

Status rank: `verified (1) > unverifiable (2) > mismatch_accepted (3)`. Status only ever moves to a lower number in normal scan paths.

`audit_sqlar()` is the one exception — it re-evaluates every stored blob against a new manifest and can write both upgrades and demotions. The manifest is authoritative for what "verified" means at any point in time.

Alias registration also triggers stale-blob cleanup. When `_store()` detects a same-MD5 alias case, it registers the alias and checks whether the incoming canonical still has any direct `files` entries with lower status than the alias target. If so, those stale blobs are removed.

### 6. Multi-variant coexistence

Two `verified` blobs for the same canonical (different MD5s) coexist without one superseding the other. `_cleanup_superseded()` only removes non-verified blobs when a verified copy exists for the same canonical — it never removes a verified blob to make room for another verified blob.

Non-verified blobs are limited to one per canonical.

### 7. Pre-existing snapshot for upgrade counting

`Scanner.__init__` takes a `pre_existing` snapshot before scanning begins. The `total_upgraded` counter is only incremented when the canonical was in `pre_existing`, preventing within-run promotions from being counted as cross-run upgrades.

### 8. `_should_store()` logic

Three conditions must all pass:

1. This exact MD5 is not already stored **for this canonical** with the same status. Scoped to `canonical_name` so that `_store()` can run and register aliases when the same MD5 is stored under a different canonical.
2. The incoming status is not lower than the best existing status for this canonical (no downgrading). Falls back to `canonical_aliases` so alias canonicals are protected.
3. For non-verified blobs: no blob of equal or better non-verified status already exists for this canonical.

### 9. Source management and persistence

Source paths are managed interactively at the start of each Build run and persisted to `bios_preservation_user.conf` as `source_1`, `source_2`, … `source_N`.

### 10. Manifest regeneration detection

The build step compares `generated_at` from the `meta` table against the incoming manifest. If they differ, `_purge_orphans()` is run before scanning.

### 11. Backup naming

Backup files: `DD_mon_YYYY_backup.zip`. If a file with today's date already exists, a counter suffix is appended (`(2)`, `(3)`, …). No existing file is ever overwritten.

### 11a. Backup sidecars (`.blob_map.json` and `.aliases.json`)

**`.blob_map.json`** — maps every `sqlar_name → {canonical_name, status}`. Used by `bios_restore.py` to identify each blob by canonical name directly, without relying on the current manifest.

**`.aliases.json`** — records every `(canonical_name, sqlar_name)` pair from `canonical_aliases`. Re-inserted on restore only if the target blob was actually re-ingested, preventing alias entries from a backup of one database being injected into an unrelated database.

### 12. 7z extraction and temp directory

py7zr 1.x removed the `read()` API. The tool uses `extractall()` to a subdirectory inside `temp/` for all `.7z` scanning. This avoids the RAM-backed `/tmp` filesystem on Linux (often capped at 50% of RAM). The temp directory is always cleaned up in a `finally` block.

### 13. YAML cache directory naming

The cache directory is named `yaml_cache/` rather than `yaml/`. A folder named `yaml/` in the project root would shadow the PyYAML library, causing `AttributeError: module 'yaml' has no attribute 'safe_load'`.

### 14. Alias canonical lookup

`_get_file_rows()` uses `canonical_aliases` as its 4th fallback lookup. `write_build_manifest()` also joins against `canonical_aliases` to fill `database_filename` for alias canonicals.

The `canonical_aliases` table is populated in three ways:

1. **`_store()` during scanning** — when an incoming blob's MD5 matches an existing `sqlar` entry under a different canonical.
2. **`reconcile_aliases()` post-scan pass** — handles canonicals whose bytes were never directly encountered but whose declared MD5 is already stored under a different canonical.
3. **`bios_restore.py` via `.aliases.json` sidecar** — re-inserts alias pairs recorded by `bios_backup.py`.

### 15. Shopping list status determination

`_sl_status_for_platform()` re-evaluates status for each (canonical, platform) pair using only that platform's declared hashes. This ensures a file verified by Platform A but undeclared by Platform B correctly appears as `unverifiable` from Platform B's perspective.

The shopping list uses a two-bucket accumulation per canonical:

- `per_md5` — one entry per distinct declared MD5 that didn't match. Already-verified MD5s are skipped.
- `no_md5` — collects platforms that declare no MD5. Emitted only when `any_verified = False` and `per_md5` is empty.

When a platform declares non-MD5 hashes only and those hashes don't match, the status is converted from `hash_mismatch` to `unverifiable`. A final sanity pass corrects any `unverifiable + known expected MD5` combination to `hash_mismatch`.

### 16. Report row expansion for multi-variant mismatches

When a file is present but has multiple declared MD5 variants and none match what is stored, the per-platform report emits one row per declared MD5. The `# STAGING PATHS` header comment notes that actual CSV row count may exceed unique staging path count for this reason.

### 17. `reconcile_aliases()` — post-scan alias reconciliation pass

Runs on every build immediately after `populate_missing_files` and before the collection statistics block.

Four cases are handled, all MD5-based:

**Case 1 — never ingested, declared MD5 already stored elsewhere.**
For each canonical with no row in `files` and no entry in `canonical_aliases`, checks whether any declared MD5 is stored under a different canonical. If found, inserts an alias row and deletes any `missing_files` rows for that canonical.

**Case 2 — `mismatch_accepted` blob superseded by a verified alias.**
Checks whether any declared MD5 for a mismatch_accepted canonical is stored as `verified` under a different canonical. If found, the stale mismatch blob is removed and the canonical is registered as an alias.

**Case 3 — `unverifiable` blob superseded by a verified alias.**
Checks whether the blob's actual stored MD5 matches a `verified` blob under a different canonical. If found, the stale unverifiable blob is removed and the canonical is registered as an alias.

**Case 4 — verified canonical with per-platform mismatch.**
If an alternate expected MD5 is already stored as `verified` under a different canonical, an additional `canonical_aliases` row is inserted. Unlike Cases 1–3, no blob is removed — both variants are valid and coexist.

> ⚠️ **Schema limitation**: Only the first Case 4 alias registered for a given canonical persists due to the single-column `canonical_name TEXT PRIMARY KEY` constraint. See the `canonical_aliases` schema note above for the correct fix path.

### 18. `remove_sqlar_entry()` — complete blob removal

Deletes a blob and all associated metadata in a single call across five tables: `sqlar`, `files`, `file_platforms`, `accepted_hashes`, and `canonical_aliases`. The `canonical_aliases` deletion is critical — without it, alias entries pointing at a deleted blob become dangling pointers that cause restore failures.

### 19. `_get_file_rows()` alias expansion for multi-variant canonicals

The original implementation guarded the `canonical_aliases` step with `if not rows:`, meaning aliases were only consulted when all previous steps returned nothing. This silently skipped Case 4 aliases. The fix adds an unconditional second alias pass that appends any alias blobs whose MD5 is not already present in the collected rows.

A related fix was also required in the shopping list accumulation loop — it now iterates over all variants and marks the canonical as verified for a platform if ANY variant satisfies that platform's declared hashes.

### 20. `run_verify_pass()` — confidence annotation

Runs as the third build pass after `reconcile_aliases()`. Controlled by the `verify_pass` config key (default `true`).

Three populations are processed:

**Loop 1 — `unverifiable` blobs in `files`.**
First attempts a hash cascade (SHA256/SHA1/CRC32) to find a matching verified blob under a different canonical; if found, removes the unverifiable blob and registers an alias. Otherwise, annotates `files.confidence` based on platform count (2+ → `high`, 1 → `low`).

**Loop 2 — alias canonicals in `canonical_aliases` with `confidence IS NULL`.**
Applies the same platform-count logic to alias canonicals, writing confidence directly into `canonical_aliases.confidence`.

**Loop 3 — `mismatch_accepted` blobs in `files`.**
Mirrors Loop 1. Skips any canonical that already has a `canonical_aliases` entry (resolved by `reconcile_aliases` Case 2).

The "best wins" rule: an existing `'high'` annotation is never replaced by `'low'`. Existing `NULL`-confidence aliases (registered via MD5, effectively certain) are skipped.

**Report interaction:** The shopping list's `Confidence` column is computed entirely at report-generation time from `len(entry["platforms"])` — not from the database. This replaced an earlier approach that read `canonical_aliases.confidence` and was unreliable due to case-sensitivity mismatches between manifest keys and `files.canonical_name`.

### 21. Known upstream hash issues (`Notes` column on `shopping_hash_mismatch.csv`)

Annotates the hash mismatch shopping list from a user-maintained CSV at `configure/known_upstream_hash_issues.csv`. Lookup is by lowercased `expected_md5`. The file is optional.

Two upstream patterns are currently known:

**Libretro stale hashes.** A small set of canonicals (e.g. `Dinothawr.zip`, `scummvm.zip`) carry MD5 values that have not been refreshed since the underlying buildbot reissued the asset. Platforms that verify MD5 (RetroDeck, RomM) track current values and resolve correctly.

**Recalbox arcade BIOSes.** Several MAME-derived arcade BIOS entries in Recalbox's manifest (`naomi.zip`, `naomi2.zip`, etc.) appear to be transcription errors. VirusTotal lookups of these hashes return no results, and independent forum reports going back to 2020 corroborate that no matching files exist in the wild.

---

← [Back to Wiki Home](Home) | [Roadmap →](Roadmap)

---

> Documentation © monster-penguin, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
