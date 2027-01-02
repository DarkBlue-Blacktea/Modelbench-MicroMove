# Modelbench-MicroMove

<p align="center">
  <img src="https://github.com/user-attachments/assets/13e3e02c-de18-4189-9085-b4be011c48cb" alt="Modelbench-MicroMove" width="900">
</p>

**Modelbench-MicroMove** is a branch of Modelbench, primarily developed with AI assistance.  
It is designed to create `.mimodel` character and special block models for [Mine-imator](https://www.mineimator.com/).

This version builds on the original Modelbench and Modelbench Community Build, adding an **Animation Controller (AC)** core, geometry fixes, Chinese IME protection, Item Sheet improvements, and other quality-of-life features.

> Current milestone: **AC V2.1 Controller Core**

---

## Features

### Core Modeling
- Full support for creating and editing `.mimodel` files
- Shape types: Part, Block, Plane, 3D Plane, Board, Sphere, Cylinder, Cone, Item Sheet, and more
- Model mirroring (X / Z axis, with optional texture mirroring)
- Export to `.obj`
- Built-in Steve / Alex templates

### Animation Controller (AC V2.1)
- Stable `ac_controller_id` persisted on controller parts (legacy files receive an ID on load)
- Blend modes: `override`, `additive`, `multiply` (with safe fallback)
- Controller weight clamped to 0–1 and triggers AC evaluation
- Controller copy preserves identity and settings
- Backward-compatible with existing controller JSON that lacks the new fields

### Other Improvements
- Correct self-rotation for Sphere / Cylinder / Cone
- Windows 11 Microsoft Pinyin (and similar IME) input protection to reduce accidental hotkey triggers
- Item Sheet load correctly restores the 3D flag and clamps grid/slot values
- Pivot Offset “Reset all values” behavior fixed
- Automatic unique naming for Parts (`Name (1)`, `Name (2)`, …)
- Home button in the view toolbar
- Undo / Redo History UI
- Controller element type (same level as Part, no mesh)

---

## Download

- **Executable**: Download the latest build from [Releases](https://github.com/DarkBlue-Blacktea/Modelbench-MicroMove/releases)
- **Source code**: Available in this repository (GameMaker project)

---

## Development Setup

This project is built with **GameMaker Studio**.

### Opening the project
1. Extract the source archive
2. Open `Modelbench.yyp` in GameMaker
3. Build and run

### IME Guard DLL (optional, Windows 11 IME protection)
A build script is provided at the project root:

```bat
build_ime_guard.bat
Requires Visual Studio (MSVC x64)
Compiles ModelbenchImeGuard.dll and registers it in the project
If the DLL is missing, the application falls back to basic textbox-focus protection
