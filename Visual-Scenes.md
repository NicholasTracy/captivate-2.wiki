# Visual scenes

Visuals are managed from the **Video** sidebar page (visualizer / video workflow).

![Visualizer editor in Captivate 2](Captivate_Visualizer.png)

## Visual scenes list

Like light scenes, you build a bank of **visual scenes** and switch the active one during a show. Visual scenes can include:

- Built-in **visualizers** (audio-reactive graphics)  
- **Effects** and compositing  
- **Media** (images/video) in supported pipelines  

## Sync with lighting

Visualizers read parameters from the **active light scene** so color and intensity can stay aligned with DMX without duplicating every setting.

Practical tip: establish the light scene first, then tune visuals to complement it.

## Visual scene transitions

The visual scene column includes **transition** controls (when multiple visual scenes exist) for crossfade or timed changes between looks.

## Detached visualizer window

Use the status bar **pop-out** icon on the Video page to open the visualizer in a second window for projection or a secondary monitor.

## Streaming / NDI

![Visualizer streaming and output settings](Captivate_Visualizer_Streaming.png)

Advanced output (FFmpeg stream, NDI) is configured from streaming-related UI in the visualizer workflow. Install optional **NDI runtime** in `assets/ndi-runtime/` or system-wide if you use NDI out. See project docs in the repo for streaming diagnostics.

## Auto scene (visual)

Visual scenes have their own **auto scene** toggle and period, independent of light auto scene.
