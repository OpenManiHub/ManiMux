# Config lists

A list selects reusable runtime configurations, a formal trial plan and one recording
root. It does not override model or inference parameters. Published variants remain
in `../experiments/`; this station's lists live in `../experiments_local/lists/`.
Any variant also works directly with `run --config` for trials.

```yaml
id: my-study
recording:
  root: /data/robot-experiments
experiments:
  - id: coin_rtc
    config: ../experiments/my-policy/coin/rtc32_beta10.yaml
    label: RTC beta 10
    trials:
      layout_ids: ['01', '02']
      repeats: 3
```

The example requires a matching concrete variant and task definitions. Relative
`config` and `recording.root` paths resolve beside this file. Optional `local` selects
a station; command-line `--local` takes precedence. Each entry can declare `history`
paths relative to the recording root; only matching recorded conditions count.

Formal output: `<recording.root>/<id>/<task>/<variant>/session-…/rollout-…`.
Reloading the same list resumes that identity and progress. Use the same
`--config-list` file for camera, generic policy and runtime. When service recipes
differ, select an entry explicitly with `--experiment-id`; switching does not
restart services automatically. `inspect --config-list` is read-only unless `--index`
is supplied, which refreshes the derived inventory.

Published lists: [`example-synthetic`](example-synthetic.yaml) (no hardware; its `local`
selects the empty `local/synthetic.yaml` station), [`example-yam-pi05`](example-yam-pi05.yaml),
[`example-yam-dream1`](example-yam-dream1.yaml) and
[`example-tianji-pi05`](example-tianji-pi05.yaml), and
[`example-flexiv-pi05-models`](example-flexiv-pi05-models.yaml).

Automatic deployment is a separate, explicitly requested workflow; do not enable it
merely to make a mixed experiment list switchable. Follow the
[model deployment boundary](../../../AGENTS.md#model-deployment-and-experiment-switching).
For ordinary studies, omit `policy_switching` and use manual model/runtime commands.

When automatic model deployment is explicitly requested, `policy_switching: on_demand` allows different XPolicyLab model recipes
with identical robot and camera services. The generic policy launcher owns one
model subprocess and loads the selected recipe on the next client connection.
Use `manimux.servers.policy --config-list <list>` without `--experiment-id` for
this mode. Model identity/capability checks still apply; active connections block
cross-model replacement. Idle RoboGUI selection rebuilds the adapter/runtime at
Prepare. Sampler changes for the same recipe retain loaded weights. Each model's
dependencies must be installed in the launcher's environment; no hardware is
owned by the model catalog.

Only the published `example-*` lists and this README are allowlisted in Git. Other local
lists remain ignored unless deliberately published together with their variants.
The former `collections/` directory is now `lists/`; YAML contents and recorded data
are unchanged. Internal `manimux.collections` and saved `collection` metadata names
remain for historical compatibility.

See the [config map](../README.md) for ownership and the
[user guide](../../../guideline.html#experiment-lists) for complete launch workflows.

## Collections, composition and idle selection

`manimux/configuration.py` composes file-relative `_base_` experiment/task references
and resolves named poses, YAML mappings and merges. `manimux/experiment.py` loads
component references, combines shared control parameters and validates experiments.
`manimux/station.py` binds device/service addresses and storage roots; provider-specific
checkpoint fields belong to `manimux/policies/recipe.py`. Application modules import
these owners directly. `manimux/cli.py` retains command dispatch and compatibility
exports for existing configuration callers.
`manimux/collections.py` validates `configs/lists/*.yaml`, assigns stable output identity,
selects trial budgets, checks saved-condition fingerprints and imports matching history.
`manimux/experiment_list.py` is the internal selection/metadata representation.

Condition fingerprints include the recorded robot assembly digest and the bindings
used by the selected assembly or camera recipe. Filter out unused station bindings
only when the assembly file matches that digest. Older manifests without an assembly
digest retain all recorded bindings for comparison. Ignore a new station binding
only when the verified current assembly and camera recipe leave it unused.
Full bindings remain in the original session manifests.
For history comparison, a newly added top-level `initial_poses` reference can
match an older assembly only if the current bytes match the current digest,
removing that single line reproduces the saved digest and the resolved start
joints agree. All other assembly content and effective robot options remain checked.
An on-demand catalog's generated recipe route is normalized to its declared endpoint
for progress comparison; model recipe, backend identity and custom routes remain checked.

Formal studies use `run --config-list ... [--experiment-id ...]`. Any concrete
runtime variant can also use `run --config` for interactive unscored trials, or
`run --config --once` for one rollout. `experiment.trial_config` copies the resolved recipe,
clears study history/layout/repeat state and assigns a separate trial output root.
The session and GUI both reject experiment preparation in this route. Camera and
generic policy launchers accept the same two inputs. Config inspection must not
import robot implementations or hardware dependencies. Public `serve` is removed. The stored/internal launch-mode values
remain `serve` (interactive) and `run` (once); these are record/protocol fields, not
public CLI names. Collection recording.root is authoritative; reject
station output overrides and variant output paths. Task/method selection and explicit
ID selection use the same `<root>/<collection>/<task>/<variant>/session-…` output.

`RuntimeSessionService` accepts idle selection after recovery and evaluation. It
checks shared service contracts before creating a session and rejects incompatible
switches. Follow the [model deployment boundary](../../../AGENTS.md#model-deployment-and-experiment-switching):
an experiment-list request does not authorize automatic model replacement. Keep
manual model/runtime commands unless that automation is explicitly requested.
Collections may enumerate incompatible services, but camera/model launchers
require an explicit ID when their recipes differ unless `policy_switching: on_demand`
delegates model loading to the generic policy catalog. That catalog requires matching
robot/camera services and loads the selected model on the next connection at Prepare.
The catalog's 120-second load deadline is covered by a connection/HELLO timeout of
at least 130 seconds and a worker readiness timeout of at least 150 seconds, with
20 seconds beyond the effective connection timeout. Longer configured waits are
preserved. Startup, connection and display-only warmup waits remain in manifests
but do not change scientific fingerprints; executable inference deadlines do.
Starting-pose-only changes are compatible and take effect at Prepare.
The selection menu lists service-compatible methods. Remaining Trials uses all
methods in the selected task's collection.
For XPolicyLab, `policy.action_dt_s` is runtime-owned and may change between
completed trials when the service recipes match. Prepare rebuilds the client
frequency and adapter timestamps; checkpoint, backend identity, horizon and
server-side timing settings still participate in compatibility checks.

Prepare uses a retained `prepare_request_id`: reading controls does not consume it.
In plain `run --config` demo/trial sessions, RoboGUI exposes an editable **Task prompt**
before Prepare. Prepare freezes the trimmed text in `task_command`; the session copies
it into that rollout's `run.task_prompt` before constructing the runtime, so warmup,
inference and episode metadata agree. Idle heartbeats preserve the local draft, while
a new service seeds it from YAML. Finish before changing instructions. Formal
`--config-list` studies retain configured prompts and evaluation controls; demo sessions
hide layout/scoring controls, including **Edit last evaluation**.

Policy plans retain the frozen task prompt even when the optional policy display label
is empty. Publishing an unlabeled policy must not clear the running task instruction.
Each episode also starts its own first-feedback timeout. An old rollout timestamp must
not mark the next Prepare unavailable or close its warmup preview; episode events do
not count as fresh robot feedback, and a missing first state still expires.

The idle session acknowledges admission with `rollout_prepare_accepted` and repeats
`prepare_ack` in idle heartbeats. The GUI clears transmission only on matching
acknowledgment, episode start, failure or a new service boundary. The session ignores
repeated admission of the same ID; a lost reply must neither strand Preparing nor
create another rollout. Resource cleanup finishes before the session advertises idle.

After Prepare and before first Start, **Back to setup** requests the existing Finish
cleanup. Setup remains locked until the owning runtime has stopped, completed required
Home/release checks and finalized its recording. A GUI Finish with no acknowledged Start
is recorded as `preparation_cancelled`, with the prepared identity retained and
`experiment_mode=false`; it skips evaluation and consumes no repeat. Start is remembered
independently of RPent's idle hold while planning. Once Start is acknowledged, Finish
retains the normal evaluation flow, even if no policy action was dispatched. Reconnects
restore the frozen Start selection so Resume cannot lose its identity.

Finish and active-rollout Home also carry retained request IDs. Reading GUI controls
does not consume them. The runtime control mailbox deduplicates Home by run directory,
episode and request ID; Home completion repeats `home_ack` in state metadata. Shutdown
progress acknowledges Finish. New ID-bearing commands must match the current episode.
`control_revision` travels with Start/Pause and returns in `control_status`: GUI intent
is not runtime confirmation. A transport timeout must not silently discard a requested
Home/Finish. The idle service polls controls every 20 ms by default.

After command validation, EdgeRuntime checks the local RoboGUI mailbox again
under its lock. Pending Home or Finish blocks the write, and a pending Pause or
stale control sample blocks task commands while allowing position hold. This
check leaves request IDs and pause latches for the next control poll. A blocked
write triggers an immediate feedback read and produces no sent-command feedback.

`OperationStatus` reports `runtime_preparing` and `runtime_home` from its own publisher
thread during blocking setup/Home. It reports phase elapsed time and process liveness,
never hardware health. Missing progress heartbeats keep Prepare blocked and show
unknown hardware state; they do not authorize another attempt or release resources.

RoboGUI keeps layout selection per task across algorithm/initial-pose session changes,
falling back only when that layout is unavailable. Rendering and history scans run
outside the control-state lock; asynchronous history results carry a selection epoch.
Reference previews cache decoded pixels by file identity; Start rereads and hashes the
selected image before freezing experiment identity. Camera labels distinguish advancing
frame metadata, stale previews and frozen end-of-trial evidence. Ended-trial images stay
visible until a new trial begins, and recorded camera videos can be downloaded for review.
Evaluation saves run asynchronously with a persistent receipt. Editing the last label
atomically writes `revision` and embeds previous labels in `history`; Skip preserves an
existing label. Run controls retain their position and diagnostic details start collapsed.

Declare optional panels in the [display recipe](../robogui/README.md).
`robogui/capabilities.py` resolves the flags. `robogui/panels/manager.py` applies them.
Keep native trace parsing in the owning agent. Reuse `panel_messages` for new models.

`robogui/panels/trajectory.py` owns the robot scene, current/history plan handles,
measured trails, discarded warmup geometry and their display controls. It receives
the offline robot view and Viser server, never the whole dashboard. The dashboard
owns episode identity, preview admission and operator lifecycle transitions; named
event handlers perform those transitions. Plan validation/metadata preparation stays
separate from rendering so the existing control-lock and FK boundaries remain intact.

`runtime/executors/gripper.py` owns smooth-executor latch, grasp/release event and
diagnostic state. It receives command history and sample period explicitly, while
`SmoothExecutor` owns arm filtering, issued-command history and final shared limits.
`runtime/timeline_plan.py` computes source/runtime plans and samples them without
changing a live timeline. `ActionTimeline.commit` retains admission ordering and
updates all active/outgoing ownership only after construction succeeds.

`runtime/dispatch_strategy.py` adapts inference and warmup to the dispatch action
contract. `PolicyDispatch` alone owns its lock, active calls and reference snapshot.
Its submission factory, plan commit and validated write each check call ownership
under that lock. A cancellation or deadline can therefore invalidate a plan after
decoding or block a command after executor preparation. See the
[RPent dispatch contract](../../agents/rpent/README.md#ownership-and-action-contracts).

`manimux/failures.py` attaches diagnostic source/stage/target at operation boundaries
without changing exception types or recovery decisions. The session retains structured
`failure` metadata and the complete exception chain in both failure events and idle
heartbeats. RoboGUI renders source, reason and next step, with expandable original
details; idle status keeps the category. Missing legacy metadata uses conservative
message classification, and unrecognized failures remain unknown. Never infer DFU,
motor damage or physical readiness from a generic connection error. Camera server
startup/read exceptions include the exact camera name, including before runtime connects.
Robot errors use a transport-neutral title. Explicit native `cartesian_reflex` or
`joint_reflex` errors remain visible through nested cleanup exceptions; classification
does not clear faults or authorize another Prepare.

`runtime/lifecycle.py` publishes `runtime_shutdown` during blocking cleanup. A dedicated
thread owns its ZMQ publisher; it never reads or commands hardware. Phases are stopping,
homing, closing, finalizing and release_blocked, scoped by run_dir and episode_id.
Preparation failures must adopt the pending episode's shutdown identity even when
the previous episode is finalized. A fresh dashboard may rejoin a `release_blocked`
owner with a nonempty session, episode and recovery token. Rejoining enables only
the recovery panel; Home or supported release still requires explicit operator
confirmation. Existing dashboard ownership rejects other sessions and episodes.
The embodiment's `observe_release` callback reports a manual gate without importing
GUI code. The dashboard blocks controls during cleanup and uses this heartbeat
separately from achieved-state freshness. Reporter liveness does not prove motion
progress or controller health. A lost cleanup heartbeat leaves hardware state unknown.

Both CLI `run --config` and session `run --config-list` call `build_runtime`, which
constructs `EdgeRuntime` for every registered inference strategy. Model workers return
actions and capabilities; they do not own robot Home or release. OpenWAM cache/sampling
variants use the same lifecycle. FastWAM's XPolicyLab adapter alone is not evidence of
a configured ManiMux real-hardware deployment.

Exit capabilities currently differ by embodiment and must not be conflated:

| Assembly | Current exit contract |
| --- | --- |
| YAM | Mandatory `home_before_close`, health-checked Home and measured release gate, independent of model/algorithm. |
| Tianji-TacCap | Has Home, but controller `stop()` disables control; has not opted into YAM's mandatory-Home contract. Audit ordering before enabling it. |
| CAN arm assembly (Piper/ARX) | Home is not implemented; `home_on_close=True` is rejected. Do not advertise automatic Home. |
| Franka FR3 / Robotiq | Home and idle recovery are unsupported. Finish stops the owned tracking session and gripper request, then closes connections; receive-only mode performs no actuator writes. |

Changing one shared path requires a strategy regression matrix and an embodiment
capability audit. The same interface name does not establish equivalent hardware behavior.

A fresh runtime is constructed at Prepare. Manifests retain resolved configuration,
source hashes, collection identity and selection metadata. Historical snapshots are
immutable; matching explicit history inputs contribute to live GUI repeat counting.
The derived inventory is refreshed during operation and by `inspect --index`; labels
remain authoritative. See [the protocol](../../../guideline.html#experiment-lists).
