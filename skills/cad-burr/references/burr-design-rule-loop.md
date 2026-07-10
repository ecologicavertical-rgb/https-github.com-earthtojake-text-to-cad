# Burr design-rule loop

Use this reference when `$cad-burr` is active. The goal is not to make CAD
generation more complicated; the goal is to make agent claims traceable to
machine-readable checks.

## What Burr checks

Burr checks declared design metadata against a rulepack. Typical metadata
describes feature intent, dimensions, source hashes, artifact hashes, holes,
bosses, insert pockets, slots, bearing seats, counterbores, spacing envelopes,
and feature-pair rules.

Burr does not infer every feature from a screenshot, and it does not make
unbounded manufacturing claims. If the CAD source does not emit metadata for a
feature, Burr may have nothing meaningful to check for that feature.

## Source expectations

Prefer build123d source that uses normal CAD operations for geometry and
`burr_build123d` helpers for metadata. Keep the metadata close to the source
parameters that create the geometry.

Useful install checks:

```bash
burr --version
python -c "import burr_build123d"
```

Typical project installs:

```bash
cargo install burr
uv add burr-build123d
```

For build123d projects, use:

```python
from burr_build123d import BurrDesignData
```

Use specialized helpers such as clearance-hole, boss, insert-pocket, slot,
bearing-seat, counterbore, or spacing-envelope helpers when they match the
feature being created. Use plain metadata declarations for features that do not
fit a helper yet.

## Check loop

Run the normal `$cad` workflow first enough to create real source and artifacts:

1. Create or repair build123d source.
2. Generate the STEP artifact from explicit source targets.
3. Run `$cad` geometry inspection and mandatory snapshot review.
4. Run Burr against the emitted design data and rulepack.

The Burr check command depends on the project layout. Common shapes are:

```bash
burr check path/to/project-or-design-data
burr check path/to/project-or-design-data --rulepack path/to/rulepack.json
```

Treat the written Burr receipt as an artifact. Keep its path in the final
answer when the user needs proof.

## Repair loop

When Burr fails:

1. Read the Burr receipt.
2. Run:

   ```bash
   burr explain --json path/to/burr-repair-report-or-receipt.json
   ```

3. Prefer exact source hints when present.
4. Edit the smallest responsible build123d source section.
5. Regenerate STEP and design data.
6. Rerun `$cad` validation that could be affected by the edit.
7. Rerun `burr check`.

Do not edit generated STEP, STL, GLB, topology, or receipt files as the fix.
Repair the source that emits the geometry and metadata.

## Decision rules

Return `passed` only when:

- STEP generation succeeded.
- Required `$cad` inspect/snapshot checks ran or a documented skip case applies.
- Burr returned a passing receipt for the intended rulepack.

Return `need_user` when missing requirements block an honest repair, such as
unknown fit target, unknown material/process, missing component envelope, or
conflicting design intent.

Return `failed` when tooling cannot generate, inspect, or check the artifact in
the current environment, or when repair attempts would be speculative.

## Reporting

Report:

- source file path
- generated STEP/STP path
- Burr design data path
- Burr receipt path
- rulepack path
- checks that passed and failed
- repair actions applied, if any
- viewer links and snapshots from `$cad`
- remaining caveats

Use direct language. Do not say "printable", "manufacturable", "safe", or
"verified" without saying exactly which checks support that claim.
