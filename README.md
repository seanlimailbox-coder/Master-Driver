# Master Driver

**Master Driver** is a cross-platform Max for Live mix-bus processor for **Ableton Live 12 (Max 9)**. This repository is a release hub for compiled packages and documentation.

## Download

- **Latest release:** [Master Driver 1.0.2 (`MasterDriver-MaxForLive-v1.0.2.zip`)](https://github.com/seanlimailbox-coder/Master-Driver/releases/tag/v1.0.2) — ~2.6 MB
- **SHA-256:** `eb23d655a4005851393dc0e9268b1fa7614b48afbb7135bc5844d16decad01be`
- **Platforms:** Self-contained cross-platform `.amxd` device with universal macOS (Apple silicon + Intel) and Windows x64 externals.

## Features

- **EQ** — Broad high and low shelves with adjustable frequency (`High`, `Low`, `Freq`). Continues processing when **Character** is bypassed.
- **Character** — Three-band dynamics and harmonic color (`Amount`, `Color`, `Mix`, `Input`) with L/M/H meters, 60 Hz refresh, and clamped 3-second peak-hold markers. Releases its `151`-sample latency at 48 kHz when bypassed.
- **Limiter** — Nine-mode True Peak limiter (`Impact`, `Contour`, `Force`, `Clear`, `Guard`, `Balance`, `Density`, `Glue`, `Instant`) with `TP`, `Gain`, `Ceiling`, and `0–12 dB` GR metering with 3-second peak hold.
- **Sidechain Drawer** — External sidechain routing (`Mix`, `Gain`) feeding **Character**.
- **Zero-Latency Bypass** — Reports `0` samples latency when both **Character** and **Limiter** are bypassed.

## Included Presets (`Master Driver/Presets/`)

Includes **12 tagged Ableton Live 12 `.adv` presets**:
`Acoustic Glue`, `Air Lift`, `Drum Impact`, `Gentle Tilt`, `Hot Master`, `Light Glue`, `Loud Club`, `Open Master`, `Parallel Mojo`, `Shelf EQ Only`, `Tight Bass Bus`, `Warm Bus`.

## Installation

Extract `MasterDriver-MaxForLive-v1.0.2.zip` and copy the **`Master Driver`** folder into your Ableton User Library:

- **macOS:** `~/Music/Ableton/User Library/Presets/Audio Effects/Max Audio Effect/Master Driver/`
- **Windows:** `%USERPROFILE%\Documents\Ableton\User Library\Presets\Audio Effects\Max Audio Effect\Master Driver\`

Requires **Ableton Live 12** with **Max for Live (Max 9)**. Restart Ableton Live after updating to reload bundled externals and index presets.
