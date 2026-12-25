# Changelog

All notable changes to this project will be documented in this file.

---

## [1.2.0] - 2026-12-25

### Added
- **Printing animation.** The printed part of the receipt feeds out in small steps like a receipt printer, then the "PRINTED" stamp drops in. **Start over** stays locked until printing has finished. The animation is skipped when the system has "reduce motion" turned on.
- **Japanese thank-you** on the printed receipt: ありがとうございました and またのご来店をお待ちしております ("We look forward to your next visit!").

### Changed
- The yellow tag now shows the new total as well as the change, for example `NEW TOTAL ¥1,500,000 (+¥1,350,000)`. Before, it showed only the difference, labelled "NEW PRICE!", which looked like the new total.

---

## [1.1.0] - 2026-12-25

### Added
- **"Where's my save?"** section with the default save folder path and a copy button for `%USERPROFILE%\AppData\LocalLow\Yonekodo Works\Doujin Shop Simulator`. If the browser blocks copying, the path is selected instead.
- Table of save slot file names: `hshop_main.json`, `hshop_slot2.json` and `hshop_slot3.json`.
- The receipt shows which **slot** was loaded.
- **Heads up** warning when the file name isn't one of the three slot names.

### Changed
- A renamed copy such as `hshop_main (1).json` is recognised as its slot, and the edited file and backup download with the correct name (`hshop_main.json`).

### Fixed
- The "PRINTED" stamp covered the file name. It now sits under the new balance.

---

## [1.0.0] - 2026-12-25

### Initial release
- **Register receipt design**: thermal-paper receipt with torn edges, monospace font and a barcode. The receipt number is taken from the save.
- Load a plain JSON save by click or drag-and-drop.
- Shows the file, save time, in-game day, shop level and old balance.
- Edit `economy.money`. Only the money digits are changed. The original formatting is kept.
- Separate error messages for: empty file, not a JSON save, compressed file, file damaged by the wrong encoding, unreadable JSON, missing or non-whole-number money, and more than one money value.
- **Heads up** warnings for a save format version other than the tested one, and for a negative balance.
- **Save a backup copy** button. It saves the exact original file as `<name>.json.backup` and ticks the backup confirmation.
- Required **"I've backed up my original save"** checkbox before printing.
- **File name warning** about browsers renaming downloads to `hshop_main (1).json`.
- Money field checks: whole numbers only, from 0 to 2,000,000,000 (below the 32-bit limit, to leave room for in-game earnings). Accepts thousands separators (`1,000,000`, `1.000.000`, `1 000 000`).
- Check before downloading: the edited save must be identical to the original except for `economy.money`.
- Printed receipt with **new balance** and change, a **Start over** button, and a message with next steps.
- 100% client-side: no data ever leaves your computer.
