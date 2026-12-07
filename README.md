# 🌕 Tranquility: Moon Landing Simulator

Pilot a lunar lander down to the surface, using limited fuel to land on a pad without crashing. It runs entirely in a single HTML file.

**[▶ Live demo](https://YOUR-USERNAME.github.io/tranquility-moon-landing-simulator/)**

## Features

- **Physics-based descent:** lunar gravity, thrust, fuel burn and rotation with limited RCS propellant.
- **Procedural cratered terrain** with long shadows, and Earth hanging in the black sky.
- **Three landing pads:** ×1 (large and easy), ×2 and ×3 (small and risky). Landing off a pad scores ×0.3.
- **Three difficulty levels:** Rookie, Pilot and Commander, which change fuel and starting speed.
- **Live flight data:** radar altitude, vertical and horizontal speed, attitude, and colour-coded warnings.
- **Dust clouds** kicked up by the engine near the ground, crashes with debris, and a planted flag on success.
- **Best score** saved in your browser.
- **Mobile:** landscape mode with on-screen buttons.

## How to land

Touch down with:
- vertical speed under **3.5 m/s**
- sideways speed under **2 m/s**
- tilt under **10°**

## Controls

| Key | Action |
|---|---|
| W / S | Throttle up / down |
| Z / X | Full throttle / engine cut |
| A / D | Rotate left / right |
| G | Stabiliser on/off |
| C | Change camera |
| Esc | Menu |
| M | Mute |

## Quick tips

1. Cancel your sideways drift first.
2. Get the lander upright (0° tilt).
3. Let it fall, then burn hard at around 300 m.
4. Aim to touch down at about -2 m/s.

## Run it

1. Save the code as `index.html`.
2. Open it in a modern browser. It needs internet to load Three.js.

## Tech

Three.js · WebGL · vanilla JavaScript

## License

MIT
