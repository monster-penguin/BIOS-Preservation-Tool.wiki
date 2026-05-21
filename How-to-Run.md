← [Back to Wiki Home](Home)

---

## Contents

1. [Interactive Menu](#interactive-menu)
2. [Command-Line](#command-line)
3. [File-Open Detection](#file-open-detection)

---

## Interactive Menu

```bash
python bios_preservation.py
```

Presents a numbered menu. After each step completes, the menu returns. Enter `0` to exit.

```
============================================================
  BIOS Preservation Tool
============================================================
  1. Update
  2. Build
  3. Stage
  4. Report
  5. Backup
  6. Restore
  7. Configure
  0. Exit
────────────────────────────────────────────────────────────
  Enter number:
```

---

## Command-Line

For scripting and automation:

```bash
python bios_preservation.py update
python bios_preservation.py build
python bios_preservation.py stage
python bios_preservation.py report
python bios_preservation.py update build stage report
python bios_preservation.py update build stage report --continue-on-error
```

Steps can be run individually or chained in any order. The launcher stops on first failure unless `--continue-on-error` is passed. A pass/fail summary is printed at the end of every run.

---

## File-Open Detection

Before any step runs, the launcher checks whether its output files are locked by another process (e.g. a CSV open in Excel, or the database open in DB Browser). If a lock is detected, the step is aborted and the locked file is named.

| Step      | Files checked |
|-----------|---------------|
| Update    | `update/combined_platform_manifest.json`, `.csv` |
| Build     | `build/bios_database.sqlar`, `combined_platform_build.json`, `.csv` |
| Stage     | `build/bios_database.sqlar`, `combined_platform_build.json` |
| Report    | `build/bios_database.sqlar`, `combined_platform_build.json`, all enabled `report/<platform>_report.csv` |
| Backup    | `build/bios_database.sqlar` |
| Dump      | `build/bios_database.sqlar` |
| Configure | _(no check)_ |

---

> Documentation © monster-penguin, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
