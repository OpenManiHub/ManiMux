# Validation snapshots

[79463eee](79463eee/) contains the complete contents of the root test package from
[ManiMux #77](https://github.com/OpenManiHub/ManiMux/commit/79463eee6198a0ad5f33ae12347c0185930e2f5e).
Keep this snapshot separate from the experiment branch's own validation scripts.
The imports, example recipes, fixtures and repository-relative paths target the
runtime at that revision. The matching [development guides](https://github.com/OpenManiHub/ManiMux/tree/79463eee6198a0ad5f33ae12347c0185930e2f5e/skills)
document the original checks.

To restore a local copy for a compatible runtime, fetch the experiment branch,
then run these commands from a clean runtime checkout with no existing test directory.

```bash
git fetch origin experiment
mkdir tests && git archive FETCH_HEAD:scripts/validation/snapshots/79463eee | tar -x -C tests
uv run --locked python -m tests.validation.chunktrust_config_probe
```

This example checks configurations offline. Inspect each probe before use.
Some require model weights, hosted API access or operator-authorized hardware.
Do not run the directory as a batch.
