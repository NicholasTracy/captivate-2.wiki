# The interface

Captivate’s main window has three big areas: a **left sidebar** of pages, the **center work area**, and a **status bar** along the top (with master / blackout near the edges).

## Left sidebar (main pages)

A narrow vertical strip of icons on the **far left**. Click an icon to switch the center view. Hover an icon if you are unsure of its name.

Typical pages (exact icons can vary slightly by theme):

| Page | What it is for |
|------|----------------|
| **Universe** | Fixture types, patch addresses, stage layout |
| **Light Scenes** | Looks, splits, groups, scene list |
| **One-shots** | Timed hits that play over the current scene |
| **Performance** | Live pads and sliders, with MIDI / Keys assign |
| **Visuals** | Opens the visualizer in a **separate window** |
| **Movers** | Moving-head calibration and mount (only if you have movers patched) |
| **Atmospherics** | Fog / haze / FX fixtures (only if those fixtures are patched) |
| **Mixer** | Raw DMX channel faders for the active universe |
| **LED** | WLED / LED layouts — enable with **Extras → Enable WLED Feature** if hidden |
| **Lighting 3D** | Opens the 3D preview in a **separate window** |

If a page is missing from the sidebar, Captivate is usually hiding it because nothing in your patch needs it yet (for example no movers → no Movers page).

## Center work area

This is the large middle region. Its contents change with the sidebar page—scene lists, LFO graphs, fixture grids, mixer faders, and so on.

## Status bar (top)

See [Getting started](Getting-Started#what-the-status-bar-is-for) for transport, master, and indicators.

Useful icons on the **right** of the status bar:

- **Connections** — DMX, Art-Net, sACN, MIDI, OSC, Ableton Link, Pro DJ Link, remote server  
- **Settings / About** — app preferences and version info  

## Pop-out windows

Many views can open in their own window (useful on a second monitor):

- Visualizer / video  
- Lighting 3D preview  
- Sometimes mixer or other pages via the UI’s open / expand controls  

Look for an **expand / open in window** control near the page title or in the status area. Closing a pop-out does not quit Captivate.

## Dialogs you will see often

| Dialog | How you open it | What it contains |
|--------|-----------------|------------------|
| **Connections** | Status bar network icon | USB DMX, Art-Net, sACN, MIDI, OSC, Link, Pro DJ Link, remote |
| **New / Load Project** | **File** menu | Create or open a show; load lets you choose which sections to apply |
| **Settings** | Status bar / menu | App preferences |
| **About** | Menu | Version and system info |

---

## Next steps

1. [Connections](Connections) — turn on DMX / MIDI / Link  
2. [DMX setup](DMX-Setup) — patch fixtures  
3. [Light scenes and splits](Light-Scenes-and-Splits) — build looks  
