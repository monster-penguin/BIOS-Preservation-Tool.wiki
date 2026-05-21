← [Back to Wiki Home](Home)

---

## Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Quick Start](#quick-start)

---

## Prerequisites

- **Python 3.10 or later** — [python.org/downloads](https://www.python.org/downloads/)
- **pip** — included with Python
- **Required Python packages:**

```bash
pip install pyyaml py7zr rarfile
```

- **UnRAR binary** (for `.rar` archive support — optional but recommended):

| OS | Command |
|----|---------|
| Windows | `winget install RARLab.WinRAR` |
| macOS | `brew install unrar` |
| Debian/Ubuntu | `sudo apt install unrar` |
| Fedora/RHEL | `sudo dnf install unrar` |

If UnRAR is not found at startup, the tool prompts you for the path and saves it to your user config for future runs. RAR support is only needed if your BIOS sources include `.rar` archives.

---

## Installation

1. Download or clone this repository
2. Install Python dependencies:

```bash
pip install pyyaml py7zr rarfile
```

3. On Windows, optionally install WinRAR for `.rar` support:

```powershell
winget install RARLab.WinRAR
```

No build step required — the tool runs directly from Python.

---

## Quick Start

```bash
# 1. Download platform hash metadata (internet required; cached for future runs)
python bios_preservation.py update

# 2. Scan your BIOS files — add source path(s) at the prompt, then press C
python bios_preservation.py build

# 3. Generate status reports for all platforms
python bios_preservation.py report

# 4. Stage verified files into platform-ready folders
python bios_preservation.py stage
```

Or chain all four steps:

```bash
python bios_preservation.py update build report stage
```

After Build, review the collection summary in the terminal. After Report, open `report/global_shopping_list.csv` to see which files are still missing or the wrong version.

---

> Documentation © monster-penguin, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
