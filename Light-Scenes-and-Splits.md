# Light scenes and splits

## Light scenes

![Light scenes, splits, and modulation pads](Captivate_Lighting_Scenes.png)

A **light scene** is a stored look: color, position, strobes, mover behavior, etc. Scenes are listed on the **Modulation** page (left column).

- Click a scene to make it **active**.  
- Create scenes with the add control in the scene list.  
- Duplicate or rename from the scene list UI.  
- **Scene energy** (bombacity) orders scenes for **auto scene** — low to high intensity.

### Auto scene

The **auto** button enables automatic scene changes on a beat **period**:

- **Period** — how often to advance (in beats).  
- **Epicness** — bias toward higher- or lower-energy scenes in the list.  
- **Energy match** (light only) — optional follow of **audio input** energy when audio analysis is on.

Auto scene advances on beat boundaries when transport is playing.

## Splits

A **split** is a layer inside the active light scene. Each split:

- Targets one or more fixture **groups**.  
- Has its own **parameters** (hue, saturation, position X/Y, width, feather, strobes, etc.).  
- Can have its own **modulators** routed to those parameters.

### Why splits?

Use splits to combine roles on one scene without making separate scenes:

- Split 1 → `front` — color and dimmer  
- Split 2 → `movers` — position and gobo  
- Split 3 → `all` — slow LFO on hue  

### Add and configure a split

1. On **Modulation**, scroll the **Splits** column.  
2. Click **Add Split**.  
3. Select the split row and choose **groups** (which fixtures receive this layer).  
4. Add parameters with **+** / parameter buttons if they are not visible yet.  
5. Adjust pads and sliders (HSV pad, XY position pad, dimension sliders, etc.).

### Parameter pads (basics)

| Control | Typical params |
|---------|----------------|
| **HSV pad** | Saturation (horizontal), brightness (vertical), hue slider |
| **XY pad** | Position X/Y, optional width/height/feather sliders |
| **Z pad** | Depth axis for 3D position (when Z is enabled) |
| **Strobe** | Strobe rate and which color channels strobe |

Hold **Alt** (secondary modifier) on some pads to adjust window **size** instead of position.

## Scene groups (fixture groups)

Groups are text tags on fixtures in the **Universe** page. Splits reference group names. A fixture can belong to multiple groups.

Common pattern:

- `all` — every fixture  
- `front`, `back`, `sides` — zoning  
- `movers`, `wash`, `strobe` — by role  

## Visual vs light

**Light scenes** drive DMX. **Visual scenes** (Video page) drive visuals; visualizers can read the active light scene’s parameters for sync.

Next: [Modulation](Modulation) for LFOs, [Visual scenes](Visual-Scenes).
