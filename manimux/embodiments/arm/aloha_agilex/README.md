# RoboTwin ALOHA-AgileX follower-arm model

[Asset source and modifications](#asset-source-and-modifications) · [ALOHA-AgileX assets](#aloha-agilex-assets)

This component provides offline geometry for the `aloha_agilex` embodiment used
by the RoboTwin recipes and standalone RoboGUI. It loads through `RobotModel` and the generic
`RobotView`; no vendor SDK is needed to view or replay actions.

Each arm has six revolute coordinates in radians followed by `gripper`, a
normalized opening: 0 closed, 1 open. The source joint order is `fl_joint1..6`
on the left and `fr_joint1..6` on the right. Display expands the last coordinate
into two finger displacements using `-0.01 + 0.055 * opening` metres, matching
the upstream recipe. This deliberately follows the recipe rather than the
URDF's nominal finger limits. The fixed TCP is 0.12 m along link6's x axis,
with link6's orientation; it does not apply RoboTwin's policy-specific EEF
rotation convention.

`AlohaAgilexKinematics` uses the same URDF for FK and numerical IK. IK honours
named fixed coordinates and the source simulation joint bounds, and accepts a
result only below 0.1 mm position and 0.0001 rad orientation error. Rejection
returns no candidate joints. The URDF's broad arm limits are simulation values,
not real-device motion limits or evidence of a collision-free path.

The included assembly has no hardware factory or SDK controller. Its geometry
must not be substituted for a calibrated ARX X5 or PiPER model. See the
[ALOHA asset guide](#aloha-agilex-assets) for preview and replay.
Physical arm setup is covered separately by the
[SDK adapter guide](../../robot/can_arms/README.md#arx-x5-and-piper-sdk-adapters).

## Asset source and modifications

Source: [TianxingChen/RoboTwin2.0](https://huggingface.co/datasets/TianxingChen/RoboTwin2.0/tree/d513175169bcdcdb6ddf3de08f10cddc55ad91f1/embodiments/aloha-agilex),
revision `d513175169bcdcdb6ddf3de08f10cddc55ad91f1`. Its dataset card declares
MIT; the RoboTwin project's MIT notice is retained in `assets/LICENSE.txt`.

Included: two follower-arm URDFs and nine shared DAE meshes. The extraction:

- Keeps the follower arms' joint origins, axes, inertias and mesh geometry.
- Uses relative mesh paths and adds the explicitly named fixed TCP.
- Omits the mobile base, leader arms, cameras and collision elements.
- Removes references to unavailable `Image_269.png` and `Image_290.png` textures
  and replaces their material channels with neutral grey. Other colours remain.

Regenerate from the original downloaded `aloha-agilex` folder, from the repository root:

```bash
python skills/manimux-development/scripts/assets/prepare_aloha_agilex.py --source /path/to/aloha-agilex
```

The generated assets are for rendering and offline kinematics. They are not a
complete ALOHA mobile-robot simulation.

## ALOHA-AgileX assets

ManiMux includes the RoboTwin ALOHA-AgileX follower arms for offline RoboGUI
preview, absolute-joint replay and FK/IK. The bundled model loads without a
robot SDK. The RoboGUI preset has no hardware controller or Home operation.

### Preview and replay

Use a [core ManiMux environment](../../../deployment/README.md), then run from the repository root:

```bash
manimux-robogui --robot aloha --demo --host 127.0.0.1 --port 8087
```

Open `http://127.0.0.1:8087`. Both arms and grippers move using synthetic joint
targets; the overview image and predicted chunks are synthetic too. Omit
`--demo` for a static preview. This demonstration does not run a checkpoint or
simulate physics. The table and dual-arm placement are display context.

To inspect recorded absolute joint targets:

```bash
manimux-robogui --robot aloha --replay-actions actions.npz \
  --action-dt-s 0.03333333333333333 --host 127.0.0.1 --port 8087
```

The NPZ contains `left_arm` and/or `right_arm` arrays of shape `(steps, 7)`:
six joint angles in radians, then normalized opening (0 closed, 1 open).
The replay interval must match the recorded action clock. EEF poses, deltas and
raw model outputs must first pass through the matching policy adapter.
See [offline replay](../../../robogui/README.md#offline-action-replay) for controls and trajectory requirements.

### Model and source

The follower-arm assets originate from RoboTwin's `arx5_description_isaac.urdf`.
ALOHA names an assembly; its geometry is not a calibrated standard PiPER or
stock ARX X5 model. The [asset description](#asset-source-and-modifications)
documents the source revision, MIT notice, TCP, visual gripper mapping and
reproducible extraction. It also describes the simulation joint bounds and
numerical IK acceptance criteria.

For physical arms, use the corresponding model and
[ARX/PiPER SDK adapter guide](../../robot/can_arms/README.md#arx-x5-and-piper-sdk-adapters). SDK installation and device
calibration are separate from loading this asset preset.
