# Inspect, evaluate, and hand off an asset

## Records and exports

Resolve paths under the USDCraft checkout:

| Content | Location |
| --- | --- |
| Records, input history, and generated program | `data/records/<record_id>/` |
| Materialized exports | `data/cache/record_materialization/<record_id>/` |
| Training annotations | `data/cache/record_training/<record_id>/` |
| CLI action-test results | `data/cache/record_evals/<record_id>/<time>/` |
| Viewer simulation/playback data | `data/cache/record_simulations/<record_id>/` |
| Failed/in-progress run workspaces | `data/local/` |
| Unsupported-request/refusal details | `data/cache/refusals/` |

Materialized assets include `model.urdf`, `model.usdz`, and
`isaac/model.usdc`; inspect the actual output tree and record metadata rather
than constructing an unverified download path. A compile directory also has an
Isaac test entrypoint, `isaac/asset.usda`.

If the user requests the latest asset, read `created_at` from existing
`data/records/*/record.json` and select the newest record. Do not infer order from
an arbitrary directory listing.

## Check, compile, and rebuild

These operations execute the Python program; inspect unfamiliar code first.
`compile` clears its output directory by default unless `--no-clean` is supplied.
Use a new, dedicated output directory rather than an existing project or record
folder.

```bash
uv run usdcraft check "/absolute/path/model.py"
uv run usdcraft compile "/absolute/path/model.py" --output "/absolute/path/new-output"
uv run usdcraft rematerialize "<record_id>"
uv run usdcraft training-annotate "<record_id>"
```

For a headless compile without image rendering, add `--no-render`; this does not
turn compilation into a physics evaluation. `generation-validate --all` and
`reconstruction-validate --all` inspect stored records but likewise do not prove
Isaac solver behavior. Use broad `--all` operations only when that scope is
requested.

Read `compile_report.json`, including warnings, `simulation_fidelity`, and
`simulation_limitations`, when describing export quality. For flexible bodies,
URDF represents static/rest geometry and does not preserve the full dynamic
surface, volume, or deformable-attachment behavior. Use the physics USD bundle
and a compatible engine to evaluate those behaviors.

The generated `model.py` is the authoring source. Export files are derived output.
Use the supported commands instead of modifying promoted record revisions,
metadata, or generated USD by hand.

## Viewer

```bash
uv run usdcraft viewer
```

Default address: `http://127.0.0.1:8770`. Keep the default loopback binding for
local inspection. A requested network review copy can use
`--read-only --host 0.0.0.0`; explain that this exposes the service on the network.
Read-only mode disables record mutations and new simulations, while stored
playback remains available.

For live viewer simulations, configure the separate Isaac engine described in
[setup](setup.md). Viewing stored simulations does not require a GPU.

## Action tests

Require a verified NVIDIA/Isaac runtime before launching these commands:

```bash
uv run usdcraft eval --record "<record_id>"
uv run usdcraft eval --record "<record_id>" --probe fold
uv run usdcraft eval --usd "/absolute/path/new-output/isaac/asset.usda"
```

`--record` and `--usd` are mutually exclusive. Default tests include drop/pick
and the asset's declared action plan. Repeat `--probe` for selected tests; do not
present a limited probe run as a full evaluation. Use `--engine-python` for a
specific engine and `--video none|problems|first|all` to select recording.
`--output`, when supplied, must point to a new or empty directory.

Inspect the actual `summary.csv` and run details:

- `status`: whether each test completed, failed, or reported `precondition_not_met`.
- `problem`: failed rule or behavior.
- `flag`: warning, including partial behavior.
- `env_ok`: whether the engine matches the expected versions.

`env_ok=false` is a version mismatch to disclose even if a test completed.
`precondition_not_met` is not a passed test.
Report results per test and retain warnings, run details, and available videos.
Never convert static export validation into a claim that the asset has passed
simulation or real-world testing.

## Handoff to the physical-AI repository

USDCraft can supply object assets for a kitchen scene or SO-ARM101 task. It does
not implement the arm controller or validate a real grasp.
Training annotations describe interaction features and operations; they are not
ready-to-execute grasp poses or normalized LeRobot joint commands.

1. Inspect the exported USD, expected physical dimensions, up axis, units,
   collision geometry, and required body model for the target simulator.
2. Use `pxr.UsdUtils.ComputeAllDependencies` on each exported entrypoint to find
   referenced layers and assets. Copy a complete dependency-preserving package
   to a new directory, maintaining relative paths. Keep different records in
   separate folders; copying only `model.usdc` can leave broken references.
3. Import that package into a separate test scene in the target runtime. Check
   dependency resolution and placement before claiming integration works.
4. Record which runtime and tests were actually exercised. The
   `sample-self-improving-physical-AI` Isaac Sim `6.0.0-dev2` demo is older than
   USDCraft's reviewed `6.2.0` action-test runtime; flexible-body or other schema
   compatibility must be tested, not assumed.

Keep generated assets, records, `.env`, API keys, `.venv`, engine installations,
and viewer build output out of a skill contribution. When asked to publish the
skill, include only its documents and metadata; publish a generated asset only
when that separate upload is requested.

## Source map

See the upstream `data/README.md`, `usdcraft/compile/README.md`,
`usdcraft/simulation/README.md`, `usdcraft/training/README.md`, and
`viewer/README.md`, plus the command definitions in `usdcraft/cli.py`.
