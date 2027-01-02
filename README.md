<p align="center">
  <img src="https://github.com/user-attachments/assets/13e3e02c-de18-4189-9085-b4be011c48cb" alt="Modelbench-MicroMove" width="720">
</p>

<h1 align="center">Modelbench-MicroMove</h1>

<p align="center">
  <b>Status:</b> AC V2.1 Controller Core<br>
  A focused branch of Modelbench with Animation Controller support and targeted improvements.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-GameMaker%20Studio%202-000000?style=flat&logo=gamemaker&logoColor=white" alt="GameMaker Studio 2">
  <img src="https://img.shields.io/badge/Language-GML%20%7C%20C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white" alt="GML & C++">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=flat&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat" alt="MIT License">
</p>

<p align="center">
  <a href="https://github.com/DarkBlue-Blacktea/Modelbench-MicroMove/releases/latest"><b>⬇️ Download Latest Release</b></a> ·
  <a href="https://github.com/DarkBlue-Blacktea/Modelbench-MicroMove/issues/new"><b>🐛 Report a Bug / Suggest a Feature</b></a>
</p>

---

### About Modelbench-MicroMove

**Modelbench-MicroMove** is a branch of Modelbench focused on Animation Controllers and practical quality-of-life fixes.  
It continues the lineage of the original Modelbench → Modelbench Community Build → Modelbench Reborn+, while concentrating on controller systems, geometry correctness, and better input handling (especially for Chinese IME users).

This project is primarily AI-assisted (“vibe-coded”) and is intended as a working experimental branch rather than a full redesign of the Modelbench interface.

---

### Key Features

#### Animation Controller (AC V2.1)
- Stable `ac_controller_id` persisted on controller parts (legacy files receive an ID on load)
- Blend modes: `override`, `additive`, `multiply` (safe fallback to `override`)
- Controller weight clamped to 0–1 and triggers evaluation
- Controller copy preserves identity and settings
- Backward-compatible with older controller JSON

#### Modeling & Geometry
- Correct self-rotation for **Sphere**, **Cylinder**, and **Cone**
- Item Sheet improvements (proper 3D flag restore, grid/slot clamping)
- Pivot Offset “Reset all values” behavior fixed
- Automatic unique naming for Parts (`Name (1)`, `Name (2)`, …)
- Controller element type (same level as Part, no mesh)

#### Quality of Life
- Windows 11 Microsoft Pinyin / IME protection (reduces accidental hotkey triggers while composing)
- Home button in the view toolbar
- Undo / Redo History UI
- Full support for existing Modelbench shapes, mirroring, `.obj` export, and Steve/Alex templates

---

### Download

Get the latest **Windows portable (`.zip`)** build from the [Releases](https://github.com/DarkBlue-Blacktea/Modelbench-MicroMove/releases/latest) page.

Source code is also available in this repository (GameMaker project).

---

### Development Notes

- Open `Modelbench.yyp` in GameMaker Studio 2 to build from source.
- Optional IME Guard DLL can be compiled with `build_ime_guard.bat` (requires Visual Studio / MSVC x64).
- See the following files for detailed change logs:
  - `AC_V2.1_CONTROLLER_CORE_NOTES.md`
  - `REPAIR_NOTES.md`
  - `ITEM_SHEET_V0.1_README.md` / `ITEM_SHEET_V0.2_README.md`

---

### Project Status

This is an experimental / transitional branch.  
Core controller functionality and several geometry/input fixes are in place, but some controller editor UI features and full runtime validation are still incomplete.

The project respects the original creators. If **Nimi** or **Swooplezz** request removal, it will be taken down.

---

### Credits & Attribution

- **Nimi** — Original Modelbench
- **Swooplezz** — ModelbenchCB v1.1.0
- **ufot-dev** — Modelbench Reborn+ / MicroMove development
- Community contributors and testers

---

### Development Note

This project is currently heavily AI-assisted. The goal is to keep models compatible with Mine-imator while iterating on controller systems and practical fixes.

---

### License

MIT License  
See the [LICENSE](LICENSE) file for full details.
Copyright (c) Nimi (Original Modelbench)

Copyright (c) Swooplezz (ModelbenchCB v1.1.0)

Copyright (c) 2026 DarkBlue-Blacktea (Modelbench MicroMove)

---

**Happy modeling!**
