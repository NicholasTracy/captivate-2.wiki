# Modulation

Modulation adds **motion** to a light scene—smooth pulses, chases, audio-reactive wobble—without rewriting the whole look by hand.

You usually work on this from the **Light Scenes** page. Active modulators appear as small panels (often with a **waveform graph**) above or beside the splits.

## What a modulator is

Think of each modulator as a repeating shape (an LFO) that pushes a parameter up and down:

- **Shape** — sine, square, saw, and similar  
- **Rate** — how fast it moves (often in beats)  
- **Amount / skew / width** — how strong or asymmetric the motion feels  
- **Target** — which split parameter it drives (for example brightness or saturation)

## Music-reactive shapes (Audio Energy & Audio Band)

Two shapes follow live audio instead of a looping waveform:

| Shape | Follows… | Good for |
|-------|----------|----------|
| **Audio Energy** | The shared **Energy** meter from the music-note menu | Whole-song intensity: brightness swells with the drop, washes that breathe with the section |
| **Audio Band** | A **frequency slice** of the spectrum (kick, snare zone, hats, …) | Hit-synced pulses; the live graph often looks like an audio **envelope / waveform** of that band |

**Setup order that stays sane**

1. Get meters moving in [Audio input](Audio-Input) (gain, optional Advanced Music Energy).  
2. Add a modulator, set shape to **Audio Energy** or **Audio Band**.  
3. Assign it to a split parameter (often brightness).  
4. Press **Play** so envelopes advance with the show clock.  
5. Tune that modulator’s sliders (Threshold / Max / Attack / …).

Full block diagrams and plain-English slider tables live on [Audio input](Audio-Input#block-diagram-audio-energy-modulator-light-scenes) (Energy meter + both modulator paths).

**Quick difference**

- **Advanced Music Energy** (music-note menu) changes the show-wide Energy reading for everyone.  
- **Audio Energy** modulator sliders only change how *this* modulator maps that reading.  
- **Audio Band** ignores the Energy meter’s Advanced sliders and listens to its own Low/High cutoffs instead.

## How to add motion (typical steps)

1. Open **Light Scenes** and select the scene you want to move.  
2. Find **Add modulator** / **+** near the modulator row (top-center of the page on many layouts).  
3. Choose a waveform and a musical **rate** (for example every 1 bar, 1/2 note).  
4. Route it to a **split parameter** (the UI lists available targets).  
5. Press **Play** on the status bar so the beat clock runs—many modulators need transport playing to advance.

## Tips that keep gigs calm

- Start with **one** modulator on brightness before stacking many.  
- Prefer beat-synced rates so looks stay musical when BPM changes.  
- If nothing moves: confirm **Play** is on, the scene is active, Master is up, and the modulator is assigned to a parameter that your fixtures actually use.

**Color Organ** is a split block, not an LFO. It maps audio bands to color and position. See [Light scenes and splits](Light-Scenes-and-Splits).

## Modulation vs the mixer

| Tool | Use it when… |
|------|----------------|
| **Modulation** | You want repeating / music-linked motion inside a scene |
| **Mixer** | You need a raw channel override right now ([Mixer](Mixer-and-Live-Control)) |

---

## Next steps

1. [Mixer and live control](Mixer-and-Live-Control) — verify channels live  
2. [MIDI and keyboard](MIDI-and-Keyboard) — map modulator controls  
3. [Visual scenes](Visual-Scenes) — optional synced visuals  
