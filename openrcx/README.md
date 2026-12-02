# GT2N OpenRCX rules model

A FasterCap-calibrated OpenRCX extraction rules file for GT2N (a
backside-power-delivery process, two independent metal stacks:
frontside signal routing, backside power delivery). This branch
contains only the rules file itself and this README — nothing else
from the development history — so it's a minimal starting point for
anyone who wants to experiment with it.

**⚠️ Verification against a reference extraction tool (Quantus /
StarRC) and a fresh real HighTide chip-build comparison are underway,
not yet complete.** This document describes what *has* been checked so
far: the solver's own internal convergence quality across the full
calibration pattern universe, and that every entry in the generated
rules file has real measured-physics data behind it (no silent empty
buckets). An earlier version of this model was compared against real
HighTide builds, but that data no longer applies — the process-stack
files and the resulting model have since been corrected (see "Current
coverage" below) — so that comparison is being redone against this
version. Treat absolute capacitance/resistance values as unverified
until that comparison is complete. Relative structure
(distance-dependence, which neighbor a wire couples to, over/under/
diagonal distinction) is real measured physics either way, which is
already more than the flat model below gives you — but don't take it
as ground truth yet.

## Why this exists

GT2N has no OpenRCX rules file upstream. Without one, every GT2N build
falls back to `setRC.tcl`/`set_layer_rc` — a single capacitance and
resistance scalar per metal layer, with no concept of which neighbor a
wire couples to, no distance-dependence, and no distinction between
over/under/diagonal coupling. This project builds a real rules file
instead: calibration geometry is generated for every relevant
layer-pair/width/spacing combination relevant to GT2N's process stack,
FasterCap (an open-source 3D field solver) solves each one's actual
capacitance, and the harvested results are assembled into
`rules/gt2n_combined.rcx.model`, the file `extract_parasitics` reads
per real net.

Even with the validation caveat above and the coverage gaps below,
this is a strict improvement over the flat scalar it replaces in one
specific sense: every entry in it is real simulated field-solver
physics of the correct geometry and distance-dependence for that
specific coupling relationship, not a single layer-wide average with
none of that structure at all. Whether that translates into closer
absolute agreement with a true reference extractor is exactly what
hasn't been checked yet.

## Current coverage

This model is generated from GT2N's corrected process-stack files
(`gt2n_process_frontside.pro`/`gt2n_process_backside.pro`), which fix a
dielectric-block mis-decomposition present in the files an earlier
version of this model was built from: each ITF `<L>_diel` block had
been read as a pure gap above `<L>`, when it's actually a composite
slab that also covers `<L>`'s own lateral fill. The corrected
lateral-fill dielectric is physically real and was previously absent
entirely — and its addition also made one specific class of pattern
genuinely harder for the field solver to converge on cleanly.

| scope | total patterns (wc1/2/3/5, both stacks) | converged |
|---|---|---|
| Full universe | 7,056 | 4,289 (60.8%) |

The 2,766 non-converging patterns (39.2%) are concentrated in
same-metal lateral coupling at tight spacing (fully-coupled
3-and-5-wire geometries) and are a confirmed, exhaustively
characterized solver-precision limitation, not a crash and not a
config-tuning gap: every exposed FastCap solver parameter (mesh
refinement, GMRES tolerance, direct/multipole interaction ratio,
preconditioner type) was swept against representative failing
patterns and none rescued them. This is the same failure signature
this project's own earlier work had already identified and root-caused
on a smaller residual, so it's treated the same way here: a documented
model gap, not something to keep spending compute chasing.

**This is still a strict improvement over the flat `setRC.tcl` scalar
in the same sense as before (see "Why this exists"), and the gap does
not translate into missing data at runtime.** A check of OpenRCX's
actual interpolation mechanism (it buckets entries by width and
linearly interpolates across spacing within a bucket, pooling every
wire-count into one shared spacing array per bucket — not independent
axes) found that **none of the 393 (stack, family, target-metal,
neighbor-pair, width) buckets in this model are missing data, and none
have an oversized gap in the middle of a bucket's spacing sweep** —
confirmed directly against the generated file too: it contains **zero
`DIST count 0` entries**. Every non-converging pattern's bucket is
still covered by the other wire-counts and spacings that did converge.

## How to use it

```tcl
get_model_corners -ext_model_file gt2n_combined.rcx.model
define_rcx_corners -corner_list "TYP"
set_extraction_rules_file gt2n_combined.rcx.model
extract_parasitics -version 2.0 ...
```

The rules file is `rules/gt2n_combined.rcx.model` in this repo. In a
HighTide-style flow, point your design's `RCX_RULES` source at this
file (copy it alongside your design, or reference it directly) and
`extract_parasitics` will use it automatically instead of falling back
to a flow's global-route-based estimate.

**One caveat for backside power-delivery analysis**: this model is
frontside-only for any consumer besides `extract_parasitics`.
OpenROAD's PSM (power-grid analysis) gets its per-layer resistance
from the separate `set_layer_rc`/`setRC.tcl` path and never reads a
`.rcx.model` file at all, so backside power-delivery analysis still
needs that older, cruder path regardless of this model's accuracy for
signal-net RC. **This is a general OpenROAD architectural limitation,
not a gap in this model or something specific to GT2N** — confirmed
directly in source (`src/psm/src/ir_solver.cpp`,
`src/est/src/EstimateParasitics.cpp`): PSM's resistance lookup is
populated exclusively by the `set_layer_rc` Tcl command's literal
scalar inputs (falling back to the LEF-declared static layer
resistance if that was never called), and there is no code path
anywhere that reads an RCX rules file into it. RCX rules are consumed
only by `extract_parasitics`, which produces per-net SPEF for STA, a
different data shape than the single per-layer value PSM expects. This
would be true for any PDK's OpenRCX model, not just GT2N's.

## How to read the rules model file

`rules/gt2n_combined.rcx.model` is plain text, organized as one block
per (reference layer, coupling family), each containing one sub-block
per neighbor layer:

```
Metal 14 DIAGUNDER 15
DIST count 360 width 0.038
0 0 0 0
0.038 0 2.99789e-05 0
...
END DIAGUNDER
```

- **`Metal <N>`** is a *combined routing-level index*, not the PDK's
  own conductor name — GT2N has two independent metal stacks (backside
  power delivery, frontside signal routing) folded into one combined
  numbering so OpenRCX can address both from a single file: backside
  layers are combined-index 1-6, frontside layers are 7-21 (a
  frontside layer's combined index is its own local PDK index + 6).
  To find a specific real conductor's entries, you need to know which
  stack it's on and convert accordingly.
- **The family** is one of `OVER`/`UNDER`/`OVERUNDER`/`DIAGUNDER`
  (plus a `RESOVER` family for resistance) — `OVER`/`UNDER` are a
  direct neighbor immediately above/below; `OVERUNDER` is sandwiched on
  both sides; `DIAGUNDER` is a neighbor below, offset diagonally
  (OpenRCX has no symmetric `DIAGOVER`). A trailing `0`/`1` on the
  family name (`OVER0`, `OVER1`) is the open-ended, 1-2-wire isolated
  measurement, kept in its own table; the bare family name (`OVER`,
  `DIAGUNDER`) is the fully-coupled table.
- **Each `DIST count N width W` row is `<distance> <coupling>
  <fringe> <resistance>`** — confirmed directly from the reader
  (`extDistRC::readRC`, `openroad-fork/src/rcx/src/extRCmodel.cpp:74-79`):
  column 1 is separation distance, column 2 is the direct coupling
  capacitance term, column 3 is fringe capacitance, column 4 is
  resistance (always `0` here; real resistance lives in the separate
  `RESOVER` family). These are per-unit-length values in the solver's
  own internal scale, not `pF`/`fF`.
- **`DIST count 0`** would mean no data was ever generated for that
  exact (reference, family, neighbor) triple — looked up at runtime,
  this returns `nullptr` and is treated as `0.0` added capacitance,
  silently, with no warning. This file contains none of these (see
  "Current coverage" above): every entry has real generated data
  behind it.

## What real chip builds show so far

A fresh comparison for this version of the model is underway, not yet
complete. An earlier, pre-correction version of this model was wired
into real HighTide gt2n chip builds and compared against each design's
existing flat-`setRC.tcl` baseline, but those results no longer apply
now that the underlying process-stack files and model have been
corrected (see "Current coverage" above), so that comparison is being
redone. If you try this model on a design that was already
timing-closed against the flat `setRC.tcl` estimate, expect to need a
normal re-closure pass (margins, clock, utilization) against real
extraction's genuinely different per-net RC — don't assume it's a
zero-effort drop-in.

## Status

GT2N currently has zero real parasitic extraction by default anywhere
upstream — every build silently falls back to a cruder-than-`setRC.tcl`
global-route estimate. This rules file is not yet wired in as that
default anywhere; using it today means pointing your own build's
`RCX_RULES` at it explicitly, as shown above.
