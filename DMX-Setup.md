# DMX setup

This is where you tell Captivate **what lights you have** and **which DMX addresses they use**.

Open the **Universe** page from the **left sidebar** (fixture / grid style icon). The center of the window shows your fixture library, patched fixtures, and stage layout tools.

![DMX setup — fixture types, stage layout, and addressing](Captivate_DMX_Settings.png)

## Two ideas: types vs patched fixtures

| Term | Meaning |
|------|---------|
| **Fixture type** | A definition: channel layout for “Generic RGB”, a specific moving head, etc. |
| **Patched fixture** | One real (or planned) unit on a universe at a start address, using a type |

You need at least one type, then one or more patched fixtures.

## Add fixture types

1. On **Universe**, find the fixture type list / library area (usually a panel listing types you already have).  
2. Add a type from:
   - Built-in / local library search  
   - [Community fixture library](Community-Fixture-Library) (download online)  
   - Import (QLC+ / Open Fixture Library style files, depending on your build)  
   - Create / edit a custom type  

Edit channels carefully: wrong channel order means wrong colors or motion.

## Patch fixtures onto a universe

1. Choose the **active universe** (universe 1 is fine for small rigs).  
2. Add a fixture instance and set:
   - **Start channel** (DMX address)  
   - **Type**  
   - Optional **name** and **groups** (for example `Wash`, `Movers`)  
3. Place it on the **stage** view (2D layout). Position matters for spatial effects and the 3D preview.

Leave gaps between fixtures so channel counts do not overlap.

## Groups

Groups are labels you attach to fixtures (and sometimes subfixtures). Light scenes use groups so a **split** can say “only Wash” or “only Movers”. Name groups simply and reuse them.

## Movers, fog, LEDs

| Gear | Where to finish setup |
|------|------------------------|
| Moving heads | Patch here, then use [Movers](Movers) |
| Fog / haze / FX | Patch types with trigger/level channels, then [Atmospherics](Atmospherics) |
| WLED strips | [WLED](WLED) (LED page—not classic DMX patch) |

While a fixture channel or range is open, edited values go out **live** on every patched fixture of that type, then restore when editing ends.

## Check output

1. [Connections](Connections) — DMX enabled, **dmx** green  
2. [Mixer and live control](Mixer-and-Live-Control) — nudge a channel  
3. Or raise a light scene with [Master](Getting-Started) up and **Blackout** off  

## 3D models (optional)

Fixture types can include a simple 3D body / emitter layout for the [3D lighting preview](3D-Lighting-Preview). You can ignore this until the patch works.

---

## Next steps

1. [Community fixture library](Community-Fixture-Library) — if you still need types  
2. [Light scenes and splits](Light-Scenes-and-Splits) — program looks  
3. [Movers](Movers) or [Atmospherics](Atmospherics) — only if those fixtures are in the patch  
