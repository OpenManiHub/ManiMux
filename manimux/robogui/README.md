# RoboGUI and replay

[Offline action replay](#offline-action-replay) · [RoboGUI, replay and recording](#robogui-replay-and-recording) · [Minimal display configuration](#minimal-display-configuration)

## Offline action replay

The RoboGUI can play a sequence of absolute robot joint configurations without a
runtime, policy server, camera service or robot connection. It displays targets,
not measured execution. Launch it on a separate port when a live RoboGUI is running.

Save one `(steps, coordinates)` NumPy array per robot group:

```python
import numpy as np

# Existing YAM trajectories: each array is (T, 7).
# Columns: six joint angles in radians, then normalized gripper opening (0 closed, 1 open).
np.savez("actions.npz", left_arm=left_actions, right_arm=right_actions)
```

Group names and dimensions must match the selected robot model. Arrays must have
finite values and the same nonzero number of steps. A single group is allowed;
other groups stay at their configured initial display pose. Raw normalized model
outputs, delta actions and end-effector poses must first be decoded to absolute
joint configurations with the matching policy adapter.

From the repository root:

```bash
envs/yam/.venv/bin/python -m manimux.robogui.dashboard \
  --robot yam --replay-actions actions.npz --action-dt-s 0.03333333333333333 \
  --host 127.0.0.1 --port 8087
```

Open the printed URL. Playback starts paused. Use **Play**, **Frame** and **Speed**
to play, pause, seek or change speed. Playback stops at the last frame; pressing Play
again restarts it. Samples are displayed at the supplied action interval, without
executor smoothing or changes to the input trajectory. The browser display can skip
frames when playback is faster than rendering.

The Python interface accepts the same named arrays directly:

```python
from manimux.robogui.action_replay import ActionReplayRoboGUI
from manimux.robogui.dashboard import load_robot_view, load_robogui_config

robot = load_robot_view(load_robogui_config(robot="yam"))
robogui = ActionReplayRoboGUI(
    {"left_arm": left_actions, "right_arm": right_actions},
    robot, action_dt_s=1 / 30, port=8087,
)
# Call robogui.tick() regularly from your event loop; call robogui.close() on exit.
```

Without `--replay-actions`, the existing live RoboGUI startup and runtime control
protocol are unchanged. Replay does not construct `PolicyRoboGUI`, bind its control
socket, connect a runtime subscriber, write rollout data, or send robot commands.
Only the robot's offline model dependencies are required. The NPZ playback path
has no video or PyAV requirement.

### Replay a ManiMux recording from RoboGUI

The live RoboGUI's **Recorded rollouts** panel reads a finalized episode and opens
state, scheduled reference or executor-command playback in a separate view. It uses
recorded tick times instead of a fixed NPZ action interval. See the
[research guide](../../guideline.html#experiments).

## RoboGUI, replay and recording

The current dashboard loads a RoboGUI YAML through `load_robogui_config()`, then
constructs `RobotView(RobotModel.from_config(model), config)`. Start from
`manimux/robogui/robot_view.py` and `robogui/robots/yam/robogui.yaml`.
A new body normally needs a `robogui/robots/<name>/robogui.yaml` pointing to its
assembled offline model, with camera slots and per-group display styles.
`--robot <name>` selects that directory; `--config <path>` selects an explicit YAML.
The standalone dashboard requires one of these selections; it never assumes a robot
from installed SDKs or station device names. `--list-robots` works without a selection.
Do not create a second kinematic definition just for display.

Runtime selection metadata supplies pose-specific study roots and compatible imported
history for the Trials summary. `study_choices` covers the entire collection. The
summary filters it by task. Only service-compatible `experiment_choices` appear in
the switching menu. Use the same pose-preservation rule as method switching;
task switches restore task defaults. Resolve this metadata once per selection, keeping
catalog defaults intact. Actual pose selection still validates existing destination
records before creating a session. Both layout repeats and aggregate progress must
read the selected pose's records; revisiting a pose restores its progress.

The [page shortcuts](../../guideline.html#robogui-shortcuts) activate the existing
Viser button IDs. Each browser tab uses its letter-shortcut preference for the
letter bindings and all shortcut hints. With shortcuts switched off, the Top expand
icon uses Viser's native image viewer. The client filters keys by focus
and open dialogs. The button callbacks handle rollout admission, Pause
and Finish/Home. When updating Viser, verify the client script delivery, button IDs
and Top image preview in a browser with synthetic data. Focus an enabled Start or
Finish button, open Top with T, and hold Enter to close it. Focus should return
to the button. Only a fresh press after release should activate it.

### Trace `--robot yam` to the rendered model

```text
--robot yam
  -> manimux/robogui/robots/yam/robogui.yaml
     model: ../../../configs/embodiment/robot/yam_dual.yaml
  -> RobotModel.from_config(yam_dual.yaml)
     components.left_yam/right_yam -> configs/embodiment/arm/yam.yaml
     implementation: manimux.embodiments.arm.yam:YamArm
  -> YamArm.load_model(**options) -> ArmModel(geometry, URDF, visual mapping)
  -> RobotView -> each assembled group's visual_urdf()
  -> ViserUrdf -> browser rendering
```

The default YAM URDF is
`manimux/embodiments/arm/yam/assets/i2rt/robot_models/arm/yam/yam.urdf`.
Its path belongs to the component's offline model, not a `yam` branch in the
RoboGUI. Both arms reuse that component; the assembly supplies group identities.
A separate end effector is composed into the group's visual model when present.

During live operation, RoboGUI receives grouped measured positions in runtime
messages. `RobotView.visual_configuration(group, q)` converts the control vector
to URDF coordinates and `ViserUrdf.update_cfg()` updates the mesh pose. For example,
one scalar gripper opening may drive two visual finger joints. This mapping belongs
to the component model; do not change policy action dimensions to match mesh joints.
The RoboGUI provides a visual representation of state and predictions, not a physics
simulation of contact, forces or dynamics. Demo supplies synthetic positions and
replay supplies saved positions through the same display model.

### Add a new body's visual representation

1. Implement the component's offline `load_model()` and supply its URDF/meshes,
   coordinate definitions and visual mapping. Follow [component ownership](../embodiments/README.md).
   Geometry loading must work without constructing an SDK connection.
2. Declare components and groups in the robot assembly YAML. RoboGUI group names and
   incoming runtime group names must agree; use the same geometry definition as adapters.
3. Add `manimux/robogui/robots/<name>/robogui.yaml`, referencing that assembly in `model`.
   Set group styles/initial poses, display placement and camera slots. Copy YAM's YAML
   structure, not its joint counts, physical dimensions or camera assumptions.
4. Load with `--robot <name>`, or keep a custom display YAML elsewhere and use
   `--config <path>`. No new per-body dashboard class or main-loop branch is required.
5. Check loading offline, all mesh paths, group dimensions, joint order, units and
   gripper extremes. Replay a known absolute joint trajectory and verify its rendered
   poses. Then verify measured-state display in an authorized real deployment.

Keep imported asset licenses and mesh references with the component. Do not require
another developer's absolute paths. `robogui_display_frame` arranges the scene; it
must not be used to change TCP offsets or control-space calibration.

A display model is distinct from `policy_adapter.PolicyAdapter`, which converts
policy inputs/actions.

Keep URDF display mapping distinct from command coordinates: rendering two fingers
does not add two action DOFs. Use offline models/assets for replay; loading an action
trajectory must not open a robot connection. Missing assets should be reported,
not substituted with invented geometry. Replay should not change live inference,
recording or session behavior. Verify action replay with a named NPZ and a finalized recorded trajectory.

Record runtime evidence under `manimux/recording/`. Distinguish predicted actions,
sent commands and measured motion; RoboGUI refresh rate is not control frequency.
Do not reintroduce teleoperation or demonstration collection as part of replay.

At rollout exit, stop the robot and policy worker, perform the configured Home
only after a successful stop on a non-fault exit, and close control resources
before video draining or Zarr finalization. Cleanup failures must leave
`run_completed: false` and their details in `result.json`; no successful finish
event is published when control cleanup fails. A late GUI cleanup error corrects
the saved result without rewriting trajectories or encoding videos again.

Idle recovery between rollouts (**Clear error**, **Return Home**, **Drag**, **Release**) is
scheduled by the `manimux run` session and implemented by the robot assembly. The
session reads the assembly's `recovery_actions`, `hand_guiding_actions` and `drag_selections`.
It calls `clear_errors()`, `recover_home(stop)` or the selected hand-guiding handler on a
fresh, disconnected assembly using the configured construction options. Hand-guiding
handlers receive groups, a stop event and an active callback; the robot owns mode entry,
duration, monitoring and cleanup. Loss of the recovery lease cancels these handlers. Service
shutdown sets the recovery stop event before joining the worker. Idle Home implementations
must cancel further motion and release owned resources before returning. For Tianji-TacCap,
Home moves the arms to
`home.joints_deg` on a 9 deg/s cosine joint profile, confirms arrival within 0.5 degrees,
then opens the grippers when end-effector control is enabled. Idle recovery Home enables
gripper control within the Tianji assembly itself. Loading or displaying Home never moves
hardware. The shared `tianji_taccap_example.yaml` retains the original pass-ball Home; pack-plate
experiments explicitly select `tianji_taccap_example.yaml` for that task's destination.

## Minimal display configuration

```yaml
# Place at manimux/robogui/robots/<name>/robogui.yaml.
model: ../../../configs/embodiment/robot/my_robot.yaml
label: My robot
camera_mode: policy
groups:
  arm:
    label: Arm
    initial: [0, 0, 0, 0, 0, 0]
```

This fragment assumes the referenced offline assembly defines a six-coordinate
`arm` group. Use its actual dimension and assets. Verify `load_robot_view()` and
NPZ playback without constructing a driver. Display placement is not calibration.

For executor work, start from `runtime/executors/direct.py` or `smooth.py`, implement
`Executor`, and extend the explicit `EdgeRuntime._build_executor` selector plus the
executor parameter parser in `cli.py`. That is construction-time dispatch, not a
per-tick vendor branch. There is currently no general executor entry-point loader.

`records.py` reads finalized experiment trajectories; `action_replay.py` owns
hardware-free display and its playback loop. The independent `python -m manimux.robogui.replay`
entry point selects an episode and stream. Dashboard has no historical replay panel.
Shared offline preset/model loaders live in `robot_view.py`. Keep these consumers out of the control loop.
The [research workflow](../../guideline.html#experiments) describes current UI and identity fields.


### Prepared layout and explicit warmup

Camera diagnostics and record management use progressive disclosure: Images is
collapsed by default while scene previews remain visible. Experiment records shows
counts and readable session/rollout results; filters, bulk mutations and storage
details are collapsed. Each rollout row separates its name from result metadata;
expand the row for its full path and file listing. Camera and recording content
share an inset from their folder borders rather than using edge-to-edge text.
These display changes do not change recording ownership or deletion confirmation.

Prepare snapshots the study rules and trial fields. Until first Start, RoboGUI permits
layout/reference changes. Start sends only `layout_id` and `reference_layout` with the
active episode ID and run directory. The runtime revalidates them against the prepared
template, updates episode metadata, and freezes the identity before execution. Subsequent
Pause/Resume cannot relabel the trial. The reference image ID supplies the layout ID when
an image is attached; its hash is recomputed at Start.

With `run.warmup_before_start: true`, a GUI-controlled rollout starts in `idle` and requires
**Activate Warmup**. Activation stays paused and submits display-only requests. Start
waits for the in-flight request, then acknowledged backend reset; only a fresh subsequent
observation enters formal execution. Warmup timings remain separate from formal metrics.
The control mailbox suppresses activation/selection on stale transport snapshots.

Physical position hold latches the measured pose after Prepare, on entry to Pause
(including control-loss and agent holds), and after Home. Waiting and Warmup keep
that target fixed; they never update it from each tick's measured position. Resume
clears the latch so the next Pause captures a fresh pose. This is position control,
not manual drag, and does not change controller gains or gravity compensation.

RPent with policy calls enabled uses this same optional activation flow. Its preview retains the selected
VLA prompt, horizon and runtime settings and reuses policy-call gripper and
calibrated path validation. The original operator pause state drives warmup;
RPent's idle hold must not hide Start. Dispatch remains disabled throughout
warming, draining and reset, so the managed native planner starts only after
reset acknowledgement and the next fresh observation. Reset failure, cancellation
or stale controls cannot enable it. Preview work creates no agent tool calls or
formal dispatched-step/chunk counts, and all timing and motion limits still apply.

Managed RPent uses the ordinary `inference.max_plan_age_s` for preview and execution.
Use the shared experiment setting when creating a variant. The loader maps the old
`agent.debug_max_plan_age_s` override to `inference.max_plan_age_s` for both archived
and live configurations. Request timeouts, control freshness and motion checks
remain separate.

`agent.policy_enabled: false` selects observation and motion primitives only for
managed RPent. This boolean defaults to true. It omits the policy worker and VLA
warmup in that runtime. Runtime
status exposes the capability; `/execute` rejects disabled policy calls and the
native Toolkit omits both `execute_policy` and `observe.policy_contract`. Shared
motion, safety, control freshness and Start/Pause/Finish behavior stay unchanged.
Use a distinct recorded variant; `false` is fingerprinted, while omission and
`true` retain the baseline fingerprint.

Warmup never submits another request in the tick that decodes a response: inline
IK can block, so the next request must use state/cameras acquired on the next tick.
Otherwise the previous decode becomes observation age in the next E2E sample and
inflates delay calibration. Completed events include `observation_age_ms`,
`request_to_decode_ms`, `decode_ms`, and `post_decode_ms`; these sum to `e2e_ms`.
`inference_ms` is the worker model-call duration (including its client/transport),
a subset of request-to-decode time, not a separate additive term or GPU-only time.
RoboGUI labels E2E explicitly and displays model-call and decode/IK durations.

`PolicyWarmup` uses `PreviewPlanner` and the same `PlanningContext` as rollout.
`PlanningContext._commit_chunk` supplies their common Timeline admission arguments,
including capture/admission clocks and command velocity. Each caller retains its
selection and anchor-conversion ordering; selection time and playback time differ
for BID and ChunkTrust and must not be collapsed into one timestamp.
The resolved config supplies the scheduler, strategy requests, decode seed/time,
source cap, trimming/blending, candidate selection, adaptive prefix, IK and executor.
Each preview owns its timeline, strategy/adapter, executor and command-safety history;
no robot or command sink is passed to it. The process decoder, when configured, is
borrowed exclusively and drained before backend reset. The physical runtime continues
to send its existing measured-position hold command, never preview commands.

Serial waits for its configured prefix to finish. Async progress/refill triggers and
RTC/PAINT condition generation use actual preview progress. AutoHorizon and candidate
samplers retain their specialized requests. There is no alternating synthetic branch
loop or ordinary-sampler fallback. Preview state uses measured feedback and real camera
frames; it does not simulate the robot achieving predicted positions. Consequently
warmup is a compute-path check, not a physical feasibility or task-success claim.

RTC/PAINT require one accepted ordinary plan and two accepted conditioned plans before
an early Start can complete draining. This follows their natural branch sequence, rather
than resetting history to manufacture another ordinary call. First calls remain visible
but are excluded from latency calibration; accepted responses update the preview
strategy's own estimator exactly as in rollout. Formal strategy history is reset and
only steady latency samples are transferred after backend reset acknowledgement.
Cold compilation may exceed the executable plan deadline: the warmed response is
reported as rejected and never bypasses configured age/deadline checks.

E2E ends at preview plan acceptance, matching formal plan timing. Step IK and executor
work occur on control ticks and are reported separately as `execution_ms`/`ik_status`;
they must not be mislabeled as GPU inference or whole-chunk decode. GUI preview cursors,
trimming and condition spans come from the runtime preview, not a free-running client
animation. Preview commands/plans are excluded from formal recordings and step counts.
The accepted plan identifies the outgoing source chunk that owned the runtime
reference immediately before the new runtime trajectory activates. Its source cursor
is evaluated at that activation, including when dense samples begin before source
row zero. Both formal and warmup views use this boundary. Warmup converts outgoing
IDs to its negative display namespace alongside the incoming ID.
Configured warmup previews provide `previous_chunk_id` (null on the first plan)
and `previous_chunk_index` together. Older configured senders that omit both fields
still render using runtime cursor updates, without an exact handoff annotation.
A partial boundary is malformed. Local animation is reserved for historical previews
without configured planning.
