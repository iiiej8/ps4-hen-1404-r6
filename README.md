<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7a1a24,50:ff2b3d,100:170208&height=200&section=header&text=R1D&fontSize=90&fontColor=ffffff&fontAlignY=35&desc=by%20r6&descSize=24&descAlignY=60&animation=fadeIn" width="100%"/>

<br/>

<img src="https://img.shields.io/badge/version-14.04-ff2b3d?style=for-the-badge&labelColor=170208"/>
<img src="https://img.shields.io/badge/platform-Web%20%2F%20JS-ff2b3d?style=for-the-badge&labelColor=170208"/>
<img src="https://img.shields.io/badge/theme-red%20%2F%20black-ff2b3d?style=for-the-badge&labelColor=170208"/>
<img src="https://img.shields.io/badge/license-MIT-ff2b3d?style=for-the-badge&labelColor=170208"/>

<br/><br/>

**A red-on-black web console build. Falling star field. Live stage rail.**
**Built by r6 — loud, sharp, and on the bench.**

<br/>

<img src="https://raw.githubusercontent.com/r6/R1D/main/assets/preview.png" alt="R1D preview" width="720"/>

</div>

---

## Table of Contents

- [What is R1D](#what-is-r1d)
- [Features](#features)
- [Screenshots](#screenshots)
- [File Layout](#file-layout)
- [Install / Run](#install--run)
- [How It Works](#how-it-works)
- [Configuration](#configuration)
- [Roadmap](#roadmap)
- [Credits](#credits)
- [License](#license)

---

## What is R1D

**R1D** is a red/black themed web build of the **FW 14.04** console stack — rebranded by **r6**.

- **Skin**: black canvas, blood-red accents, glow, monospace readouts.
- **Background**: animated falling star field (canvas, no deps, no libs).
- **Shell**: the original stage runner and REPL bootstrap stay untouched — only the skin moved.
- **Two entry files**: `h.html` and `index.html`, self-contained, no bundler.

> The logic is the original FW 14.04. The face is new. The bench is lit.

---

## Features

| | |
|---|---|
| 🔴 **Red/black palette** | `#ff2b3d` on `#080406`, glow + inner shadow on the button and rail |
| ⭐ **Falling star field** | canvas-driven, parallax drift, twinkle, zero dependencies |
| 🧱 **Stage rail** | live progress bar driven by `/jbstat` — RUN n/N → DONE / STOP |
| 🔒 **Unpressable until ready** | button stays `WAIT` until `/jbstat` reports `page_alive` |
| 🧭 **URL bootstrap kept** | `history.replaceState` pushes `h1 / repl / verbose / slots / primattempts`, then wipes the bar |
| 🎩 **Reduced-motion aware** | `prefers-reduced-motion` kills the star field, keeps the app |
| 📦 **Two files, no build step** | `h.html` + `index.html` — drop on any static host |
| 🧪 **ES5 bootstrap** | the bootstrap runs before anything else and stays ES5 on purpose |

---

## Screenshots

### Landing — R1D hero

<p align="center">
  <img src="https://raw.githubusercontent.com/r6/R1D/main/assets/shot-hero.png" alt="R1D hero screen" width="720"/>
</p>

### Stage rail — running

<p align="center">
  <img src="https://raw.githubusercontent.com/r6/R1D/main/assets/shot-running.png" alt="R1D stage rail running" width="720"/>
</p>

### Done state

<p align="center">
  <img src="https://raw.githubusercontent.com/r6/R1D/main/assets/shot-done.png" alt="R1D done state" width="720"/>
</p>

> Drop your own PNGs into `assets/` and the badges above will pick them up.

---

## File Layout
