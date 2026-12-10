# StarRC vs. OpenRCX Validation

> **Single source of truth for this branch.** Supersedes and replaces the
> former `STARRC_VALIDATION.md` (unpatched OpenRCX) and
> `STARRC_VALIDATION_PATCHED.md` (patched v1 OpenRCX) — both retired in
> favor of this one doc, which carries all three OpenRCX variants plus the
> newly-fixed v2 extraction flow. All 11 GT2N designs, same StarRC ground
> truth, same rules model (`rules/gt2n_combined.rcx.model`, md5
> `19b9c9af79545238e15df0132faf17fc`) throughout.

## OpenRCX variants compared

| Variant | Binary / branch | What it is |
|---|---|---|
| Unpatched v1 | `openroad-fork` pre-fix | Original legacy-flow (`extract_parasitics`, no `-version`) binary, no capacitance fixes |
| Patched v1 | `openroad-fork` branch `gt2n-rcx-capacitance-fix` (`0ece5d7739`) | Legacy flow + 4 capacitance bug fixes |
| Patched v2 | `openroad-fork-rcx-v2-investigate` (uncommitted) | `-version 2.0` flow + 5 crash/correctness fixes |

## Bugs patched — v1 (legacy extraction flow, capacitance-only)

1. **Fringe-lookup sort bug** — `extDistRCTable::getLastRC()` assumed its
   measurement table was sorted by distance and took the last entry as
   "largest separation"; the table is actually an unsorted concatenation of
   pooled sweeps. Fixed to scan for the true maximum separation.
2. **Frontside/backside boundary hard-stop** — the vertical shielding scan
   could walk past the frontside stack into never-characterized backside
   layers and silently treat the empty lookup as zero capacitance. Fixed to
   hard-stop at the boundary (`dbTechLayer::isBackside()`).
3. **Out-of-range distance flat-clamping** — lookups beyond the
   characterized distance range clamped flat instead of decaying, causing
   overshoot once real standard-cell geometry (next item) was found at
   distances the rules sweeps never covered. Fixed with the same 1/dist
   falloff used elsewhere in this file.
4. **Instance-geometry invisible to shielding search (dominant fix)** —
   standard-cell pin/obstruction geometry was never added to the vertical
   shielding index in the legacy flow (gated `if (_v2 && _overCell)`), so
   `M0`/`M1` standard-cell conductor — the only real conductor near most
   `M2` wires on this backside-power-delivery process — was invisible as a
   shielding source. One-line fix: `if (!_v2 || _overCell)`.

All four are capacitance-only; resistance/via-resistance confirmed
bit-identical (or unchanged to rounding) on every design.

## Bugs patched — v2 (`-version 2.0` flow, crash + correctness)

v2 previously **crashed deterministically** on 3 of 11 designs (`lfsr`,
`partition_a`, `gemmini`) inside `OverUnderRC()`'s callers. Five
independent bugs, all required to reach a clean run:

1. **Missing null checks** — `OpenEnded2`, `OverUnder`, `Model1` in
   `extmeasure_couple.cpp` dereferenced `OverUnderRC()`'s result without
   checking for `nullptr` (the sibling `OpenEnded1` already did). Added the
   same guard to all three.
2. **Invalid pointer arithmetic** — `extDistRCTable::getComputeRC()`'s
   decay logic did `measureTable_->getLast() - 1` on an array of heap
   *pointers*, not inline objects. Fixed to use indexed `get(cnt-2)`.
3. **Missing bounds check** — `extDistWidthRCTable::getRC()` was missing
   the `mou >= _metCnt` check its sibling `getFringeRC` already has.
4. **Uninitialized-memory read #1** — `measureTable_->geti(31)` silently
   grew the array via `realloc` (no zero-init) and returned a garbage
   pointer when the table had fewer than 32 real entries. Replaced with a
   fresh heap-allocated scratch object.
5. **Uninitialized-memory read #2** — same `geti()`-auto-grow hazard at
   `computeTable_->geti(n)`; added a bounds check returning `nullptr` ("no
   data for this distance") instead of a garbage pointer.

Not yet committed anywhere; lives in worktree
`openroad-fork-rcx-v2-investigate`.

## Methodology

`read_db` → `define_rcx_corners -corner_list TYP` →
`set_extraction_rules_file`/`-ext_model_file` → `extract_parasitics
-corner_cnt 1` (`-version 2.0` for the v2 column) → `write_spef`. Timing:
`read_liberty` (all of `GT2N/lib/tt/*.lib`) → `read_db` → `read_sdc` →
`read_spef` → `report_wns`/`report_tns`. StarRC and baseline/flat-model
numbers are reused verbatim across all OpenRCX variants — none depend on
the OpenRCX binary.

## Table 1: Capacitance (fF)

| Design | StarRC | Unpatched v1 | Patched v1 | Patched v2 |
|---|---|---|---|---|
| lfsr | 21.0 | 10.8 (-48.4%) | 27.1 (+29.0%) | **22.3 (+6.2%)** |
| minimax | 4,873.8 | 4,894.6 (+0.4%) | 7,537.6 (+54.7%) | **6,718.9 (+37.9%)** |
| sha3 | 8,952.4 | 11,354.3 (+26.8%) | 13,947.3 (+55.8%) | **13,180.3 (+47.2%)** |
| floonoc | 16,356.6 | 14,032.7 (-14.2%) | 24,792.8 (+51.6%) | **20,704.6 (+26.6%)** |
| gemmini | 199,541.2 | 229,689.7 (+15.1%) | 312,848.5 (+56.8%) | **276,831.3 (+38.7%)** |
| bp_uno | 330,025.1 | 364,238.9 (+10.4%) | 552,710.2 (+67.5%) | **442,570.1 (+34.1%)** |
| NVDLA partition_a | 18,653.9 | 16,543.5 (-11.3%) | 27,756.8 (+48.8%) | **23,843.8 (+27.8%)** |
| NVDLA partition_c | 284,510.1 | 318,309.5 (+11.9%) | 595,567.1 (+109.4%) | **388,700.6 (+36.6%)** |
| NVDLA partition_m | 5,676.4 | 5,162.1 (-9.1%) | 8,555.2 (+50.7%) | **7,362.8 (+29.7%)** |
| NVDLA partition_o | 120,494.8 | 136,612.7 (+13.4%) | 193,396.2 (+60.5%) | **169,129.7 (+40.4%)** |
| NVDLA partition_p | 31,239.3 | 27,176.7 (-13.0%) | 50,221.2 (+60.8%) | **37,976.9 (+21.6%)** |

**Patched v2 beats patched v1 against StarRC on every design**, in a
tighter band (+6% to +47%, avg ~+32%) than patched v1's +29% to +109%.
Both still systematically overshoot (expected: both now see
standard-cell shielding capacitance the unpatched binary missed).
Patched-v1's `partition_c` outlier (+109.4%) doesn't reproduce in v2
(+36.6%, back in band).

## Table 2: Timing — worst negative slack (ps)

| Design | Baseline | StarRC | Unpatched v1 | Patched v1 | Patched v2 | StarRC/v2 ratio |
|---|---|---|---|---|---|---|
| lfsr | 0 | 0 | 0 | 0 | **0** | n/a |
| minimax | 0 | -4,441.2 | -79.9 | -117.9 | **-100.6** | 44.1x |
| sha3 | 0 | -1,968.5 | -38.3 | -92.8 | **-98.0** | 20.1x |
| floonoc | 0 | -3,394.5 | -234.4 | -309.0 | **-138.2** | 24.6x |
| gemmini | 0 | -9,397.9 | -384.8 | -300.1 | **-181.7** | 51.7x |
| bp_uno | 0 | -20,217.1 | -1,881.8 | -4,741.4 | **-2,879.9** | 7.0x |
| NVDLA partition_a | 0 | -3,976.7 | -138.2 | -222.8 | **-254.4** | 15.6x |
| NVDLA partition_c | -755.9 (pre-existing) | -9,298.9 | -2,357.2 | -3,663.8 | **-1,503.5** | 6.2x |
| NVDLA partition_m | 0 | -1,012.6 | 0 (clean) | -6.8 | **-10.5** | 96.5x |
| NVDLA partition_o | 0 | -7,323.8 | -481.7 | -777.3 | **-776.4** | 9.4x |
| NVDLA partition_p | 0 | -5,247.8 | 0 (clean) | -204.0 | **-94.5** | 55.5x |

**Timing does not uniformly improve despite capacitance uniformly
improving.** v2 moves closer to StarRC on sha3/partition_a/partition_m
(partition_o unchanged); farther on minimax/floonoc/gemmini/bp_uno/
partition_c/partition_p. WNS is driven by a handful of critical-path
nets, not the aggregate total, so a better overall capacitance match
doesn't guarantee those specific nets improved. No design shows a false-
clean result under v2 (unpatched v1 did, on partition_m/partition_p).

## Table 2b: Timing — achievable max frequency (Fmax)

Raw WNS (Table 2) is a misleading way to compare tools: its ratio column
divides two *violation* magnitudes, so a design sitting close to timing
closure (tiny absolute WNS) produces a huge, meaningless ratio even when
the underlying RC accuracy is unremarkable (see `partition_m` below).
**Fmax is the more meaningful unit** — it is the actual clock frequency
each tool implies the design can run at, derived from the design's own
target clock period (`create_clock -period`, from `6_final.sdc`) and its
WNS:

```
Fmax (GHz) = 1000 / (period_ps − WNS_ps)
```

(WNS is negative for a violation, so `period − WNS` is the *achievable*
period, always larger than the target when there's a violation; 1000/ps
converts to GHz.) The **overclaim factor** (OpenRCX Fmax ÷ StarRC Fmax)
is dimensionless — it reads directly as "OpenRCX thinks this chip can
run N× faster than StarRC says it can."

| Design | Period (ps) | StarRC Fmax (GHz) | Unpatched v1 Fmax | Patched v1 Fmax | Patched v2 Fmax | Unpat-v1× | Pat-v1× | **v2×** |
|---|---|---|---|---|---|---|---|---|
| lfsr | 160 | 6.250 | 6.250 | 6.250 | 6.250 | 1.00 | 1.00 | **1.00** |
| minimax | 780 | 0.192 | 1.163 | 1.114 | 1.136 | 6.07 | 5.81 | **5.93** |
| sha3 | 425 | 0.418 | 2.158 | 1.931 | 1.912 | 5.17 | 4.62 | **4.58** |
| floonoc | 958 | 0.230 | 0.839 | 0.789 | 0.912 | 3.65 | 3.44 | **3.97** |
| gemmini | 1450 | 0.092 | 0.545 | 0.571 | 0.613 | 5.91 | 6.20 | **6.65** |
| bp_uno | 4628 | 0.040 | 0.154 | 0.107 | 0.133 | 3.82 | 2.65 | **3.31** |
| NVDLA partition_a | 895 | 0.205 | 0.968 | 0.895 | 0.870 | 4.72 | 4.36 | **4.24** |
| NVDLA partition_c | 1300 | 0.094 | 0.273 | 0.201 | 0.357 | 2.90 | 2.14 | **3.78** |
| NVDLA partition_m | 660 | 0.598 | 1.515 | 1.500 | 1.491 | 2.53 | 2.51 | **2.49** |
| NVDLA partition_o | 2270 | 0.104 | 0.363 | 0.328 | 0.328 | 3.49 | 3.15 | **3.15** |
| NVDLA partition_p | 1635 | 0.145 | 0.612 | 0.544 | 0.578 | 4.21 | 3.74 | **3.98** |

**The spread collapses from Table 2's 6.2x-96.5x WNS ratio down to a
tight, consistent 2.1x-6.7x overclaim factor** — every OpenRCX variant
overclaims achievable frequency by roughly the same amount on every
design; this is one consistent phenomenon, not the wild per-design
spread Table 2 suggests. `partition_m`'s "96.5x" WNS-ratio outlier is
exposed as a near-zero-denominator artifact: in Fmax terms it's one of
the *best*-matching designs (2.49x, tied with `partition_o`'s 3.15x),
not uniquely bad. v2 is still not a timing improvement over patched v1
on this cleaner metric — it overclaims *more* than patched v1 on 7 of 10
non-trivial designs — confirming (on firmer footing than Table 2 alone)
that capacitance accuracy and Fmax accuracy are genuinely different
axes.

## Per-net capacitance scatter plots: patched v1 vs. patched v2

One point per matched net, StarRC (x-axis) vs. OpenRCX (y-axis), log-log,
dashed y=x reference line.

### lfsr
![lfsr v1](figures/lfsr_capacitance.png) ![lfsr v2](figures/lfsr_capacitance_v2.png)

### minimax
![minimax v1](figures/minimax_capacitance.png) ![minimax v2](figures/minimax_capacitance_v2.png)

### sha3
![sha3 v1](figures/sha3_capacitance.png) ![sha3 v2](figures/sha3_capacitance_v2.png)

### floonoc
![floonoc v1](figures/floonoc_capacitance.png) ![floonoc v2](figures/floonoc_capacitance_v2.png)

### gemmini
![gemmini v1](figures/gemmini_capacitance.png) ![gemmini v2](figures/gemmini_capacitance_v2.png)

### bp_uno
![bp_uno v1](figures/bp_uno_capacitance.png) ![bp_uno v2](figures/bp_uno_capacitance_v2.png)

### NVDLA partition_a
![partition_a v1](figures/partition_a_capacitance.png) ![partition_a v2](figures/partition_a_capacitance_v2.png)

### NVDLA partition_c
![partition_c v1](figures/partition_c_capacitance.png) ![partition_c v2](figures/partition_c_capacitance_v2.png)

### NVDLA partition_m
![partition_m v1](figures/partition_m_capacitance.png) ![partition_m v2](figures/partition_m_capacitance_v2.png)

### NVDLA partition_o
![partition_o v1](figures/partition_o_capacitance.png) ![partition_o v2](figures/partition_o_capacitance_v2.png)

### NVDLA partition_p
![partition_p v1](figures/partition_p_capacitance.png) ![partition_p v2](figures/partition_p_capacitance_v2.png)

v2 per-net Pearson r (log-log cap, common nets): lfsr 0.973, minimax
0.994, sha3 0.985, floonoc 0.969, gemmini 0.981, bp_uno 0.924, partition_a
0.995, partition_c 0.857, partition_m 0.981, partition_o 0.987,
partition_p 0.961. `partition_c` has the weakest per-net correlation
despite an in-band aggregate total — its per-net distribution is the
least StarRC-like in the suite.

## Bottom line

Patched v2 is a strictly better capacitance match to StarRC than patched
v1 on every design, in a tighter band, with zero crashes across all 11
designs (previously 3/11 crashed deterministically pre-fix). Timing
agreement is mixed relative to patched v1 (better on 3, worse on 6,
unchanged on 1) — the capacitance fix does not translate into a uniform
timing win, since WNS tracks specific critical paths, not aggregate
totals. Resistance is unaffected by any of these fixes and is not
re-tabulated here (see git history for the resistance-sum caveat).
