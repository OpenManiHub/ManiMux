# Recording and timing

[Control-loop timing](#control-loop-timing) · [Experiment records and optional evaluation](#experiment-records-and-optional-evaluation) · [Recording management](#recording-management)

## Control-loop timing

Measure the existing control path before changing scheduling or moving work to
another thread. This diagnostic does not change command targets, chunk handoff,
control frequency, sleep policy, or model sampling settings.

### Record a timing run

The default experiment baseline is a 100 Hz host control loop and a 30 Hz RoboGUI
display cap. Higher-rate control runs are explicit diagnostics, not a new default.

Finish the current rollout and restart only the ManiMux runtime with the diagnostic
flag. Existing camera, RoboGUI and policy services can stay running:

```bash
envs/yam/.venv/bin/python -m manimux run \
  --config-list manimux/configs/lists/example-yam-pi05.yaml --experiment-id put_bottles_rtc \
  --control-timing
```

Use the usual Prepare, Start and Finish controls. A useful first sample contains
steady warmup followed by 30–60 seconds of normal execution. Do not change the
experiment's inference or execution settings for this baseline. This is a real
robot runtime command: the operator remains responsible for starting execution.

The flag sets `run.control_timing: true` in the recorded resolved configuration.
The default is false. `run.timing_max_cycles` defaults to 20000; the buffer retains
the latest cycles and reports how many earlier rows were dropped. Set a larger
bound in the experiment only when a longer capture is needed. Sampling consumes
CPU and memory; it is not a zero-overhead measurement.

Each episode saves these files when Finish or orderly abort finalizes recording:

- `control_timing.jsonl`: cycle starts, phase, scheduling targets, sleep timestamps,
  and per-stage wall/CPU spans.
- `control_timing_summary.json`: phase-separated rates, latency distributions,
  stage distributions and capture/truncation metadata.

There is no per-cycle diagnostic printing or file writing. An abrupt process kill
cannot preserve the in-memory buffer.

### Read the result

Open the finalized episode's `control_timing_summary.json` for per-phase
statistics. Use `control_timing.jsonl` to inspect individual cycles.

Interpret the measurements separately:

- Loop Hz uses adjacent cycle-start timestamps within a continuous phase.
  Warmup, running, pause and lifecycle transitions are separate segments.
- Command submission Hz uses `robot_send_command` call starts. It does not measure
  CAN packet arrival or physical motion.
- Work duration excludes the deliberate sleep. Sleep overshoot and deadline lag
  use the original schedule only when its clock is comparable to host monotonic time.
- Camera reads, RoboGUI control/publishing, worker queues, adapter decoding,
  timeline/executor, robot I/O and recording have separate spans.
- Robot spans include the assembly-lock acquisition and per-controller SDK calls.
  SDK call duration is not a direct measurement of an internal SDK lock.
- Nested spans overlap: do not add parent and child times. Thread CPU excludes
  other threads/processes; wall time minus CPU does not identify a specific lock.
- Incomplete or truncated captures are explicit. Synthetic/offline tests validate
  instrumentation, not the real robot's achieved control rate.

For comparison, retain the session manifest, this timing output and the experiment
configuration. Measure instrumentation overhead separately and confirm any eventual
scheduling change with an equivalent real-robot run.

### Camera reader comparison

The Pi05 RTC step-30000 experiment now selects
`run.sensor_reading.mode: background` with a 100 Hz polling cap. This is the generic
`SensorBase` reader, not a Pi05/YAM-specific path. The control-loop `camera_read`
span now measures snapshot access and freshness checks; its `mode` attribute
identifies the path. It excludes background RPC, copying and waiting. Compare the
whole-loop period, overrun count and command submission rate as well as this span:
background work still consumes CPU and can contend for interpreter scheduling.

For a paired comparison, change only `run.sensor_reading.mode` to `inline`, run the
same command and finish the rollout. The session manifest retains resolved reader
settings and source hashes. RoboGUI control polling, robot reads/submission, executor,
inference settings are unchanged by the camera reader change. Keep the same
scheduling implementation in both runs when comparing reader modes.

The REQ/REP driver now preserves source capture timestamps instead of stamping each
reply with receipt time. This applies to both reader modes. For frame-age or video
sampling comparisons, collect a fresh inline baseline with this same driver;
historical recordings with receipt-time camera fields cannot establish capture age.
Camera capture timestamps are host capture/receipt timestamps from the sensor
service, not a claim about hardware exposure time. On different hosts, the existing
Unix wire protocol requires synchronized clocks.

### Deadline handling

Warmup and normal control use the same deadline rule. A cycle that finishes early
sleeps only until the next scheduled start. An overdue cycle starts the next
iteration immediately and rebases the schedule to its finish time; it does not add
another full control period or replay missed ticks. At 100 Hz, 6 ms of work leaves
4 ms to sleep, while 12 ms of work leaves no sleep. The following cycle gets a new
10 ms budget. Timeline sampling still uses current monotonic time.

<a id="runtime-robogui-controls"></a>

### Runtime RoboGUI controls

The runtime's `RoboGUIBridge` uses one background control client. Its thread owns
the REQ socket throughout creation, polling, reconnect and close. The main-loop
`robogui_control` span now measures a local mailbox read, not a network round trip.
Session preparation retains its synchronous client; it does not poll concurrently
with a running rollout.

The resolved `robogui.control` configuration records these defaults:

```yaml
robogui:
  control:
    poll_hz: 100.0
    timeout_s: 0.02
    max_age_s: 0.05
```

The polling rate is a cap, not a camera or motor rate. `timeout_s` bounds each
background wait, not the age of the last valid control state. A missing reply does
not manufacture a Pause or refresh the cached sample. The loop keeps using a valid
sample until `max_age_s`; missing initial state, expired state or a stopped control
thread pauses execution. Sample age starts at request time, so a late reply cannot
make an old state appear fresh. A pending request is retained for bounded late
replies, then reconnected after the reply deadline to recover from service loss.
The preparation service retains its synchronous fail-closed `poll()` API.

Received Pause pulses and Home/Finish events remain latched until the loop consumes them. Finish
takes priority over Home, retains its `finish_home` value and stops the polling
thread. The mailbox cannot recover an event lost before a transport reply arrives;
the existing RoboGUI protocol does not acknowledge individual button events.
The reply retention bound is the larger of `timeout_s` and `max_age_s` and is checked
after each wait. The freshness check runs independently in the control loop.

`events.jsonl` records `robogui_control_state` when control reason, transport status
or error/timeout counts change. It includes sample age, last reply round-trip time,
and RoboGUI lock/read timing. `stale_control`, `robogui_pause`, `home`, `finish` and
`control_thread_stopped` are distinct. Rejected model responses also distinguish
pause/Home invalidation, session mismatch, supersession, deadline expiry and missing
actions. These records diagnose failure origin without relaxing inference deadlines.

The RoboGUI still shares its dashboard lock with rendering. Moving requests off
the control loop removes the synchronous wait from that loop, but does not prove
a bound on button-to-robot response time. Measure this separately from loop Hz.

Warmup previews use the same A/B chunk renderer and sampling animation as formal
rollouts. A display-only cursor plays at the action interval; it is not measured
execution. Predicted TCP paths remain blue, and Start/Finish clear previews and
reject late warmup messages. Warmup never commits these preview actions to the
robot timeline.


<a id="robogui-display-cadence"></a>

### RoboGUI display cadence

Live display reception and rendering run in separate threads. The receiver merges
adjacent robot-state messages into the newest sample; it retains the latest images
per camera because image updates are less frequent than joint updates. It does not
merge across robot/episode identity, plan messages or lifecycle events. Received
plans and events retain their order. This does not add reliable delivery to the
existing best-effort transport.

The renderer consumes these batches at a default cap of 30 Hz. Set the RoboGUI CLI
`--render-hz 60` to try 60 Hz; this never changes runtime, camera or motor rates.
Rendering over budget skips missed display ticks rather than replaying them.
Prediction FK is cached per chunk; the remaining path is redrawn when its cursor
changes. Each message's scene changes are batched with RoboGUI's atomic update.

The English `RoboGUI queue / draw` field reports receiver-to-callback age (including
waiting for the dashboard lock) and Python callback work, in milliseconds. These
numbers use the RoboGUI process's monotonic clock. They exclude upstream network
queueing and browser/WebSocket presentation latency; they are not end-to-end age.
RoboGUI controls still share the dashboard lock with a display callback, so this
change reduces work and callback frequency but does not eliminate that lock.

## Experiment records and optional evaluation

For everyday operation, use the [RoboGUI research guide](../../guideline.html#experiments).
Free rollouts do not require scoring. Study rollouts support optional templates,
reference images and evaluation. This checkout keeps the team study register at
`experiments.md`, outside the public documentation build. Other studies may
use their own register; everyday inference does not require one.

`manimux run` keeps one configuration available for repeated GUI-driven Prepare
requests. Each creates a fresh rollout. `manimux run --config ... --once` creates one runtime immediately;
with RoboGUI enabled it starts paused, but connection/startup motion can already occur.
Neither command launches camera, model or RoboGUI services for you.

### Saved evidence

```text
data/experiments/<campaign>/<algorithm>/session-*/
├── session-manifest.json
└── rollout-001/
    ├── meta.json
    ├── events.jsonl
    ├── result.json
    ├── data.zarr/
    │   ├── ticks/
    │   └── plans/000000/
    │       ├── canonical_raw/
    │       ├── infra_output/
    │       └── committed/
    ├── videos/
    │   ├── <camera>.mp4
    │   └── index.json
    └── evaluation/
        └── human-label.json
```

- `session-manifest.json` stores the resolved configuration in `config`, the entry YAML's byte
  hash in `config_sha256`, and ManiMux/XPolicyLab git SHAs. The hash is not a digest of the resolved
  configuration, all dependencies, or dirty source.
- `meta.json` records task, layout, algorithm, experiment mode and the Policy Server fingerprint.
  New experiment rollouts also record `repeat_id` and `reference_layout` (`task`, absolute `path`,
  `sha256`). The gallery task is distinct from the policy prompt and canonical evaluation task.
  Prepare snapshots the trial rules and provisional identity. First Start freezes the final
  layout/reference selection; metadata is also published for RoboGUI reconnection.
  Ordinary rollouts have no formal layout/repeat identity. Image hashes do not preserve overwritten
  files; keep formal references unchanged. Legacy episodes without these fields remain unknown.
- `canonical_raw` is the decoded policy chunk before the inference strategy.
- `infra_output` is the chunk after the selected inference strategy.
- `committed` is the final horizon accepted by Timeline after trimming or blending.
- `ticks` stores measured state, scheduled reference, and command. The command is the executor
  output recorded after `robot.send_command()` returns; it is not a hardware acknowledgment.
  New recordings omit `optimized`, which previously duplicated `command` exactly. Existing
  recordings remain unchanged and may contain that historical field.
- `videos/index.json` maps each camera name to its MP4 filename and capture timestamps.
  Use the indexed filename when reading a rollout's frames for overlays or alignment.
  The index also stores frame counts, dropped bundles and encoder errors.
- `human-label.json` exists only when an operator saves an evaluation. New labels use
  `human-label-v2` without a smoothness score. Historical v1 files remain unchanged;
  their task results remain usable and their old smoothness field is ignored.
- `result.json.run_completed` means the runtime finalized normally; it is never task success.

Video recording is best-effort and asynchronous. A full video queue drops video bundles rather than
blocking the robot control loop. Formal analysis must inspect `dropped_bundles` and `error`. Track
task and seam eligibility separately: unusable video does not erase a saved human task outcome.


For a concise metric-to-input map, read [What evaluation actually reads](../../guideline.html#evaluation-inputs) before the exhaustive field dictionary. Rubric options in metadata define possible scores; the selected outcome belongs to the human label. New JSON writers preserve readable UTF-8; do not reformat historical episodes because derived artifacts may bind their byte hashes.

### Offline experiment replay

#### Late human labels in RoboGUI

The scoring form displays expanded, mutually exclusive score choices from the saved
rubric: explicit stage scores, count / target scores, or binary 1 / 0 when partial
credit is not configured. No outcome is selected by default. Invalid excludes a
trial and disables score selection; an ordinary task failure should receive its
applicable score instead.

When the runtime is idle, **New rollout → Unscored experiment → Score selected experiment**
reopens the existing scoring form. Candidates are started, finalized study trials without
a human label, matching the current task under the same method output directory. The list
includes the session and rollout ID to distinguish repeated layout/repeat values.
It uses the episode's saved rubric; do not retrofit current YAML rules into old metadata.
Ordinary Run records, partial attempts and unstarted trials are excluded. Opening the form
does not issue a runtime or hardware command. Saving writes only the human evaluation.

#### Trajectory replay

Replay is separate from the live dashboard. Select a finalized episode directory:

```bash
cd {repo}
envs/yam/.venv/bin/python -m manimux.robogui.replay \
  --robot yam --episode /path/to/session-xxx/rollout-001 \
  --source state --host 127.0.0.1 --port 8087
```

Sources are `state` (measured), `scheduled` (timeline reference), and `command`
(executor output, not hardware receipt). The shared player starts paused, supports
seeking/speed, and preserves `ticks/monotonic_ns` intervals. No RGB playback or hardware
connection is performed. Use `--config /path/to/robogui.yaml` instead of `--robot` for
custom offline display models. Missing streams and `.partial` episodes are rejected.

### Interpretation

- `result.json.run_completed` means runtime completion, not task success.
- No human-label file means unreviewed, including when the operator chose Skip.
- Decoded policy actions, scheduled references, executor commands and measured
  state are distinct stages. An executor command is not a hardware acknowledgement.
- Capture timestamps, runtime ticks and video frame rates are different clocks/rates.
- `ticks.inference_ms` repeats the latest accepted latency; averaging ticks does
  not give a per-request latency distribution.
- A partial/aborted episode is not interchangeable with a finalized trial.

Session manifests record the resolved configuration and source/deployment provenance.
Check the actual manifest and saved streams before claiming a particular run can be
reproduced; checkpoint availability and hardware behavior require separate evidence.

### Choose an evaluation for your question

For deployment comparisons, each method may use its own tuned configuration. Record
those choices and the tuning budget; conclusions apply to the resulting deployment
systems. To isolate one algorithmic change, hold the other relevant settings fixed.
The framework supports both kinds of study without imposing either one.

Choose task criteria, layouts, repetitions and exclusions before a formal study.
Preserve unsuccessful attempts, missing labels and invalid-trial reasons. Use the
[experiment skill](../../skills/manimux-experiments/SKILL.md) for requested analysis.

New runtime results use `run_completed`; historical records may contain the old
`success` key with the same runtime-only meaning. Neither supplies a human task
label. Skipping evaluation leaves the human label absent and is excluded from
Human SR. Preserve historical records and their provenance hashes.

The [saved-record field reference](../../guideline.html#record-field-reference) explains
every field in the inspected Pi05/RTC record schema, repeated source/backend entries,
resolved config, tick/plan arrays and optional human labels.

## Recording management

RoboGUI's `RecordingsPanel` browses the current method output directory using
`recording.management`. Operators select complete rollouts and confirm paths and a
reason. Deletion is reversible: whole episodes move to `_archive/deleted`, outside
inventory and repeat scans. `.deleted` files reserve the original rollout IDs;
the runtime allocator must not reuse them. Restore refuses to overwrite any newer
finalized or partial recording. Saved manifests and other layouts remain unchanged.

Serialize recording changes with Prepare and evaluation. Block mutations during an
active episode, startup, recovery, pending selection, evaluation/save, or a missing
service heartbeat. Recheck the metadata/result/label revision at confirmation.
Refresh repeat history and existing derived indexes after deletion/restoration.
Imported history is read-only in this panel. Test path boundaries, partial records,
changed labels, rollback, ID allocation, progress and GUI lifecycle interlocks.
