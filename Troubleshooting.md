# Troubleshooting

Quick fixes for common “nothing happens” moments. Work top to bottom on the section that matches your symptom.

## DMX indicator is not green

On the **right** of the status bar, the small **dmx** square should turn **green** when USB DMX output is healthy.

| Color (typical) | Meaning |
|-----------------|---------|
| **Red / dark** | No USB DMX device enabled in Connections |
| **Amber** | Device enabled but the port did not open |
| **Green** | Adapter connected and sending |

**If it stays amber or never goes green:**

1. Open [Connections](Connections) and enable the adapter; set the right **Universe**.  
2. Reseat USB; try another port (avoid unpowered hubs when possible).  
3. Quit other apps that might own the COM port (QLC+, other lighting software).  
4. Reinstall FTDI / VCP drivers for clone adapters.  
5. Try the **USB Pro protocol** toggle for Enttec-style clones.  
6. On Windows, check Device Manager for the COM port.

Art-Net users: also confirm destination IPs and firewall allow rules.

sACN users: turn on **Enable sACN** in Connections, confirm **Send** is on for the universe, and match the sACN universe number on the node. Multicast needs UDP **5568** allowed through the firewall.

## Lights do not move but the UI looks busy

1. **Master** — raise it (tall fader, usually lower-left).  
2. **Blackout** — must be off (bottom of the window).  
3. **Play** — beat-driven motion needs transport playing. Patching and the mixer still work while stopped.  
4. **DMX** — indicator green; adapter universe matches the fixtures.  
5. **Addresses** — start channels do not overlap; fixture mode matches the type.  
6. **Splits** — active scene splits include the right **groups**.

## Auto scene is not changing

- Turn **auto** on in the light scene header.  
- Press **Play**.  
- Include at least **two** scenes that are not skipped.  
- Raise or lower the **beat period** (higher = slower changes).  
- **Energy** mode: scenes need meaningfully different energy targets.  
- **Audio** mode: turn **Audio mode** on in the music-note menu; confirm the meter moves.

See [Light scenes and splits](Light-Scenes-and-Splits) and [Audio input](Audio-Input).

## Audio meters never move

1. Status bar → **music note**.  
2. Choose the correct **input device**.  
3. Turn **Audio mode** on.  
4. Raise **gain** until the meter moves with the music.  
5. Prefer loopback / interface feed over the built-in mic for DJ or DAW use.  
6. If you also use MIDI clock or Link for tempo, pick one main tempo source so they do not fight ([Connections](Connections)).

**BPM range lock** (when audio beat clock is on): use the BPM control’s range dropdown on the status bar, or custom min/max in the audio menu, if detected tempo jumps between genres.

## Linux starts but MIDI does nothing

If the ALSA sequencer cannot be opened, Captivate still starts. MIDI stays unavailable until a sequencer is present.

## Ableton Link

- Enable Link in Connections (or the status **link** control).  
- **link** indicator should show enabled / connected state.  
- Other apps must join the same Link session on the LAN.  
- Use Captivate **1.1.1+** if Link misbehaved while transport was playing on older builds.

## MIDI mapping does nothing

- Enable a MIDI port in Connections.  
- Turn on the status bar **piano** (mapping mode).  
- Map on the correct **split** when the parameter is per-split.  
- Check hold/toggle options on note mappings.

See [MIDI and keyboard](MIDI-and-Keyboard).

## Remote tablet cannot connect

- Same LAN (no guest isolation).  
- Remote **enabled** in Connections; use the shown URL and PIN.  
- Firewall allows TCP on the port (default **8765**).  

See [Remote control (LAN)](Remote-Control-LAN).

## Community fixture library

**Cannot find a fixture**

- In online search, set source to **Captivate Community Library**.  
- Try manufacturer + model; hit **Refresh** after a new publish.

**Share / submit fails**

1. Fill in manufacturer and fixture name.  
2. Complete the GitHub device-code sign-in in the browser.  
3. Return to Captivate and confirm only **after** authorizing.

See [Community fixture library](Community-Fixture-Library).

## Project save / load

- Keep `.cap` and `.cfx` in the **same folder**.  
- Use **File → Load Project…** (not an old “Open” label if you still remember one).  
- Legacy `.captivate` files still load; the next save writes `.cap` / `.cfx`.  
- If a load fails, **File → New Project…**, then re-import fixtures.

See [Saving projects](Saving-Projects).

## Still stuck?

- [GitHub Discussions](https://github.com/NicholasTracy/captivate-2/discussions)  
- [Discord](https://discord.gg/96DVPcMUUv)  
- [Report a bug](https://github.com/NicholasTracy/captivate-2/issues)  

---

## Next steps

1. [Getting started](Getting-Started) — walk the first-run checklist again  
2. [Connections](Connections) — re-check DMX / MIDI / Link  
3. [Screenshots](Screenshots) — compare your screen to reference images  
