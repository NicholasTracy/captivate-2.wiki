# Audio input

Use audio when you want Captivate to follow the music—energy meter, beat sense, optional beat clock, and auto scene matching.

## Open the audio panel

On the **top status bar**, click the **music note** icon. A menu opens for the input device, meters, and analysis settings.

![Audio input settings](Captivate_Audio_Input.png)

## Basic setup

1. Choose your **input device** (audio interface, loopback / desktop audio, or microphone).  
2. Turn **Audio mode** on.  
3. Set **gain** so meters move with the music without sitting pinned at the top.  
4. Play music through that path and confirm energy / beat UI responds.

If nothing moves, the wrong device is selected or the OS is not sending audio into Captivate.

## Two different “audio followers”

Captivate has **two layers**. It helps to keep them separate in your head:

| Layer | Where you set it | What it is |
|-------|------------------|------------|
| **Show energy meter** | Music-note menu (**Level** / **Energy**) | One shared “how intense is the song right now?” value for auto scenes, visualizers, and the **Audio Energy** modulator |
| **Per-modulator audio shapes** | Light Scenes → modulator shape **Audio Energy** or **Audio Band** | Extra sliders that turn that shared energy (or a frequency slice) into motion for **one** look |

Think of the Energy meter as the **weather report for the whole show**, and each modulator as a **local thermostat** that decides how hard *this* light reacts.

---

## Block diagram: from music to the Energy meter

This is what happens under the hood when **Audio mode** is on. You do not need to memorize it—use it when a slider’s name feels abstract.

```mermaid
flowchart TB
  subgraph input [What you hear]
    SRC[Input device]
    GAIN[Input Gain]
    AGC[Auto Gain Control optional]
  end

  subgraph analyze [What Captivate measures]
    LEVEL[Level meter<br/>loudness right now]
    SPEC[Spectrum bands<br/>bass / mids / highs]
    BEAT[Beat pulse + BPM estimate]
  end

  subgraph cook [How Energy is cooked]
    MIX[Blend loudness + spectrum<br/>+ rhythm + tempo feel]
    RHY[Rhythm Emphasis<br/>bass-heavy ↔ rhythm-heavy]
    DYN[Energy Dynamics<br/>how stretched the range feels]
    NORM[Adaptive quiet floor<br/>and peak hold]
    RESP[Energy Response<br/>how fast the steady meter moves]
    ENERGY[Energy meter<br/>0% … 100%]
  end

  subgraph usedby [Who reads Energy]
    AUTO[Auto scene matching]
    VIS[Visualizers]
    MOD[Audio Energy modulators]
  end

  SRC --> GAIN --> AGC --> LEVEL
  AGC --> SPEC
  AGC --> BEAT
  LEVEL --> MIX
  SPEC --> MIX
  BEAT --> MIX
  MIX --> RHY --> DYN --> NORM --> RESP --> ENERGY
  ENERGY --> AUTO
  ENERGY --> VIS
  ENERGY --> MOD
```

### Plain-English: meters

| Meter | Everyday meaning |
|-------|------------------|
| **Level** | “How loud is the cable right now?” Good for setup. Spikes with every hit. |
| **Energy** | “How intense does this *section* of the song feel?” Quieter verses sit low; drops and choruses sit high. Smoother than Level on purpose. |
| **BPM Lock** | “How sure are we about the tempo?” Only matters when **Use Audio Beat Clock** is on. |

### Plain-English: Advanced Music Energy sliders

Turn on **Advanced Music Energy** in the same menu to show these.

| Slider | What it does for you | Under the hood (short) |
|--------|----------------------|-------------------------|
| **Energy Response** | How quickly the Energy meter follows builds, drops, and breakdowns. Higher = snappier; lower = calmer through small bumps. | Speeds or slows how the published Energy value chases the musical estimate. |
| **Energy Dynamics** | How “compressed” vs “wide” the meter feels. Lower often feels punchier (uses more of the 0–100% range); higher keeps changes gentler across a song. | Changes adaptive floor/peak span and how loud vs quiet sections are normalized. |
| **Rhythm Emphasis** | Left = kick/bass/sustained low end matter more. Right = hats, percussion, and bright hits matter more. | Rebalances bass-heavy vs transient/bright ingredients before Energy is published. |

**Tuning cheatsheet**

| Goal | Try |
|------|-----|
| Drops should snap the meter down fast | Raise **Energy Response** |
| Noisy live input makes Energy twitchy | Lower **Energy Response**, raise **Energy Dynamics** |
| Kick and bass should own scene energy | Move **Rhythm Emphasis** left |
| Percussion / bright stuff should matter more | Move **Rhythm Emphasis** right |
| Quiet songs never reach “high energy” scenes | Enable **AGC**, then lower **Energy Dynamics** if you still need more punch |

---

## Block diagram: Audio Energy modulator (Light Scenes)

When a modulator’s shape is **Audio Energy**, it reads the shared Energy meter, then applies **its own** Threshold / Max / Smoothing before moving a light parameter (brightness, hue, etc.).

```mermaid
flowchart LR
  E[Energy meter<br/>from audio menu]
  S[Smoothing<br/>modulator slider]
  T[Threshold]
  M[Max Level]
  OUT[Modulator output<br/>drives a split parameter]

  E --> S --> T --> M --> OUT
```

More precisely: Captivate smooths Energy first, then stretches the useful range between **Threshold** and **Max Level** so values below the floor become “off” and values at/above Max become “full”.

### Plain-English: Audio Energy sliders

| Slider | What you are asking for | Under the hood (short) |
|--------|-------------------------|-------------------------|
| **Threshold** | “Ignore quiet energy below this.” Raise it so soft verses leave the light alone. | Energy below this maps to **0**. |
| **Max Level** | “Treat this energy as full strength.” Lower it so choruses hit 100% sooner. | Energy at/above this maps to **1** (full). Between Threshold and Max is a ramp. |
| **Smoothing** | “How glassy vs sticky should this light follow Energy?” Higher = lazier follow; lower = tighter. | Extra lag on top of the already-smoothed Energy meter. Big jumps and drops are allowed to move a bit faster so breakdowns still feel alive. |

**Tip:** Fix the **music-note Energy meter** first (gain, Advanced Music Energy). Then use Threshold / Max on the modulator so *this* look reacts the way you want—without changing the whole show’s Energy reading.

---

## Block diagram: Audio Band modulator (“audio waveform” / frequency slice)

**Audio Band** is the other music-reactive shape. Instead of the whole-song Energy meter, it listens to a **slice of the spectrum** (for example kick-ish lows, or hat-ish highs). The modulator’s live graph often looks like a **waveform / envelope** of that band.

```mermaid
flowchart TB
  SPEC[Live spectrum<br/>from the audio input]
  LOW[Low Cutoff]
  HIGH[High Cutoff]
  BAND[Average level<br/>inside that Hz range]
  AD[Attack / Decay<br/>rise vs fall speed]
  SM[Smoothing<br/>extra calm after envelope]
  TH[Threshold → Max Level<br/>ignore floor / hit ceiling]
  OUT[Modulator output<br/>drives a split parameter]

  SPEC --> LOW
  SPEC --> HIGH
  LOW --> BAND
  HIGH --> BAND
  BAND --> AD --> SM --> TH --> OUT
```

### Plain-English: Audio Band sliders

| Slider | What you are asking for | Under the hood (short) |
|--------|-------------------------|-------------------------|
| **Low Cutoff** | “Ignore everything below this frequency.” Raise it to drop rumble / sub if you want mid/high action. | Bottom edge of the Hz window averaged from the spectrum. |
| **High Cutoff** | “Ignore everything above this frequency.” Lower it to focus on bass/kick; raise it to include brightness. | Top edge of that same window (kept a minimum gap above Low). |
| **Attack** | “How fast should the light jump *up* when the band gets loud?” Lower = snappier hits; higher = softer rises. | Envelope rise time (in musical time). |
| **Decay** | “How fast should it fall back when the hit is gone?” Lower = short blinks; higher = longer tails. | Envelope fall time (usually a bit longer-feeling than Attack for the same number). |
| **Smoothing** | Extra calm *after* Attack/Decay—good when the band is glittery or noisy. | Second smoothing stage on the envelope. |
| **Threshold** | “Band quieter than this = off.” | Same idea as Audio Energy: floor → 0. |
| **Max Level** | “Band this loud = full.” | Ceiling → 1; between Threshold and Max is the working range. |

**Typical starting recipes**

| Want… | Try |
|-------|-----|
| Kick / bass pulses | Low ~40–80 Hz, High ~120–200 Hz, low Attack, medium Decay |
| Snare / clap zone | Low ~150–250 Hz, High ~2–4 kHz |
| Hats / sparkle | Low ~4–6 kHz, High near the top of the slider range |
| Less twitch on a busy mix | Raise **Smoothing** and a little **Threshold** |

Audio Band does **not** use the Advanced Music Energy sliders. Those only cook the shared Energy meter. Band modulators cook their own frequency window.

---

## Beat clock (optional)

Turn on **Use Audio Beat Clock** if you want Captivate’s tempo to follow audio onsets.

- Prefer **one** main tempo source: audio beat clock, **MIDI clock**, or **Ableton Link**—not all at once. See [Connections](Connections).  
- When audio beat clock is active, use the **BPM** control’s range lock (and/or custom min/max in this menu) so detection stays in a sensible tempo window for your genre.

### Advanced Beat Detection

| Slider | Everyday meaning |
|--------|------------------|
| **Beat Sensitivity** | Higher = more triggers; lower = only clearer hits |
| **Minimum Beat Interval** | Ignores hits closer than this (sets a fastest-tempo floor) |
| **BPM Response** | Higher = BPM estimate follows changes faster (can jitter more) |

With Audio Mode on, status-bar **TAP** can feed a short-lived tempo hint into detection (not saved with the project).

## Using audio with scenes

1. Build looks in [Light scenes and splits](Light-Scenes-and-Splits).  
2. Turn on **auto scene** energy / audio matching when you want hands-free changes (they read the **Energy meter**).  
3. Add [Modulation](Modulation) with shape **Audio Energy** or **Audio Band** for per-look motion.

## Laptop tip

Built-in mics pick up room noise. For DJ / DAW use, prefer a **loopback** or interface feed of the mix.

---

## Next steps

1. [Modulation](Modulation) — add Audio Energy / Audio Band shapes to a scene  
2. [Mixer and live control](Mixer-and-Live-Control) — confirm output while audio runs  
3. [Troubleshooting](Troubleshooting) — if meters never move  
