# ManiMux wall footage — contributor kit

[Use with a local agent](#use-with-a-local-agent) · [What to return](#what-to-return) · [Shot contract for the editor](#shot-contract-for-the-editor) · [Portable capture paths](#portable-capture-paths) · [Submission manifest](#submission-manifest)

Give this complete folder (or its ZIP) to a colleague. It contains a self-contained
agent skill, capture guidance, an optional X11 recorder, and a validator/packager.
It has no model weights, footage, host credentials, or absolute station paths.

**We need real trained-model execution trajectories on physical robots:** actual
model inference produces actions, ManiMux executes them, and the footage shows the
resulting physical motion. Generic robot motion, scripted demonstrations, teleop,
trajectory replay or predicted-but-unexecuted paths do not qualify as primary takes.
The physical camera, robot/action visualization, active model identity and genuine
inference activity must all be visible together throughout the nominated interval.

## Use with a local agent

Extract it, then place `manimux-wall-capture/` under the local ManiMux project's
`skills/` if the agent supports that convention. If it uses another skill
location, use that location. It can also simply read the extracted `SKILL.md`.
Do not overwrite a different installed version without checking it.

Paste this prompt into the colleague's agent:

> Read the attached/extracted manimux-wall-capture/SKILL.md and apply it to this
> local ManiMux station. Inspect our actual robot, model, inference configuration,
> GUI and available recorder. Help us produce one or two clean 30–60 second RoboGUI
> clips for the ManiMux multi-embodiment video wall, with a continuous 12–20 second
> nominated execution interval in each. Use 1080p30 when smooth, or 720p30 if needed.
> The required subject is a real model's execution trajectory: verify the actual
> checkpoint, inference outputs and physical execution belong to this run. Show
> the GUI action/trajectory view, live physical camera, active model identity and
> genuine live inference status together throughout the nominated interval;
> distinguish predicted chunks from executed commands or measured motion. Do not
> substitute scripted paths, teleoperation, replay or a synthetic animation.
> Coordinate physical actions with the operator; do not start robot motion yourself
> unless explicitly authorized. Record actual provenance and any limitations, then
> validate and package the submission ZIP. Return the ZIP path for me to forward.

The agent should adapt to the local checkout and tools. It must not assume the
coordinator's port, YAM embodiment, interpreter or managed CLI exists here.
The local operator runs the task. The agent handles recording and packaging.

## What to return

One station-labelled ZIP produced by `scripts/submission.py pack`: clean GUI clips,
manifest, technical validation report and SHA-256 list. Optional synchronized
external camera and human evaluation/save footage may be included. Keep originals
locally. Send the ZIP to the coordinator; the coordinator will aggregate them for
the final editor. No rendering of the wall is required from contributors.

Python 3 and FFmpeg/ffprobe are required for the helper scripts. The recording
method itself is chosen for the local OS; X11 helper use is optional. No special
agent connector or repository-specific Python environment is required for packaging.

## Shot contract for the editor

| Shot | Requirement | Composition |
| --- | --- | --- |
| Primary GUI | Required; 30–60 s preferred, ≥12 s useful execution | Full clean RoboGUI with fixed view, visible robot/object camera, task/run state |
| External robot | Optional; same take | Fixed landscape view, both gripper/work area visible, no fast pan |
| Evaluation | Optional; 10–30 s preferred | Human reviews result, enters honest score and saves; actual visible acknowledgement |

Keep 3 seconds of handles where possible. Nominate in/out in seconds from the
submitted file's first frame, not wall-clock time. The main interval should show
meaningful continuous model-driven manipulation (approach, grasp, move, place), not only idle
waiting or a rotating 3D model. Never trim around a failure to claim success. A
failure can be useful footage when labelled accurately.

Show the real model's action/trajectory visualization alongside its physical
execution. If unavailable, resolve that gap before submitting a primary take.
Keep the visualization type explicit:
predicted future chunks, executed controller commands, and measured robot motion
are different evidence. Do not play back a prerecorded path, use a scripted
trajectory or manually teleoperate while labelling it as model-generated execution.

Keep composition consistent across takes on the same station. Do not force every
embodiment into the YAM layout: fit the relevant arms/mobile base into view and
retain the camera panel that best shows the physical task. Preserve readable
operator controls while giving the scene most of the available space. Avoid
pointer motion over the action, tooltip popups, menus, scrolling and viewpoint
orbit during the nominated interval.

1080p30 native is enough for small wall cells and a full-screen lead shot. 1440p30
native is preferable when already available. Do not record 60 fps unless the
station already sustains it without affecting control. 720p30 is valid for smaller
tiles; identify it as such. Do not pad or upscale screenshots into a fake higher
resolution. Capture an appropriate viewport rather than stretching the image.

For an optional external clip, record `offset_from_gui_seconds`: the external
clip's first frame time minus the GUI clip's first frame time. Example: if the
external recording starts 2 seconds later, offset is +2; an event at GUI time 8 s
appears at external time 6 s. Use a shared visible event/timebase and record the
method; use null when unknown. Never invent alignment or move a robot just to
create a synchronization cue.

The nominated interval must show the physical camera, robot/trajectory view, model
identity and live inference activity simultaneously. Use a fixed layout; do not
switch tabs or alternate between the model and robot. An adjacent genuine live
model-status panel is acceptable if RoboGUI lacks that information. A separate
external recording supplements the main shot and does not satisfy a missing
physical camera panel. An absent required view is a blocker for primary footage.

Show a real model inference signal: completed-inference counter, measured inference
latency/results, or action-chunk identifiers tied to that service. The indicator
must change with actual inference, not with browser/camera refresh or mock timers.
Document its source and confirm it matches the model that drives this robot.

Before marking visual review complete, watch the full nominated interval and check
for freezes, repeated stale camera frames, jump cuts, unrelated motion, clipped
text, hidden task objects, private content and recorder overlays. File metadata
alone cannot establish smooth motion or real execution.

## Portable capture paths

Use the local agent's available tools and the station's existing recorder. Discover
the display system and window dimensions; never assume Linux/X11, DISPLAY=:0,
port 18086, or a particular desktop. Keep capture at original speed.

### Existing native recorder / OBS

On Wayland use an existing PipeWire/desktop portal window capture or OBS source.
On Windows/macOS use an existing app/window recorder. Select only RoboGUI and
capture 1920×1080 at 30 fps, or 1280×720 when needed. Disable audio. Review a short
sample. Export or normalize to H.264 MP4 yuv420p after the run. If an OS screen-
recording permission is missing, ask the operator to grant it; do not bypass it.

### Included X11 helper

Only on an actual X11 desktop with FFmpeg's x11grab input. Arrange RoboGUI's content
area to the desired 16:9 size. Obtain the region from the actual visible window
using a screenshot or xwininfo; do not guess coordinates. The rectangle is absolute
screen pixels and must exclude decorations. X11 screen capture records whatever
covers that rectangle, so keep the GUI unobscured.

```bash
python3 <skill>/scripts/capture_x11.py --display "$DISPLAY" \
  --region 1920x1080+100+80 --duration 60 --output <raw-gui.mp4>
```

The coordinates above are examples, not defaults. The helper refuses a missing
display, Wayland session, non-16:9/odd-sized region, or existing output. It captures
30 fps, disables audio, limits x264 and filter threads to one, uses veryfast CRF20,
and lower scheduling priority. Ctrl-C asks FFmpeg to finalize. It never opens the
browser, launches services, selects a robot, or triggers motion. One encoder thread
is a limit, not a promise that the station can sustain 1080p30.

If capture overruns or interferes with the task, stop the recorder first. Reduce the
actual browser region to 1280×720 or use another machine. Do not cap the robot
runtime's CPU or GPU, freeze live processes, force unlimited browser frame rates,
or silently change inference/controller timing. Do not run final video rendering,
multiple capture processes, optical-flow interpolation or thumbnail generation
during a hardware run.

### After the run

Keep raw media locally. `submission.py normalize` scales down only when above the
chosen maximum width, converts cadence to 30 fps and encodes one thread at low
priority. It writes a source sidecar with original properties and SHA-256. It does
not crop, speed up, interpolate motion, or prove every encoded frame is distinct.
A source below 24 fps needs a better capture or a clearly disclosed limitation.
Full decode validation is also single-threaded. Run all offline operations one at
a time, away from active control when they could contend for station resources.

## Submission manifest

Create a fresh template with `submission.py init`. Keep the JSON machine-readable;
no comments. Use null for unavailable optional fields and explain unknown identities
in notes. Do not copy a station.yaml, environment dump, token, private checkpoint
path, or entire session directory into the submission.

### Station and package

- `schema_version`: 1.
- `created_utc`: generated by init; preserve actual date.
- `station.id`: stable public ASCII label, e.g. `lab-a-station-02`; unique among contributors.
- `station.embodiment`: actual robot/arm configuration, e.g. a public model name and
  single/dual-arm configuration. Include gripper/tool if it affects visible behavior.
- `station.os`: actual OS/display environment (e.g. Linux Wayland).
- `station.manimux_commit`: revision of the running checkout, or null if unknown.
- `station.manimux_dirty`: true/false/null; do not include unrelated diffs.
- `content_reviewed_for_sharing`: true only after clips and metadata were inspected.
- `notes`: limitations and deviations, including any recorder-induced slowdown.

### Each take

- `id`: distinct within the submission; use `take-001`, etc.
- `task_prompt`: the actual task, in English for the editor.
- `evidence_mode`: `real_robot_policy`, `teleoperation`, `replay`, or `synthetic`.
  A simulated scene or replay of trajectory commands is not a live policy run.
  Mixed mode should be split into truthful continuous intervals/takes, not hidden.
- `policy.name`: model family/version; `checkpoint_id`: shareable name, revision or
  hash, never a token or private absolute path. Both must be known for a primary
  real-model take. Keep unresolved footage as a candidate until identity is verified.
- `trajectory_source`: `model_inference` for primary takes: actual inference at the
  time of the recorded run generated the actions subsequently executed on hardware.
  For other footage, use a truthful value such as scripted, teleoperation or replay.
- `trajectory_display`: `predicted_chunks`, `executed_commands`, `measured_motion`
  or `none`. This describes the GUI overlay, not whether the robot is executing.
  Predicted chunks can include future actions never executed. Executed commands
  are not measured feedback. A camera-only candidate uses none rather than inventing
  a trace, but is not eligible as primary footage until the required view is visible.
- `inference.name`: active strategy, with any verified timing/chunk/sampling values
  in `inference.settings`. Do not infer settings from a filename or visual behavior.
- `session_id`: corresponding real run identifier if available; null otherwise.
- `config_label` / `config_sha256`: shareable config label and file SHA-256 if known.
  Do not attach the full config merely to fill provenance fields.
- `execution_evidence`: basis for the model-to-robot chain: the loaded checkpoint,
  actual inference output observed in this session, runtime action execution, and
  corresponding physical camera/feedback observations. Identify the relevant run
  or timestamp range when available. Model server availability alone is insufficient.
  Record normal runtime action conversion/scheduling without claiming raw model
  outputs are identical to controller commands. Clearly
  state when the source is an older recording rather than a newly captured run.
- `task_outcome`: `success`, `failure`, or `unknown`; `outcome_basis`: actual operator
  assessment or record that supports a claimed success/failure. None is inferred
  from GUI state alone. Success is not a condition for submitting honest footage.
- `camera_names`: public view labels; `gui_physical_camera_visible`: true only if
  a live camera of the physical robot/workspace is visible in the GUI recording.
- `model_identity_visible`, `live_inference_visible`, `trajectory_visible`: true
  only if the active model/checkpoint identity, real inference activity, and robot
  action/trajectory view are simultaneously visible with the physical camera
  throughout the nominated interval. These are required for primary takes.
- `inference_visibility_evidence`: what on-screen signal shows actual inference,
  its real data source, and how it is tied to the model executing this run. Static
  identity, connection badges, camera FPS and fabricated counters do not qualify.
- `capture_issues`: observed dropouts/freezes/latency or other defects, else [].
- `visual_reviewed`: true only after watching the full nominated interval.
- `gui.path`: e.g. `clips/take-001/gui.mp4`. `suggested_in_seconds` and
  `suggested_out_seconds`: relative to this submitted file, not the original if
  an intentional trim was made. Nominate ≥12 seconds, preferably 12–20.
- `external_robot`: null or an object with `path`, `offset_from_gui_seconds`
  (number or null), and `sync_method`. See the [shot contract](#shot-contract-for-the-editor) for the offset sign convention.
- `evaluation_clip`: null or an object with `path`.
- `evaluation`: null or the actual operator's `score`, `scale`, `assessor_label`,
  `saved_record_id`, and `save_evidence`. Missing values remain null. Example scale
  could be 0–5, but use the local study's real schema; do not impose this example.

A station with multiple embodiments can make separate submissions, which avoids
ambiguous station-level embodiment labels. A station with different policies/tasks
on one embodiment can add takes to the same manifest.

### Folder sent back

```text
<station>-<date>.zip
  manifest.json
  validation.json
  SHA256SUMS
  clips/
    take-001/
      gui.mp4
      gui.source.json           # only when normalized using the helper
      external.mp4              # optional
      evaluation.mp4            # optional
    take-002/...
```

`validation.json` records technical properties, hashes, successful decode checks,
limitations and real-policy take IDs. Passing technical checks does not independently
verify the claimed robot/model/outcome. `pack` refuses invalid data and missing decode
checks. It includes only manifest-declared media and normalization sidecars, not
arbitrary files in the submission directory. Keep outputs outside the skill folder.

The contributor sends this ZIP to the coordinator. The coordinator may place all
station ZIPs in one outer archive without renaming their clip contents. Include the
station label in each ZIP filename to avoid collisions. Do not send the source skill
again as a footage submission, and do not combine clips into a collage locally.
