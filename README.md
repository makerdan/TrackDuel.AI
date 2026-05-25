# TrackDuel — Audio Comparison Engine: Code Analysis

## Overview
TrackDuel is a **4,214-line**, single-file web application (**HTML + CSS + JavaScript**) for comparing **up to 6 audio tracks** side by side. It’s built entirely with the **Web Audio API**.

- **No external JavaScript libraries**
- Only **Google Fonts** and **Font Awesome** are loaded via CDNs

---

## Architecture

### File Structure (Single File)
- **Lines 1–71:** CSS (about **700 lines** when unminified), inside a `<style>` block
- **Lines 74–550:** HTML markup (app shell, UI components, modals)
- **Lines 551–4211:** JavaScript (about **3,660 lines**), all logic in a single **IIFE**

### Code Pattern
- **Vanilla JS**, no framework
- All state managed via **module-scoped variables** inside an **IIFE**
- Uses a `$()` shorthand for `getElementById`

---

## Key Features (with Code References)

| Feature | Key Functions | Lines |
|---|---|---|
| **Audio engine** | `initEngine()`, `activateEngine()`, `startPlay()`, `pausePlay()` | 800–850, 1550–1585 |
| **File loading** | `handleFiles()`, `decodeFile()`, `analyzeBufferAsync()` | 1048–1105, 3887–3931 |
| **Track management** | `addTrack()`, `removeTrack()`, `buildCard()` | 1061–1201, 1366–1435 |
| **A/B + blind modes** | `setMode()`, `switchActiveTrack()`, blind-order shuffle | 1305–1495 |
| **Loudness matching** | `recalcGainOffsets()`, `updateGainOffsetLabels()` | 919–957 |
| **Null test** | `toggleNullTest()`, `computeNullBuffer()`, `drawNullTestWaveform()` | 2463–2716 |
| **Crossfade A/B** | `toggleCrossfade()`, `applyCrossfadeGains()` (equal-power) | 2718–2826 |
| **Waveform overlay** | `toggleOverlayMode()`, `drawOverlayWaveform()`, `drawDiffRibbon()` | 2171–2461 |
| **3-band isolator** | `engageBandSolo()`, `createBandSoloNodes()` (LP/BP/HP filters) | 2828–3015 |
| **Spectrum analyzer** | `drawSpectrumAnalyzer()` (log freq axis, dB scale) | 3017–3149 |
| **Spectrogram** | `drawSpectrogram()` (scrolling, log-frequency, custom colormap) | 3151–3298 |
| **Peak/RMS meters** | `drawMetersTab()` (per-track vertical meters, peak hold, clip) | 3300–3472 |
| **Stereo correlation** | `drawStereoFieldTab()` (Lissajous plot + correlation meter) | 3474–3701 |
| **Scoring + export** | `buildScoringPanel()`, `generateReport()`, `exportReport()` | 1661–1878 |
| **Keyboard shortcuts** | Global `keydown` handler (Space, 1–6, B, L, I, O, V, N, Z/X/C, etc.) | 4156–4180 |

---

## Strengths

- **Zero dependencies**
All audio processing, visualization, and UI is custom-built (no Tone.js, Wavesurfer.js, Chart.js, etc.). Keeps the bundle small and CSP-friendly.

- **Advanced audio tooling**
Feature set comparable to commercial tools:
- null testing
- equal-power crossfade
- LUFS-based loudness matching
- 3-band frequency isolation
- stereo correlation analysis
- scrolling spectrogram

- **Well-designed gain routing**
`updateGains()` handles mode-dependent gain (free, A/B, blind, null-test, crossfade) and uses `linearRampToValueAtTime` for click-free transitions.

- **Crisp canvas rendering**
Uses `devicePixelRatio` to keep canvases sharp on high-density displays.

- **Consistent modal UI**
Avoids `alert()`, `confirm()`, and `prompt()`; uses a centralized `showModal()` approach.

- **Comprehensive reporting**
`generateReport()` outputs detailed text reports including:
- per-channel RMS and peak
- dynamic range
- DC offset
- clip count
- stereo balance
- scoring data

- **Strong UX patterns**
Includes:
- welcome panel with accordion feature cards
- loading overlay with progress
- memory usage tracking + warnings
- duplicate filename detection
