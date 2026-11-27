# Kripali — Celestial Birthday Keepsake

A luxury, single-page interactive birthday keepsake crafted in **pure HTML5, deep-core modern CSS3, and vanilla JavaScript** with zero external frameworks or libraries.

Designed in an obsidian midnight (`#070609`) and metallic champagne gold (`#e5c17b`) editorial palette, pairing **Cormorant Garamond** with **Plus Jakarta Sans**.

---

## Highlights & Interactive Features

- **CSS Houdini Rotating Gold Borders** — Registered `@property --angle` animating continuous `conic-gradient` metallic shimmers around primary actions, the wax seal, and the Celestial Gift Vault.
- **Live Ambient Spotlight & Magnetic Cursor** — Pointer-tracked `--mouse-x` and `--mouse-y` radial spotlight paired with a smooth lag-interpolated ring cursor (`mix-blend-mode: screen`) and a 60fps ambient golden stardust `<canvas>`.
- **Dual Celestial Alignment** — Editorial glassmorphic showcase exploring Western Sun (**Sagittarius**) and Vedic Moon / Rashi (**Scorpio / Vrishchika**).
- **3D Wax-Sealed Letter** — Interactive envelope featuring an embossed metallic gold `"K"` wax seal that unseals in 3D perspective (`rotateX(180deg)`) to reveal a heartfelt birthday letter.
- **Why I Am Always In Your Corner** — Four-pillar promise grid written with warmth, loyalty, and permanence.
- **Moments In Motion (3D Flip Portrait Gallery)** — 4 editorial `4:5` portrait frames (`photo1.jpg`–`photo4.jpg`) with real-time 3D mouse-tilt, specular sheen, staggered floating + Ken Burns zoom animations, tap-to-flip Oxford English dedications on the reverse, and instant in-browser `"Replace Photo"` uploaders.
- **Celestial Gift Vault & Star-Catching Mini-Game** — Unlocks an interactive night sky where catching all 5 drifting golden celestial orbs unlocks an official personalized **Celestial Keepsake Certificate** and wish-sparks celebration.
- **Synthesized Ambient Soundscape** — Built-in Web Audio API harmonic piano/harp chime engine toggled via the top-right **Sound On / Off** pill (no external audio files required).

---

## Project Structure

```text
Kripali-s-Day-/
├── index.html          # Self-contained single-page keepsake (HTML5 + CSS3 + Vanilla JS)
├── photo1.jpg          # Chapter I portrait
├── photo2.jpg          # Chapter II portrait
├── photo3.jpg          # Chapter III portrait
├── photo4.jpg          # Chapter IV portrait
├── images/             # Backup copies of portraits (kripali1.jpg – kripali4.jpg)
└── README.md           # Project overview and usage details
```

---

## Running Locally or Updating Portraits

1. **Swap Portraits Directly:** Replace `photo1.jpg` through `photo4.jpg` in the root folder with your preferred photos (or use the **"Replace Photo"** button on each frame directly in the browser).
2. **Preview Locally:** Serve the folder with any static HTTP server (e.g. `npx serve .` or Node/VS Code Live Server) and open in your browser.
3. **Host on GitHub Pages:** Enable **Settings → Pages → Deploy from branch (`main` / `/root`)** in this repository to share the live keepsake link.
