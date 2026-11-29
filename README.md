# Book8088-slopware

AI-hallucinated software for the mighty Book 8088 (I do what I want)

Lightweight programs for a Book 8088: Intel 8088, 640 KB RAM, HDD, CGA, MS-DOS 7 (EGA/VGA PCs work too).

Ready-to-run LPS Companion binaries are at the repository root. Copy them straight onto the Book 8088:

- [`LPSCOMP.EXE`](LPSCOMP.EXE) — the companion
- [`ROSARY.DAT`](ROSARY.DAT) — the rosary prayer texts
- [`MEALS.DAT`](MEALS.DAT) — the Meal Planner card pictures for EGA/VGA
- [`MEALSCGA.DAT`](MEALSCGA.DAT) — the same pictures dithered for CGA (the Book 8088's screen)
- [`HELLO.EXE`](HELLO.EXE) — BIOS smoke test

Copy `LPSCOMP.EXE`, `ROSARY.DAT`, `MEALS.DAT` and `MEALSCGA.DAT` **into the same directory**, and always update them together. Without `ROSARY.DAT` everything works except the Rosary, which then says the file is missing; since LPS-DOS-115-CHG03 (French accents) an older `ROSARY.DAT` is refused as damaged. Without `MEALS.DAT` the Meal Planner runs in text mode on EGA; without `MEALSCGA.DAT` the CGA planner shows empty card frames and says the file is missing. On a mono screen (MDA/Hercules) the planner is in text mode and needs neither file. The real-hardware checklist is [`lps-companion/BOOK8088-TEST.md`](lps-companion/BOOK8088-TEST.md).

Since LPS-DOS-115-CHG04 the data folder (`C:\LPS\`) holds the same JSON saves as the PicoCalc, `SAVE_A.JSN` and `SAVE_B.JSN`, so you can copy your LPS data between the PicoCalc SD card (`LPS/`) and `C:\LPS\` in either direction. Old `SAVE_A.BIN`/`SAVE_B.BIN` files are read once, converted, and left untouched.

Sources and rebuild instructions are in [`lps-companion/`](lps-companion/). A local `make dos rosary meals mealscga hello` writes new copies there; those copies stay untracked. The root files above are the ones to download.

Version 1.17 (LPS117-CHG04) changes the on-screen meal-card label from Blank to **Extra** (English and French), paints Extra on the existing card ribbon, and adds a third Extra card (17-card deck, one Extra per meal). The CSV/file identifier stays **Blank**. A v1.16 save loads in v1.17 and, if the third Extra has not been played, resaves byte-identically. A save with the third Extra played is rejected by DOS v1.16 and PicoCalc v1.16 (`SAVE_DAMAGED`, writes blocked). Update both machines together; the PicoCalc port is next.

Version 1.16 (LPS116-CHG07) keeps PicoCalc v1.15 file compatibility when no Kanban card is focused, and adds **F** to focus a card (a `*` marker, `"focus":true` in the JSON; moving the card to DONE clears it; PicoCalc v1.15 reads the key and drops it on resave) and a rewritten Daily Review (full date and ISO week, focused cards, Meal Planner counters and Next/Prochain, Up/Down/PgUp/PgDn/Home/End scrolling, and **3 Daily review** on an archived day — a deliberate divergence from PicoCalc v1.15, which still has only 1–2). Archived days have no KANBAN section and show meal lines as **--**; a per-day meal snapshot is postponed. Details and the Book 8088 checklist are in [`lps-companion/README.md`](lps-companion/README.md) and [`lps-companion/BOOK8088-TEST.md`](lps-companion/BOOK8088-TEST.md).


| Program | Directory | What it is |
|---|---|---|
| LPS Companion | [`lps-companion/`](lps-companion/) | MS-DOS port of [LPS Companion](https://github.com/TME520/LPS-Companion-PicoCalc), now at **v1.17** (PicoCalc v1.16 files when the third Extra is unplayed; Open Watcom, real-mode 8086, 80×25 text, EGA and CGA Meal Planner). Run [`LPSCOMP.EXE`](LPSCOMP.EXE) (with [`ROSARY.DAT`](ROSARY.DAT), [`MEALS.DAT`](MEALS.DAT) and [`MEALSCGA.DAT`](MEALSCGA.DAT) beside it) and [`HELLO.EXE`](HELLO.EXE) from this repository root. |
