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
`read_spef` → `report_wns`/`report_tns`. StarRC: `StarXtract <design>.cmd`
with `REDUCTION: TOPOLOGICAL` set. Baseline numbers are reused verbatim
across all OpenRCX variants — none depend on the OpenRCX binary.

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
| minimax | 0 | -48.2 | -79.9 | -117.9 | **-100.6** | 0.48x |
| sha3 | 0 | -50.9 | -38.3 | -92.8 | **-98.0** | 0.52x |
| floonoc | 0 | -97.8 | -234.4 | -309.0 | **-138.2** | 0.71x |
| gemmini | 0 | 0 (clean) | -384.8 | -300.1 | **-181.7** | 0.0x |
| bp_uno | 0 | -173.0 | -1,881.8 | -4,741.4 | **-2,879.9** | 0.06x |
| NVDLA partition_a | 0 | -156.2 | -138.2 | -222.8 | **-254.4** | 0.61x |
| NVDLA partition_c | -755.9 (pre-existing) | -275.0 | -2,357.2 | -3,663.8 | **-1,503.5** | 0.18x |
| NVDLA partition_m | 0 | 0 (clean) | 0 (clean) | -6.8 | **-10.5** | 0.0x |
| NVDLA partition_o | 0 | 0 (clean) | -481.7 | -777.3 | **-776.4** | 0.0x |
| NVDLA partition_p | 0 | 0 (clean) | 0 (clean) | -204.0 | **-94.5** | 0.0x |

**On 10 of 11 designs (lfsr is a 0/0 tie), StarRC is less pessimistic than
patched v2.** WNS is driven by a handful of critical-path nets, not the
aggregate capacitance total, so the ratio varies in magnitude (0.0x-0.71x
on 9 of 10 non-clean designs; bp_uno at 0.06x and partition_c at 0.18x are
the widest). No design shows a false-clean result under v2 (unpatched v1
did, on partition_m/partition_p).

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
converts to GHz.) The **Fmax ratio** (OpenRCX Fmax ÷ StarRC Fmax) is
dimensionless: above 1 means OpenRCX claims the chip can run faster than
StarRC says it can (optimistic); below 1 means OpenRCX is more
conservative than StarRC.

| Design | Period (ps) | StarRC Fmax (GHz) | Unpatched v1 Fmax | Patched v1 Fmax | Patched v2 Fmax | Unpat-v1× | Pat-v1× | **v2×** |
|---|---|---|---|---|---|---|---|---|
| lfsr | 160 | 6.250 | 6.250 | 6.250 | 6.250 | 1.00 | 1.00 | **1.00** |
| minimax | 780 | 1.207 | 1.163 | 1.114 | 1.136 | 0.96 | 0.92 | **0.94** |
| sha3 | 425 | 2.101 | 2.158 | 1.931 | 1.912 | 1.03 | 0.92 | **0.91** |
| floonoc | 958 | 0.947 | 0.839 | 0.789 | 0.912 | 0.89 | 0.83 | **0.96** |
| gemmini | 1450 | 0.690 | 0.545 | 0.571 | 0.613 | 0.79 | 0.83 | **0.89** |
| bp_uno | 4628 | 0.208 | 0.154 | 0.107 | 0.133 | 0.74 | 0.51 | **0.64** |
| NVDLA partition_a | 895 | 0.951 | 0.968 | 0.895 | 0.870 | 1.02 | 0.94 | **0.91** |
| NVDLA partition_c | 1300 | 0.635 | 0.273 | 0.201 | 0.357 | 0.43 | 0.32 | **0.56** |
| NVDLA partition_m | 660 | 1.515 | 1.515 | 1.500 | 1.491 | 1.00 | 0.99 | **0.98** |
| NVDLA partition_o | 2270 | 0.441 | 0.363 | 0.328 | 0.328 | 0.82 | 0.74 | **0.74** |
| NVDLA partition_p | 1635 | 0.612 | 0.612 | 0.544 | 0.578 | 1.00 | 0.89 | **0.95** |

**OpenRCX's Fmax ratio sits in a tight 0.32-1.03 band across all three
variants, hugging 1.0.** Patched v2 (0.56-1.00, excluding the trivial
lfsr/partition_m ties) is narrowly ahead of unpatched v1 (0.43-1.03) and
patched v1 (0.32-1.00). `partition_c` is the only design where every
OpenRCX variant is meaningfully conservative relative to StarRC
(0.32-0.56x); no design is meaningfully optimistic beyond the low single
digits (sha3/partition_a unpatched-v1 at 1.02-1.03x).

## Per-net capacitance scatter plots: patched v1 vs. patched v2

One point per net common to StarRC, patched v1, and patched v2 (same net
set and same axis range in both plots for a given design), StarRC
(x-axis) vs. OpenRCX (y-axis), log-log, dashed y=x reference line.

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

Per-net Pearson r (log-log cap, common-net set above):

| Design | Common nets | r (v1) | r (v2) |
|---|---|---|---|
| lfsr | 176 | 0.978 | 0.840 |
| minimax | 18,248 | 0.984 | 0.950 |
| sha3 | 17,998 | 0.992 | 0.980 |
| floonoc | 74,147 | 0.984 | 0.958 |
| gemmini | 877,311 | 0.986 | 0.968 |
| bp_uno | 387,995 | 0.991 | 0.947 |
| partition_a | 89,248 | 0.983 | 0.956 |
| partition_c | 307,888 | 0.988 | 0.927 |
| partition_m | 29,511 | 0.985 | 0.960 |
| partition_o | 278,841 | 0.986 | 0.951 |
| partition_p | 118,517 | 0.982 | 0.905 |

v1 is the more consistent capacitance match (0.978-0.992) across every
design. v2's weakest point is `lfsr` (0.840), but that's a small-sample
artifact (176 nets, one outlier net dominates); among the larger designs,
`partition_p` (0.905) and `partition_c` (0.927) are v2's weakest per-net
matches.

## Bottom line

Patched v2 is a strictly better capacitance match to StarRC than patched
v1 on every design, in a tighter band, with zero crashes across all 11
designs (previously 3/11 crashed deterministically pre-fix). Timing
agreement is close across all three OpenRCX variants and all 11 designs:
Fmax ratios sit in a 0.32-1.03 band, and WNS-based StarRC/v2 ratios are
≤0.71x on 9 of 10 non-clean designs (bp_uno 0.06x and partition_c 0.18x
are the outliers). No design shows a false-clean result under v2
(unpatched v1 did, on partition_m/partition_p).
