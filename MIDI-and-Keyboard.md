# MIDI and keyboard

## MIDI mapping mode

1. Enable at least one device under **Connections → MIDI**.  
2. Click the **piano icon** on the status bar (turns highlighted when active).  
3. Green overlays appear on mappable controls.  
4. Click a control, then move a **MIDI CC** or press a **note** to assign.

### Sliders and pads

- **CC** — absolute or relative (toggle in overlay for encoders).  
- **Notes** — hold/toggle modes and velocity options for note mappings.  
- **XY pads** — top/bottom or labeled regions for X vs Y (and per-split).  

### Buttons

Buttons (scenes, auto, blackout, sidebar pages) accept note or CC threshold triggers.

### Per-split parameters

Base parameters (`hue`, `x`, `y`, `width`, etc.) are stored **per split index**. Map split 0 on one split’s controls, then select split 1 and map again for independent control.

## Clearing mappings

While in MIDI mode, assigned controls show their MIDI input. Use the **X** on the overlay to clear a mapping.

## Keyboard shortcuts

Separate from MIDI:

- Open the **keyboard** menu button on the status bar to edit **keyboard chords**.  
- **Keyboard learn mode** (when available) assigns keys instead of MIDI while overlays are visible.

Shortcuts can trigger the same actions as MIDI buttons (scene select, tap tempo, etc.).

## MIDI clock

In **Connections**, enable **MIDI clock → BPM** to follow `0xF8` timing clock from enabled MIDI inputs for master tempo.

## Sidebar page MIDI

Sidebar icons can be mapped to switch pages (Universe, Modulation, Mixer, etc.) for hardware surface layouts.
