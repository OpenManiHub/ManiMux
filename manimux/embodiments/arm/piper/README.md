# Standard PiPER

`PiperArm` loads its model offline. `PiperController` uses the pinned pyAgxArm
driver and wire codecs with an owned CAN receiver. This preserves packet receipt
times and propagates failures that the SDK's communication wrapper suppresses.

See the [SDK adapter guide](../../robot/can_arms/README.md#arx-x5-and-piper-sdk-adapters) for firmware,
calibration, receive-only operation, lifecycle and validation scope.

The shared visual and kinematic `model.urdf` and ten `assets/meshes/*.STL` files
are derived from
[agilexrobotics/piper_ros](https://github.com/agilexrobotics/piper_ros/blob/ac41fcbcdda598f01b51cf6175ed9a24d0dacadc/src/piper_description/urdf/piper_description.urdf),
revision `ac41fcbcdda598f01b51cf6175ed9a24d0dacadc` (MIT; `LICENSE.txt`). Meshes
are copied unchanged. ROS mesh references become relative paths; collision
elements are removed. Joint origins, axes, limits, inertia, visual origins and
materials remain unchanged. The model loads outside a ROS workspace and from
the installed ManiMux wheel without a device SDK.
The default TCP is `link6` in `base_link`. URDF export precision differs slightly
from the SDK's MDH table; the integration uses this URDF consistently for FK/IK.
Normalized opening expands into the model's nominal finger travel of
`[0, 0.035]` and `[0, -0.035]` m. Physical width calibration is independently
required by the controller; the visual mapping is not a calibration procedure.

See the [PiPER asset guide](#standard-piper-assets) for offline preview,
replay, supported model scope and reproducible asset preparation. Run
`skills/manimux-development/scripts/assets/prepare_piper.py --help` to regenerate this model and its meshes
from the pinned official source. No SDK source or native libraries are bundled.

`arm.py` owns offline model loading; `controller.py` owns communication and
feedback lifecycle, station calibration and the Home release gate. Calibration
is independent of nominal finger geometry. See the
[SDK installation guide](../../robot/can_arms/README.md#arx-x5-and-piper-sdk-installation) for dependencies
and the offline API/FK probe.

## Standard PiPER assets

ManiMux includes the standard AgileX PiPER arm and two-finger gripper for
offline RoboGUI preview, absolute-joint replay and FK/IK. The PiPER component
uses one URDF for both rendering and kinematics. Loading it does not import
pyAgxArm, open CAN, enable motors or connect cameras.

This preset covers **standard PiPER**, with the official post-S-V1.6-3 joint
geometry. PiPER H, L, X, older joint-frame definitions and other grippers are
outside its scope. See the [official version note](https://github.com/agilexrobotics/piper_ros/blob/ac41fcbcdda598f01b51cf6175ed9a24d0dacadc/README.MD#0-%E6%B3%A8%E6%84%8Furdf%E7%89%88%E6%9C%AC).
Device firmware selection alone does not change the offline model's geometry.

### Preview and replay

Use an environment containing ManiMux's core dependencies, such as the
[runtime environment](../../robot/can_arms/README.md#runtime-environment). From the repository root:

```bash
manimux-robogui --robot piper --demo \
  --host 127.0.0.1 --port 8087
```

Open `http://127.0.0.1:8087`. Both arms and their grippers move using synthetic
joint targets; the overview image and predicted chunks are synthetic too.
This is a visual demonstration, not checkpoint inference or robot execution.
The dual-arm placement and table are display context, not calibrated mounting.

To inspect an existing absolute-joint trajectory:

```bash
manimux-robogui --robot piper \
  --replay-actions actions.npz --action-dt-s 0.03333333333333333 \
  --host 127.0.0.1 --port 8087
```

The NPZ contains `left_arm` and/or `right_arm` arrays of shape `(steps, 7)`:
six joint angles in radians, then normalized gripper opening (0 closed, 1 open).
The nominal visual finger coordinates are `0.035 * opening` and
`-0.035 * opening` metres. Physical width endpoints remain station calibration.
EEF poses, deltas and raw normalized model outputs must first pass through
the matching policy adapter. See [offline replay](../../../robogui/README.md#offline-action-replay) for controls and
trajectory requirements.

The TCP remains the `link6` flange in `base_link`; the gripper's mesh does not
define a new grasp-centre frame. The preset does not add hardware Home or a
validated policy deployment. For device configuration and current limitations,
see the [PiPER SDK adapter guide](../../robot/can_arms/README.md#arx-x5-and-piper-sdk-adapters).

### Source and regeneration

The URDF and all ten STL meshes come from
[agilexrobotics/piper_ros](https://github.com/agilexrobotics/piper_ros/tree/ac41fcbcdda598f01b51cf6175ed9a24d0dacadc/src/piper_description),
revision `ac41fcbcdda598f01b51cf6175ed9a24d0dacadc`. The upstream MIT notice
is retained in `manimux/embodiments/arm/piper/LICENSE.txt` and recorded in the
repository's [third-party notices](../../../../licenses/THIRD_PARTY_NOTICES.md).

The preparation script copies meshes unchanged, rewrites ROS package paths
relative to `model.urdf`, and removes collision elements. It preserves upstream
joint geometry, inertia, visual origins, materials and exporter comments.
Collision checking and a complete physics simulation are not provided by this
visual preset. Packaged paths are portable; no external ROS package or local
source checkout is needed to use the result.

To regenerate from the same source, keep the upstream checkout in the ignored
SDK workspace:

```bash
git clone --filter=blob:none --no-checkout \
  https://github.com/agilexrobotics/piper_ros.git envs/aloha/sdk/piper_ros
git -C envs/aloha/sdk/piper_ros sparse-checkout set src/piper_description
git -C envs/aloha/sdk/piper_ros checkout ac41fcbcdda598f01b51cf6175ed9a24d0dacadc
envs/aloha/.venv/bin/python skills/manimux-development/scripts/assets/prepare_piper.py \
  --upstream envs/aloha/sdk/piper_ros
```

Offline validation covers every real mesh after relocation, visual joint
mapping, rendering/FK agreement, actual RoboGUI loading, synthetic targets,
replay seeking and wheel packaging. It does not establish physical calibration
or real-robot readiness.
