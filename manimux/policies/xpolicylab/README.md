# XPolicyLab policies

[Cosmos3 offline inference guide](#cosmos3-offline-inference-guide) · [XPolicyLab integration guide](#xpolicylab-integration-guide)

## Cosmos3 offline inference guide

This guide covers **offline inference with the Cosmos3 DROID policy**. It does not start cameras or CAN, connect to YAM,
or provide a YAM configuration. The public
`nvidia/Cosmos3-{Edge,Nano}-Policy-DROID` checkpoints target single-arm DROID: inputs are three RGB
images, language, and a `7+1`-dimensional state; outputs are `32×8` absolute joint-position chunks.

### Implementation boundaries

```text
XPolicy observation
    -> policy/Cosmos3/model.py        Field renaming only
    -> official RobolabPolicyService
       Official model / transforms / normalization / denoise / postprocess throughout
    -> official H×8 action
    -> policy/Cosmos3/model.py        Split into a 7D arm and a 1D gripper only
```

The official project entry point is `NVIDIA/cosmos`; its DROID inference implementation resides in
`NVIDIA/cosmos-framework`, pinned as a nested submodule within XPolicy to
`c7e8d76b5da8aeae38cdac91c6cfd57185b2f6bc`. We do not copy or modify the official model source.

### 1. Initialize the source

```bash
cd {repo}
git submodule update --init --recursive
```

Verify the revision:

```bash
git -C third_party/XPolicyLab/policy/Cosmos3/cosmos-framework rev-parse HEAD
```

### 2. Install the official environment

```bash
cd {repo}/third_party/XPolicyLab/policy/Cosmos3
bash install.sh
```

The default Python is `{repo}/envs/cosmos3/.venv/bin/python`. The script runs the official
`uv sync --all-extras --group cu130-torch213-train --group policy-server`, then additionally installs
XPolicyLab in editable mode so the adapter and official service can load in the same process.

The pinned CUDA wheels use the CPython 3.13 ABI, so the installer defaults to `COSMOS3_PYTHON=3.13`.
To use the framework's CUDA 12.8 dependency group locally, run:

```bash
COSMOS3_CUDA_GROUP=cu128-train bash install.sh
```

### 3. Run one offline forward pass

This command loads the official Edge DROID checkpoint and runs a real forward pass with zero RGB/state inputs. It checks
only whether the model loads, the output shape is `H×8`, and all values are finite:

```bash
cd {repo}
envs/cosmos3/.venv/bin/python \
  third_party/XPolicyLab/policy/Cosmos3/offline_infer.py \
  --config third_party/XPolicyLab/policy/Cosmos3/deploy.yml \
  --prompt "Pick up the object."
```

Example fields from a successful result:

```json
{
  "status": "ok",
  "checkpoint": "nvidia/Cosmos3-Edge-Policy-DROID",
  "action_shape": [32, 8],
  "finite": true
}
```

This proves one forward pass through the official weights and XPolicy adapter, not task success.

### 4. XPolicy WebSocket offline round trip

After caching the weights, run the XPolicy debug client. It does not enter a simulator or real-world client:

```bash
cd {repo}/third_party/XPolicyLab/policy/Cosmos3
EVAL_ENV_TYPE=debug bash eval.sh \
  Cosmos3 offline edge droid_single joint 0 0 0 uv envs/yam
```

### Configuration

The default `deploy.yml` reproduces NVIDIA's Edge serving recipe in full:

- `checkpoint_path: nvidia/Cosmos3-Edge-Policy-DROID`;
- `format_prompt_as_json: true`;
- `guidance_interval: [960, 1001]`;
- `num_steps: 4`, `action_chunk_size: 32`, `action_dim: 8`;
- `conditioning_fps: 15.0`, `action_space: joint_pos`.

For Nano, use `nvidia/Cosmos3-Nano-Policy-DROID` and follow the official Nano command by setting
`format_prompt_as_json` and `guidance_interval` to `null`.

## XPolicyLab integration guide



This guide explains ManiMux integration with XPolicyLab; model-specific deployment commands belong in their respective
runbook:

- [Pi05 + YAM](../../configs/policy/pi05/yam/README.md#pi05--yam-deployment)
- [GR00T N1.7 + YAM](../../configs/policy/groot/README.md)
- [Xiaomi XR-1 + YAM](../../configs/policy/xiaomi-xr1/yam/README.md)
- [LingBot-VLA2 + YAM](../../configs/policy/lingbot-vla2/README.md)
- [ABC-DiT + YAM](../../configs/policy/abc_dit/README.md)
- [SAPolicy + YAM](../../policy_adapter/sapolicy/README.md)
- [Pi05 zero-pose + Tianji–TacCap (example study)](../../configs/policy/pi05/tianji/README.md)
- [Pi05 pack-plate + Tianji–TacCap](../../configs/policy/pi05/tianji/pack_plate/README.md#pi05-pack-plate-profile-on-tianji)
- [Pi05 pack-plate inter-hand-relative + Tianji–TacCap](../../configs/policy/pi05/tianji/pack_plate/README.md#pi05-inter-hand-relative-state-on-tianji)
- [Cosmos3 DROID offline inference](#cosmos3-offline-inference-guide)
- [Isaac 0.5 offline integration](../../configs/policy/isaac05/README.md)
- [Pi05 EEF + YAM](../../configs/policy/pi05/yam/README.md#pi05-jointeef-checkpoint-yam-eef-execution)
- [OpenWAM + YAM](../../configs/policy/openwam/README.md)
- [Diffusion Policy + YAM](../../policy_adapter/dp/README.md)
- [Xiaomi XR-1 + Tianji–TacCap](../../configs/policy/xiaomi-xr1/tianji/README.md)

Configurations follow `configs/<model>/<embodiment>/`; see naming conventions in
[`manimux/configs/README.md`](../../configs/README.md). `manimux/configs/experiments/{study}/pick_red_object/xpolicylab_smoke.yaml` (station-local; build it like the [example study](../../configs/lists/example-yam-pi05.yaml)) is only for
generic WebSocket bridge smoke tests, not a specific model experiment.

### Source relationship

`third_party/XPolicyLab/` is a Git submodule pointing to the `Cuzyoung/XPolicyLab` fork. ManiMux pins and records
the fork commit; the fork receives updates from official `upstream`. Models still run in isolated environments and processes;
ManiMux runtime does not import model dependencies such as torch/JAX.

`--recursive` also initializes third-party sources pinned inside XPolicyLab, such as official LingBot-VLA2 and
`NVIDIA/cosmos-framework` used by Cosmos3;
users need not clone them separately into arbitrary system directories.

```bash
git clone --recursive https://github.com/OpenManiHub/ManiMux.git manimux
cd manimux
git submodule status
```

For an existing checkout:

```bash
git submodule update --init --recursive
```

### Data flow

```text
YAM state + three RGB views + instruction
        -> ManiMux xpolicylab_ws worker
        -> msgpack/WebSocket INFER
        -> XPolicyLab policy/<MODEL>/model.py
        -> Native model sampler
        -> Standard XPolicy action keys
        -> ManiMux model-specific adapter
        -> ActionChunk(joint_position)
        -> ManiMux shared runtime + default/RTC strategy
```

Responsibilities remain explicit:

- XPolicy model adapters own model inputs/outputs, norm stats, and native samplers.
- ManiMux policy adapters own robot groups, action semantics, and required FK/IK.
- ManiMux shared runtime owns the timeline, execution, recording, and RoboGUI; InferenceStrategy owns request timing and conditions for ordinary
  chunks or RTC.
- Cameras, CAN, and robot drivers remain outside the model repository.

### YAM embodiment declaration

The policy recipe declares the model-side layout and batch size explicitly:

```yaml
env_cfg_type: yam_dual
robot_action_dim_info: {arm_dim: [6, 6], ee_dim: [1, 1]}
num_envs: 1
```

The experiment resolves `policy_server.config` and applies inline overrides. Its
launcher passes the resulting mapping to XPolicyLab, whose model adapter reads
`get_robot_action_dim_info(model_cfg)`. There is no ManiMux-root `env_cfg/` lookup.
`env_cfg_type` remains available for checkpoint/profile identity. Standalone model
recipes follow the same contract; no hardware or URDF is loaded in the server.

The standard YAM order is:

```text
left arm 6 + left gripper 1 + right arm 6 + right gripper 1 = 14
```

`robot.group_dims`, `group_prefixes`, and `gripper_dofs` must match this order.

### ManiMux dependencies

ManiMux needs only wire-protocol dependencies:

```bash
uv pip install --python envs/yam/.venv/bin/python -e ".[xpolicylab]"
```

Each model starts its XPolicy server in its own environment. Do not install model dependencies into `envs/yam`.

### New model integration checklist

**Integrate new models and reproductions under `third_party/XPolicyLab/policy/<POLICY>/`, without adding standalone native paths.**
First read the repository [development conventions](../../../skills/manimux-development/README.md#learned-models-and-backend-frameworks) and
[XPolicyLab contribution rules](https://github.com/Cuzyoung/XPolicyLab/blob/cb32f9f66a70acfe322e8477c8c345d11a354377/CONTRIBUTING.md). Model source, loading, preprocessing, normalization,
training adaptations, and samplers belong in XPolicyLab. ManiMux retains hardware/action adapters, configurations, lightweight launchers, and
the shared runtime. A proxy shell in XPolicyLab with the actual model still in a ManiMux native server is insufficient.

The built-in ManiMux MolmoAct2 and ABC model services, HTTP clients, experiments, and action adapters
were removed. Future MolmoAct2 deployment reuses `third_party/XPolicyLab/policy/MolmoACT2/`; any ABC reintegration
must first implement and validate an XPolicyLab adapter rather than restore deleted native or HTTP paths.

Each model needs separate server/infrastructure configurations and a runbook. Confirm:

| Item | Required source |
|---|---|
| Observation keys | Model source, processor, or training configuration |
| Camera count and order | Checkpoint, model card, or training configuration |
| State/action dimensions | Embodiment configuration and stats |
| Joint / EE / delta / absolute | Model output transform |
| Action horizon and frequency | Training configuration or checkpoint metadata |
| Norm stats | Training assets paired with the checkpoint |
| RTC support | Explicit conditioning hook in the native model sampler |

If these contracts are unknown, mark the integration blocked instead of creating a configuration that only appears runnable.

### RTC contract

RTC is not automatically provided by the WebSocket worker. Write an RTC configuration only when the model adapter implements `get_action_rtc` and
conditioning enters the native denoising/sampling process. Otherwise the server
must explicitly report RTC unsupported rather than silently fall back to ordinary inference. XPolicy declares `sampling_modes` in `HELLO_ACK`;
PolicyWorker forwards these capabilities to ManiMux, and missing RTC fails before robot connection.

### Offline self-tests

```bash
PYTHONPATH={repo}:{repo}/XPolicyLab \
  envs/yam/.venv/bin/python -m pytest \
  third_party/XPolicyLab/tests/unit/test_ws_infer_sampling.py \
  tests/unit/test_xpolicylab_plugins.py
```

These tests do not start model services, GPUs, cameras, CAN, or hardware. Check commands for specific checkpoints belong in their
model runbooks.
