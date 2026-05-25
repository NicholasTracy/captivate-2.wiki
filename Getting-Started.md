# Getting started

## Install

1. Download the installer for your OS from [Releases](https://github.com/NicholasTracy/captivate-2/releases/latest).  
2. Run the installer (Windows `.exe`, macOS `.dmg`, Linux `.AppImage`).  
3. On first launch, allow firewall access if you plan to use **Art-Net** or **LAN remote control**.

## First launch checklist

| Step | Where | What to do |
|------|--------|------------|
| 1 | **Connections** (status bar ethernet icon) | Enable your **USB DMX** adapter and set **universe count** (see [Connections](Connections)) |
| 2 | **Universe** (sidebar) | Add **fixture types** ([online library](Community-Fixture-Library) or custom) and place **fixtures** on the stage |
| 3 | **Modulation** (sidebar) | Pick a **light scene**, assign **groups** to **splits**, adjust parameters |
| 4 | Status bar | Press **Play**, raise **Master**, confirm **dmx** indicator is green |

## Transport and master

The **status bar** (top of most pages) controls timing and overall output:

- **Play / Stop** — starts or stops the internal clock (also works with Ableton Link when enabled).  
- **Tap tempo** — sets BPM from taps.  
- **BPM** — manual tempo; can follow MIDI clock if enabled in Connections.  
- **Master** — global brightness/intensity for lighting output. Keep this up during a show; a low master mutes fixtures even when scenes look active.  
- **Blackout** — instant full lighting blackout (separate from master).

## Status indicators

Small squares on the right of the status bar:

| Label | Green | Amber (DMX only) | Red |
|-------|-------|------------------|-----|
| **dmx** | USB adapter open and sending | Enabled in Connections but port not open | Nothing enabled |
| **midi** | At least one MIDI input connected | — | No MIDI |
| **link** | Ableton Link enabled | — | Link off |

Hover each indicator for a short explanation.

## Undo

**Undo / Redo** in the status bar applies to scene and DMX layout edits (not every live slider movement).

## Next steps

- [DMX setup](DMX-Setup) — build your rig  
- [Connections](Connections) — output and sync  
- [Light scenes and splits](Light-Scenes-and-Splits) — programming looks  
