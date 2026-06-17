# DMX setup

## Concepts

- **Fixture type** — definition of a light (channels, capabilities, optional 3D model). Stored in your project and fixture library.  
- **Fixture** — one physical light at a DMX **address** on a **universe**.  
- **Universe** — 512 channels; Captivate supports multiple universes (up to 16 in settings).  
- **Stage** — 2D map where you place fixtures for position-based effects.  
- **Group** — tag on fixtures used by **splits** to decide which lights a scene layer affects.  
- **Segment** — a part of a fixture (e.g. each LED pixel) with its own channels and optional 3D emitters.

## Universe page

Open **Universe** from the sidebar.

![DMX setup — fixture types, stage layout, and addressing](Captivate_DMX_Settings.png)

## Workflow

### 1. Fixture types

- **Add** (+) to create a type, **import from file**, or **Search For Fixture Online**:
  - **Captivate Community Library** — definitions shared by other users  
  - **QLC+ Fixture Library** — import from QLC+  
  - **Open Fixture Library** — import OFL definitions  

**Create custom fixture** wizard (recommended for new types):

1. **Basics** — name and manufacturer  
2. **Channels** — pick a quick layout (dimmer, RGB, mover, etc.) or build your own  
3. **Segments** — split the fixture into parts if each pixel or zone should be controlled separately  
4. **Review** — save; optionally open the **3D model** wizard next  

To share a fixture you built, see [Community fixture library](Community-Fixture-Library).

### 2. Channels and segments

- **Channels** are what DMX sends (dimmer, red, green, blue, pan, tilt, …).  
- **Segments** group channels when one physical unit has multiple zones (LED bars, matrix panels, etc.).  
- Captivate can **suggest segments** when it sees repeated RGB groups.

### 3. 3D model and emitters (optional)

For the [3D lighting preview](3D-Lighting-Preview), open **3D model & emitters → Setup** on a fixture type:

- Set the fixture body size and orientation.  
- Place **emitters** where light leaves the fixture.  
- Use layout tools for rings, grids, and PAR-style discs.

This does not change DMX addressing — it only affects preview and placement aids.

### 4. Place fixtures

- Select a fixture type, click the stage map to add fixtures.  
- Set **DMX address** and **universe** per fixture.  
- Assign **groups** (e.g. `front`, `mover`, `led`).

### 5. Multiple universes

- In **Connections → Universe count**, set how many universes you use.  
- When adding fixtures, choose the correct **universe**.  
- The **Mixer** page can switch active universe for manual control.

## Movers

If you have moving heads:

- Configure pan/tilt ranges and calibration in the fixture type.  
- Use the **Movers** page for floor bounds, pattern mode, and the pan/tilt pad.  
- Mover parameters also appear on splits when movers are in the rig.

## Tips

- **Scenes stay portable** — you program abstract controls (color, position windows), not raw channel numbers.  
- **Avoid address overlaps** — the universe view helps spot conflicts.  
- **Name fixtures** — optional display names help in large rigs.

Next: [Connections](Connections) to send DMX, [3D lighting preview](3D-Lighting-Preview), [Light scenes and splits](Light-Scenes-and-Splits).
