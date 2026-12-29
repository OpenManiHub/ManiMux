# Product video production

[Resource limits and recording pitfalls](#resource-limits-and-recording-pitfalls) · [Accepted product film](#accepted-product-film)

## Resource limits and recording pitfalls

The user's desktop froze repeatedly during earlier work. The cause was not proven.
An uncapped GPU browser capture ran at a reported ~1485 requestAnimationFrame calls
per second without improving useful captured cadence. Never restore
--disable-frame-rate-limit or --disable-gpu-vsync. Prefer the bundled recording.

The launcher binds the renderer and encoder to one permitted CPU core at nice 15.
The systemd scope has a 1536 MiB memory ceiling, zero swap allowance, and requests
60% CPU quota. This host does not delegate the CPU controller to the user manager;
its accepted CPUQuota property alone therefore does not enforce the quota.
throttle.py enforces an additional 60 ms run / 40 ms freeze duty cycle for that
scope. It unfreezes on ordinary exceptions and handled interruption. Do not kill
the supervisor with SIGKILL. If interrupted externally, unfreeze only its exact
scope with `systemctl --user thaw <unit>` before stopping the owned render.

Do not change global CPU/GPU settings, other services, or unrelated processes.
Check the actual scope's memory.max, memory.swap.max, affinity, and cgroup state;
measure rather than inferring all limits from systemd property strings. The V4
render used roughly 170–230 MB at sampled points, not a measured peak guarantee.

The decoder, encoder, OpenCV, and numerical libraries use one thread. Frames
stream directly to FFmpeg. Text caching is bounded. One decoded video frame and
one thumbnail are shared across the 36 wall cells. Blur a small intermediate image
then upscale it. Avoid retaining a full movie as uncompressed images in RAM.

If recording is necessary, first inspect source cadence. Software WebGL + CDP
screencast previously produced choppy motion despite a 30 fps container. A capped
GPU capture can help, but do not run it alongside rendering and desktop-heavy work.
Use isolated browser profiles and demo ports. Never connect hardware or trigger
Prepare/Warmup/Start just to obtain B-roll without explicit authorization.

Select source frames using round(time * source_fps), not int(): floating-point
subtraction can cause duplicated and skipped frame indices. Downsample clips to
the intended output cadence once before repeated composition. No optical-flow
interpolation or capture is needed for the default 30 fps film.

## Accepted product film

| Seconds | Scene |
| --- | --- |
| 0–10 | Staggered falling blocks in Embodiment, Policy, Inference containers |
| 10–22 | Choices connect to adaptation, scheduling/timeline, execution; then GUI/records |
| 22–29 | Intended fresh-chat deployment request |
| 29–54 | Captured doctor, up, status output with character typing |
| 54–63 | Planned Prepare, Warmup, Start; human review, score, save |
| 63–77 | Existing synthetic RoboGUI orbit, captions fading before pullback |
| 77–85 | Continuous pullback into upper-left cell, staggered 6×6 wall |
| 85–92 | Small-image blur, white wash, ManiMux title and slogan |

Use Manrope at varied weights and JetBrains Mono for code. Current palette:
charcoal #121212, panels #1E1E1E, text #F5F5F5, accent #76B900. The closing
background is white with a faint blurred wall. The video wordmark is white on
charcoal and deep green #28513A on the white closing card; the accent remains
#76B900. Use a small number of brand colors rather than tinting every label.

The closing subtitle uses the exact paper title, broken into two lines:

An open-source harness for real-world
manipulation inference and experiment management

The large ManiMux wordmark above supplies the paper's name. The subtitle omits
the redundant MANIMUX prefix and uses sentence case. Its two lines live in
assets/closing-title.txt, read when the closing scene renders.

Blocks fall with acceleration, slight tilt, soft bounce, then settle into stable
rows. Clip entries to the container interior, not across the headline. Commands
have deterministic uneven per-character delays; output follows line by line.
Scene transitions use short eased dissolves. Preserve clear pauses for reading.

The GUI source was captured from an actual synthetic RoboGUI preview. The wall
currently repeats it, synchronized, to study composition and motion. Do not call
these distinct real executions. With real clips, retain per-clip provenance and
use pre-sized proxies; do not create many live browsers or high-resolution decoders.

Historical CLI stdout in assets/inputs/commands.json includes the original local
paths and timing. Do not silently alter it and continue calling it actual output.
Recapture or explicitly label illustrative commands when changing the interface.

The earlier cuts developed the fresh-chat request, deployment lifecycle, typed
commands, architecture opener, falling integration tiles, human evaluation loop,
and video wall. The saved renderer combines them into one coherent cut. Generated
videos and legacy local capture scripts remain under recordings/agent-demo-v*/.

### Website hook-first recut (2026-10-18)

The original film above remains the source master. The homepage and its full-film
player now use the following cut.

| Output seconds | Source seconds | Scene |
| --- | --- | --- |
| 0–11 | 74–85 | RoboGUI → pullback → 36-cell wall; ManiMux title fades in at 7 s |
| 11–85 | 0–74 | Architecture → deployment → human review/score/save → RoboGUI |
| 85–92 | 85–92 | Original white closing card and paper title |

The full recut remains 2560 × 1440, 30 fps, 2760 frames, 92 seconds. Its 11-second
720p proxy plays immediately behind the homepage headline, which fades as the
video's ManiMux title appears. The wall remains repeated synthetic footage,
explicitly disclosed. Do not relabel it as real robot execution.
Use the same throttle/systemd limits with the repository `.venv/bin/python`
(Pillow is required). The script supports `--hook-only` for changing the opening
without re-encoding its existing story/closing segments. Originals are preserved.

### Continuous website hero (2026-10-18)

The homepage uses a single 720p30
synthetic RoboGUI orbit with a 0.8-second seam dissolve (23.2 seconds total).
Keep its headline persistent, separate from the full film’s wall/title sequence.
Use supported-integration wording; do not imply universal policy/inference
compatibility. The hook-first film remains available in the full-film player.
