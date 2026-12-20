# Deep Melancholy

An interactive generative net-art & procedural ambient music experience inspired by Rafaël Rozendaal's [deepsadness.com](https://deepsadness.com/).

Zero dependencies, zero audio files, zero build step — open `index.html` directly in any modern browser.

## Features

- **12 Procedural Minimalist Gallery Motifs:** Organic Aperture, Nested Arches, Fractured Disc, Liquid Horizon, Perforated Monolith, Concentric Drift, Figure-Ground, Eclipse Meridian, Optical Ribbons, Archival Window, Rothko Color Fields, and Orbital Tide — paired with **24 curated nocturnal & gallery-fog palettes**.
- **Generative Web Audio Composer (`MelancholyComposer`):**
  - **4 Harmonic Modes (`1`–`4`):** *D Aeolian (Nocturne)*, *F Dorian (Rainlight)*, *A Cathedral*, and *Eb Lydian (Alabaster)*.
  - **3 Procedural Instruments (`T`):** *Glass Harp & Singing Bow*, *Intimate Felt Piano*, and *Bowed Strings Pad*, each routed through a 3.8s stereo cathedral convolution reverb, dotted-eighth air delay, and warm harmonic bass pedal.
  - **Phrase-Arc Algorithmic Melody:** Weighted voice-leading with chord-tone gravity and spatial expressiveness (click height shapes register & brightness; horizontal position shapes stereo pan).
  - **Optional Soft Rain Ambience**, **Volume**, **Space (Reverb)**, and **3 Auto-Drift Paces** (*Still*, *Adagio*, *Flowing*).
- **Museum-Grade Experience UI:**
  - Whisper-quiet adaptive dark/light glass controls, real-time `AnalyserNode` spectrum contour, museum plate caption (palette title, plate number, motif, live chord), and **40-plate History Stack** (`←` / `→`).
  - **Vector SVG** & **2× Retina PNG** wallpaper export, live dynamic SVG favicon, responsive resize re-layout, and WCAG accessibility (`prefers-reduced-motion` support).

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Click` / `Space` / `→` | Generate next composition & note |
| `←` | Return to previous plate in history |
| `M` | Mute / unmute sound |
| `A` | Toggle contemplative Auto-Drift mode |
| `C` | Open / close Sound & Plate Studio popover |
| `T` | Cycle instrument (*Glass Harp → Felt Piano → Bowed Pad*) |
| `1`–`4` | Switch harmonic mode (*Nocturne / Rainlight / Cathedral / Alabaster*) |
| `S` | Save clean SVG artwork |
| `F` | Toggle fullscreen |

## Run Locally

```bash
open index.html
# or serve locally:
python3 -m http.server 8080
```
