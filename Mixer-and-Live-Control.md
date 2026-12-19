# Mixer and live control

Use the mixer when you need **raw DMX channel control**—to test a fixture, fix one channel during rehearsal, or confirm an address is correct.

## Open the mixer

Click the **Mixer** icon in the **left sidebar** (bar-chart style; tooltip often says something like “Live DMX channel overrides”).

The page header reads **DMX Out**. You will see a row of channel faders for the **active universe**.

![DMX mixer — per-channel control](Captivate_DMX_Mixer.png)

## What you can do here

| Control | What it does |
|---------|----------------|
| **Universe ← / →** | Switch which universe’s channels you are looking at (count comes from [Connections](Connections)) |
| **All channels** | Show all 512 channels, or only channels used by patched fixtures |
| **Reset** | Clear your manual overrides on that universe so scenes take over again |
| **Channel faders** | Drag to override a value on top of scene output |

Overrides stay until you **Reset** them or change them back. Use them for quick fixes—not as your main programming tool. Mixer overrides on unpatched addresses still go out in the DMX output, including when **All channels** is on.

## Master and Blackout (not on this page)

These live on the **left edge / bottom** of the main window (see [Getting started](Getting-Started)):

| Control | Meaning |
|---------|---------|
| **Master** | Overall lighting level for the whole show |
| **Blackout** | Instantly zeros lighting output (emergency / intermission) |

They are separate from mixer faders. Raise **Master** and leave **Blackout** off when you want lights on.

## Works while stopped

You can use the mixer when transport is **stopped**. The show clock freezes, but Captivate still sends the current look—handy for focusing a fixture without running beat-driven motion.

## During a live show

- Change **light scenes** from the scene list (or MIDI) while **Play** is on.  
- Use the mixer only when you need a temporary channel override.  
- If you use movers, optional **follow override** tools live on the [Movers](Movers) page.  
- For fog / haze / FX emergency stop, see [Atmospherics](Atmospherics).

---

## Next steps

1. [MIDI and keyboard](MIDI-and-Keyboard) — map faders and scene buttons  
2. [Visual scenes](Visual-Scenes) — optional synced visuals  
3. [Troubleshooting](Troubleshooting) — if nothing lights up  
