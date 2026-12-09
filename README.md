# Spadio: The Earth Information Jukebox

[![CI](https://github.com/prasiddhadshrestha/spadio/actions/workflows/ci.yml/badge.svg)](https://github.com/prasiddhadshrestha/spadio/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Hear a changing planet.** Built for the 2026 NASA Space Apps Challenge by Team Smooth Butter (Prasiddha Das Shrestha and Aoi), Spadio is a browser-based hackathon prototype that turns real NASA Earth imagery into live sound.

* **Live Interactive App:** [https://prasiddhadshrestha.github.io/spadio/](https://prasiddhadshrestha.github.io/spadio/)
* **3D Live Earth View:** [https://prasiddhadshrestha.github.io/spadio/live-earth/index.html](https://prasiddhadshrestha.github.io/spadio/live-earth/index.html)

---

## What It Does

Most Earth data is locked behind visual charts and maps. Spadio explores a simple idea: letting people listen to planetary data directly in the browser.

1. **Image-to-Sound Mapping:** Instead of letting AI invent audio, the browser reads actual NASA imagery and maps visual changes directly to sound (brightness to volume, vertical position to pitch, and color to tone).
2. **2D and 3D Views:** Regional and flat NASA visualizations (CO2 plumes, forest canopy height, night lights, atmospheric rivers) stay in a 2D view (`/`) so they do not distort, while global maps (sea surface temperature and precipitation) are shown on a 3D globe (`/live-earth/index.html`).
3. **Built for Accessibility:** Runs directly on GitHub Pages with high-contrast visuals, spoken narration, and full keyboard controls (`Space`, `[`/`]`, `1`-`5`, `H`, `L`, `?`).

---

## Quick Start

```bash
npm install
npm run dev
```

Visit:
- `http://localhost:5173/` for the 2D view
- `http://localhost:5173/live-earth/index.html` for the 3D Earth view

### Tests & Build

```bash
npm test        # Runs unit tests for audio mapping and image analysis
npm run build   # Builds the static site into dist/
```

---

## NASA Datasets Used
- **NASA SVS 13786**: Data Sonification Framework (Caldwell 73 reference)
- **NASA SVS 5313**: Change in Night Lights 2012-2023 (Black Marble)
- **NASA SVS 5669**: GEOS Aerosols Simulation (Dust, Smoke, Sea Salt)
- **NASA SVS 5011**: Lightning Events Detected from the ISS (2017-2023)
- **NASA SVS 4950**: GEDI Global Forest Canopy Height
- **NASA SVS 5196**: DYAMOND Global Carbon Dioxide Model
- **NASA SVS 4960**: 3D View of an Atmospheric River
- **NASA SVS 5425**: Perpetual Ocean 2 (Western Boundary Currents)
- **NASA SVS 3912**: Global Sea Surface Currents and Temperature
- **NASA SVS 5533**: Air Quality Model Runs
- **NASA SVS 4285 / EIC**: Near Real-Time Precipitation (GPM IMERG) & EIC Mosaic

---

## Team & Credits
- **Team Smooth Butter:** Co-built by Prasiddha Das Shrestha and Aoi for the 2026 NASA International Space Apps Challenge.
- **Imagery & Data:** NASA Scientific Visualization Studio (SVS), Earth Information Center (EIC), and NASA GIBS.
