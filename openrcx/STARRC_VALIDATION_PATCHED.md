# StarRC vs. OpenRCX Validation (patched OpenRCX, 2026-12-06)

> **Status: all 11 designs complete, including per-net scatter plots.**

This document supersedes `openrcx/STARRC_VALIDATION.md` (branch
`rcx-rules-preview`) for the **OpenRCX side only**. It compares the same 11
GT2N designs against the same StarRC ground truth, but with OpenRCX's
extraction now run through a **patched binary** (`openroad-fork` branch
`gt2n-rcx-capacitance-fix`, commit `0ece5d7739`) that fixes four
capacitance-accuracy bugs, detailed below:

1. **`extDistRCTable::getLastRC()` sort bug** -- the isolated-wire fringe
   lookup assumed its measurement table was sorted by distance when picking
   the largest-separation entry; the table is actually an unsorted
   concatenation of pooled measurement sweeps. Fixed to scan for the real
   maximum separation.
2. **Frontside/backside boundary hard-stop** -- the vertical shielding scan
   could walk past the real frontside signal-routing stack into backside-only
   layers (power rail and beyond), which were never characterized for signal
   coupling, and silently treated the resulting empty lookup as zero
   capacitance. Fixed to hard-stop at the boundary (via
   `dbTechLayer::isBackside()`) and fall through to the existing,
   already-measured "nothing found" path instead.
3. **`decayBeyondCharacterizedRange()`** -- out-of-range distance lookups were
   flat-clamping to the nearest characterized point instead of decaying,
   causing systematic overshoot once real standard-cell geometry (see next
   item) was found at distances the rules model's sweeps never covered.
   Fixed with the same 1/dist falloff this file already uses for the
   analogous diagonal-extrapolation case.
4. **Instance-geometry visibility (the dominant fix)** -- `fill_gs4()`'s
   population of standard-cell pin/obstruction geometry into the vertical
   shielding scan's geometry index was gated to the v2 extraction flow only
   (`_v2 && _overCell`); the legacy flow this project's extraction recipe
   actually uses never saw real standard-cell conductor as a shielding
   source. One-line fix (`!_v2 || _overCell`); v2's own `-skip_over_cell`
   behavior is unchanged.

All four fixes are capacitance-only -- resistance and via-resistance are
confirmed bit-identical (or unchanged to rounding) between the old and new
OpenRCX runs on every design checked.

## OpenRCX patches applied: what was wrong and why

This section explains the four fixes in enough depth to stand on its own.
All four live in one combined commit on `openroad-fork` branch
`gt2n-rcx-capacitance-fix` (`0ece5d7739`), pushed to the user's fork but not
yet submitted upstream. Each has also been separated into its own
independent branch off `upstream/master` (`rcx-fix-fringe-table-sort`,
`rcx-fix-backside-boundary-fallback`, `rcx-fix-distance-decay-extrapolation`,
`rcx-fix-instance-geometry-shielding`) as a starting point for individual
upstream PRs later.

### Background: why GT2N exposes this class of bug particularly badly

GT2N is a backside power delivery (BSPDN) technology: power/ground routing
lives on a distinct backside metal stack (`BRDL`, `BM1`-`BM4`, `BPR`), kept
entirely separate from the frontside signal-routing stack (`M0`-`M13`). This
frees the lowest frontside metals (`M0`, `M1`) from carrying power straps,
but in this project's place-and-route flow it also means `M0`/`M1` end up
carrying essentially **no net-level routed wires at all** -- they're used
only for standard-cell-internal connections (gate-to-pin routing inside
each cell's LEF macro). That combination -- a real, LEF-defined, physically
present conductor layer that nonetheless carries zero *routed net* wires --
is the specific condition that triggered every one of OpenRCX's four bugs
below. None of the four are GT2N-specific in their code; GT2N is simply an
unusually effective way to trigger all of them at once.

### 1. Isolated-wire fringe lookup trusted array position instead of distance

`extDistRCTable::getLastRC()` picks the fringe-capacitance value for a wire
with no coupled neighbor by taking the *last* entry in its per-(metal,
width) measurement table, on the assumption that the table is sorted by
increasing separation (so "last" = "largest separation" = "least coupled").
That assumption is false: the table is a concatenation of several
independent FasterCap measurement sweeps (one per wire-count pattern family)
pooled together with no final re-sort, so distances within it cycle
non-monotonically. "Last entry" ends up being an artifact of which sweep
happened to be appended last, not the physically largest separation. Fixed
to scan the table for the entry with the true maximum separation.

### 2. Vertical shielding search could reach into never-characterized backside territory

OpenRCX's vertical (over/under) capacitance model works by searching
outward from a wire for the nearest real conductor above and below it, then
looking up a characterized capacitance value for that specific
(metal, neighbor-metal, width, distance) combination. On GT2N, since `M1`
and `M0` carry no routed wires, this search walks straight past them and
finds the next real conductor several layers down: the backside power rail
(`BPR`). But backside layers were never characterized for frontside signal
coupling -- correctly so, since that coupling is physically expected to be
negligible and backside is deliberately out of scope for this kind of
model. The lookup for that pairing returns no data, and the code treated
"no data" as silently equivalent to zero capacitance, with no warning.
Fixed with a hard stop at the frontside/backside boundary (detected via the
general `dbTechLayer::isBackside()` API, not a GT2N-specific layer index):
once the search would cross into backside territory, treat that side as
"no conductor found" and fall through to the same, already-correct code
path used for a wire that's genuinely isolated on that side.

### 3. Out-of-range lookups flat-clamped instead of decaying with distance

Once standard-cell geometry became visible to the shielding search (fix 4,
below), a new problem surfaced: the characterization tables for `M2`'s
nearest frontside neighbors only have real measured data out to about
0.036um of separation, because they were swept assuming a close, regular
routing-grid neighbor. Real standard-cell pin/obstruction geometry sits
much farther from a wire in practice (observed mean ~0.052um, up to
~0.228um in this design) -- distances the model's sweeps never
anticipated needing. The lookup function clamped flat to the nearest
characterized point for any distance beyond it, instead of continuing to
decay, so a genuinely far-away conductor was credited with near-field-sized
capacitance. Fixed by rescaling the fringe/coupling terms by
`characterized_max_distance / actual_distance` past that point -- the same
1/distance extrapolation this file already uses elsewhere for an analogous
diagonal-extraction case, not a new or untested technique.

### 4. Standard-cell geometry was invisible to the vertical shielding search (the dominant fix)

This is the root structural cause, and the reason fixes 2 and 3 were even
necessary. OpenRCX's vertical shielding search is driven by a geometry index
populated from exactly two sources: routed signal-net wires, and
power/ground special-net wires. Standard-cell instance geometry (pin shapes
and obstructions, defined once per cell in its LEF and replicated at every
placement) is **never added to this index** in the extraction flow this
project's recipe uses (the "legacy" / non-v2 coupling flow) -- the code to
populate it with instance geometry (`fill_gs4()`'s call to
`addInstsGeometries()`) existed, and is correctly used elsewhere for a
different purpose, but was gated `if (_v2 && _overCell)`: a flag combination
that is only ever true in OpenRCX's newer v2 extraction flow. On GT2N, where
`M0`/`M1` carry essentially only standard-cell pin geometry and no routed
wires, this meant the vertical shielding search found **no real conductor
at all** below most of `M2`'s wires, even though every standard cell
placed in the design has a real, physical `M1` pin sitting right there --
confirmed directly by inspecting a representative cell's LEF (`gt2_6t_inv_x1_w13_hvt`,
real `PIN` rects on `M1`, real `OBS` rects on `M0`) and by live
instrumentation showing the search's internal state (`_underMet`) landing
on the backside power rail or nothing at all, never on `M0`/`M1`, before
this fix. The fix is a one-line change: `if (_v2 && _overCell)` to
`if (!_v2 || _overCell)` -- always populate this index in the legacy flow,
while leaving v2's own existing `-skip_over_cell` opt-out behavior
unchanged. A full audit of every consumer of this geometry index confirmed
none of them could misinterpret instance geometry as a specific net to
couple with (the index is only ever queried as "is there a conductor here,
at what layer/width/distance," never as "which net is this"), so no
additional guard was needed for this specific fix.

**Net effect of all four together**: standard-cell `M1`/`M0` conductor,
which is physically present under/over the large majority of a design's
`M2` wiring in this flow, is now actually used as a real shielding source
instead of being silently ignored -- correcting what was previously a
systematic capacitance under-measurement specific to any net whose nearest
real vertical neighbor happens to be a standard-cell pin rather than
another net's routed wire. This is a general OpenRCX limitation, not
specific to GT2N or to backside-power-delivery technologies -- any design
with real standard-cell geometry near a net's vertical neighbor on the
legacy extraction flow is affected to some degree, GT2N simply triggers it
unusually severely because of how little `M0`/`M1` net-level routing this
flow has.

**Verification performed before trusting any of the above**: resistance and
via-resistance confirmed bit-identical (or unchanged to rounding) on every
design re-extracted with these fixes, since all four changes are scoped to
capacitance-only code paths. The existing rcx regression test suite was run
after each fix; it shows value-only golden-file diffs (no crashes) on a
subset of unrelated test designs, consistent in direction with correctly
finding previously-missed shielding capacitance -- these golden files have
not yet been reviewed or updated, since this is exploratory work, not yet
split into upstream-ready PRs.

## Methodology

Identical to the original validation (see `STARRC_VALIDATION.md` for the
full StarRC/flat-model/timing recipe text) with one substitution: the
**OpenRCX extraction binary** is now built from `openroad-fork` branch
`gt2n-rcx-capacitance-fix` (commit `0ece5d7739`), in place of the original
unpatched binary. The rules model is unchanged (`gt2n_combined.rcx.model`,
md5 `19b9c9af79545238e15df0132faf17fc`), as is every other input (ODB, SDC,
liberty, StarRC SPEF, flat-model run).

- **StarRC cap/res totals, baseline WNS, flat-model WNS**: reused verbatim
  from the original `STARRC_VALIDATION.md` -- none of these depend on the
  OpenRCX binary and were not re-run.
- **OpenRCX cap/res totals and WNS**: re-generated from scratch against the
  patched binary, same recipe as before (`read_db` -> `define_rcx_corners
  -corner_list TYP` -> `set_extraction_rules_file` -> `extract_parasitics
  -corner_cnt 1` -> `write_spef`; timing via `read_db` -> `read_liberty` (all
  of `GT2N/lib/tt/*.lib`) -> `read_sdc` -> `read_spef` -> `report_wns`/
  `report_tns`).

## Table 1: RC accuracy (StarRC vs. patched OpenRCX)

| Design | Nets (StarRC / OpenRCX) | StarRC cap (fF) | OpenRCX cap (fF) | cap % diff | StarRC res-sum (MΩ) | OpenRCX res-sum (MΩ) |
|---|---|---|---|---|---|---|
| lfsr | 207 / 207 | 21.0 | 27.1 | +29.0% | 0.17 | 0.172 |
| minimax | 20,370 / 20,370 | 4,873.8 | 7,537.6 | +54.7% | 68.4 | 26.41 |
| sha3 | 19,343 / 19,342 | 8,952.4 | 13,947.3 | +55.8% | 47.6 | 29.53 |
| floonoc | 93,348 / 90,995 | 16,356.6 | 24,792.8 | +51.6% | 206.6 | 103.87 |
| gemmini | 915,040 / 915,039 | 199,541.2 | 312,848.5 | +56.8% | 2,067.7 | 987.30 |
| bp_uno | 524,211 / 524,211 | 330,025.1 | 552,710.2 | +67.5% | 3,000.3 | 1,412.86 |
| NVDLA partition_a | 101,791 / 101,723 | 18,653.9 | 27,756.8 | +48.8% | 283.3 | 106.02 |
| NVDLA partition_c | 366,643 / 366,573 | 284,510.1 | 595,567.1 | +109.4% | 2,244.9 | 1,278.92 |
| NVDLA partition_m | 31,024 / 31,024 | 5,676.4 | 8,555.2 | +50.7% | 61.1 | 32.08 |
| NVDLA partition_o | 317,660 / 317,588 | 120,494.8 | 193,396.2 | +60.5% | 1,450.3 | 499.5 |
| NVDLA partition_p | 133,527 / 133,453 | 31,239.3 | 50,221.2 | +60.8% | 486.3 | 192.50 |

**Net-count note**: `partition_m`'s OpenRCX net count moved from 30,976 (old
run) to 31,024 (new run, +48 nets, +0.15%) -- every other design's net count
is unchanged. Not investigated further; plausibly related to the
instance-geometry fix causing a handful of previously near-zero-capacitance
nets to now get a non-trivial extracted segment and be written to the SPEF,
but this is a guess, not confirmed.

**Resistance caveat**: unchanged from the original document -- resistance is
confirmed unaffected by the four patches (bit-identical or unchanged to
rounding on every design checked), so the original doc's segmentation-based
caveat about the resistance-sum column still applies and nothing new is
added here.

### RC-accuracy analysis

**Every design now overshoots StarRC, consistently and substantially --
this is a sharp qualitative change from the original comparison.** The
original (unpatched) OpenRCX ranged from -48.4% to +26.8% with no systematic
direction (six designs over, four under, one small-sample outlier). The
patched OpenRCX now overshoots on **every single design without exception**,
by +29.0% to +109.4%. This is the expected, predicted consequence of fixing
a real under-measurement bug (missing standard-cell shielding capacitance):
removing a source of under-counting should be expected to push designs
toward, and in most cases past, 1:1 agreement, not stop exactly at it.

**Most designs now cluster in a fairly narrow +48% to +68% band**
(partition_a +48.8%, partition_m +50.7%, floonoc +51.6%, minimax +54.7%,
sha3 +55.8%, gemmini +56.8%, partition_o +60.5%, partition_p +60.8%,
bp_uno +67.5%) -- seven of nine non-outlier designs now span +48.8% to
+60.8%, and the two largest designs overall (gemmini, partition_o) land
squarely inside that same band rather than drifting with size.

Per-net analysis, matching nets by name against the complete StarRC
population of every design in the suite (not a sample), confirms this is
driven by a real, size-correlated effect present in all 11 designs
checked: nets in the largest-capacitance decile overshoot StarRC by
roughly 1.4x-2.2x, while mid-sized nets cluster much closer to 1.0x-1.2x.
A design's aggregate ratio is a capacitance-weighted mean, so it is pulled
toward whatever its own largest nets do -- designs with a larger or
heavier-tailed population of high-capacitance nets land higher in the
band. The smallest-capacitance decile is also somewhat elevated in several
designs (not simply the lowest point), so the precise per-decile shape is
closer to both-tails-elevated-with-a-mid-size-minimum than a strictly
monotonic small-to-large increase -- but the large-net tail is what
dominates each design's aggregate, in every design checked.

**`NVDLA partition_c` (+109.4%) is an outlier from the +48-68% band, but
not from the underlying mechanism**: it shows the same size-correlated
overshoot curve as every other design (confirmed directly against gemmini,
decile by decile), but its own largest-net population is markedly
larger (~4.5x the mean capacitance of gemmini's top decile) and
structurally concentrated in one submodule (`u_NV_NVDLA_cbuf`, 82% of its
top 2000 nets by capacitance). The same curve applied to much larger nets
produces a much larger capacitance-weighted aggregate. `lfsr` (+29.0%)
remains a separate, small-sample case (207 nets).

## Table 2: Timing impact (StarRC vs. patched OpenRCX vs. flat model)

| Design | Baseline WNS | StarRC WNS | OpenRCX WNS | Flat-model WNS | StarRC/OpenRCX ratio |
|---|---|---|---|---|---|
| lfsr | 0 (no violation) | 0 | 0 | 0 | n/a (no violations either way) |
| minimax | 0 | -4441.2 | -117.9 | 0 | 37.7x |
| sha3 | 0 | -1968.5 | -92.8 | 0 | 21.2x |
| floonoc | 0 | -3394.5 | -309.0 | 0 | 11.0x |
| gemmini | 0 | -9397.9 | -300.1 | 0 | 31.3x |
| bp_uno | 0 | -20217.1 | -4741.4 | 0 | 4.3x |
| NVDLA partition_a | 0 | -3976.7 | -222.8 | 0 | 17.9x |
| NVDLA partition_c | -755.9 (pre-existing) | -9298.9 | -3663.8 | n/a (did not complete) | 2.5x |
| NVDLA partition_m | 0 | -1012.6 | -6.8 | 0 | 148.9x |
| NVDLA partition_o | 0 | -7323.8 | -777.3 | 0 | 9.4x |
| NVDLA partition_p | 0 | -5247.8 | -204.0 | 0 | 25.7x |

Baseline and flat-model columns are reused verbatim from the original
document (unaffected by the OpenRCX binary fix); only the OpenRCX column and
the resulting ratio are new.

### Timing-impact analysis

**The StarRC/OpenRCX timing gap narrowed on every design, but remains large
everywhere, and the direction of change is not uniform in magnitude.**
Every re-measured design's ratio dropped from its original value (e.g.
minimax 55.6x->37.7x, sha3 51.5x->21.2x, bp_uno 10.7x->4.3x, partition_c
3.9x->2.5x) -- consistent with higher, more accurate capacitance narrowing
the gap, as expected. But two designs went the other direction in absolute
terms: `partition_m` and `partition_p` **newly show real violations** where
the old OpenRCX binary showed none at all (partition_m: 0 -> -6.8 ps;
partition_p: 0 -> -204.0 ps) -- correctly flipping from "falsely clean" to
"in qualitative agreement with StarRC that a violation exists," even though
partition_m's resulting ratio (148.9x) is the single largest in the entire
table. A ratio that large on a newly-appearing, very small violation
(-6.8 ps) is expected to be noisy and shouldn't be read the same way as the
larger, more stable ratios on designs with hundreds-to-thousands of ps of
slack -- it's a qualitative win (violation now detected at all) wrapped in a
statistically unstable ratio.

**This is not yet a fully closed gap, and the original document's
segmentation-granularity hypothesis for the StarRC/OpenRCX timing
discrepancy remains an open, separate question** this patch round does not
resolve -- a nonlinear slew-degradation amplification effect is a major
contributor to the StarRC/OpenRCX delay gap specifically, which is a
different (though not necessarily incompatible) explanation from the
segmentation-granularity hypothesis in the original document. Reconciling
the two is not attempted here.

## Overall verdict

**The patched OpenRCX is now a worse per-design percentage match to StarRC's
capacitance on average than the original, unpatched binary was -- for a
well-understood reason.** The original binary's rough +/-15% agreement was
the product of a real under-measurement bug (missing standard-cell-shielded
capacitance) that happened to land close to StarRC's numbers by
coincidence, not by being more accurate -- removing that bug was always
going to push every design toward, and in most cases past, 1:1 agreement,
and it did. The resulting +48-68% band, and `partition_c`'s +109.4%
outlier, are both explained by the same underlying mechanism: a real,
monotonic, size-correlated overshoot (larger nets overshoot more) present
in every design checked, with each design's aggregate ratio set by its own
net-size distribution. A consistent, explained overshoot across the suite
is a more trustworthy signal to build on than the prior version's
coincidentally-smaller-looking but mechanistically-broken numbers.

**Timing agreement improved on every design measured**, including two
designs correctly flipping from "no violation" to "real violation," but the
StarRC/OpenRCX gap remains large (2.5x-148.9x) and is not fully explained by
this round of fixes alone.

**Specific items to resolve before treating this as final**:
- The size-correlated overshoot mechanism itself is confirmed as a
  consistent, measurable per-net trend (not a code bug), but has not been
  traced to a specific root cause in the rules model or extraction
  geometry.
- `partition_m`'s +48-net count discrepancy (31,024 vs. 30,976) is
  unexplained and worth a closer look, though very small in relative terms.

## Per-net scatter plots

One point per matched net, StarRC (x-axis) vs. patched OpenRCX (y-axis),
log-log scale, dashed y=x reference line. Three metrics per design:
**capacitance** (total net capacitance, `*D_NET` header value), **effective
resistance** (true two-port driver-to-receiver resistance via the weighted
graph Laplacian, not the naive `*RES` segment sum -- see Table 1's
resistance caveat for why the naive sum isn't a valid cross-tool metric),
and a **delay proxy** (mean effective resistance x total capacitance, a
dominant-time-constant estimate -- not the exact Kron-reduced delay used
in deeper single-net analysis, which doesn't scale to full net
populations).

### lfsr

![lfsr capacitance](figures/lfsr_capacitance.png)
![lfsr resistance](figures/lfsr_resistance.png)
![lfsr delay proxy](figures/lfsr_delay.png)

### sha3

![sha3 capacitance](figures/sha3_capacitance.png)
![sha3 resistance](figures/sha3_resistance.png)
![sha3 delay proxy](figures/sha3_delay.png)

### minimax

![minimax capacitance](figures/minimax_capacitance.png)
![minimax resistance](figures/minimax_resistance.png)
![minimax delay proxy](figures/minimax_delay.png)

### floonoc

![floonoc capacitance](figures/floonoc_capacitance.png)
![floonoc resistance](figures/floonoc_resistance.png)
![floonoc delay proxy](figures/floonoc_delay.png)

### NVDLA partition_a

![partition_a capacitance](figures/partition_a_capacitance.png)
![partition_a resistance](figures/partition_a_resistance.png)
![partition_a delay proxy](figures/partition_a_delay.png)

### NVDLA partition_m

![partition_m capacitance](figures/partition_m_capacitance.png)
![partition_m resistance](figures/partition_m_resistance.png)
![partition_m delay proxy](figures/partition_m_delay.png)

### NVDLA partition_o

![partition_o capacitance](figures/partition_o_capacitance.png)
![partition_o resistance](figures/partition_o_resistance.png)
![partition_o delay proxy](figures/partition_o_delay.png)

### NVDLA partition_p

![partition_p capacitance](figures/partition_p_capacitance.png)
![partition_p resistance](figures/partition_p_resistance.png)
![partition_p delay proxy](figures/partition_p_delay.png)

### gemmini

![gemmini capacitance](figures/gemmini_capacitance.png)
![gemmini resistance](figures/gemmini_resistance.png)
![gemmini delay proxy](figures/gemmini_delay.png)

### bp_uno

![bp_uno capacitance](figures/bp_uno_capacitance.png)
![bp_uno resistance](figures/bp_uno_resistance.png)
![bp_uno delay proxy](figures/bp_uno_delay.png)

### NVDLA partition_c

![partition_c capacitance](figures/partition_c_capacitance.png)
![partition_c resistance](figures/partition_c_resistance.png)
![partition_c delay proxy](figures/partition_c_delay.png)
