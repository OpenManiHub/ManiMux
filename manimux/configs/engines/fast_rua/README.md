# Fast-RUA-9B-SFT on vLLM

[9b_sft.yaml](9b_sft.yaml) owns the checkpoint identity, API name, loopback port
and single-GPU settings. [vllm.txt](../requirements/vllm.txt) pins the isolated
Linux x86-64 Python 3.12 environment, including vLLM 0.22.0 and PyTorch 2.11.0
CUDA 12.9 wheels. The runtime and RPent environments do not import vLLM.

Use the full [Fast-RUA-9B-SFT checkpoint](https://huggingface.co/Haodong082399/Fast-RUA-9B-SFT/tree/fe3303b771c8ffac285607e38e993d57e4840f80)
under `pretrained/Fast-RUA-9B-SFT` in the station checkpoint root. Include the
tokenizer, processor, chat template and model config. No separate Qwen weights
or speculative decoder are required.

Create a separate virtual environment on a Linux filesystem and install the
dependencies from the repository root. On exFAT, use the existing station's
copied interpreter and expanded dependencies. Keep this environment separate
from the root lockfile.

```bash
uv venv --python 3.12 <engine-env>
uv pip install --python <engine-env>/bin/python -r manimux/configs/engines/requirements/vllm.txt
uv pip check --python <engine-env>/bin/python
```

In a private station file passed via `--local`, set the following paths.

```yaml
paths:
  vllm_env: <engine-env>
  checkpoints: <checkpoint-root>
```

See the [engine runbook](#fast-rua-vllm-engine)
for standalone serving. Follow [Fast-RUA on YAM](../../../agents/fast_rua/README.md) for the official Harness, SAM3 and dual-arm runtime.

## Fast-RUA vLLM engine

For the native dual-arm Harness, use [Fast-RUA on YAM](../../../agents/fast_rua/README.md).

Prepare the isolated environment and station paths described above.
Run from the ManiMux root with ManiMux installed in the calling interpreter.
The engine command uses the station's vLLM interpreter for the model.

### Check offline

```bash
python -m manimux engine --config manimux/configs/engines/fast_rua/9b_sft.yaml --local <station.yaml> --check
```

This verifies the weight SHA-256 and architecture, then runs `vllm serve --help`
with GPUs hidden. Test image inputs and tool calling after manual startup.

### Serve manually

```bash
python -m manimux engine --config manimux/configs/engines/fast_rua/9b_sft.yaml --local <station.yaml> --serve
```

The foreground process serves on loopback. Select a single GPU with
`CUDA_VISIBLE_DEVICES` as needed. Stop the process in its terminal with Ctrl+C.
Check `http://127.0.0.1:18080/v1/models` for `fast-rua-9b-sft` before sending requests.
The engine does not manage cameras, RoboGUI or the runtime. Prepare, Warmup,
Start and Finish belong to the operator. No hardware action is implied.

### Optional RPent planner

In an agent YAML beside the other agent recipes, reference the same profile.

```yaml
planner: api
engine:
  config: ../engines/fast_rua/9b_sft.yaml
```

The path resolves beside the agent recipe. Omit `model` and `base_url`, including
CLI overrides. RPent derives both from the engine recipe and only uses the
OpenAI-compatible API. Use a local dummy `OPENAI_API_KEY` for the client in this
loopback-only setup. The existing [RPent contract](../../../agents/rpent/README.md)
controls tool execution. Referencing an engine never starts, stops or replaces it.
Validate any experiment with `manimux inspect` and test tool use on a disconnected
synthetic runtime before considering a physical deployment.
