# Executor presets

`executor.type` selects `direct`, `smooth` or `mpc`. Other fields contain the
existing smoothing, motion-limit and command-limit settings. Shared collection
and deployment control profiles retain their merge rules.

Executor selection is independent of `inference.algorithm`. Changing RTC to AAC
does not also change the filter or arm/gripper limits. Joint angles use radians,
timing uses seconds, and gripper values retain the embodiment's convention.

[`position_lead.yaml`](position_lead.yaml) is a disabled template for velocity
feedforward on radian arm joints. Copy the block under `executor` and retain the
motion limits and command profile. See the [calibration guide](../../../guideline.html#position-lead)
for required units, delay estimation and recorded signals. It also works on
ordinary complete joint chunks without RTC or sigmoid smoothing.

## Chunk IK and execution-time IK

`execution.ik.mode` is an experiment setting: `chunk` (default) retains adapter
chunk decoding, while `step` keeps an absolute TCP trajectory until each control
tick. `execution.ik.budget_ms` is optional and defaults to half the control period.
It must be positive and less than one control period.

`execution.ik.failure_policy` is shared by all action IK adapters and the step-IK
execution pipeline. It must not be reimplemented as a model-specific option:

- `hold_last_valid` (default): retain the failed group's complete previous accepted
  command, including its gripper. Retain the row and timestamp, discard the failed
  candidate as a seed, and attempt subsequent targets. The first failure holds the
  runtime-selected seed. An entirely unsuccessful chunk is an explicitly recorded
  hold, not evidence that IK solved any targets.
- `reject`: a chunk decoder raises and no part of that chunk is committed; step IK
  raises before issuing a command for that tick. Existing runtime error handling
  owns the resulting stop/hold lifecycle; this setting does not enable recovery.

Chunk IK handles each configured decode group independently. Step IK retains its
atomic all-group execution contract: failure of either arm holds both complete
arm/gripper commands. These are command targets; downstream interpolation and
executor limits still govern motion and do not prove measured physical stillness.
For differential IK with dense substeps, accept the whole target interval or replace
all of its partial samples with the previous valid command, preserve its duration,
and reset solver history before the next target. Bounded decoders continue after
ordinary point failures while budget remains; after budget expiry they hold the
remaining rows, or reject under `reject`.

The adapter factory receives the resolved execution settings; process workers receive
the same failure policy as inline decoding. The old `policy.adapter.ik_failure_policy`
is rejected with a migration message. Record per-group `ik` metadata (failure policy,
solved/failed counts, failed indices and reasons) through normal experiment recording;
do not add adapter-owned debug logs. Counts include attempted handoff lead-in knots
when present; they are decode-sequence indices, not necessarily original model rows.
Malformed input, nonfinite successful solutions and coordinate-mapping errors remain
errors in both modes. Raw mathematical IK still returns convergence status. Observation
conversion and initialization checks must not fabricate observations by applying an
action hold policy. Joint-output models without an IK conversion are unaffected.

### YAM DLS chunk IK

XR-1 and OpenWAM YAM select the chunk solver with `policy.adapter.ik_backend: mink | dls`,
like Tianji's `analytic | diff`. `mink` (default) is the strict i2rt/mink solve.
`dls` (damped least squares) solves each output step from the previous accepted joints:

```
min_q |pose error|^2 + c^2 * |q - q_previous|^2,  |q - q_previous| <= max_joint_step_rad
```

The box keeps one IK branch. Near a singularity the motion cost declines large swings
that buy little pose: j1 when a target passes the base yaw axis at lift-off from Home,
and j4/j6 when the wrist reaches j5 ~ +-pi/2. A residual within `max_position_error_m` /
`max_rotation_error_rad` is accepted and recorded as `approximations` in the `ik`
metadata. A larger residual is an ordinary IK failure for `execution.ik.failure_policy`.
It is chunk IK only, and `execution.ik.mode: step` rejects it.

Two DLS methods, selected by profile:

| Method | Profile | Cost `c` | Accuracy (teleop replay, p95) |
|---|---|---|---|
| DLS | `yam_dls_ik.yaml` | `joint_motion_cost` (0.1) on every step | 2.7 mm overall, 1.3 mm near gripper events |
| DLS gate | `yam_dls_gate_ik.yaml` | `joint_motion_cost` scaled by `singularity_gate` | 0.7 mm overall, 0.06 mm near gripper events |

```yaml
policy:
  adapter:
    ik_backend: dls
    dls_ik:
      config: ../../../embodiment/arm/yam_dls_gate_ik.yaml   # or yam_dls_ik.yaml
```

`singularity_gate: [low, high]` compares the seed's smallest 6D Jacobian singular value
`sigma_min` with the gate: full cost below `low`, none above `high` (exact tracking like
`mink`), linear in between. On the reference station both methods damp lift-off and the
wrist limit equally; the gate removes the lag on ordinary motion.

The gate is station data. `sigma_min` depends on the TCP site and on where the tasks
place the arm, so derive it from that station's own demonstrations or rollouts:

```bash
python -m tools.setup.dls_gate_calibrate {teleop_dir} [--ee-site grasp_site]
```

It reads `*joint_pos*.npy` arm trajectories or ManiMux `data.zarr` recordings and
suggests `low` = 10th percentile of `sigma_min`, `high` = 2 x `low`. Override it in the
experiment (`dls_ik: {config: ..., singularity_gate: [low, high]}`), then check lift-off
from the start pose and the wrist-limit phase on the robot before comparing methods.
The shipped `[0.03, 0.06]` comes from the reference station's 80 teleop arm
trajectories and is not a default for other stations.

The step path is adapter pose decoding -> pose ActionTimeline -> one sampled
pose per group -> ExecutionPipeline (optional PoseSpeedLimiter -> StepIKResolver
-> DirectExecutor) -> existing safety/send path.
A pose row is `[x, y, z, qw, qx, qy, qz, gripper]`, in each robot group's base frame,
with the configured TCP and normalized gripper. Decode relative outputs against
the request observation anchor, never against a later execution seed. Timeline
interpolation and blending use linear xyz/gripper and shortest-arc quaternion
SLERP. Record `absolute_tcp_pose` plan chunks; scheduled/command rows remain joints.
RoboGUI draws pose-plan positions directly, without FK on pose rows.

The execution stages are built once and IK is warmed before the control loop. Native IK starts from
the current control tick's measured joint state and solves only the current target.
The pipeline receives the last sent command separately for failure holds and
optional target limiting; the IK solver does not choose fallback commands. A shared budget
covers all arms. Under the default failure policy, if any arm fails or returns late,
hold all groups including their grippers at the last command and reset executor
velocity history. Nonfinite or incorrectly shaped successful solutions are errors. `step_ik_hold` records
failures; `run.control_timing: true` records the `step_ik` stage. YAM checks a
cooperative deadline between native solver iterations. Other native solvers are
checked after return; a long native call cannot be preempted. This is a soft
budget, not a hard real-time guarantee or proof of physical tracking.

Step mode requires direct execution, inline pose decoding, atomic groups, and
linear blend handoff. Smooth/MPC future-joint references, joint candidate scoring,
temporal ensembling, command-cubic blending, waypoint handoff and decoder diffIK
substeps are rejected explicitly. `execution.ik.solver: native` is the default
(`ik_backend: analytic` where that adapter exposes the option). Execution-time
`solver: differential` is a separate optional model capability, described below;
it does not select the adapters' decode-time diffIK.
Ordinary joint adapters need no IK mode and reject `step`.

Serial/async support all pose-producing IK adapter families. RTC/PAINT require an
explicit pose condition codec: OpenWAM YAM and XR1 YAM support both; Pi05 Tianji,
Pi05 Flexiv EE, XR1 Tianji and UMI-DP Tianji support RTC. The other adapters reject conditioned
step modes. RTC executor forecasts are unsupported. `InferenceRequest` carries
`action_condition_space` explicitly, since Tianji joint and dual-pose arrays can
both have width 16. A pose condition goes directly back to model coordinates;
conditioning does not solve future IK.

Example: `configs/experiments/{openwam-study}/put_bottles/<serial-step-ik-variant>.yaml` (station-local; build it like the [example study](../lists/example-yam-pi05.yaml)).
Existing presets retain chunk IK; the new example is not activated automatically.

### Flexiv execution-time differential IK

Select `execution.ik: {mode: step, solver: differential, differential: {...}}`.
The complete parameter example is
`configs/experiments/example-flexiv-pi05/stack_cube/ee_umi_diffik_serial.yaml`;
`ee_umi_diffik_async.yaml` uses ordinary Async with the same controller.
Both use 100 Hz Direct execution, inline absolute-pose decoding and a shared
5 ms dual-arm solve budget. Existing chunk and native-step choices retain their
behavior. The optional `create_differential_ik()` model factory must be supported;
unsupported models and invalid options fail during offline configuration checks.

The solver, `kinematics/flexiv_diff.py:FlexivDifferentialIK`, is adapted from [tianji-control's Flexiv teleop solver](https://github.com/SII-LiuLab/tianji-control/blob/4d20258bdf8d53d66798da07691d7c5bbcb4c023/algos/flexiv_diff_ik.py).
It uses the selected nominal or calibrated URDF's flange FK and spatial Jacobian,
bounded least squares for joint velocity, Cartesian speed caps, joint-limit
velocity damping, measured/command tracking bounds, and nullspace limit avoidance.
Tool/mount transforms are removed exactly once by the composed model. All public
parameters use metres, radians and seconds; the YAML records the collection
constants explicitly. No SDK IK, controller connection or external checkout is used.

Each solve receives the **last emitted command**, **current measured state** and
nominal control period separately. The integration interval is capped by
`max_step_dt_s`; missed ticks never accumulate a catch-up jump. The reference
observation used to decode model poses remains unchanged. A `DifferentialIKStepResult`
reports an accepted bounded increment, not exact pose convergence. Joint velocity
or soft-limit saturation is valid progress; an infeasible tracking box, solver
failure or expired shared budget invokes the same all-arm-and-gripper hold/reject
policy as native step IK. There is no final-target residual acceptance test: a
distant or unreachable target may produce bounded motion without ever arriving.

The Direct executor retains configured arm/gripper motion limits. Its final
command is checked against the differential solver's admissible position interval;
acceleration limiting cannot silently override joint/tracking bounds. A violation
uses the same atomic hold/reject path and resets executor history. Only roundoff
at the solver's joint bounds is clipped. Solver history resets after a discarded
step and during initialization; warmup uses an independent solver and no dispatch.
`step_ik_hold` records failures; `step_ik_limited` records accepted steps with an
active joint-velocity bound. Cartesian twist caps may apply without activating a
joint bound. Control timing records the shared solve stage. These are soft
deadlines, not hard real-time guarantees, collision checking or physical tracking
qualification.


### Optional pose target speed limit

`execution.ik.pose_speed_limit` defaults to `null` (off), including in step mode.
An enabled mapping accepts `max_linear_m_s` and `max_angular_rad_s`; provide at
least one positive finite number, leaving the other absent/null if unrestricted.
This option requires step mode. It does not modify legacy chunk IK.

The independent `PoseSpeedLimiter` limits the current sampled TCP target before IK. Its reference is
FK of the last actually sent joint command, while the IK initial configuration
is the measured state. One interpolation fraction bounds translation and shortest
rotation by speed times the nominal control period. A stalled tick does not earn
a larger catch-up step. The gripper remains governed by its existing executor
limits. The limiter keeps no independent cursor: failed IK and executor limiting
cannot advance a hidden target. Pose FK and limiting are skipped when disabled.

This is a target-increment limit, not a guarantee on measured velocity or the
joint path between targets. IK tolerances and downstream joint limiting still
apply. It does not stretch Timeline timestamps, rewrite RTC/PAINT conditions, or
wait for limited targets to be reached. Under sustained limiting, execution may
lag and intermediate source targets may be skipped; evaluate that tracking error
before using it in a timing-sensitive rollout. This intentionally differs from
ManiUniCon's waypoint-time stretching. `ExecutionResult.ik_status` includes
`pose_speed_limited` fractions for the affected groups; hold events include them.

```yaml
execution:
  ik:
    mode: step
    pose_speed_limit:  # omit this mapping, or set null, to disable
      max_linear_m_s: 0.25
      max_angular_rad_s: 0.6
```


### Execution component responsibilities

`runtime/edge.py:EdgeRuntime` composes the control loop and retains all robot/sensor
startup, pause, Home, command submission and shutdown ownership. It builds the
formal `ActionTimeline`, passes it to `PolicyPipeline` and resets it in place.
`PolicyPipeline.advance` receives measured observations and command history.
The policy pipeline has no device reference or hardware command sink.

- `runtime/policy_pipeline.py:PolicyPipeline` owns request sequences/deadlines,
  response buffering, decode forecast and pause invalidation.
  It decodes, selects and admits policy chunks, then schedules requests. Local
  agent motion uses the same timeline and sequence counter through `admit_motion`.
  Preserve selection, anchor-conversion and actual-admission clocks independently.
  Multi-inflight adapters use execution-reference seeds. Coalesced uploads may
  never return, so the formal pipeline skips per-request state copies in this mode.
- `runtime/planning.py:PlanningContext` initializes isolated planning state for
  both this pipeline and `PreviewPlanner`. Preview keeps its own strategy,
  timeline and executor. Warmup uses independent planning state.
- `runtime/episode.py:EpisodeContext` owns rollout identity, Start selection and
  presentation metadata. `runtime/reporting.py:RolloutReporter` formats recorder
  and RoboGUI output without deciding scheduling or hardware actions. Keep raw,
  transformed and committed plans, rejection evidence and event field precedence.
  Raw action summaries must tolerate malformed groups so adapter validation
  can record the rejection and its cause.
- `runtime/diagnostics.py` renders command rejection and grouped/chained failure
  details. Diagnostics must not replace the original command failure.

`runtime/execution.py:ExecutionPipeline.step` is the active-tick execution entry.
It does not receive model responses, accept chunks, change Timeline timestamps,
perform safety validation, or send hardware commands. The control loop retains
those orchestration/lifecycle duties and records returned execution diagnostics.

- `runtime/pose_limits.py:PoseSpeedLimiter` clips one TCP target per group. It owns
  no IK, executor, trajectory clock, or independent progress cursor. It is absent
  when limiting is disabled.
- `runtime/ik.py:StepIKResolver` solves that target from measured joints. It returns
  a joint reference on complete success, or `None` if any group fails. It does not
  limit target speed, select a hold command, reset an executor, or send commands.
- `ExecutionPipeline` composes the optional stages and the existing joint executor.
  It includes pose limiting and all arm solves in one deadline. On IK failure it
  resets executor velocity history and returns an atomic last-command hold.
- The existing `Executor` receives only joint references, including its unchanged
  full reference horizon in chunk/joint mode. It owns joint command generation.

The pipeline returns `ExecutionResult(reference, command, ik_status)` so scheduled
joint recording and failure events remain visible without reproducing execution
logic in the control loop. The same executor instance remains available for
existing pause, reset and forecast behavior. `ExecutionPipeline.hold` owns the
shared runtime/preview gap behavior: Smooth decelerates with retained velocity;
Direct and MPC reset to the last command. Pause and Home remain runtime-owned.
No waypoint scheduling or waypoint-time stretching is introduced by this component split.

## Model identity changes require a HELLO check

Adding a field to `backend_identity.fields` changes the runtime handshake contract.
A successful config loader or `--check` is insufficient: verify that the loaded
model's `runtime_metadata()` or the server's explicit metadata allowlist actually
publishes that field in HELLO_ACK. Prefer the loaded model's effective setting over
copying an expected value into the response. Exercise matching, mismatching and
missing fields through the HELLO builder and runtime comparator before providing
launch commands. Do not remove identity checks to make a missing-field error pass.

## Pose decoding and process warmup

`PoseAdapter` accepts optional `gripper_output: reject|clip` (default reject).
Clipping applies only to finite normalized apertures before IK, records the maximum
correction, and leaves `raw_model_eef` unchanged. Failed solves still hold the entire
previous arm/tool command through `execution.ik.failure_policy`.
`pose_frame: flange` requires the configured assembled TCP to coincide with the
flange at both opening limits; ordinary `tcp` remains the default.

Pre-Start warmup supports `policy.action_decoding: process` for the existing
Serial/Async/RTC decoder paths. It borrows the runtime decoder exclusively,
uses the same offline geometry and failure policy, drains pending results and
awaits backend reset before Start. Parallel pose decoding retains each arm's
configured kinematics. Warmup never owns a hardware command sink.
