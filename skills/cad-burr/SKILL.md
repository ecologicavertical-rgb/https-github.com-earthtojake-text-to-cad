---
name: cad-burr
description: Experimental Burr-verified CAD generation loop. Use when the user wants CAD authored through the normal CAD skill while also emitting Burr design metadata, running Burr design-rule checks, repairing source from Burr receipts, and only claiming confidence from checks that actually passed.
---

# CAD Burr generation and repair loop

Provenance: maintained in [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad).
Use the installed local skill files as the runtime source of truth; the
repository link is only for provenance and release review.

## Purpose

Create or modify STEP-first parametric CAD with Burr design-rule feedback in the
loop. This skill is an experimental companion to `$cad`: `$cad` remains
authoritative for the CAD brief, build123d source, STEP generation, inspection,
snapshots, exports, positioning checks, and CAD Viewer handoff. `$cad-burr`
adds a mandatory Burr pass/fail/repair loop around that workflow.

Burr checks declared design intent and metadata. It does not replace geometry
inspection, snapshot review, CAD Viewer review, manufacturing process review,
tolerance analysis, FEA, or fabrication testing.

## Use this skill when

Use this skill when the user asks for Burr-verified CAD, design-rule checked
CAD, CAD with machine-readable repair receipts, or an agent loop that should
catch declared mechanical/design-rule mistakes before handing off the artifact.

Use `$cad` directly when the user wants ordinary CAD generation without Burr
metadata or design-rule enforcement. Use fabrication-specific skills such as
`$sendcutsend`, `$gcode`, or `$bambu-labs` for vendor, slicing, or printer
handoffs after the CAD artifact exists.

## Required tools

Before claiming Burr verification, confirm the required Burr tooling is
available in the active environment:

```bash
burr --version
python -c "import burr_build123d"
```

If the tools are missing, install them only when the user or workspace policy
allows dependency installation. Typical installs are:

```bash
cargo install burr
uv add burr-build123d
```

If Burr cannot be installed or run, stop and report the blocker. Do not silently
fall back to `$cad` while still calling the result Burr-verified.

## Required workflow

Load `references/burr-design-rule-loop.md`, then use `$cad` for the underlying
CAD workflow. The Burr loop is mandatory inside this skill:

1. Write the normal CAD brief and plan through `$cad`.
2. Author or modify build123d source so it emits Burr design data alongside the
   STEP artifact.
3. Generate the STEP from explicit source targets through `$cad`.
4. Run the normal `$cad` inspection and mandatory snapshot review.
5. Run `burr check` against the generated design data and rulepack.
6. If Burr fails, run `burr explain --json`, repair the smallest responsible
   source section, regenerate, rerun `$cad` validation, and rerun Burr.
7. Stop after a passing Burr receipt, an honest user-question blocker, or a
   failed/tooling-blocked result with receipts.

Do not finish from image verification alone. A screenshot can catch visible
geometry mistakes, but it cannot prove that declared holes, bosses, slots,
spacing envelopes, source hashes, or rulepack constraints were checked.

## Confidence boundary

Only claim the level of confidence proved by the commands that actually ran:

- Passing `$cad` inspect/snapshot checks support geometric and visual review
  claims for the generated artifact.
- Passing Burr receipts support declared design-rule claims for metadata and
  rules that Burr actually checked.
- Neither `$cad` nor Burr alone proves structural safety, process capability,
  tolerance stackups, compliance, material suitability, or print success.

If a feature has no Burr metadata, say so. If a rulepack does not cover the
feature or failure mode, say so. If Burr repair guidance is unavailable or too
ambiguous, repair through the normal `$cad` repair loop and report that the
repair was not sourced from an exact Burr receipt.

## Progressive references

Load these files only when their trigger applies:

- `references/burr-design-rule-loop.md` - Burr metadata, checking, repair, and
  reporting workflow.

Use `$cad` references for the underlying CAD work:

- `$cad` `references/cad-brief.md` - converting prose, reference images, and
  technical drawings into a CAD brief.
- `$cad` `references/build123d-modeling.md` - build123d modeling patterns,
  topology, selectors, features, labels.
- `$cad` `references/step-generation.md` - STEP generation from Python source,
  direct STEP/STP imports, and post-generation steps.
- `$cad` `references/inspection-and-validation.md` - validation sequence,
  selector refs, facts, planes, measurements, alignment, diff, frame, and
  validation reporting.
- `$cad` `references/snapshot-review.md` - mandatory snapshot policy, packet
  sizing, targeted views, and converting visual findings into geometry checks.
- `$cad` `references/positioning.md` - part-local datums and origins, assembly
  transforms, build123d joints, CLI alignment validation, and positioning
  reports.
- `$cad` `references/repair-loop.md` - diagnosis and source repair procedures
  after generation, geometry, or viewer failures.

Final responses should include generated files, Burr receipt paths, Burr status,
returned `$cad-viewer` links, verification snapshots, validation actually run,
assumptions, and caveats.
