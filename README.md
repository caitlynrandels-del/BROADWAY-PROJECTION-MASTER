# VOID // Broadway Projection Master

**Live app:** <https://caitlynrandels-del.github.io/BROADWAY-PROJECTION-MASTER/>


A living background designed to be projected onto a large screen behind a Broadway stage performance.

Single.html file. No dependencies. Canvas-rendered for 4K60 projection.

### Concept
One system, three readings of the same elements:

- **COLLECTOR (subject)** — wireframe/light orb at rule-of-thirds. The subject.
- **FIREFLY-LIKE** — abstract energy motes (not literal bugs) that drift, flicker, and are converted for use
- **STORAGE STRUCTURE** — shelf / orbital ring / trellis that holds converted energy, with Minecraft-style stacking (up to 8 high)

An invisible **mycelium (fungi) dressing** underlies the stage as a force field, influencing drift. Invisible to audience, visible for tech.

Key is **transitions**: the stage doesn't cut, it reorganizes. All positions, scales, and behaviors lerp over 5s.

#### Phases
0. **STORAGE** — collector stores energy in upstage shelf towers
1. **NUCLEUS / GALAXY** — collector = nucleus, energy = orbiting electrons/stars, storage = orbital ring
2. **IVY** — collector = growth tip, energy = buds, storage = trellis with growing SVG vine lines

Auto morph ~45s, but frequency-driven: audio/bass energy and MIDI density accelerate the next morph.

### Why this build for projection
- **Lifted blacks:** Default #0A0A0F charcoal void (pure #000 washes grey on projectors), 2% vignette option
- **Large forms:** 4x scale, 0.25x speed, no blur filters, epilepsy-safe
- **Photographic depth:** foreground bokeh (blur), middleground subject, background structure, 2% parallax
- **Performance:** single <canvas>, <12 particles, 60fps at 3840x1080+

### Show Control (testable now)

No HUD for audience. Tech overlay hidden by default.

**Keyboard:**
- `SPACE / Enter / →` — GO next phase (SM cue)
- `1,2,3` — direct phase jump
- `B` — Blackout (0.8s fade)
- `F` — Freeze
- `M` — Toggle mycelium reveal
- `V` — Cycle void mode: Charcoal / Pure Black / Vignette
- `S` — Spawn burst
- `R` — Reset
- `T` — Tech table overlay (phase, stacks, FPS)

**MIDI:**
- `60-84` spawn firefly-like at mapped X, velocity = brightness
- `36-47` = GO
- `CC1` glow, `CC7` drift, `CC74` vignette

**OSC / QLab:**
```js
window.postMessage({address: '/void/phase', args: [2]})
window.postMessage({address: '/void/go'})
window.postMessage({address: '/void/blackout'})
window.postMessage({address: '/void/spawn'})

## Copyright / License
Copyright (c) 2026 Caitlyn Connor Randels. All rights reserved.

Viewing and interacting with the site at https://ccrandels.com/ is permitted. Copying, modifying, redistributing, or reusing the code, design, data, or concepts (including Oroboro, Orb logic, Unified System, and RMF) without written permission is prohibited.
