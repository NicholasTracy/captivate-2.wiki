# Connections

Open **Connections** from the **top status bar** (network / ethernet-style icon on the right). A dialog appears over the main window titled **Connections**. Scroll the dialog for every section: DMX, Art-Net, sACN, MIDI, OSC, Ableton Link, Pro DJ Link, and Remote control.

![Connections dialog](Captivate_Connections_Dialog.png)

## DMX (USB adapters)

1. Set **Universe Count** to how many universes your show uses (1–16).  
2. Click your adapter in the list to enable it (it should look selected / active).  
3. Assign each enabled adapter a **Universe** number.  
4. If you use **Open DMX USB**, set its refresh rate when that control appears.  
5. If an FTDI-style adapter is not detected correctly, try the **USB Pro protocol** toggle for that device.

When output is healthy, the small **dmx** indicator on the status bar turns **green**.

![Connections with devices enabled](Captivate_Connections_With_Devices.png)

## Art-Net

For each universe you want on the network, type the destination IP (for example `192.168.1.50`). Leave a universe blank to turn Art-Net off for that universe.

Allow Captivate through the firewall if Windows/macOS prompts you.

## sACN (E1.31)

1. Turn on **Enable sACN**.  
2. Set **Priority** (0–200; default 100) if another sender shares the network.  
3. For each Captivate universe, set the **sACN universe** number. Leave the address as **multicast**, or type a unicast IP.  
4. Turn **Send** off for a universe you do not want on sACN.

Blank destination uses the universe multicast address on UDP port **5568**. Allow Captivate through the firewall.

## MIDI

Click MIDI ports in the list to enable them for control and (optionally) tempo.

When at least one input is on, you can enable **MIDI clock → BPM** with the toggle under the MIDI section. See [MIDI and keyboard](MIDI-and-Keyboard).

## Ableton Link

Use the **Ableton Link** switch to join a shared tempo with Link-compatible apps on the same network. This is network sync, not a MIDI cable.

The status bar **link** indicator turns green when Link is on.

## OSC

Turn on **Listen for OSC** to receive control on the listen port (default **9000**). Turn on **Send OSC** to publish live `/captivate/…` state to the send host and port.

## Pro DJ Link

Captivate can follow Pioneer Pro DJ Link on the LAN. Checked CDJs that are playing set tempo and beat phase, including the pitch slider. If Link role is **Follow**, local tempo stays blocked — use **Full** or **Leader** when the CDJs should set the clock. This turns off MIDI clock in and audio beat clock.

## Tempo priority (simple rule)

Captivate can follow several tempo sources. In practice:

1. **Pro DJ Link**, when a checked CDJ is playing and Link role allows local tempo.  
2. Else if **MIDI clock BPM** is on and clock is arriving, that can drive BPM.  
3. Else if **Ableton Link** is on, Link can drive tempo.  
4. Else you can use **audio beat clock** ([Audio input](Audio-Input)) or tap / type BPM manually.

## Remote control

The **Remote control** section starts a small web server for phones/tablets on your LAN. Details: [Remote control (LAN)](Remote-Control-LAN).

## Close the dialog

Use **Close** at the bottom right, or the dialog’s close control. Your choices stay applied.

---

## Next steps

1. [DMX setup](DMX-Setup) — patch fixtures  
2. [Community fixture library](Community-Fixture-Library) — if you need fixture definitions  
3. [Audio input](Audio-Input) — optional, after lights respond  
