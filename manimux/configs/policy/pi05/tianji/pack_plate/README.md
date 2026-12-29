# Pi05 pack-plate deployment

[Pi05 pack-plate profile on Tianji](#pi05-pack-plate-profile-on-tianji) · [Pi05 inter-hand-relative state on Tianji](#pi05-inter-hand-relative-state-on-tianji)

## Pi05 pack-plate profile on Tianji

The [public example](../../../../experiments/example-tianji-pi05/README.md)
selects a wrist-camera EE profile through the
[wrist-only recipe template](wrist-only.yaml).
Bind the operator's matching model export and normalization through a private
station. Concrete checkpoint steps, local training directories and installation
receipts are not part of this public recipe.

### Contract

Preserve the checkpoint's state encoding, action horizon, native interval, wrist
camera order and per-arm TCP frame. The backend restores anchor-relative model
actions to the shared absolute TCP representation; the ManiMux adapter owns FK,
IK and gripper mapping. RTC conditions use the same observation anchors and units.

The assembly owns tool geometry, controller configuration and Home behavior.
The public assembly contains offline geometry only; select a private assembly
with installation-specific Home targets and measured tool loads before connection.
Execution-time choices such as differential IK, dense substeps, blending or waypoint
handoff belong to the experiment and must satisfy the shared runtime contract.
Keep device bindings, calibration and deployment-specific tuning in private files.

For another state representation, see the
[inter-hand-relative profile](#pi05-inter-hand-relative-state-on-tianji).
Use `manimux inspect` and applicable service `--check` modes before the
[shared launch workflow](../../../../../../guideline.html#launch). Robot connection and
motion require explicit operator authorization. Offline configuration and fake-data
checks do not establish real-model timing or physical task success.

## Pi05 inter-hand-relative state on Tianji

Use the public [inter-hand-relative recipe template](inter-hand-relative.yaml)
with a private experiment and station. Supply the matching model export, training
profile, normalization and calibration. No training-run selection or held-out
validation result is published by this template.

### State and action contract

For common-frame TCP transforms `T_R` and `T_L`, the state encodes
`inv(T_L) @ T_R` for the right hand and `inv(T_R) @ T_L` for the left hand, with
the checkpoint's rotation representation, hand order and gripper convention.
Resolve `state_base_to_common` from the actual assembly and checkpoint calibration.
It is a model configuration input, independent of the RoboGUI display frame.

The observation's original per-arm TCP poses remain action anchors. State
conversion uses a copy and must not mutate those anchors. Predictions and RTC
conditions are converted against the same request observation. Absolute TCP
targets passed to IK remain in each arm's own base frame.

Use the configured execution-reference IK seed without replacing measured model
input. The shared failure policy covers arm and gripper together. Preserve horizon,
timing, frame, tool geometry and normalization when comparing inference methods.

### Installation workflow

Start with the [Tianji example study](../../../../experiments/example-tianji-pi05/README.md).
Put device mappings, service endpoints and artifact roots in a private station;
put model selection and execution settings in its private experiment. Inspect the
resolved configuration and applicable service checks before launch. Follow the
[shared launch guide](../../../../../../guideline.html#launch); obtain explicit permission
before robot connection, Home or execution. Retain local trial evidence separately.
