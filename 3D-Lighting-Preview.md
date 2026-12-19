# 3D lighting preview

A live **3D stage view** of your rig. Colors and brightness follow the show so you can check looks in rehearsal (and still use it while playing). Emitters glow and throw beams that follow fixture color and brightness.

## Open the preview

From the app menu: **Extras → Open Lighting 3D Window (Alpha)**.

It opens in its **own window** so you can park it on a second monitor. This feature is marked **Alpha**—useful, but expect ongoing polish.

![3D lighting preview](Captivate_Lighting_3D.png)

## What you need first

DMX still works without 3D setup. The preview looks best when fixture types have a simple **3D model and emitters**:

1. Open [DMX setup](DMX-Setup) (**Universe** page).  
2. Edit a fixture type.  
3. Open **3D model & emitters** (setup wizard).  
4. Place **emitters** where light leaves the fixture (lens, pixels, beam).

Place fixtures on the Universe stage map so their room positions match reality.

## Move the camera

| Action | Result |
|--------|--------|
| **Drag** in the view | Orbit around the room |
| **Scroll** | Zoom |
| **Home** | Reset to the default camera |

## Select and place fixtures

- **Left-click** a light to select it.  
- **Left-click** empty space to hide the move/rotate gizmo.  
- **Right-click** a light to show the gizmo. Drag arrows to move it, or rings to rotate fixed lights. Moving heads can be moved here; rotation stays locked.  
- Press **Q** for move or **E** for rotate while the gizmo is visible.  
- Gizmo moves write fixture location, so positions stick with the project and stay in sync with the Universe map.

## Preview options

| Option | Purpose |
|--------|---------|
| **Curtain** | Show or hide a backdrop |
| **Floor outline** | Outline of the dance floor / bounds |
| **Room** | Walls—set width, depth, and height to match the venue |

## When the preview looks wrong

- Emitters missing or on the wrong segment of a multi-pixel fixture  
- Fixture position / rotation wrong on the Universe stage map  
- WebGL unavailable on the machine (Captivate shows a fallback; DMX still works)

---

## Next steps

1. [DMX setup](DMX-Setup) — fix models and stage positions  
2. [Light scenes and splits](Light-Scenes-and-Splits) — program the looks you are previewing  
3. [Movers](Movers) — if you use moving heads  
