# Light scenes and splits

## Light scenes

![Light scenes, splits, and modulation pads](Captivate_Lighting_Scenes.png)

A **light scene** is a saved look: color, position, strobes, mover behavior, and more. Scenes are listed on the **Modulation** page (left column).

- Click a scene to make it **active** (usually on the next beat while playing).  
- Use **+** to add a scene, or the copy icon to duplicate one.  
- Drag the handle on the right to **reorder** scenes.  
- Rename a scene by clicking its name when it is selected.

### Scene energy (color bar)

When a scene is selected, you see a **color bar** under its name. This is the scene’s **energy** level:

- **Cool colors (left)** — calmer, softer looks  
- **Warm colors (right)** — bigger, more intense looks  

Energy matters when you use **auto scene** with **energy** matching turned on (see below).

### Include or skip a scene in auto mode

Each selected scene has a small **disable** icon. Click it to **skip** that scene when auto mode runs (the icon looks faded when the scene is included). Skipped scenes stay in your list but auto mode will not pick them.

You need at least **two included scenes** for auto mode to change anything useful.

---

## Auto scene (automatic scene changes)

Auto scene lets Captivate **change light scenes for you** while the show is **playing**.

Find the controls in a row under the scene list header:

| Control | What it does |
|---------|----------------|
| **auto** | Turns automatic scene changes on or off |
| **Number** (1–64) | How many **beats** to wait between changes |
| **energy** (light only) | Pick by matching energy instead of random |
| **audio** (when shown) | Follow your music’s loudness instead of the slider |
| **Slider or meter** (when energy is on) | Your target energy, or live music level |

### When does auto scene run?

- **Play** must be on — auto scene does not advance while stopped.  
- The **auto** button must be on.  
- At least two scenes must be **included** (not skipped).  
- When a switch happens, it lines up with the **beat**.

### How long between changes?

The number next to **auto** is **beats between switches**. For example, **4** means “change scene every four beats.” Larger numbers = slower scene changes.

If you **click a scene yourself**, the timer resets — auto waits another full period before switching again.

### How the next scene is chosen

There are three ways auto picks the next scene:

#### 1. Random (default)

With **energy** off, Captivate picks a **random** included scene (never the same scene twice in a row if another choice exists).

#### 2. Match energy (slider)

Turn **energy** on. Captivate picks the included scene whose **color bar** is **closest** to your target:

- Move the **slider** left for calmer scenes, right for more intense scenes.  
- If two scenes are equally close, Captivate picks one of them at random.

This is useful when you want the show to move between calm and intense looks on a schedule, without listening to audio.

#### 3. Match energy from music

With **energy** on **and** **audio** on (and audio input enabled — see [Audio input](Audio-Input)):

- Captivate uses how **loud** your music is right now as the target.  
- Quiet parts → calmer scenes. Louder parts → more intense scenes.  
- A small **meter** shows the current loudness instead of the slider.

The scene list may **highlight** which scene would match your music at that moment. That is a preview only — the actual switch still waits for the beat period.

### Visual scenes

**Visual** scenes on the Video page have their own **auto** button and beat period. Visual auto always picks **randomly** from included visual scenes — there is no energy matching for visuals.

---

## Splits

A **split** is a layer inside the active light scene. Each split:

- Targets one or more fixture **groups**.  
- Has its own **parameters** (hue, saturation, position X/Y, width, feather, strobes, etc.).  
- Can have its own **motion effects** routed to those parameters.

### Why splits?

Use splits to combine roles on one scene without making separate scenes:

- Split 1 → `front` — color and dimmer  
- Split 2 → `movers` — position and gobo  
- Split 3 → `all` — slow color sweep on everything  

### Add and configure a split

1. On **Modulation**, scroll the **Splits** column.  
2. Click **Add Split**.  
3. Select the split row and choose **groups** (which fixtures receive this layer).  
4. Add parameters with **+** if they are not visible yet.  
5. Adjust pads and sliders (color pad, position pad, dimension sliders, etc.).

### Parameter pads (basics)

| Control | Typical use |
|---------|-------------|
| **Color pad** | Saturation (side to side), brightness (up and down), hue slider |
| **Position pad** | Pan/tilt or X/Y position; optional size sliders |
| **Depth pad** | Front-to-back position when depth is enabled |
| **Strobe** | Strobe rate and which colors strobe |

Hold **Alt** on some pads to adjust **size** instead of position.

## Scene groups (fixture groups)

Groups are text tags on fixtures in the **Universe** page. Splits reference group names. A fixture can belong to multiple groups.

Common pattern:

- `all` — every fixture  
- `front`, `back`, `sides` — zoning  
- `movers`, `wash`, `strobe` — by role  

## Visual vs light

**Light scenes** drive DMX. **Visual scenes** (Video page) drive visuals; visualizers can read the active light scene’s parameters for sync.

Next: [Modulation](Modulation) for motion effects, [Audio input](Audio-Input) for music-linked features, [Visual scenes](Visual-Scenes).
