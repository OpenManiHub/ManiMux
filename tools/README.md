# Station tools

Run these optional utilities from the repository root with the environment
for your robot or model. For a first demo, follow the [quick start](../README.md#start-with-prompts).

- [Setup](setup/README.md) covers SDK checks, environment installation, DLS calibration
  and ChunkTrust export.
- [Diagnostics](diagnostics/) covers [control timing](../skills/manimux-development/references/control-timing.md),
  [chunk speed](../skills/manimux-experiments/references/chunk-speed.md),
  [handoffs](../skills/manimux-experiments/references/human-and-seam.md) and
  [RealSense latency](../manimux/embodiments/sensor/realsense/README.md).
  The RealSense capture mode opens a camera.

To compare inference methods, run `uv run manimux matrix --help` or follow the
[worked example](../skills/manimux-inference/references/inference-matrix.md#selecting-configurations).
