# NEON DRIFT

A single-file retro 3D arcade racer built with vanilla WebGL — no libraries,
no assets, no build step. Everything (procedural tracks, flat-shaded meshes,
engine audio) is generated in code.

## Running

Open `race.html` in any modern browser. That's it.

## How to Play

- **Goal:** finish 3 laps ahead of the 3 AI rivals (REX, VEX, ZUM).
- **Enter** — start the race / generate a new track after racing
- **W / ↑** — throttle
- **S / ↓** — brake / reverse
- **A D / ← →** — steer
- **Space** — handbrake drift
- **R** — reset to track
- **M** — mute sound

## Features

- Procedurally generated closed-loop tracks (Catmull-Rom splines, new layout every race)
- Arcade drift physics with a handbrake and DRIFT indicator
- Waypoint AI with curvature-based braking and varying skill
- Flat-shaded WebGL renderer with CRT scanline/vignette overlay
- HUD: lap counter, position, current/best lap time, speedometer, minimap
- WebAudio engine hum and countdown beeps

## Files

- `race.html` — the entire game (HTML, CSS, JS in one file)
