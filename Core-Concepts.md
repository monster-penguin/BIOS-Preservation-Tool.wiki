← [Back to Wiki Home](Home)

---

**Canonical** — a unique BIOS file identity across all platforms. Two platforms calling the same bytes by different names equals one canonical. The tool deduplicates by content, not by name.

**Blob** — one physical binary stored in the database. A canonical may have multiple blobs when different platforms accept different verified regional variants (e.g. a Japanese and a US version of the same BIOS, each with a distinct MD5). Only `verified` blobs coexist this way; `unverifiable` and `mismatch_accepted` blobs are limited to one per canonical.

**Present** — at least one blob is stored for this canonical.

**Missing** — no blob found in any scanned source yet.

**Verified** — a stored blob's hash matches a hash declared for this canonical by at least one platform.

**Unverifiable** — stored, but no platform declares any hash to check against. The file cannot be confirmed correct, but it is not missing. Confidence is determined by how many platforms declare the file:

- **High confidence** — 2 or more platforms declare this file. You almost certainly have the right file; it just can't be hash-checked.
- **Low confidence** — exactly 1 platform declares this file. Less corroboration.
- **Unresolved** — no platform corroboration found (should not occur in normal operation).

The build's verify pass (Pass 3) also annotates `unverifiable` blobs in the database with high/low based on platform count, and may resolve them to verified aliases when their non-MD5 hashes match a verified blob under a different canonical name.

**Hash mismatch** — stored, but the blob's hash matches none of the values declared by any platform. You have a file, but it appears to be the wrong version. Confidence is determined by how many platforms declare the specific expected MD5:

- **High confidence** — 2 or more platforms independently declare the same target MD5. Strong signal that this is the version worth hunting for.
- **Low confidence** — only 1 platform declares this target MD5.
- **Unresolved** — should not occur in normal operation.

Note: the build summary's `hash mismatch` count covers only blobs no platform can verify at all. Files that are verified for one platform but the wrong version for another show as `verified` in the build summary and appear as per-platform mismatch rows in the shopping list.

> **A file's identity is its hash, not its name.** `BIOS.ROM`, `bios.rom`, and `Boot.ROM` are the same file if they share the same MD5. Filename case is always preserved exactly as declared in the source YAML.

---

> Documentation © monster-penguin, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
