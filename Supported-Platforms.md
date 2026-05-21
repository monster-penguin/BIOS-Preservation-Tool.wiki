← [Back to Wiki Home](Home)

---

| Key       | Display Name | Notes |
|-----------|-------------|-------|
| retroarch | RetroArch   | |
| batocera  | Batocera    | |
| recalbox  | Recalbox    | |
| retrobat  | RetroBat    | |
| emudeck   | EmuDeck     | |
| lakka     | Lakka       | Inherits RetroArch file list |
| retrodeck | RetroDECK   | |
| retropie  | RetroPie    | Inherits RetroArch file list; archived upstream |
| romm      | RomM        | EmulatorJS-based; stages to `bios/{platform_slug}/` |
| bizhawk   | BizHawk     | Standalone; stages to `Firmware/`; SHA1-primary |

RetroArch, Lakka, and RetroPie share the same underlying file list — identical counts across these three in report output is correct and expected.

BizHawk declares SHA1 hashes for most files rather than MD5. Files with no declared MD5 will show as `unverifiable` in the shopping list (no MD5 to search for), even when their SHA1 is known.

---

> Documentation © monster-penguin, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
