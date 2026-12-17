# Abstract Visual Attention & Reaction

**v1.0.0 · Godot 4.7.2 · GDScript · MIT**

Match both contour and color as targets change across four blocks. The display tracks 40 trials and keeps the response area free of controls.

| Start screen | Exercise |
| --- | --- |
| ![Abstract Visual Attention & Reaction start screen](screenshots/cover.png) | ![Abstract Visual Attention & Reaction exercise](screenshots/exercise.png) |

This exercise is part of a modular cognitive training platform. It runs independently and integrates with [Cognitive Games for Odoo 18](https://github.com/domadordelvent/odoo-cognitive-games). It is not a clinical diagnostic instrument. No claim of clinical efficacy is made.

## Quick start

Import `project.godot` in Godot 4.7.2 and press **F5**. For a fresh checkout from a terminal, run the following commands in the repository root.

```sh
godot --headless --editor --import
godot --path .
```

## Odoo integration

Open **Cognitive Games → Play** in [18.0.8.0.0](https://github.com/domadordelvent/odoo-cognitive-games/releases/tag/18.0.8.0.0). The bundled Web export queues completed sessions for the signed-in user. **Results** retains the original JSON and **Statistics** supports longitudinal review. Retries reuse the session ID to prevent duplicates.

![Abstract Visual Attention & Reaction running in Odoo](screenshots/odoo.png)

Desktop sessions are written to `user://cognitive-results/abstract-visual-attention-reaction/`. Set `COGNITIVE_RESULTS_DIR` to change the parent directory.

## Features

- Twelve fixed abstract silhouettes in four colors: blue, yellow, pink, and green.
- Forty stimuli per session, organized into four blocks of ten.
- A new target shape/color combination every ten stimuli.
- Randomized schedules with three target appearances per block and distractors sharing just the shape or just the color.
- Reaction times, response accuracy, error counts, and persistent local history.
- Brief visual error feedback and optional interface sounds with Mute/Unmute.
- Responsive layout, a menu gallery of all twelve shapes, and no network or external runtime dependencies.

## How to play

1. Select **Start Game** and memorize the target's **shape and color** during its three-second preview.
2. Wait for the **3–2–1** countdown. Preparation clicks are ignored.
3. Click anywhere in the game window, except the menu controls, only when **both** the shape and color match the target. Ignore all other figures.
4. Each figure appears for **one second**, separated by a random blank interval of **one to four seconds**. Only the first response to each figure counts. Clicking during a blank interval is a premature response.
5. After every ten stimuli, **NEW TARGET** appears for 1.5 seconds, followed by the next target preview and countdown. The next block uses a different combination.
6. Complete all **40 stimuli in four blocks** to see your results. Select **Session history** from the menu to review the ten most recent completed sessions.

**End test** or losing window focus discards an incomplete session. Mute/Unmute is available during play. Interface actions, session start, and completion have generated audio cues; stimuli, responses, target changes, and error feedback are silent.

### The twelve abstract shapes

The menu's neutral 3 × 4 gallery shows the actual twelve outlines in library order (`abstract_01` through `abstract_12`, left to right, top to bottom). These identifiers are internal labels, not familiar object names to memorize.

The silhouettes combine compact rounded masses, elongated profiles, broad curves, angular cutouts, unequal lobes, and pointed contours. All twelve have fixed coordinates and orientation, with comparable filled areas. Curved edges use sampled cubic Bezier paths; the same polygon renderer draws both the gallery and gameplay figures. Shape and color are independent, giving **48 possible combinations**. Recognition requires the complete shape/color pair.

### Feedback and statistics

A small **red X** appears near the upper-right corner of the stimulus panel for about **400 ms** after an incorrect response: a false alarm, an omitted target, or a premature click. Feedback does not interrupt the session or change stimulus deadlines. Correct hits and correct rejections show no indicator.

Results include hits, omissions, false alarms, correct rejections, premature responses, and accuracy:

```text
Accuracy = (hits + correct rejections) / 40 × 100
```

Premature responses are counted separately. Mean, median, fastest, and slowest reaction times use **correct target responses only**, in milliseconds. Missing reaction-time values appear as a dash. Timing starts at Godot's completed-render callback and uses its monotonic microsecond clock; physical display and input latency depend on your hardware and operating system.

## Install and run

Requires **Godot 4.7.2 Standard** (GDScript; .NET is not required) and a graphics driver supporting Godot's GL Compatibility renderer. No addons, asset downloads, or package installation are required.

```bash
git clone https://github.com/domadordelvent/abstract-visual-attention-reaction.git
cd abstract-visual-attention-reaction
godot --editor --path .
```

Open `project.godot` in Godot and press **F6** for the main scene or **F5** to run the project. To launch directly:

```bash
godot --path .
```

If your executable has another name, replace `godot` in these commands. This repository contains source, not prebuilt application exports.

## Local history and independence

Completed session summaries are stored locally in `user://sessions.json`, with the most recent ten retained. On a standard Linux installation, the dedicated directory is:

```text
~/.local/share/godot/app_userdata/abstract-visual-attention-reaction/
```

Godot respects `XDG_DATA_HOME` when set. Other platforms resolve `user://` through Godot's platform-specific application data directory. Writes use a temporary file and rename; read/write problems are reported in the interface.

This application has its own settings, history, scene, scripts, theme, palette, and audio bus. It does not use the sibling Visual Attention & Reaction application's files or saved sessions. Local history, caches, and generated data are excluded from Git.

## Automated verification

Run these commands from the repository root with Godot 4.7.2 and Python 3 available:

```bash
godot --headless --path . --script tests/run.gd
godot --headless --path . --script tests/errors.gd
godot --path . --script tests/preview.gd
godot --path . --script tests/errors_preview.gd
godot --display-driver headless --audio-driver PulseAudio --path . --script tests/audio.gd
python3 tests/shape_distinction.py
python3 tests/independence.py
```

Run graphical suites sequentially on an active desktop. They use real rendering and injected mouse events, resize the window, and save diagnostic screenshots under `/tmp/abstract-*`. The audio suite requires PulseAudio or PipeWire's PulseAudio compatibility service. Test sessions write temporary history files rather than saving completed sessions into your history. The optional sibling isolation check runs when `visual-attention-reaction/` is present beside this checkout.

See [TEST_RESULTS.md](TEST_RESULTS.md) for verified results and limitations.

## License

The game is released under the [MIT License](LICENSE). DejaVu Sans retains its [font license](presentation/LICENSE.txt). See the [Godot license and third-party notices](https://godotengine.org/license/).
