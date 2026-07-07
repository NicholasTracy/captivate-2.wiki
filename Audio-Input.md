# Audio input

Open the **music note** icon on the status bar to work with sound from your computer, an interface, or a microphone.

Audio powers several features:

- **Energy meter** in the status bar  
- **Auto scene** matching from music loudness  
- **Motion effects** that follow the beat or loudness  
- Optional **beat clock** to drive show tempo from the music  

## Turn audio on

1. Click the **music note** icon.  
2. Choose your **input device** (mic, line in, or “desktop” / loopback where supported).  
3. Turn **Audio mode** on.  
4. Adjust **gain** until the level meter moves with your music.

Use **Auto gain** if levels are uneven; turn it off if the meter pumps too much.

## Energy meter

When audio is on, the status bar shows a small **level meter**. This reflects how loud the input is and feeds features like auto scene **audio** matching and music-linked motion effects.

### Advanced music energy (optional)

Expand **Advanced music energy** to tune how the meter responds:

| Setting | What it changes |
|---------|------------------|
| **Energy response** | How quickly the meter follows changes in loudness |
| **Energy dynamics** | Punchy vs smooth — how sharply quiet/loud moments stand out |
| **Rhythm emphasis** | Whether bass or rhythm drives the reading more |

Defaults work for most rooms. Adjust if auto scene or motion effects feel too sluggish or too jumpy.

## Beat clock (optional)

**Audio beat clock** makes Captivate’s **tempo and beat pulse** follow your music.

Turn it on only when you want the show BPM driven by audio instead of manual tempo, tap, or Ableton Link.

**Important:** Only **one** external tempo source can be active at a time. If **MIDI clock → BPM** is on in [Connections](Connections), turn that off before enabling audio beat clock (and vice versa).

### Advanced beat detection (optional)

Expand **Advanced beat detection** if beats are missed or fire too often:

- **Sensitivity** — how easily a beat is detected  
- **Minimum time between beats** — ignores very fast false triggers  
- **BPM response** — how quickly tracked tempo follows the music  

You can also **tap tempo** on the status bar while audio is on to give beat detection a short hint (not saved with the project).

### BPM range lock (optional)

When **audio beat clock** is on (and MIDI clock or Link is **not** driving tempo), a small **range dropdown** appears under the **BPM** label in the status bar, to the left of the tempo readout.

Use it when you know the genre or tempo window of the material being played. Captivate will prefer BPM estimates inside that range and resolve half-time / double-time mistakes toward the locked window.

| Preset | Typical range |
|--------|----------------|
| **All** | No lock — full detection range |
| **Downtempo** | 80–100 BPM |
| **Hip-hop** | 80–105 BPM |
| **House** | 118–132 BPM |
| **Techno** | 125–140 BPM |
| **DnB** | 168–178 BPM |
| **Hardstyle** | 148–158 BPM |
| **Custom** | Your own min/max (see below) |

**Custom:** choose **Custom** from the dropdown, then open **Advanced beat detection** in the audio menu and set **Custom BPM min** and **Custom BPM max**.

This only affects **audio beat clock** detection. It does **not** limit manual BPM, tap tempo, MIDI clock, or Ableton Link.

## How audio fits with tempo sync

Captivate always keeps time through its internal clock (Ableton Link when enabled). External sources **set** that tempo:

1. **MIDI clock** (if enabled in Connections) — highest priority  
2. **Audio beat clock** (if enabled and detecting beats)  
3. Otherwise — manual BPM, tap tempo, or Link peers  

Beat **timing** nudges from audio onsets only apply when **audio beat clock** is on, not when MIDI clock drives tempo.

## Tips

- Use a **stereo mix** or dedicated output bus if you want the same mix the audience hears.  
- For quiet venues, raise gain slowly to avoid clipping.  
- Auto scene **audio** matching only needs **Audio mode** on — beat clock is separate and optional.
- If audio beat clock hunts between half-time and double-time, try a **BPM range lock** preset that matches your set.

See also: [Light scenes and splits](Light-Scenes-and-Splits) (auto scene), [Connections](Connections) (MIDI clock), [Troubleshooting](Troubleshooting).
