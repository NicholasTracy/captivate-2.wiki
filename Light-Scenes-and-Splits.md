# Light scenes and splits

Light scenes are your **looks**. Splits decide **which fixtures** a look controls and with what base levels.

Open **Light Scenes** from the **left sidebar** (lightbulb-style icon). You will typically see:

- A **vertical list of scenes** on the left (starter names like “Cool Stage Wash”, numbered rows)  
- **Modulators / LFOs** toward the top-center when the scene uses them  
- **Split** panels below with groups, sliders, Color Organ, and 2D / depth pads  

![Light scenes, splits, and modulation pads](Captivate_Lighting_Scenes.png)

## Scenes

1. Click a scene in the list to make it active (it usually highlights).  
2. Use **+** / add controls to create scenes; rename them clearly for the gig.  
3. Scene strength / intensity controls (often a slider on the scene row) blend how hard that look pushes.

**Epicness / auto scene** settings (when shown) help Captivate pick scenes automatically—pair with [Audio input](Audio-Input) for energy-based changes.

## Splits

A scene can have one or more **splits**. Each split is a bucket:

- Which **groups** it affects (for example only `Wash`)  
- Base parameters (brightness, color, etc.)  
- Optional randomizer / spatial controls  

### Typical split controls you will see

| Control | What to expect on screen |
|---------|---------------------------|
| **Groups** | Checkboxes or chips for group names from your patch |
| **Brightness / color sliders** | Vertical or horizontal faders in the split panel |
| **Position pad** | A dark square with a crosshair for mover / spatial aims |
| **Z Depth pad** | Depth pad on splits, including when Add Params arms depth |
| **Color Organ** | Maps audio bands to color and position (Left → Right, Right → Left, Center Out; with Z Depth, Front → Back / Back → Front) |
| **Gobo / Prism / Focus** | Optics sliders when those maps live in split channels; can break out per fixture type |
| **Width / Height / Feather** | Shape how broad the effect is |
| **Absolute split ranges** | Nested maps and continuous leaves use absolute DMX min/max |

If you see “No fixtures patched yet”, go back to [DMX setup](DMX-Setup).

## Groups checklist

1. On Universe, give fixtures group names (`Wash`, `Movers`, …).  
2. In a split, enable only the groups that should take that part of the look.  
3. Use separate splits when washes and movers need different motion.

## Auto scene (optional)

When enabled, Captivate can change scenes for you (random, energy match, etc.). Start with manual scene selection until the patch feels solid, then experiment.

## Generate scenes

**Extras → Generate Scenes…** builds a bank of starter looks for the patched rig. The generator follows the same look rules as a careful hand-built show: readable mover paths, gobo/prism craft, Color Organ, and music without stacking too many modulators. Review the bank and delete what you do not need.

Generated one-shots are covered on [One-shots](One-Shots).

---

## Next steps

1. [Modulation](Modulation) — add motion to the active scene  
2. [Audio input](Audio-Input) — optional beat / energy drive  
3. [Mixer and live control](Mixer-and-Live-Control) — verify channels  
