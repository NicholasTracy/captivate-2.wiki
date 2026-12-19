# MIDI and keyboard

Map knobs, pads, and keys so you can run Captivate without staring at the mouse during a show.

## Before you map

1. Open [Connections](Connections) (network icon on the status bar).  
2. Enable at least one **MIDI** input in the list.  
3. Close Connections.

## MIDI mapping mode

1. Click the **piano** icon on the **top status bar**. It highlights when mapping mode is on.  
   - If no MIDI device is enabled, Captivate opens Connections instead—turn a port on, then try again.  
2. **Green overlays** appear on controls you can map.  
3. Click the control you want, then move a **MIDI CC** or press a **note** on your controller.  
4. Click the piano icon again to leave mapping mode.

### Sliders and pads

- **CC** — usual choice for faders and knobs. Some overlays let you pick absolute vs relative (helpful for endless encoders).  
- **Notes** — good for buttons; overlays may offer hold / toggle and velocity options.  
- **XY pads** — map X and Y (or pad regions) separately when the overlay shows those options.

### Buttons and pages

Scene buttons, auto scene, blackout, and even **sidebar pages** can take note or CC triggers so a hardware surface can jump pages for you.

### Per-split tip

Many split parameters (hue, position, width, …) are stored **per split**. Map controls while the split you care about is selected, then select the next split and map again if you need independent hands-on control.

## Clear a mapping

In MIDI mapping mode, open the control’s overlay and use **X** (or the clear control) to remove the assignment.

## Keyboard shortcuts

Separate from MIDI:

1. Click the **keyboard** icon on the status bar.  
2. Use **Assign keys** / learn mode when available.  
3. Overlays work much like MIDI learn—click a control, then press the key chord.

Typical uses: scene select, tap tempo, blackout, page switches.

## Performance pads

The [Performance](Performance) page has its own **MIDI** and **Keys** buttons. Use those to assign pads and sliders. The status-bar piano / keyboard icons still map the rest of the app. Sidebar page buttons stay clickable during MIDI learn.

## MIDI clock (tempo)

In **Connections → MIDI**, turn on **Drive BPM from MIDI clock** when your controller or DAW sends timing clock. Captivate then follows that tempo instead of audio beat clock. Prefer **one** main tempo source (MIDI clock, Ableton Link, or audio)—see [Connections](Connections).

---

## Next steps

1. [Mixer and live control](Mixer-and-Live-Control) — verify mapped faders  
2. [Light scenes and splits](Light-Scenes-and-Splits) — map scene buttons  
3. [Remote control (LAN)](Remote-Control-LAN) — optional phone/tablet UI (mapping stays on the PC)  
