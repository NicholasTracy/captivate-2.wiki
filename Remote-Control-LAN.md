# Remote control (LAN)

Optional **browser UI** for phones and tablets on the same network as the show computer. The PC runs full Captivate; remotes control a subset of features.

## Enable on the show computer

1. Open **Connections** (status bar).  
2. Scroll to **Remote control (LAN)**.  
3. Turn on **Enable remote control**.  
4. Note the **URL** (e.g. `http://192.168.1.42:8765`) and **PIN**.

## Connect from a phone or tablet

1. Join the same Wi‑Fi / LAN.  
2. Open the URL in Chrome or another modern browser.  
3. Enter the **PIN**.

![Remote control sign-in on a phone or tablet](Captivate_Remote_Login.png)

4. Use **Scenes & modulation** or **DMX mixer** tabs; open **Connections** from the remote status bar for status.

## What works on remote

- Scene selection and modulation-oriented controls  
- DMX mixer-style control  
- Connections status (DMX/MIDI/Link indicators)  
- Audio meter visibility and some audio settings sync to the host  

## What stays on the PC only

- Fixture editor and Universe layout  
- Full visualizer / Video editor  
- Laser ILDA editor  
- Lighting 3D  
- MIDI learn and keyboard shortcut editing  
- Save/load file dialogs  

Audio **capture** runs on the show computer; remotes see levels and can adjust settings that sync to the host.

## Security

- Intended for **trusted local networks** only.  
- Use a strong PIN; regenerate if shared widely.  
- Allow inbound TCP on the chosen port (default **8765**) through the firewall if clients cannot connect.

Full technical notes: [docs/remote-control.md](https://github.com/NicholasTracy/captivate-2/blob/Main/docs/remote-control.md) in the repository.
