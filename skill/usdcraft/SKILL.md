---
name: usdcraft
description: Use when setting up USDCraft, generating simulation assets from text or an image, reconstructing an object from a mesh and photo, exporting URDF/USD/USDZ, or inspecting and evaluating assets for a physical-AI workflow.
license: Apache-2.0
metadata:
  upstream: NVlabs/USDCraft
  reviewed-revision: 8522224eb333df7752bd7b8fe291720e3e54e467
---

# USDCraft asset generation and reconstruction

Use USDCraft v2 to create assets as SDK-based Python programs, compile their exports,
inspect records, and evaluate their behavior. This skill packages the operating
workflow; USDCraft remains a separate source checkout and Python environment.

## Choose the workflow

| User input or goal | Workflow |
| --- | --- |
| Text, one reference image, or both | Generation |
| Source mesh plus one photo of the same object | Reconstruction |
| Existing `model.py` | Check and compile |
| Existing record | Viewer, rematerialization, annotations, or action tests |
| CSV of independent requests | Validate the CSV, then run the matching batch |

Use the exact user-supplied prompt, files, labels, coordinate conventions, and
settings. Request missing required inputs; do not invent a reconstruction photo,
unit scale, robot calibration, or asset specification.

## Establish the runtime

Read [setup](references/setup.md) for installation, runtime selection, and the
boundary between macOS asset workflows and NVIDIA physics evaluation.

Locate the user's USDCraft checkout, or create a separate checkout when setup is
requested. Confirm its `pyproject.toml` identifies `usdcraft` and its `scaffold.py`
exists. Run all `uv run usdcraft ...` commands from that checkout, not from this
skill directory or the physical-AI repository.

This reference was checked against commit
`8522224eb333df7752bd7b8fe291720e3e54e467`. For a different checkout, inspect its
`AGENTS.md`, relevant component documentation, and command `--help` before applying
version-specific instructions. Do not reset an existing checkout to the reference
commit or replace the robot's LeRobot environment.

## Run the requested operation

Read [workflows](references/workflows.md) for exact commands, the Codex confirmation
flow, API credentials, batch schemas, and expected outputs.

- Inside Codex, prefer the `generation-codex` / `reconstruction-codex` commands
  unless the user requests the API workflow. They require an authenticated Codex
  CLI; having this skill installed does not supply that executable or a login.
- Preserve the conversation's model and reasoning settings. If the user overrides
  them, pass `--model` and `--reasoning` together. Do not substitute a preferred
  model silently.
- A Codex single-run preflight prints a summary and fingerprint but starts no
  generation. Use `--direct` when the user explicitly requests immediate execution,
  or confirm the unchanged fingerprint once that exact run is authorized. Reuse
  existing authorization; ask only when required inputs or authorization are
  missing. Never treat a preflight exit code of zero as a completed asset.
- API single runs and both batch variants start directly. Validate a batch with
  `--validate-only` before launching the authorized workload.
- On `status=blocked` / exit code 3, report `blocked_reason` and stop. Do not retry
  by rephrasing the request or fabricate a successful record.

`check` and `compile` execute the supplied Python asset program. Inspect unfamiliar
programs and use a suitable isolated environment. Let USDCraft write its records;
do not hand-edit `record.json`, promoted revisions, or generated exports.

## Verify and hand off

Read [evaluation and handoff](references/evaluation.md) for output locations,
dependency-preserving USD packaging, physics tests, and integration with
`sample-self-improving-physical-AI`.

Report the actual `record_id`, artifact paths, warnings, and viewer command.
Distinguish successful generation/export from simulator import and completed
physics tests. Report evaluation `status`, `problem`, `flag`, and `env_ok` from the
result files, including failures and version mismatches.

For SO-ARM101 work, generated objects are inputs to a simulation scene. USDCraft
does not connect to the physical arm, calibrate it, or supply a validated
real-world grasp trajectory. Physical robot operation remains a separate task.

Source attribution and adaptation scope are in [NOTICE](NOTICE); the workflow
documents are distributed under the accompanying [Apache 2.0 license](LICENSE).
