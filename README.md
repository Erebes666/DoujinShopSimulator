# Doujin Shop Money Editor

A small editor for changing your money in **Doujin Shop Simulator** saves. It's styled like a shop register receipt and runs in your browser.

It's a single HTML file. There's nothing to install, no server is involved, and your save never leaves your computer.

---

## Features

- Edit your **money** (`economy.money`)
- Click to choose your save file, or drag it onto the page
- "Where's my save?" section with the default folder path, a copy button and the save slot file names
- Shows which **slot** you loaded, the in-game day, shop level and current balance
- **Save a backup copy** of your original save before editing
- Shows the new total and the change before you save, for example `NEW TOTAL ¥1,500,000 (+¥1,350,000)`
- Checks the save file and stops with a clear message if anything looks wrong (see [Safety checks](#safety-checks))
- The print button stays locked until you confirm you've backed up your save
- Checks the edited file before downloading it: the money must have the new value, and nothing else may have changed
- Printed receipt with the **new balance**, the change, a "PRINTED" stamp and a Japanese thank-you, plus a **Start over** button

---

## How to use

1. **Close the game.**

2. **Find your save file.** By default it's in:
   ```
   C:\Users\YourUsername\AppData\LocalLow\Yonekodo Works\Doujin Shop Simulator
   ```
   Quickest way there: paste this into the File Explorer address bar and press Enter. It fills in your username for you:
   ```
   %USERPROFILE%\AppData\LocalLow\Yonekodo Works\Doujin Shop Simulator
   ```
   > AppData is a hidden folder. You won't see it while browsing unless hidden items are shown, but pasting the path works either way.

   | Save slot | File name |
   |---|---|
   | Slot 1 | `hshop_main.json` |
   | Slot 2 | `hshop_slot2.json` |
   | Slot 3 | `hshop_slot3.json` |

3. **Open `doujin-shop-money-editor.html`** in your browser.

4. **Load your save file** by clicking **Open your save file…** or dragging the file onto the page.

5. **Back up your save.** Click **Save a backup copy**, or copy the file somewhere safe yourself. The backup is named, for example, `hshop_main.json.backup`. Because it doesn't end in `.json`, the game won't mistake it for a save slot. To restore it, remove `.backup` from the name.

6. **Enter the new balance.** Whole numbers only. `1000000`, `1,000,000`, `1.000.000` and `1 000 000` all work.

7. Tick **I've backed up my original save**, then click **PRINT RECEIPT**.

8. **Check the file name** in your Downloads folder. If a file with the same name was already there, your browser may have named the new one `hshop_main (1).json`. Rename it to exactly `hshop_main.json` (or the slot's name).

9. **Replace** the original file in the save folder with the downloaded one, then start the game.

---

## Safety checks

When you load a file, the editor stops without changing anything and tells you why if the file:

| Problem | Message |
|---|---|
| Is empty | The file is empty. |
| Isn't a JSON save | This doesn't look like a game save. |
| Is compressed | This file is compressed, not a plain save. |
| Was damaged by the wrong text encoding | The save file looks damaged. |
| Is cut off or isn't valid JSON | The save data is unreadable. |
| Has no money value, or it isn't a whole number | Couldn't find the money in this save. |
| Has more than one possible money value | Couldn't pin down the money value (the editor won't guess). |

It opens the save but shows a **Heads up** warning if:
- the file name isn't one of the three slot names above. A renamed copy such as `hshop_main (1).json` is still recognised, and the edited file downloads with the correct name,
- the save uses a format version other than the one it was tested on (`version` 2), or
- the current balance is negative.

The money field rejects empty values, negative numbers, decimals, letters, and anything above **¥2,000,000,000**.

That cap is deliberately below the 32-bit integer limit (2,147,483,647). It leaves about 147 million yen of room, so earning more in the game shouldn't make the money overflow to a negative number. How the game handles very large amounts hasn't been tested.

Your original file is never modified. The editor only downloads new files.

---

## Compatibility

| Browser | Status |
|---|---|
| Chrome | Tested |
| Edge | Tested |
| Firefox | Tested |

The save file is plain text, so the editor doesn't need any special browser features. Any recent browser should work.

The printing animation is skipped if your system has "reduce motion" turned on.

---

## Technical notes

- A save file is **plain UTF-8 JSON** on a single line, with no compression. A UTF-8 byte-order mark is kept if the file has one.
- Money is stored at `economy.money` as a whole number.
- The edit only replaces the digits of the money value in the original text. Everything else stays exactly as it was: formatting, key order and number formats.
- Before downloading, the editor reads the edited file back and checks that it's identical to the original except for `economy.money`.
- **Ledger:** the save also keeps a transaction history in `economy.ledger`. In the tested saves, the ledger amounts add up exactly to `economy.money`. The editor only changes `money` and doesn't add a ledger entry, so after editing the two no longer match. Check your money in-game after loading, and after a day has passed.

| Field | Location | Type |
|---|---|---|
| Money | `economy.money` | Integer |

---

## Disclaimer

This tool is for personal, single-player use only. Use it at your own risk, and always keep a backup of your original save. This project isn't affiliated with or endorsed by Yonekodo Works or the developers of Doujin Shop Simulator.
