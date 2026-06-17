# Getting started

## Install

1. Download the installer for your OS from [Releases](https://github.com/NicholasTracy/captivate-2/releases/latest).  
2. Run the installer (Windows `.exe`, macOS `.dmg`, Linux `.AppImage`).  
3. On first launch, allow firewall access if you plan to use **Art-Net** or **LAN remote control**.

### macOS first launch

Captivate may not be notarized yet. If macOS blocks the app, right-click **Captivate 2** in Applications → **Open**, or allow it under **System Settings → Privacy & Security**.

## New project or open a show

Use the **File** menu:

| Action | What it does |
|--------|----------------|
| **New Project…** | Name your show, pick a save location, optional starter template |
| **Open…** | Open an existing `.cap` project file |
| **Recent Projects** | Jump back to shows you opened recently |
| **Save** / **Save As…** | Save your work (see [Saving projects](Saving-Projects)) |

Captivate can **autosave** in the background while you work. Still save manually before a gig.

## First launch checklist

| Step | Where | What to do |
|------|--------|------------|
| 1 | **Connections** (status bar ethernet icon) | Enable your **USB DMX** adapter and set **universe count** |
| 2 | **Universe** (sidebar) | Add **fixture types** and place **fixtures** on the stage |
| 3 | **Modulation** (sidebar) | Pick a **light scene**, assign **groups** to **splits**, adjust parameters |
| 4 | Status bar | Press **Play**, raise **Master**, confirm **dmx** indicator is green |

## Transport and master

The **status bar** controls timing and overall output:

- **Play / Stop** — starts or stops the show clock. While **stopped**, motion freezes but you can still adjust the mixer, patch fixtures, and use connections.  
- **Tap tempo** — sets BPM from taps.  
- **BPM** — manual tempo; can follow MIDI clock or audio beat clock when those are enabled.  
- **Beat meter** — shows where you are in the bar.  
- **Master** — global brightness for lighting. Keep this up during a show.  
- **Blackout** — instant full lighting blackout (separate from master).

## Status indicators

Small squares on the right of the status bar:

| Label | Green | Amber (DMX only) | Red |
|-------|-------|------------------|-----|
| **dmx** | USB adapter open and sending | Enabled but port not open | Nothing enabled |
| **midi** | At least one MIDI input connected | — | No MIDI |
| **link** | Ableton Link enabled | — | Link off |

Hover each indicator for a short explanation.

## Audio

Click the **music note** icon for input device, gain, beat clock, and energy settings. See [Audio input](Audio-Input).

## Undo

**Undo / Redo** in the status bar applies to scene and DMX layout edits (not every live slider movement).

## Next steps

- [Saving projects](Saving-Projects) — how files are stored  
- [DMX setup](DMX-Setup) — build your rig  
- [Connections](Connections) — output and sync  
- [Light scenes and splits](Light-Scenes-and-Splits) — programming looks and auto scene  
