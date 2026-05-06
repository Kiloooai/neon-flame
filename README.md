# Neon Flame

Interactive flame simulation. Rising fire particles transition from white/yellow at the base through orange and red to smoke at the top. Wind sliders control horizontal/vertical drift. Click to create fire bursts.

**Live:** https://kiloooai.github.io/neon-flame

## Features

- **Buoyant particles** — Rise with acceleration, simulating heat lift
- **Color gradient** — Life-based: white → yellow → orange → red → smoke
- **Wind control** — Horizontal and vertical drift
- **Mouse burst** — Click to add a burst of flame
- **Glow** — Neon shadow blur on particles
- **Adjustable** — Burn rate (spawn), lift strength, wind X/Y, trail fade

## Visual Behavior

Particles spawn at the bottom, move upward with slight random horizontal spread. As they age, their color shifts from hot (white/yellow) to cool (red/smoke) and they shrink. The background fade creates motion blur trails.

## Controls

| Slider | Effect |
|--------|--------|
| **Burn Rate** | Particles spawned per frame |
| **Lift** | Upward velocity strength |
| **Wind X / Wind Y** | Horizontal and vertical drift |
| **Fade** | Background fade amount (trail persistence) |

- **Clear** — Remove all particles
- **Pause** — Stop simulation

## Running

Open `index.html` directly.

```bash
npx serve .
```

MIT License.
