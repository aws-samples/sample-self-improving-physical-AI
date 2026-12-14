# Generation, reconstruction, and batches

Run these commands from the USDCraft checkout. Examples use placeholders such as
`"<user request>"` and `<record_id>`; replace them with the exact user inputs.
When constructing a command programmatically, pass an argument list or correctly
quote shell arguments so user text cannot become shell syntax.

## Generation

Generation accepts text, one reference image, or both. For image-only generation,
omit the prompt argument instead of inventing one.

Codex preflight:

```bash
uv run usdcraft generation-codex "<user request>"
uv run usdcraft generation-codex --image "/absolute/path/reference.jpg"
```

These commands check inputs and print a summary plus `approval_fingerprint`.
They do not generate an asset. They require valid inputs and a discoverable
Codex runtime; the renderer is checked when execution begins, not during
preflight. With `--json`, the summary uses `status=awaiting_approval` and the
field `fingerprint` instead of the human-readable `approval_fingerprint`.

After the exact run is authorized, repeat it with its unchanged fingerprint:

```bash
uv run usdcraft generation-codex "<user request>" --confirm-generation "<fingerprint>"
```

For an explicitly requested immediate run:

```bash
uv run usdcraft generation-codex "<user request>" --direct
```

Keep prompt, files, model, reasoning, and options unchanged between preflight and
confirmation. If any change, obtain a fresh preflight. The two authorization flags
are mutually exclusive. Use existing user authorization for that exact run rather
than requesting it again; if authorization is missing, show the concrete summary
and request approval.

API execution starts immediately:

```bash
uv run usdcraft generation "<user request>"
uv run usdcraft generation "<user request>" --image "/absolute/path/reference.jpg"
```

Both routes support `--label`, `--image-observation`, `--keep-workspace`, and
`--json`. Pass optional changes only when requested. Provider-specific flags such
as `--api-style` and `--timeout` are not Codex single-run flags.

## Reconstruction

Reconstruction requires a mesh and **one photo of the same object**. Accepted
source formats include USD/USDA/USDC/USDZ, GLB/glTF, OBJ, STL, PLY, OFF, and XYZ.
If the photo is missing, request it instead of calling reconstruction with a
substitute or silently changing to generation.

```bash
uv run usdcraft reconstruction-codex "/absolute/path/mesh.glb" --image "/absolute/path/photo.jpg"
```

The Codex command performs preflight. To execute an authorized unchanged request,
add `--confirm-reconstruction "<fingerprint>"`; for an explicit immediate-run
request, add `--direct`.

API execution:

```bash
uv run usdcraft reconstruction "/absolute/path/mesh.glb" --image "/absolute/path/photo.jpg"
```

Additional inputs, only when supplied by the user:

| Option | Meaning |
| --- | --- |
| `--prompt`, `--guidance` | Object specification and reconstruction guidance |
| `--label` | Display name |
| `--up-axis`, `--front-axis` | Source coordinate axes |
| `--meters-per-unit` | Source unit scale |
| `--mesh-cleanup` | Remove background and detached clutter before reconstruction |
| `--image-observation` | Separate image inventory step |
| `--photo-evidence` | Registered photo/mask/camera-pose evidence package |

Write a negative axis with an equals sign, for example `--front-axis=-Y`.
Respect embedded USD/glTF axes and scale; do not infer an arbitrary conversion.
Read `usdcraft/reconstruction/README.md` before using registered photo evidence.
API reconstruction has `--max-turns`; the Codex command does not.

## Model selection

For Codex, either omit both runtime flags inside a supported session or pass both:

```text
--model <user-selected-model> --reasoning <user-selected-effort>
```

Do not pin an example model into every command. If the user specifies only one
setting and the other cannot be resolved from session context, obtain the missing
value before execution.

## Batches

Generation CSV headers:

```csv
row_id,prompt,image_path,label
```

`row_id`, `prompt`, and `image_path` are required columns. A row must supply text
or an image (or both). `label` is optional.

Reconstruction CSV headers:

```csv
row_id,source_path,image_path,label
```

The first three columns are required. Row IDs must be unique. Input paths resolve
relative to the CSV directory, not the current shell directory. Empty optional
cells use defaults; unknown columns are rejected. Read the upstream Generation
or Reconstruction README for additional columns before creating them.

Validate before executing:

```bash
uv run usdcraft generation-codex-batch "/absolute/path/jobs.csv" --validate-only
uv run usdcraft reconstruction-codex-batch "/absolute/path/jobs.csv" --validate-only
```

This checks CSV structure and options only. It does not prove that referenced
files exist or decode, or that the model/runtime/renderer is ready. Check those
requirements before executing the actual workload.

Remove `--validate-only` to execute the authorized batch. Codex batches start
directly and have no per-row confirmation step. For API batches, use
`generation-batch` or `reconstruction-batch` instead; both also support
`--validate-only`.

Codex command-line `--model` and `--reasoning` overrides must be paired. CSV
per-row overrides must be paired for both execution routes; API command-line
flags can be set independently. Codex rows must leave API-only fields empty.
Only API batches have
`--run-timeout` (default 1920 seconds per row; zero removes the limit). Preserve
the user's concurrency choice; do not expand a single requested asset into a
batch.

## Results and failures

Successful generation/reconstruction reports a `record_id`. Use the command's
reported result and existing record metadata; a zero exit code from preflight or
CSV validation is not generation success.

When a single run returns `status=blocked` with exit code 3, report
`blocked_reason`; no new successful record exists. Stop rather than repeatedly
rewording or rerunning it. For batches, inspect the per-row outcomes and report
partial success accurately; do not automatically rerun failed or blocked rows.

Failed workspaces normally remain under `data/local/`. Preserve them for
diagnosis. Never synthesize a record or alter its metadata to make a failed run
look successful.

## Source map

In the upstream checkout, read `usdcraft/generation/README.md`,
`usdcraft/reconstruction/README.md`, and `usdcraft/cli.py`. The command modules
under `usdcraft/generation/` and `usdcraft/reconstruction/` implement preflight,
execution, and persistence; `usdcraft/pipeline/` implements shared runtime and
batch behavior.
