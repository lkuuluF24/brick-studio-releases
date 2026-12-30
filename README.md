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

**Updates** (from version 0.1.9): at startup the application checks for a newer release and
shows a notice; **About** shows the status and an update button. With the Windows installer
and the Linux AppImage, the new version is downloaded and installed on restart; on macOS,
with the `.deb` package or the zip, the button opens the download page.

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
- The part clicks onto the **real studs** of the part you aim at, even when that part is
  turned (held by an axle), offset by half a stud (jumper plate) or has studs on its side:
  the new part then lies on them, and `R` turns it around the stud.
- Click the palette to **recolor** the selection. The eyedropper (left of "Color", `I` key or
  `Alt+click` on a part) picks up a part's color.
- ☆ next to a part adds it to your **favorites**: "★ Favorites" and "Recent" are at the top of
  the family list.
- **Replace** (or `Alt+click` in the library) swaps the selected parts for the next part you
  pick, without moving them.
- Or **drag** a part from the list onto the scene: it is placed when you release it
  (released anywhere else, nothing is placed).
- Drag in empty space to orbit the view, scroll to zoom.
- `F` tilts the part 90° forward (`Shift+F`: onto its side; twice: upside down). With nothing
  being placed, `F` tilts the selection in place.

### Working underneath: ground and flipped view

- The ground is only a reference: it blocks nothing, so you can attach parts under the model,
  even below height 0. Its grid grows with the model. Seen from below, it becomes almost
  transparent.
- **Flip** (top right of the scene) moves the camera under the model, upside down, as if you
  turned it over in your hand; the parts do not move. Aim at the bottom of a part to attach a
  part there. Click again to turn the view back upright.
- **To ground** puts the model back on the ground: its lowest point goes back to height 0.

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
  hole) or 90° (axle in a cross hole). Or **drag the orange ring**: the selection rotates live,
  5° at a time (1° with `Shift`, 90° for an axle in a cross hole); release to apply, `Esc` to
  cancel. A red ring means a collision.
- **Gears turn together**: rotating a part around its axle also turns the spur gears whose
  teeth mesh with its own, in the opposite direction and by the tooth ratio, with their group
  or the parts locked on the same cross axle, down the whole gear train. If a driven gear is
  held by the rest of the model (axle locked in a beam…), the rotation is refused. Gears now
  slide onto axles even when their cross hole is drawn in four quarters (16-tooth gear).

### Bars, clips and hinges

- A **bar** (bar, plate handle, antenna…) brought onto a **clip** clicks into it, centered,
  then slides through the clip; a clip brought onto a bar snaps onto it. A bar also fits a
  hollow stud, the tube under a 1 × 2 plate, or a minifigure hand.
- **Hinges**: the single finger of a click hinge fits between the two fingers of the other
  half; classic hinge plates fit 2 fingers into 3.
- A part held by a bar or a hinge rotates around it, like on a Technic axle (`R` or the
  orange ring).

### Selecting, moving, grouping

- Click = select a part; `Ctrl+click` adds or removes one; `Ctrl+A` = all.
- `Shift`+drag in empty space draws a **selection box** (`Ctrl` as well: adds to the
  selection). `C` or a double-click selects **everything connected** to the selection (parts
  that are really attached, not just touching).
- `Ctrl+C` / `Ctrl+X` / `Ctrl+V`: copy / cut / paste; the pasted parts keep their layout and
  follow the mouse.
- **Mirror** (`S`): places a mirrored copy of the selection; `Shift+S` flips it in place. Parts
  that come in left and right versions (wings, slopes) are swapped for their counterpart.
- Dragging a selected part moves it with the rest of the selection; arrow keys = nudge by one
  stud, `Page↑` / `Page↓` = one plate up / down; `D` = duplicate; `Del` = delete.
- `Ctrl+G` **groups** the selection: the group is selected, moved and rotated as one block.
  `Ctrl+Shift+G` ungroups.
- `Ctrl+Z` / `Ctrl+Y`: undo / redo. The ▾ button next to them lists the **history** of your
  actions: click one to go back to that point (and forward again).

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
- **📷 Angle** (active step tools) keeps the current 3D view as the instructions angle for this
  step and the following ones; 📷 in the list brings the 3D view back to it.
- **Sub-assembly**: tick it on consecutive steps, and the instructions draw them in a numbered
  box ("build this first") on the page of the step where the sub-assembly is attached.
- **Turn model over**: tick it on a step, and the instructions show the "turn the model over"
  icon on that page, then draw the model upside down from that step on (until the next ticked
  step turns it back).

### Inventory and orders

- The inventory counts parts by part number and color, with the element ID when there is one.
- Exports: **CSV**, **Rebrickable** list and **BrickLink XML**, to import on those sites to
  find or order the parts. **Copy → BrickLink** copies the wanted list and opens BrickLink's
  upload page: just paste it.
- Parts or colors with no match on those sites are marked ⚠ in the inventory (they are
  exported under their LDraw number, to check on the site).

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
| `F` / `Shift+F` | tilt 90° forward / onto its side |
| `Esc`, right-click | stop placing, deselect all |
| `Ctrl+click` | add to / remove from the selection |
| `Shift`+drag | selection box |
| `C`, double-click | select everything connected |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | copy / cut / paste |
| `S` / `Shift+S` | mirrored copy / mirror in place |
| `I`, `Alt+click` | eyedropper (pick up a part's color) |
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
