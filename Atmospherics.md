# Atmospherics

Control **fog, haze, and other FX fixtures** that use trigger and level-style channels.

The **Atmospherics** page only appears when your patch includes fixtures with those FX channels. If it is missing, add the right fixture types on [DMX setup](DMX-Setup).

![Atmospherics and FX](Captivate_Atmospherics.png)

## Open Atmospherics

Click the **Atmospherics** icon in the **left sidebar** (air / FX style). The page title is often **Atmospherics + FX**.

## What you can do

| Control idea | Plain meaning |
|--------------|----------------|
| **Arm / select fixtures** | Choose which fog / haze / FX units respond |
| **Triggers** | Fire a burst (momentary, interval, and similar modes depending on the fixture) |
| **Level** | How hard the continuous output runs when the fixture supports it |
| **Groups** | Limit tools to a named set of FX units |
| **System Active** | Master enable for atmospherics output |
| **Allow Pyro** | Extra confirmation path for pyro-capable fixtures—leave off unless you intend it |
| **Emergency Stop** | Immediately blocks atmospherics output |

Treat **Emergency Stop** like a safety kill for haze/fog/FX—not the same as lighting **Blackout**, though you may want both in an emergency.

## Safe first use

1. Patch and address the machine correctly on **Universe**.  
2. Confirm [Connections](Connections) DMX is green.  
3. On Atmospherics, keep **Allow Pyro** off unless that is truly your rig.  
4. Arm one fixture, use a short trigger, watch the machine—not only the UI.  
5. Set levels conservatively; haze builds in a room faster than it clears.

## With the rest of the show

Atmospherics can run while you use light scenes and the mixer. Lighting **Blackout** does not replace **Emergency Stop** for FX—know where both controls are before a gig.

---

## Next steps

1. [DMX setup](DMX-Setup) — confirm FX fixture types and addresses  
2. [Mixer and live control](Mixer-and-Live-Control) — test raw channels if a trigger seems wrong  
3. [Troubleshooting](Troubleshooting) — if nothing fires  
