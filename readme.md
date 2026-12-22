# SwarSynth Studio Pro v3.0 — Master Edition

![Version](https://img.shields.io/badge/version-3.0%20Master-06b6d4?style=flat-square)
![Dependencies](https://img.shields.io/badge/dependencies-zero-10b981?style=flat-square)
![Web Audio API](https://img.shields.io/badge/engine-Web%20Audio%20API-a855f7?style=flat-square)
![Offline Ready](https://img.shields.io/badge/offline-100%25%20ready-f59e0b?style=flat-square)

A zero-dependency, offline-ready, single-file Web Audio multi-instrument workstation engineered for desktop, tablet, and mobile browsers. Features 6 synthesized Indian and Western instruments, Just Intonation (`12-TET` / `JUST`), a 4-string Plucked Tanpura, a sample-accurate Tabla rhythm engine, per-instrument FX sends, a Mini Piano Roll, and faster-than-real-time Offline Stereo WAV Bounce.

---

## Key Features

### 6 Synthesized Instruments (100% Web Audio API)
- **Concert Grand Piano:** Multi-harmonic additive oscillators + velocity-sensitive hammer transient + dynamic lowpass filter.
- **Concert Harmonium:** Triple reed banks (**Bass**, **Male**, **Female**) + Detuned **Coupler** + delta-time **Auto/Manual Bellows** air-pressure physics.
- **Rhodes Electric Piano:** FM bell tine synthesis with warm stereo tremolo.
- **Analog Poly Synth:** Detuned dual-saw oscillators with resonant filter envelope.
- **Plucked Santoor:** Bright shimmering harmonic pluck with dynamic decay.
- **Bansuri Bamboo Flute:** Pure sine/triangle blend with delayed pitch vibrato and filtered breath noise.

### Indian Classical & Studio Engine
- **Live Tuning:** Instant toggle between **12-TET** and **Hindustani Just Intonation (Shruti)**, plus **440Hz / 432Hz** concert pitch with live retuning of held notes.
- **Plucked Tanpura & Drone:** Switch between a 4-string plucked jvari sequence (*Pa/Ma – Sa' – Sa' – Sa*) and continuous drone, with **SYNC SA** lock to the keyboard tonic.
- **Sample-Accurate Tabla & Rhythm:** Lookahead scheduler with **Teentaal (16)**, **Keherwa (8)**, **Dadra (6)**, **Rupak (7)**, **Modern Beat**, and **Metronome** — complete with **Classic/Variation Theka**, **Laya (`0.5× / 1× / 2×`)**, and **Bayan Meend** pitch-bend.
- **Per-Instrument FX Sends & 3-Band EQ:** Independent Reverb, Delay, and Chorus send levels per instrument, global FX bus, 3-band EQ, soft-clip saturation, and master dynamics compression.

### Recording, Export & Workflow
- **Mini Piano Roll:** Live visual note display with playhead, **1-Bar Count-In**, and **1/16 & 1/8 Quantize**.
- **Export Suite:** Live Stereo **WAV** (`AudioWorkletNode` via `data:` URL — works even from `file://`), **⚡ Offline WAV Bounce** (`OfflineAudioContext`), **Standard MIDI (`.mid`)**, **Validated JSON Takes**, and **Shareable URL Setup Links**.
- **Ultra-Responsive & Accessible:** Multi-touch glissando with strike-velocity & haptics (`VIB`), Web MIDI API support, `ECO` low-power mode, Mobile Landscape Performance Layout, and keyboard-accessible keys (`Tab` + `Enter`).

---

## Keyboard Shortcuts

| Key / Action | Function |
| :--- | :--- |
| `Z X C V B N M , . /` | Lower Octave White Keys |
| `S D G H J L ;` | Lower Octave Black Keys |
| `Q W E R T Y U I O P [ ]` | Upper Octave White Keys |
| `2 3 5 6 7 9 0 =` | Upper Octave Black Keys |
| `Shift` | Hold Sustain Pedal |
| `Space` | Pump Harmonium Bellows |
| `Esc` | Panic (All Notes Off) / Close Guide |

---

## Repository Structure

```text
.
├── index.html                    # Complete SwarSynth Studio Pro v3.0 workstation
├── manifest.json                 # PWA Web App Manifest (optional offline install)
├── sw.js                         # Service Worker for offline caching
├── README.md                     # Project documentation
└── .github/
    └── workflows/
        └── deploy.yml            # Automated GitHub Pages deployment
```

---

## Deploy to GitHub Pages (2 Minutes)

1. **Create a new GitHub repository** and push these files to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Release SwarSynth Studio Pro v3.0"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
2. Go to your repository on GitHub → **Settings** → **Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
4. The included `.github/workflows/deploy.yml` will automatically deploy your site to:
   `https://<your-username>.github.io/<your-repo>/`

---

## Browser Compatibility

| Browser | Audio Engine | Live Stereo WAV | Offline Bounce | Web MIDI |
| :--- | :---: | :---: | :---: | :---: |
| Chrome / Edge (Desktop & Android) | Full | Full | Full | Full |
| Firefox | Full | Full | Full | Partial |
| Safari (macOS & iOS) | Full | Full | Full | N/A |

---

## License

MIT License — free to use, modify, and deploy.