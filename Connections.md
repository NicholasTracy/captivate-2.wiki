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

![DMX settings — universe count, refresh rate, and related options](Captivate_DMX_Settings.png)

## Art-Net

For Ethernet nodes:

1. Set **Universe count** if you use more than one universe.  
2. Under **Art-Net**, enter the target **IP per universe** (or legacy single IP if shown).  
3. Art-Net sends in parallel with USB; route universes so the same channel is not driven twice unintentionally.

## MIDI

1. Connect MIDI interfaces; devices appear under **MIDI**.  
2. Click a device to **enable** it.  
3. Optional: **MIDI clock → BPM** follows timing clock (`0xF8`) from enabled inputs.  
4. Use [MIDI and keyboard](MIDI-and-Keyboard) to assign controls.

## Ableton Link

Enable Link in **Connections** to sync tempo and phase with other Link apps. The **link** indicator turns green when Link is on.

## Universe count

**Universe count** sets how many universes are available for routing, Art-Net rows, and mixer navigation. Should be ≥ the highest universe used by any fixture.

## WLED

Discover and control **WLED** LED controllers on your network from Connections. Enable a controller, set its universe mapping, and use it alongside your DMX rig.

![WLED controllers in Connections](Captivate_WLED.png)

## Remote control

See [Remote control (LAN)](Remote-Control-LAN).
