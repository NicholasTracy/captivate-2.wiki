# The interface

Captivate 2 uses a **sidebar** for main pages and a **status bar** for transport, save/load, and connections. Many pages can open in a **detached window** (pop-out icon on the status bar).

## Sidebar pages

| Page | Purpose |
|------|---------|
| **Universe** | Fixture types, library, online search, stage map, addressing |
| **Movers** | Pan/tilt and mover controls (when movers exist) |
| **Modulation** | Light scenes, motion effects, **splits** and parameters |
| **Video** | Visual scenes and visualizer editor |
| **Mixer** | Raw DMX channel view and manual overrides per universe |
| **Atmospherics** | Fog/haze-style triggers (when supported fixtures exist) |
| **LED** | WLED and LED strips (enable from the menu — see [WLED](WLED)) |

**Lighting 3D** and **Laser** open from the menu in separate windows. See [3D lighting preview](3D-Lighting-Preview).

## Status bar

Left to right (typical layout):

| Area | Purpose |
|------|---------|
| **Save / Load** | Quick access to project files |
| **Play / Stop** | Show clock — motion runs while playing |
| **Tap / BPM / Beat meter** | Tempo and beat position |
| **Audio** (music note) | Input device, gain, beat clock, energy — [Audio input](Audio-Input) |
| **Link** | Ableton Link on/off and peer count |
| **Master / Blackout** | Whole-show intensity and emergency blackout |
| **Connections** (ethernet) | DMX, Art-Net, MIDI, Link settings |
| **MIDI map** (piano) | Assign MIDI controls |
| **Indicators** | **dmx**, **midi**, **link** status squares |

## File menu

| Item | Purpose |
|------|---------|
| **New Project…** | Start a named show with optional template |
| **Open…** / **Recent Projects** | Open saved `.cap` projects |
| **Save** / **Save As…** | Save project and sibling `.cfx` library |
| **Autosave** toggle | Background saves while editing |

See [Saving projects](Saving-Projects).

## Modulation page layout

- **Left** — Light scene list, **auto scene** controls, scene energy bars.  
- **Right** — Motion effects at the top, **Splits** below with parameter pads for the selected split.

Help buttons (**?**) on many sections open short how-to popovers.

## Connections overlay

Open via the **ethernet icon** on the status bar.

Sections: **DMX**, **Art-Net**, **MIDI**, **Ableton Link**, **Remote control**. See [Connections](Connections).

## MIDI mapping mode

**Piano icon** toggles **MIDI mapping mode** (needs at least one enabled MIDI device). Controls show green overlays; click a control, then move a knob or press a note to assign.

See [MIDI and keyboard](MIDI-and-Keyboard).

## Stopped vs playing

While **stopped**, motion and auto scene freeze, but you can still:

- Use the **mixer** and manual overrides  
- Edit fixtures, scenes, and mappings  
- See **audio** meters and connection status  

Press **Play** to run the show clock again from the same position.

## Bottom status messages

The bottom strip shows warnings (blackout, low master, etc.) and general status. Click to open the status log when messages are present.
