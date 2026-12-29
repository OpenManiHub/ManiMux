# Inference presets

[Model sampling matrix](#model-sampling-matrix) · [Inference algorithm versus executor](#inference-algorithm-versus-executor) · [Opt-in inference composition](#opt-in-inference-composition)

This directory supplies reusable **algorithm defaults**. An experiment selects
`inference.algorithm`, optionally references a preset through `inference.config`,
and declares its comparison parameters inline. Inline values override the preset, and
the effective variant is authoritative: a preset name alone does not establish the
executed window.

| Preset | Algorithm and schedule | Key values |
| --- | --- | --- |
| [`rtc_retime.yaml`](rtc_retime.yaml) | Single-inflight RTC with timeline conditions | Shared TCP timing, progress matching and gap recovery |
| [`sigmoid_smooth.yaml`](sigmoid_smooth.yaml) | Complete Serial, Async or RTC chunks | Four-row overlap, half-row sigma, no secondary blend |
| [`yam_rtc.yaml`](yam_rtc.yaml) | RTC parameters only; the experiment sets `algorithm: rtc` | 12-step window, delay 4, beta 9.1, 4-row blend |
| [`yam_rtc_multi_inflight.yaml`](yam_rtc_multi_inflight.yaml) | RTC, multi-inflight at 30 Hz observations | min 12 executed, delay 4, beta 9.1 |
| [`yam_chunktrust_ahs.yaml`](yam_chunktrust_ahs.yaml) | ChunkTrust adaptive horizon, Serial | candidates 10–50 rows |
| [`yam_chunktrust_ahs_rtc.yaml`](yam_chunktrust_ahs_rtc.yaml) | ChunkTrust adaptive horizon + RTC, single-inflight | beta 10 |
| [`yam_bid_backward.yaml`](yam_bid_backward.yaml) | BID backward, Serial | 16 samples, 16-row window |
| [`yam_bid_single_inflight.yaml`](yam_bid_single_inflight.yaml) | BID backward, single-inflight refill | 16 samples, 5-row window |
| [`yam_bid_multi_inflight.yaml`](yam_bid_multi_inflight.yaml) | BID backward, multi-inflight | 16 samples, 5-row window |
| [`yam_bid_deadline.yaml`](yam_bid_deadline.yaml) | BID backward, deadline schedule | 16 samples, 5-row window |
| [`yam_bid_aac.yaml`](yam_bid_aac.yaml) | BID candidates, AAC chooses the execution length | 16 samples |
| [`yam_act_serial.yaml`](yam_act_serial.yaml) | ACT temporal ensemble, Serial | 5-row window |

The `example-*` studies mostly write their timing inline so each method file is
self-contained. For example, `example-yam-pi05/put_bottles/rtc.yaml` runs RTC with a
32-row minimum and beta 10 and does not use `yam_rtc.yaml`; the ChunkTrust variants
reference their presets. Either form is valid: reference a preset when several variants
share it, and override only what one method changes:

```yaml
inference:
  algorithm: rtc
  config: ../../../inference/yam_rtc.yaml
  rtc: {beta: 10.0}          # this variant's change
```

- These presets select scheduler/algorithm combinations; they do not establish model
  sampling support or hardware validation.
- Model-side sampling and cache options belong to the policy recipe.
- Execution smoothing and command limits belong to `executor/` and embodiment
  control profiles. `blend_policy_steps` governs runtime chunk handoff.

Current Pi05 fixed windows are 32/50. Other policies need a window within their
actual horizon and a deliberate comparison protocol; AutoHorizon remains adaptive.
Historical settings remain evidence, not launch recommendations.

For parameter meanings, supported combinations and warmup behavior, use the
[user guide](../../../guideline.html#optional-algorithm-composition).
For model capability verification, use the
[inference skill](../../../skills/manimux-inference/SKILL.md).

## Model sampling matrix

This integration targets the existing **YAM** deployments: Pi05 JAX joint,
XR1 anchor-relative EEF, LingBot-VLA2 relative joint, DP absolute XYZ/Euler,
and OpenWAM absolute EEF20. A hook and a passing CPU test establish an
implementation path; they do not establish checkpoint latency, GPU memory
capacity, closed-loop stability, or task success.

| Deployment | Serial / Async / ACT ensemble | RTC | PAINT | AAC | AutoHorizon |
|---|---|---|---|---|---|
| Pi05 JAX joint | Existing | Existing | Existing | Existing; full chunk decoding fixed | Existing |
| Pi05 Flexiv JAX absolute joint | Existing | Shared Pi05 hook; CPU integration checked | Not enabled | Not enabled | Not enabled |
| Pi05 Flexiv JAX flange EE / UMI H50 | Real weights + recorded observations, offline IK/runtime checked | Pose conditions + diffIK; real weights/runtime checked | Not enabled | Not enabled | Not enabled |
| Xiaomi XR1 | Existing | Existing | Added flow hook | Added independent batched candidates | Added action attention hook |
| LingBot-VLA2 | Existing | Withdrawn (2026-10-18; latency budget failure) | Added flow hook | Added repeated independent inference | Added action attention hook |
| DP U-Net DDPM | Existing runtime paths | Added VP guidance adaptation | Not applicable | Added batched candidates | Not applicable |
| OpenWAM joint flow | Existing runtime paths | Added joint-flow guidance | Added joint-flow inversion adaptation | Added independent seeds | Added MoT attention hook |

ACT here means the existing temporal-ensemble execution algorithm, not the ACT
policy architecture. Pi05 PyTorch and Pi05 EEF are outside this matrix. Other
embodiments need their own action conversion validation.

The loaded server's `HELLO.capabilities.sampling_modes` is authoritative.
OpenWAM specialized flow modes require CFG scale 1 and a single-stream, full-horizon
backend. RTC allows either compile setting and can opt into `dit_cache_enabled: true`
with `dit_cache_modes: [default, rtc]`. Compiled RTC has synthetic CPU regression
coverage; real-checkpoint CUDA correctness and latency still require a separate probe.
PAINT supports compilation and opt-in `dit_cache_modes: [default, paint]`, with
cache resets between generation, inversion and regeneration. The real-checkpoint
recorded-input probe verified compiled calls and cache isolation; cached outputs
are approximate and closed-loop quality is untested. AutoHorizon retains the
`compile_enabled: false` boundary and disables reuse. Unsupported cache modes fail. AutoHorizon additionally requires
the joint self-attention MoT driver. LingBot RTC is withdrawn. LingBot requires a complete native horizon
for PAINT/AutoHorizon. LingBot now supports compiled functional attention capture;
its pinned vendor must expose `get_predict_velocity_fn` and the explicit attention return. AutoHorizon
needs at least three denoising evaluations and one action token per waypoint.
Unsupported combinations must fail rather than execute the default sampler.

ABC-DiT's existing `yam_abc_dit_rtc_200k*.yaml` deployments use the generic
`train_time_rtc` strategy and model hook. Fixed runtime prefix 7 / request progress
16 retain the official model prefix 4: only the final four fixed rows condition
the model, while all seven rows are preserved in the returned 30-row trajectory.
ABC no longer advertises `paint`; its separate `rtc` hook remains inference-time
guidance. The mount-compensation adapter transforms the generic action condition
through the same joint/frame mapping as observations and decoded actions.

ManiMux's websocket server wrapper accepts `policy_server.autohorizon` with
`hold_thr`, `run_len` and `max_entropy_q`; standalone server recipes place that
block at their top level. `manimux/policies/xpolicylab/autohorizon.py` binds the existing
selector through a call-local context for Pi05 JAX and the shared XR1/LingBot/OpenWAM
path. XPolicyLab files, third-step attention capture and runtime alignment stay
unchanged. Omitted configuration leaves the original model method in place.
Response metadata reports the effective thresholds. Validate `run_len < H` against
the attention matrix: the pinned selector's full-horizon convolution can collapse
to a scalar. Direct XPolicyLab launchers do not apply the wrapper options. See
[AutoHorizon usage](../../../guideline.html#autohorizon) for defaults and YAML.

### Selecting configurations

Use `manimux matrix` from the repository root.
It reads an existing task, retains its checkpoint, cameras, embodiment,
action interval and executor, then generates selecting YAMLs validated through
`manimux.cli.load_config`. It starts neither services nor robots. It refuses to
overwrite existing outputs. DP's measured-history strategy is preserved.
OpenWAM's entire generated comparison disables compilation and DiT caching.

```bash
uv run manimux matrix \
  --base manimux/configs/experiments/example-yam-pi05/put_bottles/serial.yaml \
  --output-dir data/configs/pi05-inference \
  --execution-steps 16 --paint-delay-steps 4 --async-trigger progress \
  --methods serial async act rtc paint autohorizon
```

For AAC, include `aac` in `--methods` and pass `--aac-stats` explicitly. The
statistics must describe EE increments for the selected embodiment and data;
a statistics file from another installation is not evidence that it matches a
new task. AAC requests 20 samples by default in the generated smoke presets;
review memory and latency before fixing the experiment budget.

`--async-trigger progress` retains the complete prediction and uses
`chunk_policy_steps` as the source-progress threshold, including latency-trimmed rows.
`--async-trigger refill` (the compatibility default) caps the source prefix to K and
sets the refill threshold to K action intervals. Choose explicitly; these are different
experiments even when K is equal. Progress currently requires built-in Async with
single-inflight scheduling, not an observation-history strategy plugin.
The generator covers the listed standalone methods; configure BID and ensemble
compositions through the [composition guide](../../../guideline.html#optional-algorithm-composition).

Inputs for the remaining families (station-local experiments; build them like the [example study](../lists/example-yam-pi05.yaml)):

- XR1: `manimux/configs/experiments/{xr1-study}/put_bottles/manimux_step30000.yaml`.
  Supply `--policy-server manimux/configs/policy/xiaomi-xr1/yam/{recipe}.yaml`
  when the base only describes the client. H=30; example K=12, d=4.
- LingBot: `manimux/configs/experiments/{lingbot-study}/<task>/<sampling-variant>.yaml`.
  The former sampling example binds an existing screwdriver checkpoint and disables robot
  execution. It does not restore the retired task into the experiment register.
  H=50; example K=16, d=4.
- DP: `manimux/configs/experiments/{dp-study}/put_bottles/serial_eef_step100000.yaml`.
  H=6; example K=3. PAINT and AutoHorizon are reported as not generated.
- OpenWAM: `manimux/configs/experiments/{openwam-study}/put_bottles/serial_step30000.yaml`.
  Supply `--policy-server manimux/configs/policy/openwam/yam/{recipe}.yaml`, your bound copy of
  [`finetune.yaml`](../policy/openwam/yam/finetune.yaml).
  H=32; example K=12, d=4.

These K/d values are smoke-test examples, not matched study settings. Keep
checkpoint, seed policy, denoising evaluations, action interval, executor,
timeout and scene fixed when estimating an algorithm's effect. PAINT uses three
flow passes, AAC uses multiple samples, and AutoHorizon varies execution length;
equal denoising-step settings do not imply equal compute or equal wall time.
PAINT needs `0 < d <= K` and `K+d <= H`; measured delays can still make a run
infeasible. Do not truncate a checkpoint's action horizon to fit a preset.

### Code ownership and action conversion

`manimux/runtime/` owns request times, overlap masks and execution prefixes.
`policy_adapter/<model>/yam.py` maps canonical absolute joint targets into each
model's physical action representation. `policies/xpolicylab/client.py` transports
the transformed condition with the observation. `third_party/XPolicyLab/policy/<model>/`
owns normalization, noise, sampling and output metadata.

- XR1: old absolute joint targets go through FK and are rebased to the new
  observation's EE frame before normalization. PAINT now uses the RTC codec.
- LingBot: the server subtracts the current observed arm joints, then applies
  training normalization and padding; grippers remain absolute.
- OpenWAM: FK produces absolute per-arm EEF20, then the **action** index map is
  applied. Unified proprio and action indices need not be identical.
- DP: FK produces absolute per-arm XYZ/Euler plus gripper; normalized conditions
  are inserted at `n_obs_steps - 1`, the start of the returned action window.
  Its camera/state input uses measured history, not repeated current frames.

AAC scores all candidates in the same physical EE-increment space. Relative
joint/EEF outputs are anchored before scoring; absolute EEF candidates are
scored without IK. It returns the full selected native chunk and
`aac.execution_steps`. The embodiment adapter decodes the full horizon before
the runtime selects the execution prefix. This also preserves fixed-horizon
LingBot, DP and OpenWAM adapters. StarVLA returns the same execution-length key.

### Algorithm provenance and validation limits

- [PAINT Algorithm 1](https://arxiv.org/html/2606.19774v1) supplies the naive
  forward, backward Euler inversion, prefix-noise replacement and final forward
  sequence. `third_party/XPolicyLab/utils/flow_sampling.py` implements the flow sequence for
  XR1/LingBot. `policy/OpenWAM/sampling.py` extends it to the checkpoint's joint
  video/action grid; this is a local WAM adaptation, not an official WAM port.
- [RTC](https://arxiv.org/html/2506.07339v2) uses guided denoising and runtime
  overlap weighting. DP's `policy/DP/rtc.py` uses a variance-preserving PiGDM
  approximation, `r_t² = sigma_t²`, with a capped epsilon correction and the
  native diffusion scheduler. Metadata identifies it as `vp_pigdm_capped_v1`.
  It is **not** Pi05's flow-Euler recurrence or a validated official DP port.
  OpenWAM identifies its conditioned sampler as `joint_flow_v1`.
- [AutoHorizon](https://arxiv.org/html/2602.21445v1) captures third-step action
  self-attention. The selector is copied from the previously audited official
  implementation at `c7504f1756109103f2cfcc2e23f1b1a23841c885`; its reverse-pointer
  convention is preserved. New model-specific attention hooks retain the full
  visible-key softmax before extracting the action block. Their usefulness for
  XR1/LingBot/OpenWAM still needs measurement.

Offline checks cover flow invariants, independent candidate seeds, attention
selection, joint/EEF score equivalence, action-reference conversion, preservation
of sampling fields, execution-prefix timing and real config-loader dispatch.
Tests live locally under the repository's test ignore policy. Run from the
correct checkout; the parent has a legacy `client_server` package that can
shadow XPolicyLab tests.

```bash
PYTHONPATH=. envs/yam/.venv/bin/python -m pytest -o addopts='' -q \
  tests/unit/test_inference_expansion.py

cd third_party/XPolicyLab
PYTHONPATH=..:policy/Pi_05/openpi/src JAX_PLATFORMS=cpu \
  policy/Pi_05/openpi/.venv/bin/python -m pytest -o addopts='' -q \
  tests/unit/test_flow_sampling_expansion.py tests/unit/test_ws_infer_sampling.py \
  tests/unit/test_lingbot_vla2_xpolicy_adapter.py tests/unit/test_openwam_artifact_identity.py \
  tests/unit/test_pi05_aac_adapter.py tests/unit/test_pi05_paint_adapter.py
```

Before counting a new pair as model-validated, load the intended checkpoint and
verify HELLO, a default request, a specialized request, finite/full-horizon output,
metadata and reset behavior. For guidance, test zero weights against default with
identical noise and nonzero weights against a known prefix. For AAC, check actual
candidate diversity; for AutoHorizon, compare identical-noise actions with default.
Record latency and peak memory. These real-weight checks and robot trials remain
outstanding for the newly added combinations.


### Shared sampler structure and cache validation

`third_party/XPolicyLab/utils/sampling_contracts.py` owns CPU request checks (shapes, finite
values, weights in [0,1], positive beta). It imports neither Torch nor JAX.
Pi05 asks for writable copies; each model retains its normalization and schedule.
`flow_sampling.rtc_correction` shares only the clean-estimate Torch VJP between
OpenWAM, FastWAM and the generic RTC sampler. Pi05 JAX, Xiaomi and LingBot native
loops remain separate. Do not force them through a common scheduler.

OpenWAM's `dit_cache_modes` is a startup-validated allowlist, default `[default]`.
The engine selects cache per request without swapping its global cache object.
RTC stores corrected action predictions and native video predictions; reuse
skips forward and VJP together. Preserve native similarity and skip rules.
PAINT stores raw joint-flow predictions and resets cache at each of its three
integration passes. Its response reports aggregate and per-pass counters.
For an all-task example and commands see [RTC cache](../../../guideline.html#openwam-rtc-cache).
Keep uncached parity tests distinct from approximate cached quality/latency tests.

### Compilation support

Verify compilation support in the selected backend and sampler implementation.
Use the loaded server's metadata and current capability checks. Cache, precision,
attention capture and graph compilation are separate controls. Keep measurements
and private checkpoint comparison tables in local experiment records.

## Inference algorithm versus executor

External planners can submit bounded serial policy calls to one rollout through
`manimux-rpent serve`. Its shared mailbox accepts motion and policy calls, holds between calls and receives feedback
after command dispatch, reusing the existing client, adapter and executor. See
[unified RPent tools](../../agents/rpent/README.md) for the protocol and lifecycle.

Current experiment entries explicitly select `executor.type: direct` for every
inference method. New experiment configs follow that selection; Smooth/MPC remain
available implementations, not the current experiment baseline.

Direct bounds normalized grippers using explicit action-contract indices (or the
existing shared motion-limit indices), including when no rate limits are configured.
It clips the requested aperture before rate shaping and the final command afterwards;
rate history retains the emitted position increment at saturation. It never infers a
gripper from group width or clips arm coordinates. The input reference and recorded
`infra_output`, `canonical_raw` and committed plans remain untouched. Formal ticks
with clipping emit `gripper_clipped`; warmup emits `warmup_gripper_clipped` through
the preview event channel. Each event identifies plan/tick/time and per-group
`coordinate_index`, `raw_aperture`, `clipped_aperture`,
`unclipped_command_aperture`, `command_aperture`, `reference_clip_delta` and
`command_clip_delta`. Deltas are after minus before. Events describe executor
decisions before dispatch, not sent-command evidence. Large overshoots remain
recorded rather than being relabelled as valid model outputs.

Ordinary asynchronous chunking is named **Async** (`inference.algorithm: async`).
Serial selects `inference.algorithm: serial`; its schedule defaults to `serial`.
Both use the same chunk strategy implementation with unchanged timing behavior.
ManiMux remains the framework/package/CLI name. `manimux` is not an algorithm or
strategy selector; configs must select `async` or `serial` explicitly. Runtime
metadata uses these names. Existing record metadata and output directories are
not rewritten. Strategy plugins for ordinary asynchronous chunking report `async`.

Read `manimux/runtime/scheduling.py` (`RequestScheduler`) and
`manimux/runtime/inference.py` (`InferenceStrategy`, `build_inference_strategy`).
The scheduler owns request admission: in-flight capacity, optional frequency cap,
ordinary refill/continuous triggers, and serial execution completion. It calls the
strategy only when transport admission allows a request. The strategy retains
algorithm readiness (RTC/PAINT execution windows, ACT query interval, selected
AAC/AutoHorizon prefix), sampling fields, chunk preparation and response feedback.
Do not reimplement transport busy checks in each algorithm.

For `request_trigger: refill`, `refill_threshold_s` must convert to a finite,
positive integer nanosecond duration using the scheduler's rounding. Reject zero
and positive values that round to zero during configuration validation. Admission
remains strictly below the threshold; an empty or exhausted timeline has zero
remaining duration and is therefore eligible with every valid refill threshold.

Ordinary Async can opt into `request_trigger: progress` with `single_inflight`.
The shared `chunk_policy_steps` becomes its source-progress threshold rather than
`max_chunk_policy_steps`; retain the full model horizon. `DefaultChunkStrategy`
updates its source offset only on accepted plans and adds `timeline.cursor(now)`
to count latency-trimmed rows like RTC/PAINT. Reset clears accepted progress;
warmup and rejected responses do not advance it. The scheduler still owns capacity,
and this mode does not consult `refill_threshold_s`. Validate K < H, no source cap,
`drop_infer_latency` or `first_step_when_ready`, and blend handoff. The shared
`handoff_skip_steps` rules still apply.
With `first_step_when_ready` and an uncropped adapter output, progress starts at
zero on activation, so K policy intervals pass before the next submission.
With progress-triggered Async, a complete first chunk on the observation clock
starts untrimmed at commit. Later chunks use their source time grid. Adapter
timing offsets, pretrimmed chunks and dense trajectories keep their declared grid.
VLASH also starts its first measured-state chunk untrimmed. Time-aligned strategies
such as asynchronous BID follow their configured action-start mode from the first
chunk. Plan age and E2E latency use the measured capture time, including when the action
grid starts at a different time.
This is distinct from `min_plan_hold_policy_steps`, which gates replacement,
not submission. Warmup uses the same progress trigger through its private planner.

On each eligible control tick, the scheduler calls the optional
`observe_snapshot(snapshot)` hook **before** admission checks. DP/UMI history plugins
use it to retain camera/state samples while inference is busy. `build_submission`
then consumes that history and may return `None` for algorithm reasons. Call
`scheduler.on_submitted(now_ns)` only after submitting the prepared request, and
reset the scheduler together with the strategy. Warmup keeps its independent,
reset-fenced single-request lifecycle. Request-sequence invalidation, deadlines,
and paused/Home response filtering remain in the runtime.

`inference.min_plan_hold_policy_steps` defaults to zero (direct replacement).
Its primary purpose is to prevent rapid plan replacement during continuous
multi-inflight inference; continuous single-inflight can use it too. It is an
optional replacement gate, not a request cadence, model horizon or control rate.
Ordinary Serial/RTC presets should leave it at zero unless an additional hold is
explicitly needed. Existing nested RTC execution/request parameters are unchanged.
Positive values require resolved single-inflight/multi-inflight and inline decoding.
`EdgeRuntime` retains only the newest eligible raw response until
`ActionTimeline.replacement_ready` permits replacement: count model policy intervals
from the active runtime trajectory's activation, capped by its end. A command-cubic
blend activates at its blend start. Receipt frees the
single-inflight slot; releasing a buffered response must not free a newer request.
Recheck the response's own deadline and accepted sequence at release. Decode,
select/prepare and commit against the release clock, retaining the request's
observation decode seed until then. Supersession, Pause and Home discard pending
state through the strategy rejection lifecycle. RTC/PAINT use their reference-plan
fence for buffered single-inflight too; prefix checks and ACT fusion use aligned
handoff timestamps. The zero path retains its original preparation and scheduling.
This setting does not change RTC's separate request-cadence parameter of the same
name. Usage is in [minimum execution horizon](../../../guideline.html#minimum-execution-horizon).

`inference.strategy` still selects `module:factory` or a
`manimux.inference_strategies` entry point. Existing history wrappers share the
same scheduler as their delegate. Streaming/continuous custom strategies remain
unsupported until their lifecycle and action-reference handling are validated.
See [scheduling and action clocks](../../runtime/README.md#inference-implementation-contract) for the config matrix.

The optional `StrategyActionDecoder` protocol declares `decode_action(raw, context, *, adapter)` and decodes
candidate predictions using the existing adapter. `decode_strategy_action` uses it
for inline execution and warmup; other strategies retain the original single decode.
The optional `StrategyChunkSelector` protocol declares `select_chunk(chunk=..., now_ns=...)` and defers candidate selection
until immediately before commit. For this path, selection and `prepare_chunk` use
the same timestamp as timeline commit, and recording captures the selected full
prediction before prefix preparation. Warmup commits only to its isolated preview
timeline. Strategies that need the final alignment clock without candidate selection
can declare `prepare_at_commit = True`. Check plan age separately at admission.
PAINT checks the conditioning reference after anchor conversion. The forecast
sets the prefix length. A late response remains eligible if it passes the usual
reference, freshness and horizon checks. Commit feedback records
`time_trimmed_steps` once, excluding intentional handoff skips. Rejection feedback
uses the full wait when preparation ran, otherwise the worker time.

BID uses these hooks with adapters declaring `supports_candidate_decoding`; it retains
its full reference and timing only after plan acceptance. Selected-prefix strategies
(including AAC and AutoHorizon) declare `hold_last_step` so the terminal target receives
a full policy interval. With commit-time playback, any dense samples leading into
target zero start at commit. The first source target keeps its offset from the
first dense sample. The source and runtime plans end together, K policy intervals
after target zero. Prefix preparation preserves the decoded
runtime trajectory and applied handoff; the timeline caps dense rows to the selected
source prefix. The timeline's shared
`first_future_step` defines latency rounding for both selection and commit.
Model sampling and wire conversion remain in the backend.

`EnsembleSource.ensemble_scope` declares the allowed contribution range. With
`full_prediction`, the wrapper fuses/stores the complete prediction and then calls
the source's `prepare_chunk` to crop execution. With `execution_prefix`, it calls
`prepare_chunk` first and fuses/stores only its output. Preparation runs once;
RTC/PAINT use it for validity checks and currently return the full horizon. Fixed
BID and Serial ACT use full_prediction; AAC, AutoHorizon and BID+AAC use
execution_prefix. The wrapper must not dispatch on algorithm names. Rejection
removes pending candidates and rejected ensemble contributions; reset clears both
the wrapped strategy and ensemble history. Warmup may decode/select previews but
never advances accepted plan history.

For user-facing enable/disable examples and the distinction between RTC sampling,
Timeline seam blending and output ensembling, use
[Supported combinations](../../../guideline.html#optional-algorithm-composition).
The combination flag defaults off; standalone ACT remains enabled by its algorithm
selection regardless of that flag. Do not present a valid combination as a measured
improvement, or change the contribution scope as a cosmetic refactor.

`RequestState.expected_decode_ns` carries the shared `DecodeForecast` value at
submission (zero for inline decoding). Strategies consume this snapshot instead
of maintaining another decode window. Train-time RTC's `decode_max` estimator
combines it with the last accepted request's submission-to-worker-completion time
and current observation age, counting prefix rows from the action origin; see
[the timing contract](../../runtime/README.md#train-time-rtc). The current model
latency is not yet observable when a hard prefix must be submitted.

`manimux/runtime/timeline.py` owns `ActionTimeline`: committing and sampling decoded
joint trajectories on the runtime clock. Keep chunk handoff here and in the
strategy. Do not fake measured state or modify observations to implement another
algorithm's overlap/truncation behavior.

Serial scheduling uses `algorithm: serial`, `inference_schedule: serial` and
`action_start_mode: first_step_when_ready`. It accepts inline or process decoding;
the existing in-flight flag covers both inference and decoding. A decoded chunk
must retain source offset zero. `ActionTimeline` limits dense runtime rows to the
selected source prefix before shifting execution to commit time. The next request
waits for that execution window to finish; physical measured arrival is separate.
The configured `max_plan_age_s` still limits observation-to-commit age, including
provider latency; `first_step_when_ready` does not reset that safety clock.
`plan_too_old` events and agent receipts retain the measured age, configured limit,
inference duration and request-scoped response artifact directory. Provider success
and runtime admission are separate outcomes. Deadline, session and action-space
rejections also preserve their actual cause in agent receipts instead of a generic
`policy_response_rejected` message. Do not extend the age limit merely because a
provider response arrives within its separate transport timeout.

Read `manimux/runtime/executors/base.py`: an executor implements `reset(state)`,
`horizon_steps` and `step(now_ns, state, reference) -> RobotCommand`. It consumes
`ActionHorizon` and owns command generation/smoothing/configured limits, not model
requests or hardware sessions. Follow the actual executor construction in
`runtime/edge.py` when adding a type; do not assume the policy plugin loader applies.
Per-group gripper indices come from assembly layout, not a universal last-column
assumption. Reject unsupported behavior rather than silently choosing another mode.

`executor.smooth.gripper.mode` is a tagged, mutually exclusive aperture mapping:
`continuous` forwards normalized model openings, `curve` applies its required
`deadzone` and `exponent` before IK and timeline commit, and `close_latch` owns the
stateful close/open thresholds in the executor. Do not place curve parameters in
`policy.adapter` or latch thresholds beside a continuous/curve mode. Common
`group_indices` and motion rates remain valid for every mode. The loader derives the
adapter-side stateless mapping from this single authored block so recorded plans,
IK and hardware commands use the same aperture.

Curve mapping is supported by `JointAdapter`, Tianji absolute-EE adapters (XR-1
and Pi05), and the Tianji UMI-DP adapter. Other adapters reject this mode at
construction. An adapter must declare `supports_gripper_mapping = True` only when
it maps decoded tool coordinates before timeline commit and inversely maps RTC
conditions back into model units. Use the shared `GripperMapping`; leave measured
observations and arm coordinates unchanged. Zero-weight RTC padding stays padding.
`hysteresis` initializes its closed/open state from measured aperture; `close_latch`
retains its separate explicit-reset and inference-hold behavior.

Three independent timing controls for Smooth `close_latch` default to off.
They apply per group and leave arm commands unchanged.

- A nonnegative `plunge_close_sync_tol_rad` delays a new close request while any
  arm joint exceeds the allowed absolute error from the current reference.
  `plunge_close_sync_source` selects the bounded command (`command`, default)
  or the current joint feedback (`measured`). While waiting, target at least
  `close_threshold + 0.08` or the previous aperture, whichever is greater,
  capped at `open_value` and subject to rate limits. A sustained request latches
  after `plunge_close_max_hold_s` (default 0.54 s) even if error remains high.
  Null removes the time limit. Canceling the request clears the timer.
- A positive `stationary_release_dwell_s` requires continuous low arm command
  speed during open intent after the minimum closed period. The dwell and
  `open_confirm_s` timers run concurrently. Exceeding
  `stationary_release_max_speed_rad_s` (default 0.25 rad/s) restarts the dwell.
  Command speed alone cannot establish physical rest.
- A positive `stale_open_hold_s` keeps the target open for that interval after
  the latch releases when the current plan's observation was captured at or
  before release. A newer observation can command closure immediately. Inference
  gaps preserve the release timestamp. Explicit resets clear it.

For scheduling changes use a deterministic clock and synthetic chunks to check
timestamps, overlap, delayed/rejected responses and reset as relevant. For executor
changes check actual arm/tool limits and output groups. Preserve capability checks;
an algorithm setting alone does not implement the model's sampling hooks.

### Retimed RTC, sigmoid handoff and joint position lead

Use the [configuration guide](../../../guideline.html#retimed-rtc) and the
`example-tianji-pi05/pack_plate` variants. Keep all three features opt-in. The
existing RTC recipe remains the baseline. Verify ordinary joint execution and
late-response recovery with a virtual clock, a synthetic single arm and a
disconnected command sink.

- Preserve checkpoint identity with `native_action_interval`. Use the playback
  interval for decoding and scheduling. In `kinematics/retiming.py` share TCP knots
  across partitions before IK. Return the complete solved path with its original
  TCP targets, then choose a common phase in `runtime/rtc/retimed.py`.
- Keep real admission and preview on the same `PlanningContext` hooks. A gap
  attempt uses issued-command feedback. A failed attempt requires a newer
  observation and unconditioned row-zero restart before normal RTC resumes.
  Never extrapolate an expired timeline or bypass the plan age check.
- Commit sigmoid handoffs in `runtime/timeline.py` against old time-aligned
  references before installing the candidate. Apply the window independently
  to nominal and compensated grids. Do not stack blend steps or handoff skips.
- `runtime/position_lead.py` differentiates original joint samples before phase
  selection. Only the executor reads `RuntimeTrajectory.executor_groups`.
  Use the nominal trajectory for subsequent conditions. The optional recorded
  `ticks/pre_executor_target` distinguishes feedforward from executor smoothing.
  A missing target during a hold is stored as NaN.

### Signed Async handoff adjustment

For standalone single-inflight Async using `drop_infer_latency` and blend handoff,
`handoff_skip_steps` may be negative: retain that many latency-trimmed rows at the
same handoff clock, extending the remaining trajectory. Total crop is clamped at
zero and the first chunk is not adjusted. Source-progress triggers count the actual
crop plus the active cursor. This changes timing alignment, not physical speed
limits, and does not guarantee continuous commands. Other algorithms retain their
existing nonnegative restrictions.

### RTC waypoint handoff skip

`handoff_skip_steps: S` is an execution-only prefix crop in `ActionTimeline.commit`,
after inference, waypoint planning and diff IK have finished. With the same request
and outgoing reference, changing `S` must not change RTC conditions or weights,
model output processing, IK seeds, waypoint targets, or the decoded joint path.
UMI history alignment retains its trained first-action offset and never shifts
conditions to compensate for a future crop.

The timeline first verifies the uncut waypoint's reference and handoff clock, then
removes `S` source rows and the corresponding duration of dense runtime samples.
The start times stay fixed; later decoded points occupy the earlier time slots,
and the end moves earlier by the skipped duration. No replacement lead-in is
generated. A nonzero crop can remove the continuous waypoint seed and introduce
a position jump; the executor still applies its configured limits. Waypoint chunks
require `blend_policy_steps: 0`. Missing/late/changed waypoint validation remains
independent of skip; there is no shifted-condition rejection.

The first chunk is unskipped. Choose `S < H`; a crop that exhausts the usable decoded
suffix is rejected. RTC keeps the original `H` decoded rows and accounts for the
actual committed trim when reading its cursor. The next request therefore sees
the surviving outgoing actions, without offsetting its new condition by `S`.
An empty overlap uses default sampling. Numeric initial delay is validated against
the model horizon (`2*initial_delay_policy_steps <= H`), not a skip-shifted mask.
Measured delay remains wall-clock latency and excludes intentional skip.
Acceptance events distinguish `rtc_source_horizon` (`H`), `rtc_effective_horizon`
(`H-S`, before latency trimming), and `rtc_handoff_skip_steps`.

<a id="robogui-replay-and-recording"></a>

## Opt-in inference composition

The factory retains one base strategy and optionally wraps it with `EnsembleStrategy`
when `temporal_ensemble.enabled` is true. Composition reuses existing decode, selection,
prepare, acceptance and rejection hooks; it introduces no second runtime loop.
`bid.execution_horizon` is `fixed` by default and accepts `aac` for candidate selection
with an adaptive prefix. These new paths use complete inline absolute-joint decoding.

Serial ACT also uses `EnsembleStrategy`, around a small `SerialACTStrategy` that
reuses default request construction and crops the execution prefix after fusion.
`chunk_policy_steps` sets K (null means H); the asynchronous query-interval alias
is bypassed in serial mode. Full unfused predictions remain in the ensemble history,
anchored at each commit time. The existing serial scheduler and final-row hold enforce
K action intervals; the model horizon, observation timestamps and asynchronous ACT
strategy remain unchanged.

AAC/AutoHorizon retain serial defaults but permit explicit single/multi-inflight
schedules. Asynchronous adaptive preparation caps source rows before Timeline removes
expired rows. AAC defers candidate selection/history until commit for asynchronous or
ensemble paths. AAC requires inline decoding, including plain serial AAC with
client-side selection. XPolicyLab and StarVLA receive accepted history through
`AacInferenceRequest.aac_previous`. The runtime validates finite `aac_features`
of shape `(num_samples, full_horizon, 2, 7)` before committing the selected prefix.
Serial clients using `"0"` or `"mean"` may omit this field. Backward selection and
deferred candidate selection require it. Rejection retains the last accepted
history. Pause, Home and reset clear it and invalidate pending replies.
PAINT streaming retains the accepted-plan identity with each condition and rejects
replaced references.
The streaming wrapper accepts existing PAINT/AutoHorizon sampler modes without changing
XPolicyLab. See [the composition timing contract](../../runtime/README.md#optional-algorithm-composition)
for reference history, horizon validity and unsupported combinations.
