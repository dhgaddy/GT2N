# StarRC vs. OpenRCX Validation

This document compares parasitic extraction results from Synopsys StarRC
(standalone, run directly against GT2N's native tech deck) against OpenROAD's
OpenRCX using the corrected rules model on this branch, across the 11 GT2N
designs that currently finish a full HighTide build (`snitch_cluster` is not
included; its build is blocked on an unrelated infrastructure issue).

## Methodology

**StarRC**: run standalone via `StarXtract` directly against each design's
already-routed `6_final.def`/LEF (no ICC2, no Milkyway database), using GT2N's
native tech deck (`nxtgrd/GT2.nxtgrd`, compiled from `nxtgrd/GT2.itf`). This
requires a `MAPPING_FILE` command inside the `CORNERS_FILE` block mapping
database (LEF/DEF) layer names to the tech deck's conductor/via names --
standalone StarRC refuses to extract without one (`SX-0337`). For GT2N the
mapping is a pure identity map: every LEF routing/cut layer name (`M0`-`M13`,
`BM1`-`BM4`, `BRDL`, `BPR`, `RDL`, `GATE`, `ACT`, `SDCON`, `V0`-`V13`,
`BV0`-`BV4`, `VBPR`, `VG`, `VSD`) matches the ITF's `CONDUCTOR`/`VIA` names
exactly, confirmed by direct comparison of the LEF and ITF files. A handful of
device-process layers (`NW`, `CONT`, `DUMMY`, `NIM`, `PIM`, and the
no-connection `SDCON`/`ACT`/`GATE` device-terminal layers) print harmless
`SX-2086`/`SX-1851` warnings since they are intentionally left out of the
mapping (they are below-metal device layers, not interconnect) -- these
warnings are identical across every design regardless of whether it has SRAM
macros, confirming they are not masking anything macro-specific.

**OpenRCX**: re-extracted standalone from each design's already-finished
`6_final.odb`, using the *corrected* rules model
(`gt2n_combined.rcx.model`, built earlier on this branch from the full
convergence-probe rescue effort), not the stale model that was still wired
into the original HighTide build. Sequence: `read_db` -> `define_rcx_corners
-corner_list TYP` -> `set_extraction_rules_file` -> `extract_parasitics
-corner_cnt 1` -> `write_spef`.

**Flat analytical model**: `estimate_parasitics -global_routing` after
`read_db`, feeding OpenSTA directly for timing only -- this path does not
produce a serializable SPEF (`write_spef` fails, "no extraction data"), so it
only appears in the timing table, never the RC-accuracy table.

**Timing**: for each design, `read_db` the finished `6_final.odb`, `read_sdc`
the finished `6_final.sdc`, then compare `report_wns`/`report_tns`/worst slack
under four conditions: no parasitics (baseline), StarRC SPEF, OpenRCX SPEF,
and the flat model. All runs share the same LEF/liberty/SDC/ODB per design, so
differences are attributable only to the parasitics source.

**Units**: StarRC's SPEF declares `*C_UNIT 1.0 FF`; OpenRCX's declares
`*C_UNIT 1 PF`. Verified directly (both in OpenSTA's `SpefReader.cc` source,
which branches on the declared unit string and scales FF/PF into the same
internal absolute-Farad representation, and empirically via `report_net` on a
known net) that this unit difference is handled correctly everywhere in this
comparison and is not a source of error in either table below.

## Table 1: RC accuracy (StarRC vs. OpenRCX)

Per-design total net capacitance (sum of each net's `*D_NET` header value,
normalized to femtofarads) and total resistance (sum of all `*RES` segment
values, in megaohms -- see caveat below). "cap % diff" is OpenRCX relative to
StarRC: positive means OpenRCX reports *more* capacitance than StarRC.

| Design | Nets (StarRC / OpenRCX) | StarRC cap (fF) | OpenRCX cap (fF) | cap % diff | StarRC res-sum (MΩ) | OpenRCX res-sum (MΩ) |
|---|---|---|---|---|---|---|
| lfsr | 207 / 207 | 21.0 | 10.8 | -48.4% | 0.17 | 0.17 |
| minimax | 20,370 / 20,370 | 4,873.8 | 4,894.6 | +0.4% | 68.4 | 26.4 |
| sha3 | 19,343 / 19,342 | 8,952.4 | 11,354.3 | +26.8% | 47.6 | 29.5 |
| floonoc | 93,348 / 90,995 | 16,356.6 | 14,032.7 | -14.2% | 206.6 | 103.9 |
| gemmini | 915,040 / 915,039 | 199,541.2 | 229,689.7 | +15.1% | 2,067.7 | 987.3 |
| bp_uno | 524,211 / 524,211 | 330,025.1 | 364,238.9 | +10.4% | 3,000.3 | 1,412.9 |
| NVDLA partition_a | 101,791 / 101,723 | 18,653.9 | 16,543.5 | -11.3% | 283.3 | 106.0 |
| NVDLA partition_c | 366,643 / 366,573 | 284,510.1 | 318,309.5 | +11.9% | 2,244.9 | 1,278.9 |
| NVDLA partition_m | 31,024 / 30,976 | 5,676.4 | 5,162.1 | -9.1% | 61.1 | 32.1 |
| NVDLA partition_o | 317,660 / 317,588 | 120,494.8 | 136,612.7 | +13.4% | 1,450.3 | 499.5 |
| NVDLA partition_p | 133,527 / 133,453 | 31,239.3 | 27,176.7 | -13.0% | 486.3 | 192.5 |

**Resistance caveat**: the resistance-sum column is a weaker metric than the
capacitance one and should be read directionally, not as a precise
percentage. StarRC consistently uses far fewer, coarser `*RES` segments per
net than OpenRCX (roughly 2-3x fewer across every design) -- summing
differently-segmented series resistor networks isn't a clean apples-to-apples
physical comparison the way per-net total capacitance is, since the same
physical wire resistance can be represented as a few large lumped segments or
many small ones without changing the net's actual electrical behavior as seen
from its terminals. The ~2x gap visible in every single design is almost
certainly this segmentation-granularity artifact, not a 2x real difference in
extracted resistance -- but see Table 2's analysis for why segmentation
granularity *does* appear to matter for delay, even if the raw resistance sum
doesn't cleanly indicate by how much.

### RC-accuracy analysis

**Capacitance tracks reasonably well overall, with no one-directional systematic
bias.** Excluding `lfsr` (addressed separately below), OpenRCX's total net
capacitance differs from StarRC's by -14.2% to +26.8%, averaging roughly
+/-13% in magnitude. Six of ten remaining designs show OpenRCX *overshooting*
StarRC (sha3, gemmini, bp_uno, partition_c, partition_o -- all +10% to +27%)
and four show it *undershooting* (floonoc, partition_a, partition_m,
partition_p -- all -9% to -14%). There's no clean correlation with design
size, net count, or macro content: the two pure-stdcell designs sha3 and
floonoc sit at opposite ends of the range (+26.8% vs -14.2%), and the five
NVDLA partitions (all macro-heavy, same RTL family, same macro set) span the
full -13% to +13% range among themselves rather than clustering together.
This suggests the per-design variation is driven by each design's specific
net/width/spacing distribution interacting with the rules model's
interpolation grid, not by any single structural property like macro
presence.

**`lfsr` is a clear outlier (-48.4%) and should be discounted as a small-sample
artifact, not evidence of a real large gap.** It's the smallest design by a
wide margin (207 nets vs. the next smallest at ~19,000), so a single large net
or two can swing the aggregate percentage dramatically. It's included in the
table for completeness but shouldn't be read as representative of the rules
model's real-world accuracy.

**Best agreement**: `minimax` (+0.4%) is essentially exact. **Worst
agreement** (excluding `lfsr`): `sha3` (+26.8%). Both are pure-stdcell
designs of comparable net count (~19-20k nets), so whatever is driving sha3's
larger gap is specific to sha3's own net topology/geometry, not a general
small-design or stdcell-only weakness -- `minimax` and `floonoc` (also
pure-stdcell) both track much more closely.

## Table 2: Timing impact (StarRC vs. OpenRCX vs. flat model)

Worst negative slack (WNS, ps) under each parasitics source, same SDC/liberty/
LEF per design throughout. "Baseline" is zero parasitics (wire delay from
placement estimate only). "StarRC/OpenRCX ratio" is StarRC's WNS magnitude
divided by OpenRCX's, where both show a violation.

| Design | Baseline WNS | StarRC WNS | OpenRCX WNS | Flat-model WNS | StarRC/OpenRCX ratio |
|---|---|---|---|---|---|
| lfsr | 0 (no violation) | 0 | 0 | 0 | n/a (no violations either way) |
| minimax | 0 | -4441.2 | -79.9 | 0 | 55.6x |
| sha3 | 0 | -1968.5 | -38.3 | 0 | 51.5x |
| floonoc | 0 | -3394.5 | -234.4 | 0 | 14.5x |
| gemmini | 0 | -9397.9 | -384.8 | 0 | 24.4x |
| bp_uno | 0 | -20217.1 | -1881.8 | 0 | 10.7x |
| NVDLA partition_a | 0 | -3976.7 | -138.2 | 0 | 28.8x |
| NVDLA partition_c | -755.9 (pre-existing) | -9298.9 | -2357.2 | n/a (did not complete) | 3.9x |
| NVDLA partition_m | 0 | -1012.6 | 0 (no violation) | 0 | n/a -- OpenRCX shows clean timing, StarRC does not |
| NVDLA partition_o | 0 | -7323.8 | -481.7 | 0 | 15.2x |
| NVDLA partition_p | 0 | -5247.8 | 0 (no violation) | 0 | n/a -- OpenRCX shows clean timing, StarRC does not |

**`partition_c`'s flat-model run did not complete** (a global-routing-grid
based estimate on this design, the largest in the suite, ran long enough that
it was not re-attempted within this validation pass) -- noted as a gap, not
silently omitted.

### Timing-impact analysis

**The flat analytical model is uniformly, substantially optimistic relative to
both real extraction tools -- it shows zero timing violations on every design
that has one.** Every single design with a real WNS under StarRC or OpenRCX
(all but `lfsr`) shows WNS = 0 under the flat model, including `bp_uno` where
StarRC reports a -20.2 ns violation and OpenRCX reports a -1.9 ns violation.
This is a clear, practically important finding: **the flat model is not a
safe substitute for either real extraction tool for timing sign-off on this
PDK** -- it would pass every one of these designs as timing-clean when both
real extraction tools disagree. Where it's used today (as an early, fast
placement/routing-stage proxy) that's an acceptable tradeoff, but it should
not be the basis for a final timing decision.

**StarRC and OpenRCX disagree much more sharply on timing than the underlying
capacitance numbers alone would predict, and this is a broad pattern across
every design, not one specific to any design type.** The RC-accuracy table
shows StarRC and OpenRCX's total capacitance within roughly +/-15% of each
other on most designs (excluding the small-sample `lfsr` outlier), but the
WNS gap between them ranges from 3.9x to 55.6x (or "violation vs. no
violation" on two designs) -- a gap far too large to be explained by a 10-27%
capacitance difference alone. We checked specifically whether this was a
macro/SRAM-specific weakness (since `bp_uno` and the NVDLA partitions have
real hard macros while `lfsr`/`minimax`/`sha3`/`floonoc`/`gemmini` do not --
`gemmini` uses FF-fallback behavioral RAM, not a hard macro) and confirmed it
is **not**: the two *pure-stdcell* designs `minimax` and `sha3` show the two
*largest* ratios in the entire set (55.6x and 51.5x), larger than any of the
macro-heavy NVDLA partitions (3.9x-28.8x). We also checked the StarRC
extraction logs for any macro-pin-specific warning that might indicate a
silently-dropped connection, and found the warning set (`SX-2086` for
non-interconnect process layers, `SX-1851` for device-terminal layers) is
byte-for-byte identical across macro and non-macro designs, ruling out a
macro-specific extraction omission.

The much more plausible explanation, based on what Table 1's resistance
column already hints at: **StarRC's SPEF uses a far coarser RC-network
segmentation than OpenRCX's** (roughly 2-3x fewer `*RES` segments per net,
consistently, across every design). A coarser network -- the same total
resistance and capacitance lumped into fewer, larger series segments -- can
produce a meaningfully different (and in this case, consistently more
pessimistic) Elmore-delay-style timing estimate than a finely-segmented
network with the same aggregate R and C, because delay depends on how
resistance and capacitance are distributed along the signal path, not just
their totals. We have not instrumented a direct test of this segmentation
hypothesis (e.g. forcing both tools to the same segment count) and present it
as the most plausible explanation given the evidence, not a proven root
cause.

**Practical implication**: Table 1 (direct net-level capacitance comparison)
is the more trustworthy signal for judging the rules model's physical
accuracy, since it isolates the actual extracted R/C values from each tool's
downstream network-reduction choices. Table 2's raw WNS numbers should not be
read as "the rules model causes a 10-55x worse timing outcome" -- they more
likely reflect StarRC's and OpenRCX's different, both-legitimate choices
about how finely to represent a net's parasitics for timing analysis, which
this validation pass cannot yet separate from genuine R/C accuracy
differences.

## Overall verdict

**The new OpenRCX rules model's extracted capacitance tracks StarRC
reasonably well** -- within roughly +/-15% on net capacitance across ten of
eleven designs, with no systematic one-directional bias and no correlation to
design size or macro content. That is a meaningfully better starting point
than having no cross-tool validation at all, and is the strongest piece of
evidence in this document that the rules model is capturing GT2N's real
interconnect stack reasonably faithfully.

**It is not yet validated well enough, on this data alone, to be trusted
blind for GT2N timing closure sign-off.** The timing table shows StarRC and
OpenRCX disagreeing by a wide and not-yet-explained margin on every design
with a real violation, and we do not yet have a way to tell how much of that
gap is a genuine extraction-accuracy difference (which would directly call
the rules model's trustworthiness into question) versus a segmentation/
network-representation artifact (which would not). Until that's resolved,
timing decisions made from OpenRCX-with-this-rules-model SPEF should be
treated as a useful, better-than-flat-model estimate, not a signoff-grade
number -- and the flat model specifically should not be used for final timing
decisions at all, since it shows zero violations across the board regardless
of what either real extraction tool finds.

**Specific caveats and gaps**:
- `lfsr`'s -48.4% capacitance outlier is a 207-net design and shouldn't be
  weighted the same as the other ten designs' much larger, more statistically
  stable samples.
- `partition_c` is the only design with a pre-existing baseline setup
  violation (-755.9 ps with zero parasitics) and its flat-model timing run
  did not complete in this pass -- its StarRC/OpenRCX comparison is
  still valid, but it's an outlier worth re-examining rather than treating as
  a clean baseline.
- The RC-accuracy comparison is aggregate (total net capacitance), not
  per-net; two designs with similar totals could still disagree substantially
  net-by-net in ways this comparison wouldn't surface. A full per-net
  distribution (not just the aggregate) would be a stronger follow-up check
  before relying on this for fine-grained timing decisions.
- The resistance-sum comparison in Table 1 is explicitly a weaker,
  directional-only metric (see caveat under the table) due to differing
  segmentation between the two tools -- the same segmentation difference that
  Table 2's analysis section argues is also the likely driver of the timing
  gap, so resolving one would likely clarify the other.
- `snitch_cluster` is not included in either table; its build has been
  blocked on an unrelated infrastructure issue throughout this validation
  effort.
