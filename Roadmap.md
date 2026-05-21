Planned improvements and agreed design decisions not yet implemented.

← [Back to Wiki Home](Home)

---

## Contents

1. [Stronger verification for `unverifiable` canonicals](#1-stronger-verification-for-unverifiable-canonicals)
2. [Wire `reconcile_aliases` into restore, retire `.aliases.json` sidecar](#2-wire-reconcile_aliases-into-restore-retire-aliasesjson-sidecar)
3. [Emulator-level preservation tool](#3-emulator-level-preservation-tool-new-parallel-tool)

---

## 1. Stronger verification for `unverifiable` canonicals

**Status:** Partially addressed — confidence annotation implemented; size/CRC32 cross-matching pending

### What's implemented

A third build pass, `run_verify_pass()`, now runs after `reconcile_aliases` on every build (controlled by `verify_pass = true/false` in config). It annotates every unverifiable blob with a confidence level:

- **High confidence** — 2+ platforms corroborate the file's presence, or a non-MD5 hash matches a verified blob under a different canonical name.
- **Low confidence** — exactly 1 platform declares the file.

Confidence is stored in `files.confidence` and `canonical_aliases.confidence`. See [Developer Notes §20](Developer-Notes#20-run_verify_pass----confidence-annotation) for full implementation detail.

### Still to address

- **Size matching** — the manifest sometimes declares `size` even when no hashes are known. A filename + size agreement is a meaningfully stronger signal than filename alone.

- **CRC32 as a lightweight secondary hash** — some platforms declare CRC32 but not MD5. A CRC32 + filename match is substantially better than filename alone and is already present in the manifest data model.

- **Cross-platform corroboration against manifest declared hashes** — if the same filename appears across multiple platforms all declaring the same MD5, and an unverifiable canonical matches that filename and size, the probability it represents the same file is high.

- **User-confirmable flagging** — for cases where none of the above signals reach a high-confidence threshold, surface the candidate in the report as "probable duplicate — recommend review" rather than auto-correcting.

---

## 2. Wire `reconcile_aliases` into restore, retire `.aliases.json` sidecar

**Status:** Planned — `.aliases.json` retained as safety net in the interim

With `reconcile_aliases` now running at the end of every build, most aliases can be re-derived from scratch after a restore rather than being read from the sidecar.

### To complete this

- Call `reconcile_aliases(conn, canonical_map)` at the end of `bios_restore.py` after blobs are re-ingested and `populate_missing_files` has run.
- Once that is in place, `.aliases.json` is redundant for all MD5-resolvable aliases (Cases 1–3 of the reconciliation pass).

### Why `.aliases.json` is kept for now

The one case it uniquely handles is an unverifiable-to-unverifiable alias — a canonical with no declared hashes whose bytes are stored as an alias of another canonical that also has no declared hashes. No MD5 comparison is possible, so reconciliation cannot find it. This edge case is covered by [Roadmap item 1](#1-stronger-verification-for-unverifiable-canonicals).

> **Note:** `.blob_map.json` is not affected and must be retained regardless — it is the only mechanism for identifying non-verified blobs whose canonical has since left the manifest (orphans), and reconciliation cannot substitute for it.

---

## 3. Emulator-level preservation tool (new parallel tool)

**Status:** Design complete — ready to implement

### Context

The platform tool is top-down: it answers "what does Batocera/RetroDECK/etc. expect?" The emulator tool is bottom-up: it answers "what does each emulator actually load at runtime, verified from source code?" These are complementary axes and intentionally kept as separate tools.

Source data: the `emulators/` directory in Abdess/retrobios (~330 YAML files, one per emulator). Every file entry traces to a specific line of emulator source code.

---

### Agreed design decisions

**Architecture — separate tool, separate database.**
A completely independent tool (`emulator_preservation/`) with its own sqlar database. No runtime dependency between the two tools.

**Update step — fetch all emulator YAMLs at once.**
All ~330 YAMLs are fetched from `emulators/` on every update run. Files are tiny; the whole directory is well under 1 MB. Cached locally in `emulator_yaml_cache/`. Re-download gated by `yaml_refresh = true` config flag. Emulators with `files: []` (HLE-only, no BIOS needed) are silently skipped.

**Manifest schema — emulator-keyed.**
The combined manifest is keyed by emulator name (YAML filename stem). Each entry carries emulator-level metadata (`display_name`, `type`, `core_classification`, `systems`, `cores`, `profiled_date`, `source`, `upstream`) and a list of file entries preserving all declared YAML fields.

**Storage key — `{md5}.{ext}`**, identical to the platform tool convention. Files are hashed on ingest regardless of what checks are declared.

**Verification model** — check all declared values present in the file entry: `md5`, `sha1`, `sha256`, `crc32`, `size`, `known_hash_adler32`. All declared checks must pass for a file to be `verified`.

**Status vocabulary (four states):**

| Status | Meaning |
|--------|---------|
| `verified` | File present, all declared checks pass |
| `unvalidated` | File present, at least one declared check fails |
| `unverifiable` | File present, no hash or size declared |
| `missing` | File not found in any scanned source |

**Report unit — per emulator.** One CSV report per emulator. Each row is a file that emulator declares. Report columns include rich context the platform tool lacks: `required`, `hle_fallback`, `description`, `source_ref`, `note`, `validation`, `region`, `mode`.

**Selection at build/report time.** Filter by `systems` (Nintendo, Sega, Sony, etc.) or by `core_classification` (`official_port`, `community_fork`, `frozen_snapshot`, etc.) rather than by individual emulator name.

**Staging — explicitly deferred.** No stage step in v1.

**Cross-reference with platform database — deferred.** When implemented: a one-way read at report time only. No shared write path.

---

### Still to decide before implementation

- **Manifest JSON structure** — key open question: how to normalise the `validation` field's two possible shapes (list vs dict with `core`/`upstream` keys) at parse time.

- **`bios_zip` / `contents` field** — some BIOS entries are ZIPs with declared internal file structure (each member with its own CRC32). V1 treats the ZIP as a single blob and skips inner-file validation. Flagged for a future pass.

- **`agnostic: true` files** — V1 behaviour: if a file is present and within declared size constraints, treat as `verified`. If nothing present, `missing`.

- **`known_hash_adler32`** — Dolphin IPL files use Adler-32. Python's `zlib.adler32()` handles this natively. Confirm before implementation.

- **Shopping list** — one row per missing or unvalidated file entry, with emulator name, filename, required flag, and declared hashes. No MD5 variant expansion or per-platform aggregation.

---

← [Back to Wiki Home](Home)

---

> Documentation © monster-penguin, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
