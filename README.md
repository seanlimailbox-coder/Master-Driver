# Master Driver 1.0.4 — Max for Live Mix-Bus Processor

> **Latest Release:** [Master Driver v1.0.4](https://github.com/seanlimailbox-coder/Master-Driver/releases/tag/v1.0.4) · [Download `MasterDriver-MaxForLive-v1.0.4.zip`](https://github.com/seanlimailbox-coder/Master-Driver/releases/download/v1.0.4/MasterDriver-MaxForLive-v1.0.4.zip) (`2,653,117` B, SHA-256 `52fc3ee4c0997b7a10db3d4b744f9ef01a21ee6d5cd85f825bf21e8ac1ea1e8d`)

**Master Driver 1.0.4** is a self-contained, cross-platform Max for Live mix-bus processor for **Ableton Live 12 (Max 9)**, bundling universal macOS (`x86_64` + `arm64`) and Windows x64 externals along with **12 tagged Live 12 presets**.

## New Features and Improvements in 1.0.4
- **Sidechain Listen & Refined Sidechain Rail:** Added a Live-matched **SC Listen** headphone button to monitor the external sidechain signal, paired with refined disclosure button dimensions, recessed inactive status light, and light/dark theme-adaptive borders.
- **Right-Click Limiter Oversampling:** Right-click the **Limiter** enable button to select native **`Off / 2× / 4× / 8×`** oversampling. Exposed as an automatable parameter in Live and excluded from presets.
- **Preset-Controlled Sidechain Drawer:** The sidechain drawer open/close state now persists inside Live Sets and `.adv` presets without creating an automation lane.

## Features
- **EQ:** Broad high and low shelves with adjustable frequency (`High`, `Low`, `Freq`). Keeps processing when Character is bypassed.
- **Character:** Three-band dynamics and harmonic color (`Amount`, `Color`, `Mix`, `Input`) with L/M/H meters, 60 Hz refresh, and clamped 3-second peak-hold markers. Releases its 151-sample latency at 48 kHz when bypassed.
- **Limiter:** Nine-mode True Peak limiter (`Impact`, `Contour`, `Force`, `Clear`, `Guard`, `Balance`, `Density`, `Glue`, `Instant`) with right-click `Off/2×/4×/8×` oversampling, `TP`, `Gain`, `Ceiling`, and `0–12 dB` GR metering with 3-second peak hold.
- **Sidechain Drawer:** External sidechain routing (`Mix`, `SC Gain`) feeding Character, plus **SC Listen** headphone button.
- **Zero-Latency Bypass:** Reports `0` samples latency when both Character and Limiter are bypassed.

## Included Presets (`Master Driver/Presets/`)
12 concise, tagged Ableton Live 12 `.adv` presets: `Acoustic Glue`, `Air Lift`, `Drum Impact`, `Gentle Tilt`, `Hot Master`, `Light Glue`, `Loud Club`, `Open Master`, `Parallel Mojo`, `Shelf EQ Only`, `Tight Bass Bus`, `Warm Bus`.

## Installation
Unzip and copy the **`Master Driver`** folder (containing `Master Driver.amxd` and `Presets/`) into your Ableton User Library:

- **macOS:** `~/Music/Ableton/User Library/Presets/Audio Effects/Max Audio Effect/Master Driver/`
- **Windows:** `%USERPROFILE%\Documents\Ableton\User Library\Presets\Audio Effects\Max Audio Effect/Master Driver\`

Requires **Ableton Live 12** with **Max for Live (Max 9)**. Restart Ableton Live after updating to reload bundled externals and index presets.
