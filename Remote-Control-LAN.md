# Remote control (LAN)

Optional **browser UI** for phones and tablets on the same network. The show computer still runs full Captivate; remotes control a useful subset.

## Enable on the show computer

1. Open [Connections](Connections) (network icon on the status bar).  
2. Find the **Remote control** section.  
3. Turn on **Enable remote control**.  
4. Note the **URL** (often like `http://192.168.x.x:8765`) and the **PIN**.  
5. Allow Captivate through the firewall if the OS asks (inbound TCP on the chosen port; default **8765**).

## Connect from a phone or tablet

1. Join the **same Wi‑Fi / LAN** as the show computer (avoid guest networks that isolate clients).  
2. Open the URL in a modern browser (Chrome works well).  
3. Enter the **PIN** and tap **CONNECT**.

![Remote control sign-in](Captivate_Remote_Login.png)

4. Use the remote tabs (for example **Scenes & modulation** or **DMX mixer**). Open **Connections** from the remote status area to check host status.

## What works on remote

- Scene selection and many modulation-oriented controls  
- Mixer-style DMX control  
- Connection status (DMX / MIDI / Link style indicators)  
- Audio meters and some audio settings that sync to the host  

## What stays on the PC only

- Universe / fixture editor  
- Full visualizer / Video editor  
- Performance pad layout editing  
- One-shot bank editing  
- Lighting 3D  
- WLED / LED layout editor  
- MIDI learn and keyboard shortcut editing  
- Save / load file dialogs  

Audio **capture** always runs on the show computer. Remotes can see levels and change settings that sync back to the host.

## Security

- Meant for **trusted local networks** only.  
- Use a strong PIN; change it if you share the URL widely.  
- Do not expose the port to the public internet.

---

## Next steps

1. [Mixer and live control](Mixer-and-Live-Control) — same ideas on the PC  
2. [MIDI and keyboard](MIDI-and-Keyboard) — hardware control on the show machine  
3. [Troubleshooting](Troubleshooting) — if the tablet cannot connect  
