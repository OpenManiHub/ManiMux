---
name: manimux-development
description: Implement or review ManiMux drivers, policy adapters, agent bridges, scheduling, execution or RoboGUI.
---

# Extend ManiMux

Never start hardware services, connect a robot or cause motion without explicit permission.
Use fake devices and disconnected command sinks. Check existing configuration support
before introducing code. Read the relevant [engineering guidance](README.md)
and follow local instructions in the component you edit.

## Choose the owning layer

| Change | Reference |
| --- | --- |
| Arm, gripper, camera, SDK or kinematics | [Components](../../manimux/embodiments/README.md) |
| Model client, sampler or action adapter | [Shared contract](../../manimux/policies/README.md#mandatory-shared-contract-for-every-model-and-backend) |
| Agent integration | [Harnesses](README.md#harness-frameworks) · [RPent](../../manimux/agents/rpent/README.md) |
| Scheduling, IK or executor | [Runtime](../../manimux/runtime/README.md#runtime-robogui-and-configuration-ownership) · [Execution](../../manimux/runtime/executors/README.md) |
| Display, replay or experiment selection | [RoboGUI](../../manimux/robogui/README.md) · [Config lists](../../manimux/configs/lists/README.md) |
| Timing or hardware diagnostics | [Timing](../../manimux/recording/README.md#control-loop-timing) · [Sent commands](../../manimux/embodiments/robot/yam/README.md#submitted-and-sent-yam-commands) · [Tianji](../../manimux/embodiments/arm/tianji/README.md) |

Trace the YAML through its loader to the implementation. Keep SDK quirks in the
component and model implementations upstream. Share adapters, command validation
and one device lifecycle across policy and agent execution. Preserve IK failure
handling, warmup parity, pause and finish semantics. Before changing cleanup or
Home, review [hardware exit safety](../../manimux/embodiments/README.md#hardware-exit-safety).
Test faults offline. Failed Home must never trigger automatic torque release.

## Deployment handoff requires a complete run without hardware commands

For a new or changed model or adapter, send representative observations through
the real provider, response validation, adapter, configured scheduler, timeline
and executor into a disconnected sink. Verify zero hardware connections and sends
through setup, execution and cleanup. Exercise consecutive requests, retain
redacted accepted and rejected responses, and fix shape, range and timeout errors.
Report unavailable checks and distinguish software evidence from physical validation.

## Keep experiments and development debugging separate

Preserve rollout evidence including rejected responses and timings. Keep temporary
fixtures and checks outside production code. Follow the [contribution checks](../../.github/CONTRIBUTING.md).
Commit or push only when requested.

## Leave context in independent work directories

Keep a Git-excluded `WORKSPACE.md` in each new scratch checkout or worktree.
Record purpose, branch, base, target, scope, validation, next step and cleanup
conditions. Update it when resuming or handing off. Exclude credentials.
