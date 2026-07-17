# WLED

Drive **WLED** LED controllers on your network with the same light scenes and modulation as your DMX rig.

## Enable the LED page

1. Open the app menu **Extras → Enable WLED Feature**.  
2. An **LED** button appears in the **left sidebar** (often amber).  
3. Click it to open the LED layout editor.

![WLED / LED layout](Captivate_WLED.png)

This preference is stored with your project’s GUI settings—re-enable it if a loaded show hides the page.

## Add a WLED controller

1. On the **LED** page, add or edit an **LED pixel fixture**.  
2. Choose **Select WLED Host**:
   - Use **search / scan** to find controllers on the LAN, or  
   - Type an IP or hostname (for example `wled.local`).  
3. Match pixel count, segments, and channel layout to how the controller is wired (confirm in the WLED app first).  
4. Place the LED fixture on the stage map and give it **groups**, just like DMX fixtures.

## Use with light scenes

Once set up, WLED follows the same [light scenes](Light-Scenes-and-Splits), [modulation](Modulation), and groups as the rest of the show. Include LED groups in splits when those strips should take a look; leave them out when they should stay dark.

## Tips

- Keep controllers on the **same LAN** as the show computer.  
- Guest Wi‑Fi and client isolation often break discovery.  
- USB DMX and Art-Net still use [Connections](Connections); WLED is network LED, not a classic DMX universe patch.

---

## Next steps

1. [Light scenes and splits](Light-Scenes-and-Splits) — put LED groups into splits  
2. [DMX setup](DMX-Setup) — if you also run conventional fixtures  
3. [Troubleshooting](Troubleshooting) — if discovery fails  
