<div align="center">

# ⚽ Football Analysis Using AI

Built on the `pitch-replay` engine. **Turn football tracking data, or your own broadcast footage, into an interactive replay with live tactical stats.**

Moving players on an anti-aliased pitch · possession and passes · space control · defensive lines · team shape · speeds and sprints · 1080p MP4 export

[![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e)](LICENSE)
[![uv](https://img.shields.io/badge/packaged%20with-uv-DE5FE9)](https://docs.astral.sh/uv/)
[![Renderer](https://img.shields.io/badge/renderer-skia%20%2B%20pygame--ce-0ea5e9)](#-how-it-fits-together)
[![Detection](https://img.shields.io/badge/extract-RF--DETR%20%2B%20ByteTrack-f59e0b)](#-extract-your-own-clip)
[![No GPU needed](https://img.shields.io/badge/demo-no%20GPU%20needed-64748b)](#-quick-start-five-minutes)

<img src="docs/images/demo.png" alt="Replay of the offline demo with space control, defensive lines and speed labels" width="100%">

<sub>The offline demo: nearest-player space control, defensive lines (25 m / 22 m), team hulls, speed labels and the live HUD.</sub>

</div>

---

## ✨ Highlights

| | Feature | What you get |
| :-: | --- | --- |
| 🎬 | **Instant demo** | Ten seconds of open Metrica tracking data, or a deterministic synthetic clip offline. No GPU, model or footage needed. |
| 🗺️ | **Space control** | Each visible one-metre cell goes to its nearest observed player, shown as team-tinted territory with live shares. |
| 📏 | **Defensive lines** | Line height from each team's own goal line, shown only when the back line is safely in shot. |
| 🔺 | **Team shape** | Width × length and convex-hull area of the players in shot, with the player count `n`. |
| 🏃 | **Speed and sprints** | Smoothed km/h labels per track; sprints turn amber, and each track gets top speed and a sprint count. |
| 📊 | **Running HUD** | Possession share and pass counts through the displayed frame, so seeking works both ways. |
| 🔥 | **Heatmaps and trails** | Whole-clip heatmaps per team and trails that break cleanly at tracking gaps. |
| 🎥 | **1080p export** | The same renderer pipes frames to FFmpeg (H.264, CRF 16); also side-by-side 3840×1080 with the source video. |
| 🛰️ | **Footage → tracking** | Optional extractor: assisted pitch calibration, shot cuts, RF-DETR, ByteTrack, team colours and the ball path. |
| 🧩 | **Open format** | A versioned JSON/Parquet tracking contract in centre-origin metres. Plug in your own importer, detector or layer. |

---

## 🚀 Quick start (five minutes)

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then:

```sh
git clone https://github.com/Mohamed20384/Football-Analysis-Using-AI.git
cd Football-Analysis-Using-AI
uv venv --python 3.12
uv pip install -e ".[dev]"
uv run --no-editable pitch-replay demo
```

That's it: a window opens with a live replay.

- 🌐 The demo fetches ten seconds of open **Metrica** tracking data. If that is unavailable, it uses a deterministic synthetic clip.
- ✈️ Use `demo --offline` to skip the network entirely. The offline demo scripts transfers between three players on each team so possession and pass counts change.
- 💾 The clip is saved to `build/demo`. Downloads and converted clips are cached in `~/.cache/pitch-replay`; set `PITCH_REPLAY_CACHE` to an absolute directory to override it. The cache works from any working directory, and no third-party data or footage is bundled.
- 🐍 Python 3.11+ is supported; 3.12 is the tested development environment.

---

## 🧰 Commands

```sh
# Demo, without opening a window
uv run --no-editable pitch-replay demo --offline --no-view -o build/demo

# Import open tracking data
uv run --no-editable pitch-replay import metrica     --match-id 1       --start 0 --end 60 -o build/open
uv run --no-editable pitch-replay import skillcorner --match-id 1925299 --start 0 --end 60 -o build/open

# Watch it with space control, defensive lines and speed labels
uv run --no-editable pitch-replay view build/demo --control --lines --labels speed

# Whole-clip statistics as JSON
uv run --no-editable pitch-replay stats build/demo

# Export to MP4
uv run --no-editable pitch-replay render build/demo -o build/demo.mp4 --trails --shape --control --lines --labels speed
uv run --no-editable pitch-replay render build/demo -o build/pitch.mp4 --size 1280x720 --start 1 --end 5 --heatmap home --no-hud --no-labels
```

| Command | Purpose |
| --- | --- |
| `demo` | Download open data (or use the offline demo) and open the viewer |
| `import metrica \| skillcorner` | Convert an open-data match window to the tracking format |
| `view` | Interactive replay window |
| `stats` | Whole-clip team means, shape, lines, space, top speed and sprints as JSON |
| `render` | MP4 export (pitch only, or `--side-by-side` with the source video) |
| `calibrate` / `extract` | Build tracking from your own footage *(optional `extract` extra)* |

---

## 🎮 Window controls

| Key | Action |
| --- | --- |
| <kbd>Space</kbd> | Pause / resume |
| <kbd>←</kbd> / <kbd>→</kbd> | Seek −5 / +5 seconds |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Faster / slower: 0.25×, 0.5×, 1×, 2×, 4×, 8× |
| <kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> <kbd>4</kbd> | Set 0.5× / 1× / 2× / 4× |
| <kbd>R</kbd> | Restart |
| <kbd>L</kbd> | Cycle labels: track ID / smoothed speed / off |
| <kbd>C</kbd> | Toggle nearest-player space control |
| <kbd>D</kbd> | Toggle defensive lines |
| <kbd>T</kbd> | Toggle trails |
| <kbd>H</kbd> | Cycle heatmap off / home / away |
| <kbd>S</kbd> | Toggle team shape |
| <kbd>I</kbd> | Toggle HUD |
| Left click | Select a track; clicking empty pitch clears the selection |
| <kbd>Esc</kbd> | Quit |

Resize the window to change the render size. Playback clamps at the ends and pauses at the last frame. Hollow faded rings show unobserved positions.

---

## 🏗️ How it fits together

```mermaid
flowchart LR
    subgraph Sources
        A[Metrica / SkillCorner<br/>open data] --> I[importers]
        B[Synthetic demo] --> C
        V[Your broadcast clip] --> X[extract<br/>calibrate · detect · track · teams · ball]
    end
    I --> C[(Clip<br/>metadata + frames table)]
    X --> C
    C --> S[stats]
    C --> R[Renderer<br/>one RGB image per frame]
    S --> R
    R --> W[pygame window]
    R --> E[FFmpeg pipe → MP4]
```

Importers and the synthetic demo produce a `Clip`: metadata plus a typed frames table. See [the tracking contract](docs/tracking-format.md) for the versioned JSON/Parquet schema, centre-origin metre coordinates, visibility semantics and shot segments. Stats consume the clip. `Renderer` draws one RGB image; pygame displays it, and the exporter pipes it to FFmpeg. You can replace an importer or add a renderer panel without bringing video models into the viewer.

```text
src/pitch_replay/
├── cli.py          # pitch-replay entry point
├── importers.py    # Metrica / SkillCorner via kloppy
├── synthetic.py    # deterministic offline demo
├── tracking.py     # Clip + JSON/Parquet contract
├── stats.py        # possession, passes, shape, lines, space, speed
├── renderer.py     # skia pitch, layers and HUD
├── viewer.py       # pygame window + controls
├── playback.py     # clock, seeking, speeds
├── export.py       # FFmpeg/libx264 pipe
└── extract/        # optional footage → tracking pipeline
```

The HUD's possession share and pass counts are running totals through and including the displayed frame, precomputed so seeking works in either direction. Possession percentages count only frames with a known owner; no ownership data yet is shown as a dash. Same-team ownership changes count as passes, ignoring no-owner frames between them. `stats` / `stats.summary()` keep reporting whole-clip totals. Heatmaps also cover the whole clip; selected-track speed and distance reflect the displayed frame. Team hulls and trails use observed samples in usable frames, with trails broken at gaps. A zero-frame clip draws a normal empty pitch.

---

## 📐 Position statistics

`view` and `render` accept `--control`, `--lines` and `--labels id|speed|off`; `--no-labels` is an alias for `--labels off`. The full HUD shows `SPACE (visible now)` and `SHAPE (now)` for the current frame. The compact side-by-side HUD adds space shares when control is on. `stats` prints whole-clip team means, separate shape (`frames_measured`), line (`line_frames`) and space (`space_frames`) frame counts, smoothed top speed and sprint counts per track as JSON; a single line on stderr says whether attacking directions come from metadata, were inferred, or are unknown. Undefined JSON measurements are null.

<details>
<summary><b>🗺️ Space control</b></summary>

<br>

Space control assigns each visible one-metre cell to its nearest observed player. It is nearest-player, not a physical model: acceleration, facing, velocity and reaction time are ignored. It needs at least three observed players per team. Exact ties stay unassigned; shares use all visible cells, so they can sum to less than 100%. Control tints fall back to warm home / cool away when translucent kit colours are too similar; HUD swatches identify the pair. Extracted camera footprints limit shading; missing camera coverage hides control. Open tracking without a view table uses the full pitch only when `source_video` is null. Older extracted folders with `source_video` but no `view.parquet` have unknown coverage: control and lines stay hidden. Re-extract them to obtain camera footprints.

</details>

<details>
<summary><b>🔺 Team shape and attacking direction</b></summary>

<br>

Team shape is of the players in shot (`n` is shown): width is the y extent, length is the x extent, and area is the convex hull area. At least four players must remain. When directions are known, the deepest player is excluded only inside his own penalty area and at least three metres behind the next player.

Direction is explicit in `home_attacks`, or inferred from the median team mean-x difference (at least three metres, with four observed players per team). Each 10-second window with at least 25 valid frames must agree in sign and have at least a three-metre median separation. A change of ends or ambiguous window leaves direction unknown. Inferred lines carry `*`, and both HUDs say "direction inferred". Interleaved teams may leave direction unknown.

</details>

<details>
<summary><b>📏 Defensive lines</b></summary>

<br>

Defensive-line height is the deepest remaining player's distance from his own goal line. Lines are hidden when the back line may be out of shot: extracted views must contain points five metres behind the candidate line at both touchlines (0.5 m inside each touchline). On a typical broadcast camera defensive lines are often hidden because this full-width rear margin is out of shot. This conservative visibility margin is a heuristic, not proof every defender is visible.

Unknown direction also hides lines. Set `extract --home-attacks left|right` when known; right means home attacks toward +x. A single direction applies to the whole clip; split clips at changes of ends.

</details>

<details>
<summary><b>🏃 Speed and sprints</b></summary>

<br>

Speed labels show whole numbers with a smaller `km/h` unit, pale cyan below the sprint threshold and amber at or above it. The HUD identifies the label mode as `labels: speed (km/h)`. Speeds come from centred displacement over a 0.6-second window, requiring every intervening frame to be present, observed and usable. Window edges, gaps and speeds above 12 m/s are blank.

Sprints merge above-threshold samples separated only by unknown (NaN) speeds; any measured speed below 7 m/s splits a run. At least one second of measured above-threshold frames is required; unknown time does not count. Short bursts and sharp turns can be reduced by smoothing. Selected-track sprint counts cover the whole clip and are labelled accordingly. All new statistics use home/away observations only; unknowns, referees, balls and carried positions contribute nothing.

</details>

---

## 🎥 Extract your own clip

Got broadcast footage? The optional extractor turns it into the same tracking format.

```mermaid
flowchart LR
    F[Broadcast clip] --> CAL[Assisted pitch<br/>calibration]
    CAL --> SH[Shot cuts]
    SH --> DET[RF-DETR<br/>detection]
    DET --> TR[ByteTrack]
    TR --> TM[Team colours]
    TM --> BL[Ball path]
    BL --> OUT[(tracking/)]
    OUT --> VW[view · stats · render --side-by-side]
```

```sh
uv pip install -e ".[dev,extract]"
uv run --no-editable --extra extract pitch-replay calibrate YOUR_CLIP.mp4 -o build/calibration.json
uv run --no-editable --extra extract pitch-replay extract YOUR_CLIP.mp4 -o build/tracking --calibration build/calibration.json
uv run --no-editable pitch-replay view build/tracking
uv run --no-editable --extra extract pitch-replay render build/tracking -o build/side.mp4 --side-by-side
```

Use a continuous main-camera wide shot and check the mapping. Bring your own footage; its rights are your responsibility. The far touchline is negative y, at the top of the rendered pitch; near is positive y. Calibration anchors default to every four seconds. [The walkthrough](docs/extract.md) explains controls, CPU/GPU selection, caches, optional model adapters and limits.

<details>
<summary><b>More extraction details</b></summary>

<br>

- Side-by-side export defaults to 3840×1080 and uses numpy composition with the same stock FFmpeg/libx264 pipe as pitch-only export. Each pane is 1920×1080; source annotations are drawn after resizing and the pitch has a compact HUD.
- Display colours preserve readable contrast; original kit colours stay in metadata.
- Pre-placed calibration points require clicks, nudges or Enter confirmation.
- Geometric validation rejects degenerate/reflected fits and high leave-one-out error; four-point fits and one-sided propagation report unknown error.
- Unusable segments distinguish camera-away shots from missing pitch mapping.
- [Extension examples](docs/extending.md) cover detectors, pitch mappers, stats and renderer layers.

</details>

---

## 🎞️ Video export

Video export uses the stock `imageio-ffmpeg` wheel and its bundled executable; no encoder build is needed. `imageio_ffmpeg.get_ffmpeg_exe()` resolves it and honours `IMAGEIO_FFMPEG_EXE` if you supply a different FFmpeg with `libx264`. The exporter does not change the environment or gate executables by licence.

| Setting | Value |
| --- | --- |
| Codec | H.264 (`libx264`) |
| Quality | CRF 16, preset medium |
| Pixel format | `yuv420p` |
| Frame rate | the clip's own |
| Size | positive, even dimensions (default 1920×1080) |

Import and export windows are start-inclusive and end-exclusive, with nonnegative finite seconds and an end no earlier than the start; bounds beyond the clip clamp to its end. Failed exports leave no partial video and preserve any existing destination.

---

## ⚠️ Limits (read before you quote a number)

- Measurements cover tracks **while on screen**, not an entire match or a named player's total.
- Carried positions draw faded and add no statistics. Missing frames, unusable camera segments and implausible jumps add no speed or distance.
- Empty frames and clips without a ball remain valid; possession is unknown when no observed player is near an observed ball.
- The nearest-player heuristic and rough ownership-change pass counts are not reliable event annotations.
- A team needs three noncollinear observed players for a hull.
- No named identity, offside or event recognition is implemented.

<details>
<summary><b>📡 Open-data note: SkillCorner visibility flags</b></summary>

<br>

SkillCorner's open feed includes extrapolated positions. kloppy 3.19 drops its detection flags, so `import_open_data` restores those flags from the file kloppy already cached before converting the clip, without a second download. When kloppy supplies the flags, restoration is skipped. Direct `clip_from_kloppy` calls with SkillCorner datasets must preserve player `other_data["is_detected"]` and frame `other_data["ball_is_detected"]`; datasets without that visibility provenance are rejected rather than treated as measured.

</details>

---

## 🧭 Roadmap

Space control by time-to-reach, per-half attacking direction, pressure on the ball carrier, jersey numbers, validated football events, a web viewer and more. See [ROADMAP.md](ROADMAP.md). None of these items are claimed as current features.

---

## 🛠️ Development

Run the tests from the repository root:

```sh
SDL_VIDEODRIVER=dummy uv run --no-editable --extra extract pytest -q
uv run --no-editable --extra extract pytest -m models -q   # downloaded model weights (opt in)
uv run --no-editable pytest -m network -q                  # live open-data download (opt in)
```

The live download test uses a fresh temporary cache and is deselected by default; the renderer budget test runs by default (threefold allowance under `CI`). No display is needed for tests. Development used kloppy 3.19.1, skia-python 144.1, pygame-ce 2.5.8 and imageio-ffmpeg 0.8.1; resolved versions are in `uv.lock`.

Non-editable development runs watch `src/**/*.py` in uv's build cache key, so source changes rebuild the local wheel. If an older cached install persists, run `uv pip install --refresh-package pitch-replay --reinstall-package pitch-replay ".[dev,extract]"`.

<details>
<summary><b>🩺 Troubleshooting</b></summary>

<br>

- **`No module named pitch_replay` on macOS.** On some macOS setups files in `.venv` are hidden, so Python ignores an editable install's `.pth` file. Run `uv run --no-editable --extra extract ...` (omit `--extra extract` for the viewer). Pytest also sets `pythonpath = ["src"]`.
- **Extras disappear.** `uv run` synchronizes selected extras; use `--extra extract` or `--no-sync` after installing extraction dependencies.
- **Headless machines.** Set `SDL_VIDEODRIVER=dummy`; interactive calibration still needs a normal display.

</details>

---

## 📜 Licence

The project is **MIT** (see [LICENSE](LICENSE)). Neither the default nor extract install imports a GPL/AGPL Python dependency; LGPL pygame-ce is allowed. The BSD-licensed imageio-ffmpeg Python wrapper runs the wheel's GPL FFmpeg build as a separate program, so that executable has its own redistribution obligations: redistributors must follow its licence or supply their own appropriately licensed build. No model weights or footage are bundled. User-installed AGPL adapters are a separate explicit opt-in. See the [dependency notes](docs/dependencies.md), which include the optional environment, and [FFmpeg licensing](https://ffmpeg.org/legal.html).

## 🙏 Credits

The `pitch-replay` engine behind this project was created by **[Sujar Henry](https://github.com/Sujar-Henry/pitch-replay)** and is shared here under the MIT licence. Open tracking data comes from [Metrica Sports](https://github.com/metrica-sports/sample-data) and [SkillCorner](https://github.com/SkillCorner/opendata), loaded with [kloppy](https://github.com/PySport/kloppy).

<div align="center">

<br>

**If this helped you, give it a ⭐**

</div>
