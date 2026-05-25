# The interface

Captivate 2 uses a **sidebar** for main pages and a **status bar** for transport, save/load, and connections. Many pages can open in a **detached window** (pop-out icon on the status bar).

## Sidebar pages

| Page | Purpose |
|------|---------|
| **Universe** | Fixture types, fixture library, online fixture search, placing fixtures on the stage map, per-universe addressing |
| **Movers** | Pan/tilt and mover-specific controls (shown when movers exist in the rig) |
| **Modulation** | Light scenes, modulators (LFOs, etc.), **splits** and per-split parameters |
| **Video** | Visual scenes and built-in visualizer editor (opens visualizer workflow) |
| **Mixer** | Raw DMX channel view and manual overrides per universe |
| **Atmospherics** | Fog/haze-style fixture triggers (when atmos-capable fixtures exist) |
| **LED** | WLED and LED strip layout (optional; enable from the menu — see [WLED](WLED)) |

**Lighting 3D** and **Laser** open in separate windows from the menu / extras, not as primary sidebar tabs on all setups.

## Modulation page layout

The **Modulation** page is split vertically:

- **Left** — Light scene list, **auto scene** controls, scene energy ordering tools.  
- **Right** — Modulators at the top, **Splits** list below with parameter pads/sliders for the selected split.

Use the split list to add splits and assign fixture **groups** to each split.

## Connections overlay

Open via the **ethernet icon** on the status bar.

![Connections dialog](Captivate_Connections_Dialog.png)

Sections:

- **DMX** — USB adapters, universe assignment per device, USB Pro protocol toggle for clones  
- **Art-Net** — IP per universe  
- **MIDI** — enable inputs, optional MIDI clock → BPM  
- **Ableton Link** — tempo/phase sync  
- **Remote control (LAN)** — optional browser UI  

## MIDI mapping mode

**Piano icon** on the status bar toggles **MIDI mapping mode** (requires at least one enabled MIDI device). Controls show green overlays; click a control, then move a knob or press a note to assign.

See [MIDI and keyboard](MIDI-and-Keyboard).

## Tooltips

Many controls use **hover tooltips** (MUI). If a control has both a short label and a longer explanation, hover to read it.

## Bottom status messages

The bottom strip rotates **warnings** (blackout, emergency stop, stopped transport, low master) and general status. Click to open the status log when messages are present.
