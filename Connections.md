# Connections

Open **Connections** from the status bar (ethernet icon).

![Connections dialog](Captivate_Connections_Dialog.png)

## DMX (USB)

Captivate lists compatible **FTDI USB DMX** interfaces (product id `6001`, typical Enttec/Open DMX family and many clones).

1. Plug in the adapter.  
2. In **DMX**, click your device row to **enable** it (border = enabled).  
3. Set **Universe** for that adapter (which universe number it outputs).  
4. Confirm the status bar **dmx** square is **green** (not just amber).

![Connections with DMX and MIDI devices enabled](Captivate_Connections_With_Devices.png)

### Status dot on the device row

| Color | Meaning |
|-------|---------|
| Green | Port open; DMX sending |
| Amber | Enabled but not connected (driver, cable, or port in use) |
| Red | Disabled |

### USB Pro protocol

Enable **USB Pro protocol** for adapters that use Enttec USB Pro framing but do not respond to auto-detect (common clones). Leave off for genuine Open DMX if auto-detect works.

### Open DMX refresh rate

When an Open DMX device is present, adjust **Open DMX refresh rate** (Hz) if you need smoother or lighter USB traffic.

## Art-Net

For Ethernet nodes:

1. Set **Universe count** if you use more than one universe.  
2. Under **Art-Net**, enter the target **IP per universe**.  
3. Art-Net sends in parallel with USB — route universes so the same channel is not driven twice by mistake.

## MIDI

1. Connect MIDI interfaces; devices appear under **MIDI**.  
2. Click a device to **enable** it.  
3. Optional: **Drive BPM from MIDI clock** — master tempo follows MIDI timing clock from enabled inputs.  
4. Use [MIDI and keyboard](MIDI-and-Keyboard) to assign knobs and buttons to controls.

**Note:** MIDI clock and **audio beat clock** cannot both be on. Enabling one turns the other off.

## Ableton Link

Turn **Ableton Link** on to share **tempo and beat position** with other Link apps on the same network (Ableton Live, other Link-enabled tools).

- The **link** indicator on the status bar turns green when Link is on.  
- The Link button in the status bar shows whether Link is on and how many other apps are connected.  
- Optional **start/stop sync** shares play and stop with Link peers when enabled.

When Link is off, Captivate still runs its own internal clock — Link is not required for shows.

### Tempo priority (what drives BPM)

Captivate keeps one master clock. These sources can **set** the tempo:

| Priority | Source | When |
|----------|--------|------|
| 1 | **MIDI clock** | “Drive BPM from MIDI clock” is on and clock is arriving |
| 2 | **Audio beat clock** | On in the audio menu, with beats detected |
| 3 | **Link peers / manual** | Link session tempo, BPM slider, or tap tempo |

See [Audio input](Audio-Input) for beat clock and energy settings.

## Universe count

**Universe count** sets how many universes are available for routing, Art-Net rows, and mixer navigation. Set it to at least the highest universe number used by any fixture.

## Remote control

See [Remote control (LAN)](Remote-Control-LAN).
