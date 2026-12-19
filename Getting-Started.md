# Getting started

This page walks you from download to a first working light. Follow the steps in order.

## 1. Download the right installer

Open the [latest release](https://github.com/NicholasTracy/captivate-2/releases/latest) and pick your platform:

| Your computer | File to download |
|---------------|------------------|
| **Windows** | `Captivate.2.Setup.<version>.exe` |
| **Linux** | `Captivate.2-<version>.AppImage` |
| **Mac (Apple Silicon — M1/M2/M3/M4…)** | `Captivate.2-<version>-arm64.dmg` |
| **Mac (Intel)** | `Captivate.2-<version>-x64.dmg` |

**How to check your Mac:** Apple menu → **About This Mac**.  
If it says **Chip: Apple M…**, use **arm64**. If it says **Processor: Intel…**, use **x64**.

## 2. Install

### Windows
Run the setup `.exe` and follow the prompts. Launch **Captivate 2** from the Start menu or desktop shortcut.

### Linux
Make the AppImage executable, then run it (or use your distro’s AppImage helper).

### macOS
Captivate 2 is **not** Apple-notarized, so macOS will warn you the first time. That is expected.

1. Open the `.dmg` and drag **Captivate 2** into **Applications**.  
2. Eject the DMG.  
3. In **Applications**, **right-click** Captivate 2 → **Open** (do not double-click the first time).  
4. Click **Open** when macOS says it cannot verify the developer.

If it still blocks you: **System Settings → Privacy & Security → Open Anyway**.  
Full recovery steps (including “damaged and can’t be opened”): [macOS install guide in the repo](https://github.com/NicholasTracy/captivate-2/blob/Main/docs/MACOS-INSTALL.md).

## 3. Create a project

When Captivate opens, use the top menu:

1. **File → New Project…**  
2. Choose **Empty Project** (blank) or **Default Scenes** (starter looks already built).  
3. Pick a folder and a name. Captivate writes two files side by side (see [Saving projects](Saving-Projects)).

![New project dialog](Captivate_New_Project.png)

You can also **File → Load Project…** to open an existing `.cap` show, or use **Recent Projects**.

## 4. First-run checklist

Do these in order. You do **not** need every feature on day one.

| Step | Where to click | What you should see / do |
|------|----------------|---------------------------|
| **A. Turn on DMX** | Top status bar → **network / ethernet-style** icon (opens **Connections**) | Turn on your USB DMX adapter, or enable **Art-Net** / **sACN** if you use a network node. Set **Universe Count** if you use more than one universe. Close the dialog. The small **dmx** indicator on the right of the status bar should turn **green** when output is live. |
| **B. Patch fixtures** | Left sidebar → **Universe** (often a grid / fixture icon) | Add fixture types, then place fixtures on the stage and set their DMX start address. Details: [DMX setup](DMX-Setup). If you need a definition you do not have yet: [Community fixture library](Community-Fixture-Library). |
| **C. Make a look** | Left sidebar → **Light Scenes** (lightbulb-style icon) | Select or create a scene. Assign fixture **groups** to **splits**. Raise scene intensity. Details: [Light scenes and splits](Light-Scenes-and-Splits). |
| **D. Go live** | Status bar | Press **Play** (transport). Raise **Master** (tall fader, usually lower-left). Confirm fixtures respond. Keep **Blackout** off unless you intend to kill output. |

Optional next: click the **music note** on the status bar to pick an audio input for beat / energy ([Audio input](Audio-Input)), then add motion with [Modulation](Modulation).

## What the status bar is for

Across the **top** of the main window you will usually find:

- **Save / Load** icons — project files  
- **Undo / Redo** — scene and patch edits (not every live fader nudge)  
- **Stop / Play** and **TAP** — show clock and tempo tapping  
- **BPM** number — current tempo  
- A long **beat / progress** strip  
- Small status squares on the **right**: **midi**, **osc**, **dmx**, **link** (hover for a tip)  
- Icons for **Connections**, **settings**, and related menus  

Across the **bottom**: a status message (for example “All is well”) and **BLACKOUT**. **MASTER** is typically a tall fader on the far left.

| Control | Plain meaning |
|---------|----------------|
| **Play / Stop** | Starts or freezes the show clock. While stopped you can still patch and mix. |
| **Tap** | Tap along with the music to set BPM. |
| **Master** | Overall lighting level. Keep it up during a show. |
| **Blackout** | Instant full lighting blackout. |

## Firewall note

If you use **Art-Net**, **sACN**, or **LAN remote**, allow Captivate through the firewall when your OS asks.

---

## Next steps

1. [Saving projects](Saving-Projects) — how your show is stored on disk  
2. [The interface](The-Interface) — sidebar pages and windows  
3. [Connections](Connections) — finish DMX / MIDI / Link setup  
