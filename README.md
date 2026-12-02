# Spadio: The Earth Information Jukebox

**Hear a changing planet.** Built for the 2026 NASA Space Apps Challenge by Team Smooth Butter, Spadio is an audio-first instrument that turns NASA Earth imagery into deterministic, real-time synthesized sound in the browser.

* **Live Interactive App:** [https://prasiddhadshrestha.github.io/spadio/](https://prasiddhadshrestha.github.io/spadio/)
* **3D Live Earth Twin:** [https://prasiddhadshrestha.github.io/spadio/live-earth/index.html](https://prasiddhadshrestha.github.io/spadio/live-earth/index.html)

---

## What It Is & Why It Works

Going beyond narrating visual charts or letting AI invent audio, Spadio lets users directly hear planetary data patterns through three core architectural decisions:

1. **Deterministic Web Audio DSP:** An offscreen Canvas scans 48 spatial bands per frame directly in the browser, mapping pixel brightness to volume, vertical position to scale-quantized pitch (Pentatonic, Natural Minor, Whole Tone), and hue to oscillator timbre so every shift in sound reflects real pixel data.
2. **Spatial Fidelity (2D vs. 3D Split):** Flat Cartesian datasets (CO2 plumes, forest canopy lidar, night lights, atmospheric rivers) stay on a calibrated **2D SVS Laboratory Console (`/`)** instead of warping onto a sphere, while the **Three.js 3D Live Earth globe (`/live-earth/index.html`)** handles global sea surface temperature and precipitation radar.
3. **Production Resilience & Accessibility:** Powered by NASA GIBS endpoints supporting cross-origin access with environment-guarded routing for static GitHub Pages deployment, paired with 7:1 high contrast, spoken narration, and full keyboard navigation (`Space`, `[`/`]`, `1`-`5`, `H`, `L`, `?`).

---

## Quick Start

```bash
npm install
npm run dev
```

Visit:
- `http://localhost:5173/` for the 2D SVS Console
- `http://localhost:5173/live-earth/index.html` for 3D Live Earth

### Run Tests & Production Build

```bash
npm test        # Runs 15 unit tests across audio mapping & analysis
npm run build   # Compiles unified multi-page production bundle into dist/
```

---

## Official NASA Datasets Integrated
- **NASA SVS 13786**: Data Sonification Framework (Caldwell 73 reference)
- **NASA SVS 5313**: Change in Night Lights 2012–2023 (Black Marble)
- **NASA SVS 5669**: GEOS Aerosols Simulation (Dust, Smoke, Sea Salt)
- **NASA SVS 5011**: Lightning Events Detected from the ISS (2017–2023)
- **NASA SVS 4950**: GEDI Global Forest Canopy Height
- **NASA SVS 5196**: DYAMOND Global Carbon Dioxide Model
- **NASA SVS 4960**: 3D View of an Atmospheric River
- **NASA SVS 5425**: Perpetual Ocean 2 (Western Boundary Currents)
- **NASA SVS 3912**: Global Sea Surface Currents and Temperature
- **NASA SVS 5533**: Air Quality Model Runs
- **NASA SVS 4285 / EIC**: Near Real-Time Precipitation (GPM IMERG) & EIC Mosaic

---

## Team & Credits
- **Team**: Smooth Butter (NASA International Space Apps Challenge 2026)
- **Imagery & Visualizations**: NASA Scientific Visualization Studio (SVS) & Earth Information Center (EIC)
- **Audio Engine**: W3C Web Audio API deterministic DSP (zero AI hallucinations at runtime)
