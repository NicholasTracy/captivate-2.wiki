# WLED

Captivate can drive **WLED** LED controllers on your network alongside your DMX rig. WLED is set up from the **LED** sidebar page (enable **LED** from the menu if you do not see it).

![WLED fixture and controller setup](Captivate_WLED.png)

## Add a WLED controller

1. Open **LED** in the sidebar.  
2. Add or edit an LED fixture definition.  
3. Set the **WLED host** (mDNS name such as `wled.local` or an IP address). Use **search** to scan the local network for controllers.  
4. Configure pixel routing (segments, channels per pixel, universe mapping) to match how the controller is wired.  
5. Place LED fixtures on the stage map like DMX fixtures so scenes and splits can target them.

## With light scenes

Once configured, WLED output follows the same **light scenes**, **splits**, and **modulation** as your DMX fixtures. Assign **groups** on LED fixtures so splits can include or exclude them.

## Tips

- Keep the WLED controller on the same LAN as the show computer for reliable discovery.  
- Confirm the controller’s LED count and segment layout in the WLED app before mapping channels in Captivate.  
- Universe and channel mapping must not overlap other fixtures on the same universe unless intentional.

Related: [DMX setup](DMX-Setup) for universes and addressing, [Connections](Connections) for USB DMX and Art-Net output.
