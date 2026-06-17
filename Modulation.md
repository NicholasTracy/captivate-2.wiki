# Modulation

Modulation is how Captivate **animates** your lights over time — like automatic waves on a synthesizer.

## Motion effects

On the **Modulation** page, the **motion effects** section (above splits) lists LFOs and other sources. Each can target parameters on splits (depth, timing, beat sync, etc.).

Typical workflow:

1. Create or select a **motion effect** (+ button).  
2. Pick a **shape** (sine, ramp, random, music-linked, …).  
3. Connect it to parameters on a split (hue, position, intensity, …).  
4. Drag the **graph** to shift timing; use shape sliders to fine-tune.

Click the **?** help on the motion effects header for a full walkthrough.

## Beat sync

Transport **BPM** and **beat position** (from internal clock, Link, MIDI clock, or audio beat clock) drive beat-aligned motion. Press **Play** during rehearsal so beat-synced effects match the show.

See [Connections](Connections) and [Audio input](Audio-Input) for tempo sources.

## Music-linked motion

Some shapes follow **live audio** (energy or onsets). Turn **Audio mode** on in the audio menu so the engine hears your music.

## Randomization

**Randomizer** controls (where shown on a split) can add variation to parameters. Use **Undo** if an experiment goes wrong.

## Modulation vs mixer

| | Motion effects | Mixer |
|---|----------------|--------|
| Purpose | Musical, automated scene animation | Manual per-channel DMX |
| Affects | Scene parameters → engine → DMX | Raw channel values |
| Best for | Looks, motion, color evolution | Testing one dimmer, quick fix |

## Per-split MIDI

MIDI mappings are per **split** for base parameters. Map the same knob on each split if you need independent control.

See [MIDI and keyboard](MIDI-and-Keyboard).
