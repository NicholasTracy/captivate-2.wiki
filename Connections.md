# Connections

Open **Connections** from the **top status bar** (network / ethernet-style icon on the right). A dialog appears over the main window titled **Connections**, with columns for DMX, Art-Net, MIDI, Ableton Link, and Remote control.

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

## MIDI

Click MIDI ports in the list to enable them for control and (optionally) tempo.

When at least one input is on, you can enable **MIDI clock → BPM** with the toggle under the MIDI section. See [MIDI and keyboard](MIDI-and-Keyboard).

## Ableton Link

Use the **Ableton Link** switch to join a shared tempo with Link-compatible apps on the same network. This is network sync, not a MIDI cable.

The status bar **link** indicator turns green when Link is on.

## Tempo priority (simple rule)

Captivate can follow several tempo sources. In practice:

1. If **MIDI clock BPM** is on and clock is arriving, that can drive BPM.  
2. Else if **Ableton Link** is on, Link can drive tempo.  
3. Else you can use **audio beat clock** ([Audio input](Audio-Input)) or tap / type BPM manually.

## Remote control

The **Remote control** section starts a small web server for phones/tablets on your LAN. Details: [Remote control (LAN)](Remote-Control-LAN).

## Close the dialog

Use **Close** at the bottom right, or the dialog’s close control. Your choices stay applied.

---

## Next steps

1. [DMX setup](DMX-Setup) — patch fixtures  
2. [Community fixture library](Community-Fixture-Library) — if you need fixture definitions  
3. [Audio input](Audio-Input) — optional, after lights respond  
