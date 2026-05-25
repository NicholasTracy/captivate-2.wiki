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

The device row in Connections shows a matching **green dot** when the port is actually open.

## No light output but scenes look active

1. **Master** — raise the master slider on the status bar.  
2. **Play** — transport must be running for many modulated effects.  
3. **Blackout** — must be off.  
4. **DMX** — indicator green; correct universe on adapter vs fixtures.  
5. **Addresses** — fixtures on the right universe and channel.  
6. **Splits** — active scene has splits with correct **groups** assigned.

## MIDI mapping does nothing

- Enable MIDI device in **Connections**  
- Turn on **MIDI mapping mode** (piano icon)  
- Map on the correct **split** (parameters are per split index)  
- For notes used as sliders, check hold/toggle mode in the overlay  

## Auto scene not changing

- Enable **auto** on the Modulation page  
- Press **Play**  
- Add at least two scenes with different energy levels  
- Check **period** (beats between changes)  
- If using audio energy match, enable **audio input** in Connections/audio menu  

## Audio input / energy

Open the **audio** menu on the status bar:

- Select the correct input device  
- Enable audio analysis if you need beat/energy features  
- Confirm levels move in the meter when sound is present  

## Ableton Link

- Enable Link in Connections  
- **link** indicator should be green  
- Other apps must join the same Link session  

## Remote tablet cannot connect

- Same LAN / Wi‑Fi (no guest isolation)  
- Firewall allows TCP on the remote port (default 8765)  
- Use the exact URL and PIN from Connections  
- Remote server must be **enabled** on the show PC  

## Community fixture library

### Cannot find a fixture online

- In **Search For Fixture Online**, set **Source** to **Captivate Community Library** (not only QLC+ or OFL).  
- Use the manufacturer list and model search; new submissions appear after maintainers publish them.  
- Try **Refresh** if you recently heard a fixture was added.

### Submit to Library fails or only opens the browser

1. Confirm **Manufacturer** and **Fixture Name** are filled in on the fixture.  
2. For GitHub sign-in: enter the code Captivate copied when the browser opens.  
3. Click **OK** in Captivate only **after** you authorize on GitHub.  
4. If the browser form opens instead: paste JSON into **Fixture JSON**, match manufacturer/model fields, submit.  
5. See [Community fixture library](Community-Fixture-Library) for the full flow.

### Import from online source errors

- Check your internet connection.  
- GitHub may rate-limit heavy browsing; wait a moment and tap **Refresh**.  
- QLC+ / OFL files are converted on import; some exotic channel layouts may need manual edits after import.

## Build / developer issues

See the [README](https://github.com/NicholasTracy/captivate-2/blob/Main/README.md): Node 25.9+, Python for native modules, VS 2022 on Windows, Linux dev packages for CI.

## Get help

- [GitHub Discussions](https://github.com/NicholasTracy/captivate-2/discussions)  
- [Discord](https://discord.gg/96DVPcMUUv)  
- [Report a bug](https://github.com/NicholasTracy/captivate-2/issues)  
