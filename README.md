# Solstice Basin — Golden Dawn

**An ultra-realistic, fully procedural enclosed caldera sea at sunrise — in one self-contained HTML file.**
Towering volcanic peaks ring a glassy ocean basin while the sun climbs out of an eastern mountain pass. Terrain, ocean, sky, mist, clouds, post-processing and the entire soundscape are generated at runtime with GLSL shaders, procedural geometry and the Web Audio API. No models, no textures, no HDRIs, no audio files.

### ▶ **[Launch the live demo →](https://mykelbarua.github.io/solstice-basin/)**

`https://mykelbarua.github.io/solstice-basin/` · desktop or laptop with a WebGL2 browser and sound on for the full effect.

![Solstice Basin at golden dawn](preview.jpg)

> `sunrise.html` — 111 KB, single file. The only external dependency is Three.js r169, pinned through an import map (same version for `three` and `three/addons/`).

---

## Highlights

### 360° mountain basin
- **385 × 385 heightfield** shaping a closed ring of jagged peaks around a central sea: irregular shoreline with rocky coves and headlands, radial buttresses and erosion gullies, a low eastern saddle aligned to the sunrise azimuth, a graded seabed (−42 m basin depth) and 8 sea stacks rebuilt as dedicated high-resolution polar meshes.
- **Custom slope/height rock material** (`MeshStandardMaterial` extended via `onBeforeCompile`): dark wet basalt with specular sheen at the waterline, striated granite on steep faces, moss and scree mid-height, patchy snow catching pink-gold light on upper peaks, wall-aware procedural bump with screen-space derivatives, silhouette rim light, and aerial-perspective fog that samples the live horizon colour in the view direction.
- Directional sun shadows, sky/ground hemisphere fill, and a horizon profile computed from the home viewpoint so the sun *always* breaks over the saddle — not over empty sky.

### GLSL ocean (not a blue plane)
- **8 layered Gerstner waves** (dispersion-derived speeds, 5 vertex-displaced + 3 evaluated per pixel for crisp normals), attenuated by real water depth near shore.
- Dual-octave FBM wind-ripple normal perturbation with glassy slick lanes drifting across the surface.
- Fresnel sky reflection from the analytic scattering model, plus a **ray-marched heightfield pass** that reflects rock silhouettes into the water.
- Mirror-lobe **golden sun-glitter path** with distance-gated sparkle.
- **Beer–Lambert absorption** (shallow turquoise → deep slate-teal), lit seabed with animated caustics, and an aqua scatter halo around every shore.
- Backlit **emerald-gold subsurface scattering** through crests facing the sun, whitecap crest foam, and **crashing shoreline foam rings** driven by a chamfer shoreline-distance texture, so foam hugs sheer stacks as well as coves.

### Sky, clouds, light & atmosphere
- **Rayleigh + Mie scattering sky dome** (phase functions, per-channel airmass extinction) driven live by solar elevation, with an elevation-keyed palette that runs from deep indigo pre-dawn → rose/peach → crisp amber-gold morning (−11° to +24°).
- Limb-darkened solar disc, Mie halo, volumetric-style shaft fans through the pass, faint stars before dawn, and two animated FBM cloud strata lit by density gradients toward the sun (rose-gold undersides, cool lavender tops).
- Four **layered mist ribbons** pooling along the wet cliff bases, undulating in the vertex shader and thinning as the sun climbs.
- HDR pipeline: MSAA ×4 half-float targets → restrained UnrealBloom (threshold-gated so only sun and glints bloom) → screen-space god rays gated on the saddle silhouette → ACES Filmic tone mapping (`OutputPass`) → filmic vignette + fine grain.

### Cameras
- **Free Orbit**: damped OrbitControls with zoom-to-cursor, deep zoom from wave-skimming distance to an eagle-eye view of the whole ring, and collision clamping so the camera never dips underwater or enters a mountain.
- **Cinematic drone presets** with eased transitions (position, look target, FOV) and subtle banking derived from each path's yaw rate:
  1. **Drone Orbit** — slow high-altitude 360° sweep inside the rim, gazing at the rising sun.
  2. **Wave Skim (FPV)** — low glide a few metres above the crests, aimed at the misty eastern pass.
  3. **Ridge Dive** — rises over a pass shoulder, dives into the sunlit basin, pulls back up.
  4. **Cliff Vantage** — gently breathing view from a rim cliff, across foam-fringed water toward dawn.
- **Telemetry HUD** (altitude, distance to nearest shore, FOV, sun elevation, FPS), a **Lens/FOV slider**, and a **Hide UI** cinema mode (`H`).

### Procedural Web Audio engine
- Prominent **Sound On / Off** pill that creates and resumes the `AudioContext` on click, with independent **Master / Waves / Wind** sliders.
- Ocean surf: continuous low-passed brown-noise basin rumble, five staggered stereo-panned pink-noise swells with asymmetric rise → break → recede envelopes and filter sweeps, plus high-bandpassed foam fizz trailing each break.
- Valley breeze (band-passed pink noise drifting across the stereo field) and resonant cliff whispers gusting organically.
- Sparse, distant, synthesized shorebird calls through an echo line, fading in as daylight strengthens.
- **Acoustic altitude & shore coupling**, recomputed every frame: diving low opens the surf and amplifies foam fizz; climbing softens direct waves and lifts high-altitude wind.

---

## Run it

**Live:** open **https://mykelbarua.github.io/solstice-basin/** — nothing to install.

**Locally:** no build step either.

```bash
# option 1 — just open the file
open sunrise.html            # macOS   (xdg-open on Linux, start on Windows)

# option 2 — serve it locally
python3 -m http.server 8080  # then visit http://localhost:8080/sunrise.html
```

You need network access for the Three.js import map (`unpkg.com/three@0.169.0`) and a **WebGL2** browser (current Chrome, Edge, Firefox, Safari). Everything else is generated in-page.

## Controls

| Action | Input |
|---|---|
| Orbit / pan / zoom | Drag · right-drag · scroll or pinch (zooms toward cursor) |
| Sunrise progress (0.00 pre-dawn → 1.00 morning) | Dawn Progress slider |
| Play / pause the sunrise | Play button or `Space` |
| Camera modes | Free Orbit · Drone Orbit · Wave Skim (FPV) · Ridge Dive · Cliff Vantage |
| Field of view | Lens · FOV slider (26°–86°) |
| Quality | Balanced (DPR ≤ 1.5, 2048 shadow map) / Ultra (DPR ≤ 2, 4096 shadow map, extra wave octave, deeper bloom & rays) |
| Sound | Sound On/Off pill; Master · Waves · Wind volume sliders |
| Telemetry HUD | “Telemetry” button (top right) |
| Hide interface | “Hide UI” button or `H` — move the pointer to reveal “Show UI” |
| Reset to the opening view | `R` |

Console tinkerers: the scene exposes `window.SOLSTICE` (`setTime(t)`, `setMode('fpv')`, `snapMode('dive', 20)`, `applyQuality('ultra')`, `camera`, `controls`, `STATE`, `Sound`, …).

## How it works (short version)

| Layer | Technique |
|---|---|
| Terrain | Seeded Perlin/ridged FBM on a 385² grid → ring mask, gullies, 8-patch pass, outer falloff, seabed depth curve; stacks meshed separately on 108 × 26 polar grids |
| Terrain shading | `onBeforeCompile` injections into `MeshStandardMaterial` (albedo/roughness from height + slope + wall-aware noise, derivative bump, rim term, custom aerial perspective) |
| Water | 344² grid displaced by 5 Gerstner waves; fragment pass adds 3 analytic detail waves + 4-tap ripple gradient; 8-tap heightfield shadow march; 9-tap reflection march |
| Shore data | Chamfer distance transform from waterline-crossing cells → `R32F` texture read by ocean foam, aqua fringe and mist |
| Sky | `sphere`-mapped analytic scattering + 2 cloud layers (10+ FBM octaves) + sun disc/halo/shafts |
| Post | `EffectComposer` → RenderPass → UnrealBloomPass → custom god-ray pass → OutputPass (ACES) → vignette/grain pass |
| Audio | 30+ Web Audio nodes: looped generated pink/brown/white buffers, biquads, StereoPanners, gain envelopes scheduled with look-ahead, delay-line bird echo, compressor on master |

## Verified

Tested in headless Chromium (WebGL2 via ANGLE/GLES, software GL) with CDP:

- loads with **zero console messages or page errors**;
- first frame at `t = 0.38` places the sun 0.7° above the measured saddle horizon;
- play/pause, timeline scrub (0.62 → 12.2°, 06:18 “Morning Light”), camera chips, FOV slider, Ultra toggle, telemetry, Hide UI + `H`, and Sound on/off (AudioContext `running` → `suspended`) all exercised;
- collision clamp pushes a camera forced inside a cliff to terrain + 3.2 m and a submerged camera back to +2.15 m;
- drone sweeps, ridge dive, FPV loop, cliff vantage, eagle-eye view and close-up sea stacks reviewed frame by frame.

## Known limits

- Procedural rock reads as strong stylized-CG at arm's length; in extreme close-ups the sea stacks show their procedural nature instead of photoreal micro-detail.
- Three.js is loaded from a CDN (pinned to r169) — offline use requires swapping those two import-map URLs for local copies.
- WebGL2 required; on very old integrated GPUs switch to *Balanced* (or collapse the control deck and hide the UI for maximum frame rate).

![Interface](preview-ui.jpg)

## License

MIT © 2026 Mykel Barua — see [LICENSE](LICENSE).
