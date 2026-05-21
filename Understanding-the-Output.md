← [Back to Wiki Home](Home)

---

## Contents

1. [Build counts vs report counts](#build-counts-vs-report-counts)
2. [Shopping list row count](#shopping-list-row-count)
3. [Status is never downgraded](#status-is-never-downgraded)

---

## Build counts vs report counts

The build summary counts **canonicals across all platforms combined**. Each platform report counts only the canonicals that specific platform declares. Missing and unverifiable per-platform counts will always be lower than the global totals — a canonical declared only by RetroDECK does not appear in the Batocera count.

**Hash mismatch is different**: per-platform hash_mismatch counts can be *higher* than the global total. The build's global `hash mismatch` count only covers blobs where no platform anywhere can verify the file — the hard case. A file the build calls `verified` (matched one platform's declared hash) can still be the wrong version for a *different* platform that expects a distinct regional revision. That per-platform mismatch does not affect the global count but does produce rows in the shopping list and increments the per-platform hash_mismatch counter.

The blob count on the `Blobs stored:` line can exceed the canonical count. This happens when multiple verified regional variants of the same BIOS are stored. Both count as one canonical but two blobs.

Canonicals whose physical bytes are stored under a different canonical name (aliases) are rolled into the `verified` count in the summary — they have no blob of their own but staging produces a verified file for them, so they are functionally verified from a user's perspective.

---

## Shopping list row count

The shopping list row count will differ from the per-platform hash_mismatch counts, and both will differ from the build's global `hash mismatch` count. These measure three different things:

| Metric | Unit | What it counts |
|--------|------|----------------|
| Build `hash mismatch: N` | canonicals | Blobs no platform can verify — the hard case |
| Per-platform `hash_mismatch=N` | canonicals | Files that platform expects but your stored version doesn't satisfy |
| Shopping list rows | expected MD5 versions | Specific versions you need to hunt for |

A single canonical that is globally verified but mismatched for Recalbox (which declares 5 regional variants, none matching) counts as 1 in the per-platform line and contributes 5 rows to the shopping list — one row per version to hunt for. The same file appearing as a mismatch on four platforms that all expect the same MD5 produces one shared shopping list row (not four), because the row is keyed by the expected MD5 and those platforms are listed together in the Platforms column.

Additional row-count effects:

- **Missing may consolidate** — multiple canonicals sharing the same expected MD5 merge into one row
- **Unverifiable may expand** — alias canonicals whose primary blob is unverifiable each appear as their own row alongside the primary canonical

---

## Status is never downgraded

A `verified` blob can never be displaced by a `mismatch_accepted` or `unverifiable` blob, regardless of scan order. When a better copy is found, the lower-status blob is deleted and replaced. When multiple verified variants of the same canonical exist, all are kept.

For `unverifiable` and `mismatch_accepted` blobs, only one is kept per canonical at a time. If the same canonical is encountered again from a different source at the same status, the duplicate is silently discarded. A status upgrade — e.g. a subsequent scan finds an `unverifiable` copy for a canonical previously stored as `mismatch_accepted` — replaces the existing blob.

---

> Documentation © monster-penguin, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
