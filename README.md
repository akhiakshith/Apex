# VOLT STUNT — 3D Browser Stunt Game

[Play the live game](https://apex-black-alpha.vercel.app) · [Visit my portfolio](https://akshith-portfolio-tau.vercel.app) · [Source code](https://github.com/akhiakshith/Apex)

A browser-based 3D stunt-driving game built with HTML, CSS, JavaScript and Three.js. Drive across a night-time stunt course, use ramps to perform flips and rolls, manage nitro, and build a score through clean landings.

## Features
- 3D driving scene rendered with Three.js.
- Ramps and stunt mechanics, including flips and barrel rolls.
- Nitro boost and score tracking.
- Keyboard and on-screen touch controls.
- Static front end with no application build step.

## Controls
| Action | Keyboard | Touch |
|---|---|---|
| Accelerate / front flip in air | W / ↑ | ▲ |
| Brake / back flip in air | S / ↓ | ▼ |
| Steer / barrel roll in air | A / D / ← / → | ◀ ▶ |
| Nitro | Shift / Space | NITRO |

## Run locally
    git clone https://github.com/akhiakshith/Apex.git
    cd Apex
    python3 -m http.server 8000

Open http://localhost:8000.

## Deployment
The game is deployed at https://apex-black-alpha.vercel.app. The project is a static HTML/CSS/JavaScript site; Three.js is loaded from a CDN.

## Project files
- index.html — page structure and Three.js setup.
- style.css — layout and visual styling.
- game.js — driving, controls and stunt gameplay.
- vercel.json — Vercel static-site routing configuration.
