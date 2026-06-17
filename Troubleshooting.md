# Troubleshooting

## DMX indicator stays red or amber

| Indicator | Meaning |
|-----------|---------|
| **Red** | No USB DMX device enabled in Connections |
| **Amber** | Device enabled but serial port did not open |
| **Green** | Adapter connected and sending |

**Amber fixes:**

- Reseat USB; try another port  
- Close other apps using the COM port (QLC+, Lightkey, etc.)  
- Reinstall FTDI/VCP drivers for clones  
- Toggle **USB Pro protocol** for Enttec-style clones  
- On Windows, check Device Manager for the COM port  

## No light output but scenes look active

1. **Master** — raise the master slider on the status bar.  
2. **Blackout** — must be off.  
3. **Play** — many motion effects need transport playing; mixer and patching still work when stopped.  
4. **DMX** — indicator green; correct universe on adapter vs fixtures.  
5. **Addresses** — fixtures on the right universe and channel.  
6. **Splits** — active scene has splits with correct **groups** assigned.

## Auto scene not changing

- Turn **auto** on in the Modulation page scene header.  
- Press **Play** — auto scene does not run while stopped.  
- Include at least **two scenes** (not skipped with the disable icon).  
- Check the **beat period** number — higher = slower changes.  
- For **energy** mode: scenes need different **color bar** positions; similar energy = little visible change.  
- For **audio** mode: turn **Audio mode** on in the audio menu; confirm the level meter moves.

See [Light scenes and splits](Light-Scenes-and-Splits).

## Audio input / energy

Open the **music note** icon on the status bar:

- Select the correct input device  
- Turn **Audio mode** on  
- Confirm the meter moves when sound is present  
- For beat clock: enable **Audio beat clock** (and disable MIDI clock if both were on)

See [Audio input](Audio-Input).

## Ableton Link

- Turn Link on in **Connections** or the status bar **Link** button  
- **link** indicator should be green when enabled  
- Other apps must join the same Link session on the network  
- If Link looks “stuck” off while playing, update to **1.1.1** or later (toggle fix)

## MIDI mapping does nothing

- Enable MIDI device in **Connections**  
- Turn on **MIDI mapping mode** (piano icon)  
- Map on the correct **split** (parameters are per split)  
- For notes used as sliders, check hold/toggle mode in the overlay  

## Remote tablet cannot connect

- Same LAN / Wi‑Fi (no guest isolation)  
- Firewall allows TCP on the remote port (default 8765)  
- Use the exact URL and PIN from Connections  
- Remote server must be **enabled** on the show PC  

## Community fixture library

### Cannot find a fixture online

- In **Search For Fixture Online**, set **Source** to **Captivate Community Library**.  
- Use manufacturer list and model search.  
- Try **Refresh** if a fixture was just published.

### Submit to Library fails

1. Fill in **Manufacturer** and **Fixture Name**.  
2. For GitHub sign-in: paste the code Captivate copied when the browser opens.  
3. Click **OK** in Captivate only **after** authorizing on GitHub.  

See [Community fixture library](Community-Fixture-Library).

## Project save / load

- Keep `.cap` and `.cfx` files in the same folder.  
- Use **File → Open** for `.cap` projects; legacy `.captivate` may migrate on load.  
- If load fails, start **New Project** and re-import fixtures.

See [Saving projects](Saving-Projects).

## Get help

- [GitHub Discussions](https://github.com/NicholasTracy/captivate-2/discussions)  
- [Discord](https://discord.gg/96DVPcMUUv)  
- [Report a bug](https://github.com/NicholasTracy/captivate-2/issues)  
