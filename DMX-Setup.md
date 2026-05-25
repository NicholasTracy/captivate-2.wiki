# DMX setup

## Concepts

- **Fixture type** — definition of a light (channels, capabilities, 3D model, groups). Stored in your project and fixture library.  
- **Fixture** — an instance of a type at a DMX **address** on a **universe**.  
- **Universe** — 512 channels; Captivate supports multiple universes (up to 16 in settings).  
- **Stage** — 2D map where you place fixtures for position-based effects (X/Y/Z windows, spatial modulation).  
- **Group** — tag on fixtures used by **splits** to decide which lights a scene layer affects.

## Universe page

Open **Universe** from the sidebar to manage fixture types, place fixtures on the stage, and set addresses.

![DMX setup — fixture types, stage layout, and addressing](Captivate_DMX_Settings.png)

## Universe page workflow

### 1. Fixture types

- Open **Universe** (fixtures list on the left).  
- **Add** (+) to create a type, **import from file**, or **Search For Fixture Online**:
  - **Captivate Community Library** — native Captivate definitions (manufacturer → model)
  - **QLC+ Fixture Library** — import from the QLC+ project on GitHub
  - **Open Fixture Library** — import OFL JSON definitions
- Edit a type to define channels (dimmer, RGB, pan/tilt, gobo, etc.), sub-fixtures, and optional 3D/emitter layout.

To share a fixture you built with others, see [Community fixture library](Community-Fixture-Library).

### 2. Place fixtures

- Select a fixture type, click the stage map to add fixtures.  
- Set **DMX address** and **universe** per fixture.  
- Assign **groups** (e.g. `front`, `mover`, `led`) — splits use these names.

### 3. Multiple universes

- In **Connections → Universe count**, set how many universes you use.  
- When adding fixtures, choose the correct **universe**.  
- The **Mixer** page can switch active universe for manual control.

## Movers

If you have moving heads:

- Configure pan/tilt ranges and calibration in the fixture type.  
- Use the **Movers** page for floor bounds, pattern mode (follow/tandem/mirror), and the pan/tilt pad.  
- Mover-related parameters also appear on splits when the mover bundle is active.

## Tips

- **Scenes stay portable** — parameters are abstract (hue, position window, etc.), not “channel 47 = 200”. Adding fixtures later usually does not break scenes.  
- **Avoid address overlaps** — the universe view helps spot conflicts.  
- **Name fixtures** — optional display names make a large rig easier to manage.

Next: [Connections](Connections) to send DMX, then [Light scenes and splits](Light-Scenes-and-Splits).
