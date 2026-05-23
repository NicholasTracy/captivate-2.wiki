# Modulation

Modulation is how Captivate animates parameters over time — similar to a synthesizer.

## Modulators

On the **Modulation** page, the **modulators** section (above splits) lists LFOs, envelopes, and other sources. Each modulator can target parameters on splits (amount, phase, sync to beat, etc.).

Typical workflow:

1. Create or select a **modulator**.  
2. Choose what it modulates (which split, which parameter).  
3. Set rate/sync (often beat-synced), depth, and shape.  
4. Use **preview** controls where available to audition on the active split.

## Beat sync

Transport **BPM** and **phase** (from internal clock, Link, or MIDI clock) drive beat-aligned modulators. Ensure **Play** is on during rehearsal so period-based effects match the show.

## Randomization

**Randomizer** controls (where present on the modulation UI) can seed parameter or modulator values for variation. Use undo if an experiment goes wrong.

## Modulation vs mixer

| | Modulation | Mixer |
|---|------------|--------|
| Purpose | Automated / musical control of scene parameters | Manual per-channel DMX override |
| Affects | Abstract params → engine → DMX | Raw channel values |
| Best for | Looks, motion, color evolution | Fixing one stuck channel, testing a dimmer |

## Per-split MIDI

MIDI mappings are per **split index** for base parameters (split 0, split 1, …). Map the same CC to different splits by assigning on each split’s controls in MIDI mode.

See [MIDI and keyboard](MIDI-and-Keyboard).
