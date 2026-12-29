# Real-time chunking

## Command-continuous handoff and RTC command prediction

`inference.blend_mode: command_cubic` explicitly selects a Hermite bridge from the
last issued joint command and nominal-control-tick velocity at commit to source row
`trim + blend_policy_steps - 1` and its outgoing tangent. The source row grid and
RTC execution cursor are unchanged. The plan activates at commit, before its first
retained source row if necessary. Sampling and recorded committed rows include the
bridge; canonical raw rows remain untouched. Gripper indices use a monotone smoothstep.
`linear` remains the default. Cubic requires standalone Async/RTC with Smooth, complete-group decoding and at least
two blend rows; it rejects adapter runtime trajectories, waypoint handoffs and serial holds.

With `handoff: blend`, `blend_mode: command_cosine` supports Async, Serial and RTC
joint plans with a positive blend length. The timeline adds outgoing displacement to
the last command, clamps each coordinate between that command and its new target,
then blends toward the target with cosine weights. Both grids use the same source
clock. Gripper coordinates come from the explicit action layout and keep the
incoming apertures. ReClock shaping and step IK retain their linear-mode checks.

RTC `condition_source` selects `canonical` (default), `timeline`, or `executor`.
The optional strategy `set_condition_predictor(callable)` hook receives the executor's
`predict_commands(timeline, origin_ns, dt_ns, steps, group_order, now_ns)` callable.
It returns a valid-row mask and packed absolute joint rows without mutating live state.
Smooth predicts by copying its filter state and stepping the accepted timeline at
nominal control cadence. Its recent command history covers observation timestamps
before the latest command. Reset/hold clear this history. Missing delay-prefix history
falls back to unconditioned inference; missing future rows get zero weight. Feedback
pose guards and latched/discrete grippers are unsupported. This predicts commands,
not measured motion, and does not anticipate a replacement plan or control jitter.

`ActionContext.decode_reference` carries a separately timestamped accepted joint
horizon to inline and process adapters. SAPolicy's opt-in
`policy.adapter.ik_seed_source: previous_plan` interpolates the first decoded row's
seed from that horizon, falling back to the existing runtime seed outside coverage.
Later IK rows retain sequential seeding. Measured observations are not modified.
This reduces seed-time mismatch; it does not enforce branch continuity or cap steps.
