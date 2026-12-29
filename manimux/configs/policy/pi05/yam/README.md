# Pi05 on YAM

[Pi05 + YAM deployment](#pi05--yam-deployment) · [Pi05 joint+EEF checkpoint: YAM EEF execution](#pi05-jointeef-checkpoint-yam-eef-execution)

## Pi05 + YAM deployment

Use a current entry from the [experiment index](../../../experiments/README.md)
or adapt the [annotated Pi05 example study](../../../experiments/example-yam-pi05/README.md).
Retired red-object/screwdriver commands and local pilot measurements are not deployment
presets; retrieve their historical revision only when investigating those runs.

### Environments and station

Prepare the YAM environment using the [component installation](../../../../embodiments/arm/yam/README.md).
Initialize the pinned model framework with
`git submodule update --init -- third_party/XPolicyLab` and follow its
[Pi05 installation](https://github.com/Cuzyoung/XPolicyLab/blob/cb32f9f66a70acfe322e8477c8c345d11a354377/policy/Pi_05/README.md#installation).
The model interpreter is normally `third_party/XPolicyLab/policy/Pi_05/openpi/.venv/bin/python`;
the hardware interpreter is normally `envs/yam/.venv/bin/python`. A fresh clone does
not create either environment or supply weights. Install the intended ManiMux checkout
into the environments that launch its modules.

Use [station setup](../../../local/README.md#connect-your-local-robot) for actual
CAN interfaces, camera serials, service endpoints and `paths.checkpoints`. The recipe
selects checkpoint and normalization subpaths under that root. Keep those paired;
do not override expected backend identity to bypass a mismatch.

### Model and action contract

For the current YAM joint recipes:

- Input uses three separate RGB streams, task text and 14-D robot state: left 6 joints
  plus gripper, followed by right 6 joints plus gripper. Read the experiment's
  `policy.adapter.camera_map` for stream-to-model mapping.
- Output is absolute joint targets with checkpoint-specific horizon and action interval.
  A 50-step profile may use 30 Hz action points; other checkpoints can
  differ. `robot.control_hz` is the command frequency, not the model action frequency.
- Normalization, training config, model action format, sampling seed/steps and weights
  belong to the model recipe. Runtime scheduling, executor, start/Home motion and
  limits belong to the experiment and referenced control profile.
- Joint-only and joint+EE checkpoints are different deployments. Pi05 EEF uses its
  [own adapter/runbook](#pi05-jointeef-checkpoint-yam-eef-execution). Sharing a port does not make them compatible.

Inspect current values rather than copying a historical timing/executor table.
The public joint-only bottle example is
`manimux/configs/experiments/example-yam-pi05/put_bottles/rtc.yaml`;
its paired model recipe is selected by `policy_server.config`.

### Offline configuration and artifact checks

Run from the repository root, substituting your experiment and station. This example
only loads configuration; it does not construct devices or load model weights:

```bash
envs/yam/.venv/bin/python - <<'PYCODE'
from pprint import pprint
from manimux.collections import load_collection

catalog = load_collection('manimux/configs/lists/example-yam-pi05.yaml')
config = catalog.choices['put_bottles_rtc'].config
pprint({
    'task': config['run']['task_prompt'],
    'output_dir': config['run']['output_dir'],
    'action_dt_s': config['policy']['action_dt_s'],
    'horizon': config['policy']['horizon_policy_steps'],
    'inference': config['inference'],
    'executor': config['executor'],
    'control_hz': config['robot']['control_hz'],
    'execute': config['robot']['options']['execute'],
    'start_motion': config['robot']['options']['move_to_start_on_connect'],
    'home': config['robot']['options']['home_on_close'],
})
PYCODE
```

Validate model artifact paths and print the resolved server contract without loading
weights or listening on a port:

```bash
third_party/XPolicyLab/policy/Pi_05/openpi/.venv/bin/python -m manimux.servers.pi05 \
  --config-list manimux/configs/lists/example-yam-pi05.yaml --experiment-id put_bottles_rtc \
  --check
```

Append the same `--local <station.yaml>` to supported startup/check commands when
using a non-default station. A successful path check is not a real-weight forward,
backend capability handshake, connected robot or task success.

### Run and collect

Use the [four-process launch sequence](../../../../../guideline.html#launch): camera,
Pi05 server, RoboGUI and ManiMux runtime. Reuse compatible live services instead of
starting a second owner. Camera, model and runtime use the same collection/station.
`run` does not launch the other services. Prepare can connect and move the robot
according to the experiment; it is not an offline check.

For several tasks/methods sharing one deployment, use a
[validated config list](../../../../../guideline.html#experiment-lists).
Select Task/Method/Layout → Prepare Run or Prepare Experiment → Activate Warmup →
Start rollout → Finish & Home → save/skip evaluation. A layout or scoring is not
required for Prepare Run. After Finish, wait for finalization/recovery before the
next trial or service shutdown. Avoid broad process-kill commands.

A runtime code/YAML change needs a runtime restart. Changes to model initialization,
weights or normalization require the matching model service too. The currently loaded
HELLO identity/capabilities decide whether specialized sampling is available.
See [inference settings](../../../../runtime/README.md#inference-implementation-contract) and the
[model matrix](../../../inference/README.md#model-sampling-matrix) for algorithm selection; do not infer support
from the menu alone.

For native-joint Pi05 Serial/AHS studies, the opt-in model setting
`denoise_trace_request_control: true` with `return_denoise_trace: true` lets one
loaded model serve both methods. Require the live `denoise_trace.request_control`
capability: the shared client requests traces for AHS and explicitly disables
them for ordinary Serial/Async. The same request-controlled JAX server also
advertises AutoHorizon with at least three denoising steps; attention requests use
the existing trace-free attention sampler. AHS and Async+AHS request traces only
on their default-sampling calls. These methods keep their original sampler paths. This changes
request output selection, never model loading or deployment ownership. Legacy
deployments retain their startup-selected behavior. Validate plain/trace/plain
requests offline; real-weight latency and robot behavior require separate evidence.

### Evidence

Use the selected experiment's `run.output_dir`, then the saved per-rollout identities
and resolved config to find the actual run. Runtime finalization is separate from
human task success. Check video indexes for missing frames/errors before using video
as evidence. [Experiment setup and evaluation](../../../../../skills/manimux-experiments/SKILL.md)
links the recording schema, cohort selection and report CLI. Keep historical trials
separate from results for new settings.

### VLASH-trained joint checkpoints

The [VLASH example](../../../experiments/example-yam-xpolicylab/vlash.yaml)
selects the runtime strategy and a placeholder policy recipe. In a private copy,
fill in the checkpoint step, training dataset ID, normalization digest and trained
delay range.

Use `Pi_05_VLASH` for the independent VLASH core implementation. Its vendored
OpenPI source is verified against the training snapshot manifest; its wrapper
reuses the Pi05 transport and advertises only `default` sampling. Launch through
`manimux.servers.policy` in the Pi05 environment, using the same private config
list and station as camera/runtime. Do not load it through `Pi_05_TrainRTC`.

The checkpoint must retain `provenance/recipe.json` beside its step directory,
`assets/continuation.json` with method `none`, and its own shifted-anchor
normalization. The recipe selects `train_config_name: pi05_yam_vlash` and declares
`vlash: {max_delay_steps: ..., state_source: previous_action}` in backend identity.
Keep checkpoint paths in private recipes with `${paths.checkpoints}` bindings.

`inference.algorithm: vlash` uses `vlash.delay_policy_steps` and
`vlash.min_execute_policy_steps`. The latter is observation-relative progress,
including the future output offset, matching the existing TT-RTC source window.
For delay d>0, images stay at t. Model state uses the outgoing Direct target at
t+d-1, including its normalized gripper bounds. The prediction starts at t+d.
Early responses wait for the prediction grid, and late responses crop expired
rows on that grid. Plan age and E2E latency use the original capture time.
Bootstrap and exhausted outgoing plans use delay zero with measured state.
The first accepted bootstrap chunk starts from row zero at acceptance.

Current qualification is limited to single-inflight inline absolute joint
output, Direct execution and no blend/rate mapping. Preserve measured state for
runtime safety/recording; only the wire model input uses the future-state copy.
Warmup uses the same strategy and separately exercises bootstrap/future-state
branches. Source/transform/timeline checks do not establish real-weight forward
latency or physical success.

## Pi05 joint+EEF checkpoint: YAM EEF execution

The paired experiment is
`manimux/configs/experiments/{pi05-eef-study}/put_bottles/manimux_eef_step30000.yaml` (station-local; build it like the [example study](../../../lists/example-yam-pi05.yaml)).
It uses the existing bottle-task joint+EEF step-30000 checkpoint. No retraining
or checkpoint modification is required.

### Action contract

The training targets have 26 dimensions: 14 joint/gripper values followed by
12 auxiliary EEF values. Each arm's six auxiliary values are translation and
rotation-vector deltas relative to the observation TCP frame. In EEF mode the
model adapter preserves all 26 values through the checkpoint's normalizer and
restores absolute targets using the observation's FK anchors:

- `p_target = p_observation + R_observation @ delta_position`
- `R_target = R_observation @ Rotation.from_rotvec(delta_rotation)`

Every row uses the same observation anchor; deltas are not integrated between
rows. Wire poses use XYZ+WXYZ. Grippers come from joint-output columns 6 and 13.
The model still receives joint state and the original three RGB cameras.

The runtime supplies the FK anchors, receives absolute EEF targets, and applies
YAM's existing Mink/quadprog IK with joint limits. Measured joints seed the first
solve; subsequent targets use the previous solution. The model predicts 50 rows;
only the first 20 rows enter IK and execution. The shared
`execution.ik.failure_policy` defaults to `hold_last_valid`: hold the complete arm
and gripper command at a failed point and attempt subsequent targets. `reject`
rejects the chunk. Experiment metadata records substitutions and target poses;
the grouped IK interface does not expose rejected candidate joints or final residuals.
Successful plans retain the decoded EEF targets in adapter metadata.

This uses the existing ManiMux single-inflight scheduling recipe, action spacing
1/30 s and the existing YAM smooth executor. The EEF mode advertises only default
sampling; RTC, PAINT, AAC and AutoHorizon are rejected. Existing joint recipes
continue to return 14 joint/gripper dimensions with their existing capabilities.

### Startup

From `{repo}`, use separate terminals. Finish the old rollout and
exit its runtime before starting a new robot owner. Matching camera and RoboGUI
services can be reused.

```bash
envs/yam/.venv/bin/python -m manimux.servers.camera.server \
  --config-list manimux/configs/lists/{pi05-eef-study}.yaml --experiment-id put_bottles_manimux_eef_step30000
```

```bash
envs/yam/.venv/bin/python -m manimux.robogui.dashboard \
  --robot yam --host 127.0.0.1 --port 8086
```

```bash
XLA_PYTHON_CLIENT_PREALLOCATE=false \
third_party/XPolicyLab/policy/Pi_05/openpi/.venv/bin/python -m manimux.servers.pi05 \
  --config-list manimux/configs/lists/{pi05-eef-study}.yaml --experiment-id put_bottles_manimux_eef_step30000
```

```bash
envs/yam/.venv/bin/python -m manimux run \
  --config-list manimux/configs/lists/{pi05-eef-study}.yaml --experiment-id put_bottles_manimux_eef_step30000
```

The model endpoint is `ws://127.0.0.1:8530`. RoboGUI flow is Prepare, Start rollout,
Finish & Home. The experiment retains the existing initial/home pose behavior;
Prepare can move the arms. JAX compiles on the first request, so that first plan
may exceed the age budget and be rejected before subsequent warm requests.
