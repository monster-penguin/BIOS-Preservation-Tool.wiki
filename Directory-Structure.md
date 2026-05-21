← [Back to Wiki Home](Home)

---

```
bios_preservation/
├── bios_preservation.py              ← master launcher (entry point)
├── configure/
│   ├── bios_preservation.conf        ← default config (do not edit directly)
│   └── bios_preservation_user.conf   ← your overrides (auto-created by Configure)
├── scripts/
│   ├── bios_update.py                ← Step 1: parse YAMLs, build manifest
│   ├── bios_build.py                 ← Step 2: scan sources, build database
│   ├── bios_stage.py                 ← Step 3: stage files per platform
│   ├── bios_report.py                ← Step 4: generate per-platform reports
│   ├── bios_backup.py                ← Step 5: export all blobs to a dated zip
│   ├── bios_restore.py               ← Step 6: restore database from a backup zip
│   └── bios_configure.py             ← Step 7: interactive configuration editor
├── yaml_cache/                       ← downloaded platform YAML files (auto-created)
├── update/                           ← manifest outputs (auto-created)
├── build/                            ← database and build manifests (auto-created)
├── stage/                            ← staged platform output (auto-created)
├── report/                           ← per-platform CSV reports (auto-created)
├── backup/                           ← dated backup zips (auto-created)
├── orphans/                          ← blobs orphaned during restore (auto-created if needed)
└── temp/                             ← .7z extraction workspace (auto-created)
```

All relative paths in `bios_preservation.conf` resolve from the `bios_preservation/` root. The tool can be run from any working directory.

---

> Documentation © monster-penguin, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
