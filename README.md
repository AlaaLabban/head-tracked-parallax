# Head-Tracked Parallax

A webcam head-tracked "window into a 3D world". Move your head and the scene shifts in real depth,
like looking through a glass pane into a room.

**[Try the live demo](https://alaalabban.github.io/head-tracked-parallax/)** (needs a webcam;
nothing leaves your browser).

![The parallax room in the default Neon Noir theme](docs/hero.png)

A single self-contained web page that tracks your head through the webcam and drives a virtual 3D
camera in real time. As you lean and move, the scene parallaxes convincingly: a webcam-based take on
Johnny Lee's Wii head-tracking demo. I built it to make flat 3D content, including imported CAD
models, feel physically present on an ordinary screen, for demos, galleries and exhibition stands.

## Features

- **Webcam head-tracked parallax.** MediaPipe Face Mesh tracks your head and the virtual camera
  moves to match, always looking at the centre of the scene to create the "window" effect.
- **Auto-calibration and manual recenter.** The neutral head pose is captured on first detection.
  Press `C` to recenter, and `X` to flip horizontal tracking if your webcam mirrors the feed.
- **Stereoscopic anaglyph 3D.** Renders the scene from two eye-offset cameras and composites them
  with a red/cyan (Dubois) colour matrix. View with red/cyan glasses. Eye separation is tunable.
- **Hand cursor (toggle).** Lazy-loads MediaPipe Hands. Your index fingertip drives a glowing 3D
  cursor (X/Y) and palm size sets its depth (Z). With physics on it swats objects; with physics off
  it highlights the nearest shape.
- **Physics (toggle).** Zero-gravity bouncing inside a closed box with cannon-es. The centre object
  stays anchored while the others bounce off the walls and each other.
- **Model loader and scene editor.** Import `.glb`/`.gltf` files (auto-scaled and centred), select
  objects by clicking, transform them with a Move/Rotate/Scale gizmo, edit colour, metalness,
  roughness and scale, add primitives and delete. The camera can be frozen while editing.
- **Iris tracking (toggle).** Switches Face Mesh into refined mode and tracks iris centres instead
  of eye corners for steadier input.
- **Six visual themes.** Neon Noir, Synthwave, Vapor Mint, Solar Flare, Glacier and Monochrome, each
  recolouring the background, fog, walls, reflections, shapes, lights and interface live.
- **Zero install, single file.** Markup, styles and logic all live in one `index.html`; libraries
  load from a CDN.

| Scene editor | Anaglyph 3D |
|---|---|
| ![Scene editor with the torus knot selected and the move gizmo showing](docs/editor.png) | ![Red/cyan anaglyph mode](docs/anaglyph.png) |

![Four of the six themes: Neon Noir, Synthwave, Solar Flare and Glacier](docs/themes.png)

## How it works

**Tracking to camera**
1. The webcam feeds frames to **MediaPipe Face Mesh**, which returns facial landmarks each frame.
2. A **tracking point** is taken as the midpoint between the eyes (outer eye corners, or iris
   centres in iris mode).
3. A **depth proxy** comes from the **inter-ocular distance**, made isotropic by scaling the
   vertical component by `vh/vw`. It grows as you lean towards the camera and shrinks as you lean
   back, and is steadier than MediaPipe's per-landmark z.
4. On first detection the neutral pose (x, y, inter-ocular distance) is stored as calibration. Each
   frame, the difference from calibration maps to a camera offset (`tx`, `ty`) and a lean distance
   (`tz`).
5. The camera **always looks at the scene centre**, so moving your head off-axis reveals the sides
   of the room: the parallax "window" illusion.
6. **Lerp smoothing** separates the noisy per-frame tracking target from the rendered camera
   position, so motion stays fluid.

**Rendering**
- Three.js `WebGLRenderer` with **ACES Filmic tone mapping**, sRGB output, **PCF soft shadows** and
  the pixel ratio capped at 2.
- A **procedural environment map** is generated at runtime with `PMREMGenerator` from a gradient
  sky sphere, so the metallic shapes get reflections without any external HDR file.
- The scene is a **hollow room**: five walls with inset grid lines (the front is left open as the
  window) plus fog for depth, with a torus knot at the centre and metallic shapes around it.
- **Anaglyph:** the scene is rendered from two horizontally offset cameras into two render targets,
  then combined on a full-screen quad by a shader applying the Dubois red/cyan matrices.

## Tech stack

| Layer | Technology | Version |
|---|---|---|
| Markup and styling | HTML5, CSS3 | |
| Logic | Vanilla JavaScript (ES modules, no build step) | |
| 3D engine | [Three.js](https://threejs.org) | `0.160.0` |
| Three.js add-ons | `GLTFLoader`, `TransformControls` (via import map) | `0.160.0` |
| Head tracking | MediaPipe Face Mesh | `0.4.1633559619` |
| Camera and drawing helpers | MediaPipe Camera Utils / Drawing Utils | `0.3.1632432234` / `0.3.1620248257` |
| Hand tracking | MediaPipe Hands (lazy-loaded) | `0.4.1675469240` |
| Physics | [cannon-es](https://github.com/pmndrs/cannon-es) | `0.20.0` |
| Fonts | Google Fonts: Chakra Petch, IBM Plex Mono | |
| Delivery | jsDelivr CDN | |

No package manager, bundler or build tooling is used.

## Requirements

- A modern browser with **WebGL** and **`getUserMedia`**. Chromium-based browsers (Chrome, Edge)
  are recommended for MediaPipe.
- A **webcam** for head tracking.
- The page must be served over **`https`** or **`http://localhost`**. `getUserMedia` needs a secure
  context, so opening the file directly with `file://` blocks the camera.
- An **internet connection** at runtime, since libraries and fonts load from a CDN.
- Optional: **red/cyan anaglyph glasses** for the stereoscopic mode.

## Running it locally

There is no build or install step; serve the folder over local HTTP:

```bash
git clone https://github.com/AlaaLabban/head-tracked-parallax.git
cd head-tracked-parallax
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Any static server works (`npx serve .`, `php -S localhost:8000`).

## Usage

1. Click **▶ Start Camera** and allow webcam access.
2. **Move your head** left, right, up and down, and lean in and out: the scene parallaxes in
   response.
3. Use the **Controls** panel (top right) to toggle Anaglyph 3D, Iris tracking, Physics and the
   Hand cursor, switch theme, or open the **Scene Editor**.
4. Keyboard shortcuts:

   | Key | Action |
   |---|---|
   | `C` | Recenter the neutral head pose |
   | `X` | Flip horizontal tracking direction |

5. **Scene Editor:** click an object (in the scene or the list) to select it, drag the
   Move/Rotate/Scale gizmo, adjust colour, metalness, roughness and scale, add primitives,
   **Import `.glb`/`.gltf`**, or delete. The camera freezes while editing by default.

## Configuration

All tunables live in the `CONFIG` object near the top of the `<script type="module">` block in
`index.html`:

| Parameter | Default | Description |
|---|---|---|
| `SMOOTHING` | `0.12` | Lerp factor for camera motion (lower is smoother but laggier) |
| `SENS_X`, `SENS_Y` | `26`, `22` | Horizontal and vertical head-tracking sensitivity |
| `SENS_Z` | `42` | Lean-in/out (depth) sensitivity |
| `MAX_X`, `MAX_Y` | `5.5`, `4.0` | Maximum camera offset in scene units |
| `Z_BASE` | `7.0` | Resting camera distance |
| `Z_MIN`, `Z_MAX` | `3.5`, `10.0` | Clamp range for lean distance |
| `INVERT_X`, `INVERT_Y` | `false`, `false` | Flip tracking direction (also the `X` key for horizontal) |
| `ROOM` | `16` | Room size in scene units |
| `ANAGLYPH_EYE_SEP` | `0.42` | Stereo eye separation (raise for a stronger 3D effect) |
| `HAND_GAIN` | `0.95` | How far the hand cursor ranges across the room |
| `HAND_RADIUS` | `2.3` | Interaction reach of the hand cursor |
| `HAND_PUSH` | `16` | Impulse strength when swatting objects (physics on) |

Themes are defined in the `THEMES` object; each entry sets background, fog, walls, grid colours,
reflection gradient, shape palette, lights and interface accents.

## Known limitations

- **Camera won't start.** The page must be served over `https` or `http://localhost`; `file://` and
  some embedded preview frames don't grant camera access.
- **Needs internet.** Libraries and fonts load from a CDN; there is no offline build.
- **CAD exports may not appear.** SolidWorks and similar `.glb` exports often lack a proper scene
  graph, use non-standard material extensions or aren't triangulated, so the loader adds nothing
  visible. Re-exporting through **Blender** (import glTF, export glTF/GLB) or
  **[gltf-transform](https://gltf-transform.donmccurdy.com)** fixes it.
- **Performance.** Hand cursor and Anaglyph together roughly double the per-frame work (two
  MediaPipe models and two scene renders). All extras are off by default.
- **Lighting matters.** Strong backlight, low light or extreme angles degrade tracking. Only one face
  is tracked.
- **No face, no motion.** The camera holds still when tracking is lost, which matters for unattended
  displays (see Roadmap).
- **Anaglyph colours.** The anaglyph path skips ACES tone mapping, so colours differ slightly from
  the normal view.

## Roadmap

- **Kiosk mode:** hide all panels for clean exhibition display.
- **Auto-rotate fallback:** slowly orbit the camera when no face is detected.
- **Multiple model slots:** load several models and switch between them without reloading.
- **Caption labels:** show a design name or spec next to the model.
- Further ideas: true off-axis (asymmetric frustum) projection, bloom, Kalman-filter smoothing,
  head roll/pitch/yaw tilt, WebXR, and shareable scene state in the URL.

## License

[MIT](LICENSE)
