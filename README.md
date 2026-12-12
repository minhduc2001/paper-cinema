# Paper Cinema

An Agent Skill for handcrafted **3D/2D pop-up papercraft** scenes, dioramas, games and videos, built with Three.js or
Canvas: procedural printed cardstock, thin lit cut edges, soft world-coloured shadows, springy hinge rises and a
tilt-shift macro lens, plus scripts that capture and audit the result.

<table>
  <tr>
    <td><img src="assets/gallery/spring-gardens.jpg" alt="Spring gardens pop-up world" width="100%"></td>
    <td><img src="assets/gallery/snow-hamlet-night.jpg" alt="Snowy hamlet at night" width="100%"></td>
    <td><img src="assets/gallery/desert-oasis.jpg" alt="Desert oasis" width="100%"></td>
  </tr>
  <tr>
    <td><img src="assets/gallery/range/space-station.jpg" alt="Paper space station" width="100%"></td>
    <td><img src="assets/gallery/range/reef.jpg" alt="Paper coral reef" width="100%"></td>
    <td><img src="assets/gallery/range/paper-ui.jpg" alt="Paper UI screen" width="100%"></td>
  </tr>
</table>

<p align="center">
  <img src="docs/media/popup-rise.gif" alt="The 3D template's countryside folding up from the page" width="560"><br>
  <sub>The bundled 3D template rising from the page (<code>capture.py ... rise:video=3.4,15</code>, rendered without a GPU).</sub>
</p>

## Quick start

```bash
git clone https://github.com/maiductuan/paper-cinema.git
cd paper-cinema
npx serve assets
```

Then open the two starter templates (three.js loads from a CDN, so you need a network connection):

- **3D pop-up world:** <http://localhost:3000/templates/popup-3d/> (arrows / WASD to walk, click to fold the world flat, drag to look)
- **2D pop-up scene:** <http://localhost:3000/templates/popup-2d/>

Useful URL switches: `?size=1080x1920`, `?capture` (no on-screen hint), and on the 3D template `?mood=golden|dusk|night`
and `?diag=key`.

Capture a still of either template (needs Python 3 with numpy and Pillow, `pip install playwright`, and Chrome or
`playwright install chromium`):

```bash
python scripts/capture.py assets overview --page templates/popup-3d/index.html   # -> assets/frames/overview.png
python scripts/capture.py assets overview --page templates/popup-2d/index.html
# Linux / CI without a GPU: WebGL falls back to SwiftShader automatically, or force it:
python scripts/capture.py assets overview --page templates/popup-3d/index.html --gl software --ready-timeout 600
```

## Highlights

- **Paper material model:** thin cardstock (`1.5–3%` of the hero's height), layered ink prints (`P.layer`, `P.parts`,
  `drawnPiece`), one-side lit cut edges, dead-matte shading (`PAPER_CINEMA_PCSS`) and hinged spring rises (`FlapSpring`).
- **3D kit (`assets/lib/paperkit-3d.js` + `templates/popup-3d`):** a three.js harness with the light, tilt-shift lens,
  fixed clock, walking hero and capture hook already wired; you write only `scene.js`. `paper-motion.js` (hinges,
  springs, camera controllers) and `paper-life.js` (weather, flyers, smoke, creatures) plug into it.
- **2D kit (`assets/lib/paperkit-2d.js` + `templates/popup-2d`):** procedural paper, cut outlines and printed marks in
  Canvas 2D, and a pop-up world harness that needs no WebGL (hinged cards, cast shadows, a baked tilt-shift, walking).
- **Sound:** `paper-sound.js` (paper flaps, footsteps) and `paper-music.js` (a felt-piano score) render offline for the mix.
- **Deterministic capture (`scripts/capture.py`):** stills and videos on a fixed clock through headless Chrome:
  WebCodecs H.264 on a GPU, PNG frames otherwise, safe-zone overlays for 9:16, optional audio mix, page-error and
  frame-count checks. Runs on GPU-less Linux / CI with SwiftShader (`--gl software`).
- **Visual QA (`scripts/measure.py`, `scripts/ab_sheet.py`):** exposure, palette, shadow warmth and tilt-shift focus
  gates, and blind side-by-side sheets for critique.

### Guided workflow: narrated films and Reels

`references/narrated-film.md` describes a **workflow** for narrated multi-shot films; it is guidance for the agent, not
a shipped tool. The repo has no script that calls a TTS service or generates `shots.js` / `timeline.json`: you (or
the agent) write those for each project. The workflow covers:

- narration-first timing: synthesize the voiceover, then drive shot cuts, pop-up cues and subtitles from one shot table;
- motivated `WS` / `MS` / `MCU` / `CU` coverage, a shared `posAt(t)` for tracked movers, 9:16 safe-box framing and
  per-shot depth of field;
- restrained effects (a few ambient `paper-life` layers, at most 1–2 bursts);
- voiceover with **Google Cloud Text-to-Speech Chirp 3 HD** voices or, separately, **Gemini TTS**, mixed in FFmpeg with
  sidechain ducking to `-16 LUFS` (true peak `-1.5 dBFS`).

## Install as a skill

```bash
npx skills add maiductuan/paper-cinema
```

Or clone directly into your agent skills folder:

```bash
git clone https://github.com/maiductuan/paper-cinema.git ~/.claude/skills/paper-cinema
# or ~/.gemini/config/skills/paper-cinema
```

## Repository structure

```text
paper-cinema/
├── SKILL.md                  # Core skill instructions & quality checklist
├── references/
│   ├── look.md               # Material, light, lens: the detailed numbers
│   ├── motion.md             # Hinges, FlapSpring, camera controllers, paper-life
│   ├── formats.md            # 16:9, 9:16 Reels/Shorts/TikTok safe areas, video export
│   ├── sound.md              # Paper flaps, footsteps, felt-piano music & -16 LUFS mix
│   ├── narrated-film.md      # Workflow: multi-shot storytelling, CU/MCU framing, TTS voiceover & QA
│   └── ...                   # Structures, mechanisms, procedural art, Three.js, 2D, paper UI
├── assets/
│   ├── lib/                  # paperkit-3d.js, paperkit-2d.js, paper-motion.js, paper-music.js, paper-sound.js, paper-life.js
│   ├── templates/            # popup-3d (harness.js) & popup-2d (harness-2d.js) starters
│   ├── examples/             # Reference scene modules
│   └── gallery/              # Style & range frames
├── docs/media/               # README media
└── scripts/
    ├── capture.py            # Deterministic still & video exporter
    ├── measure.py            # Exposure, palette, shadow warmth & tilt-shift audit
    └── ...
```

## Author & License

Maintained by **maiductuan**. Released under the **MIT License** (see [LICENSE](LICENSE)).
