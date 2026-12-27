# Brick Studio

**English** · [Français](README.fr.md) · [Español](README.es.md)

A 3D editor to assemble bricks, design your own models, and get building instructions and
the list of parts to order out of them. Runs on Linux, Windows and macOS, in English, French
and Spanish.

**➜ [Download the latest version](https://github.com/lkuuluF24/brick-studio-releases/releases/latest)**

![Brick Studio: parts library, 3D scene, building steps and inventory](docs/en/editor.png)

## Installation

| System | File |
|---|---|
| Linux | `…-linux-amd64.deb` (`sudo apt install ./Brick-Studio-….deb`) or `…-linux-x86_64.AppImage` (make it executable, then run it) |
| Windows | `…-win-x64.exe` (installer) or `…-win-x64.zip` (portable version) |
| macOS | `…-mac-arm64.dmg` (Apple Silicon) or `…-mac-x64.dmg` (Intel) |

On first launch, the application downloads the [LDraw](https://library.ldraw.org) 3D parts
library (≈ 130 MB, no account or key needed), only once. After that, it works offline.

The installers are not signed:
- **Windows**: SmartScreen → "More info" → "Run anyway".
- **macOS**: if the application is reported as "damaged", run
  `xattr -cr "/Applications/Brick Studio.app"`, then open it.

## How it works

The screen has three areas: the parts **library** and the color palette on the left, the
**3D scene** in the middle, the **building steps** and the **inventory** on the right. The
**Brick Studio ▾** menu, top left, holds New, Open, Save, the building instructions, full
screen, the **language** (FR / EN / ES) and "About" (installed version, link to new
versions).

### Picking and placing a part

- The library holds more than 20,000 parts, sorted into families: bricks, plates, tiles,
  slopes, Technic… In each family, basic parts are sorted by size (1×1, 1×2, 1×3…), followed
  by the variants. Printed parts are hidden by default ("printed" checkbox).
- Search accepts a part number (`3001`), a name (`brick 2 x 4`) or a keyword.
- Pick a color in the palette: "existing" only shows the colors the part is actually produced
  in. The colors you use move to the front of the palette; when you open a model, its colors
  are lined up from most to least used.
- Click a part: it follows the mouse, see-through, snapped to the studs. Aim at the **top**
  of a part to click it on top, at the **bottom** to attach it underneath, at a **side** to
  put it next to it. Click = place (as many times as you like); `R` = rotate 90°; `Esc` or
  right-click = stop. A red part cannot be placed there.
- Or **drag** a part from the list onto the scene: it is placed when you release it
  (released anywhere else, nothing is placed).
- Drag in empty space to orbit the view, scroll to zoom.

### Technic: axles, pins and holes

![An axle goes through two Technic bricks with a gear at its end; a second axle carries an angle connector pushed onto its tip](docs/en/technic.png)

- An **axle** or a **pin** brought near a hole lines up and slides into it; a part with a
  hole (gear, beam, connector, hub) brought onto an axle threads onto it. An axle fits a round
  or cross-shaped hole, a pin only a round one.
- Once engaged, the part **slides along the axle** following the mouse, half a stud at a
  time. `R` rotates it around the axle, `Shift+R` switches to the part's next hole (on a
  connector with several holes, for instance).
- Collisions use the real shape of the parts: an axle can go through a hole that is open on
  both sides (Technic brick, gear), but it stops at the bottom of a closed hole (end of a
  connector, blind hole). Keyboard moves and rotations that would push a part into another
  one are refused.
- A placed part held by an axle or a pin (the red connector here) can then **rotate around
  that axle**, shown in orange: select it, then `R` / `Shift+R`, in steps of 22.5° (round
  hole) or 90° (axle in a cross hole).

### Selecting, moving, grouping

- Click = select a part; `Ctrl+click` adds or removes one; `Ctrl+A` = all.
- Dragging a selected part moves it with the rest of the selection; arrow keys = nudge by one
  stud, `Page↑` / `Page↓` = one plate up / down; `D` = duplicate; `Del` = delete.
- `Ctrl+G` **groups** the selection: the group is selected, moved and rotated as one block.
  `Ctrl+Shift+G` ungroups.
- `Ctrl+Z` / `Ctrl+Y`: undo / redo.

### Building steps and instructions

![A page of the building instructions: parts of the step, new parts outlined](docs/en/instructions.png)

- Every placed part belongs to the current **step**. The right panel lists the steps:
  "+ Step" adds one, the arrows go from one to the next, and you can move the selection to
  another step.
- **Re-splitting steps**: select parts, then "Selection → new next step" (`E` key): a step is
  created right after the active step, the parts move into it and the following steps are
  shifted. You stay on the active step, so you can keep going: ideal to rework a model split
  into too few steps.
- The **Instructions** button produces the building instructions: a cover, then one page per
  step with a box listing the parts to add (thumbnails and quantities) and a view of the model
  with the new parts outlined, then the full inventory. **PDF / Print** exports it.

### Inventory and orders

- The inventory counts parts by part number and color, with the element ID when there is one.
- Exports: **CSV**, **Rebrickable** list and **BrickLink XML**, to import on those sites to
  find or order the parts.

### Files

Models are saved in the LDraw `.mpd` format, readable by other LDraw software (LDCad, LeoCAD,
Stud.io…). The name given to the file becomes the model's name (instructions title, PDF
name). **Open** reads back an `.mpd` or `.ldr` file.

Part and color names come from the LDraw and Rebrickable catalogs, which are in English: they
stay in English whatever the application's language.

## Shortcuts

| Key | Action |
|---|---|
| `Ctrl+N` / `Ctrl+O` / `Ctrl+S` | new / open / save |
| `R` / `Shift+R` | rotate (90°, or around the Technic axle) / reverse, next hole |
| `Esc`, right-click | stop placing, deselect all |
| `Ctrl+click` | add to / remove from the selection |
| `Ctrl+A` | select all |
| `M` | move the selection (it follows the mouse) |
| arrows | nudge the selection by one stud |
| `Page↑` / `Page↓` | raise / lower the selection by one plate |
| `D`, `Ctrl+D` | duplicate the selection |
| `Del` | delete the selection |
| `E` | push the selection into a new next step |
| `Ctrl+G` / `Ctrl+Shift+G` | group / ungroup |
| `Ctrl+Z` / `Ctrl+Y` (or `Ctrl+Shift+Z`) | undo / redo |
| `F11` | full screen |

## Data

- 3D parts: [LDraw](https://library.ldraw.org) library (CC BY 4.0).
- Categories, colors and part numbers: [Rebrickable](https://rebrickable.com).

This repository only holds the published versions of the application.
