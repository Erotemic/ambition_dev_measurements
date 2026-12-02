# Sprite authoring architecture: selected measurement evidence

**Provenance:** extracted during documentation consolidation from the sprite
renderer handoff at `1f45f8e4cd51c14057bbd0c4cbe5cf3c6e9b623b`, as supplied
with Ambition `5a34399e4c92d65a4a69bc8b4b8ac85862dc9396`. The individual
experiments were reported on earlier revisions during that campaign; these
hashes identify the retained report, not the exact before/after code of each
experiment. From the sprite submodule, the complete original report is
available with:

```bash
git show 1f45f8e4cd51:docs/planning/authoring-architecture-speed-and-lineage.md
```

These are selected **previously reported** measurements, not new runs or a
claim of current performance. Sample counts, timing scopes, environments and
output checks are retained where reported. Machine identity, raw timings,
exact commands, backend versions and per-experiment revision pairs are not
available for every case in that source; do not manufacture missing metadata
or treat unlike workloads as one benchmark. Remeasure on the relevant machine
before choosing a new optimization. See [hardware](../hardware.md) and
[profiling lessons](../profiling-lessons.md).

## Preview and preparation

The selected-source canonical path avoids catalog discovery and unrelated
backends. Five cold processes per case:

| Request | Median before | Median after | Other reported results |
|---|---:|---:|---|
| Cactus Cat | 1.03 s | 0.13 s | Peak RSS 119 to 33 MiB; target modules 839 to 2 |
| Ninja Bruiser, explicit module | 1.00 s | 0.14 s | Five target modules loaded |
| Sandbag, named config | 1.02 s | 0.18 s | Four target modules loaded |

All three images, 1,936 checked catalog entries, grouped/config stills,
48 Gargoyle and Ninja Bruiser bundle files and 66 maintained lineage images
and provenance records matched. Cactus Cat and Ninja Bruiser could render
without NumPy, resvg, Qt, the packer or history modules.

Earlier import/first-side-frame isolation checks used five fresh processes per
revision: Anne Druid 0.445 to 0.328 s and 71.4 to 59.5 MiB peak memory;
Eve 0.382 to 0.255 s, Ninja Wrestler 0.517 to 0.417 s, and Blue Scarf Duelist
0.443 to 0.307 s (about 12 MiB less median peak memory each for the latter
three). The selected side and round views matched their references.

| Workload | Before | After | Scope and comparison |
|---|---|---|---|
| Fia still preparation | 22 rigs | 1 rig per still | Three images matched; one local production portrait step 33.5 to 3.0 s |
| Fia transformation previous-form preparation | 10 rigs, 114 clip-view entries | 2 drawn views, no clip solves | One local call per form: median sheet preparation 25.7 to 15.1 s, peak memory across three calls 93 to 86 MiB; 123 retained files matched, 13 duplicate review files removed per bundle |
| Alice v2 portraits | 605 clip views, 5 rigs | 6 clip views, 3 rigs | Three cold hook calls: median 13.6 to 11.5 s, median peak memory 419 to 400 MiB; portrait PNG/RON and canonical still matched; sheet review rigs remained intact |
| Four townsfolk cold stills | 5–10 views, 31–57 clips; 3.7–7.6 s | 1 view, 1 clip; 1.3–1.7 s | One run per target; images matched; 62 files in Port Wren and Quison bundles matched |
| Sanic/Super Sanic canonical | 1 selected paint plus 168 gameplay-bounds paints | 1 paint | Same frame and crop; full build still measures body and attack bounds |
| SVG mite still | 9 paints | 1 paint | Five mite/Genghis stills and 120 bundle files matched |
| Exploding Mite, eight walk subframe previews | 64 idle + 16 walk paints | 8 idle + 16 walk paints | Idle/geometry changes invalidate floor measurement; 288 sampled mite frames matched |
| Exploding Mite, first walk key | 17 paints | 10 paints | Same native pose |
| Pointed Polygon walk draft | 34 paints | 20 paints | Preserved row bounds and planting; 336 complete-row frames matched |

The native Studio Fia/Alice checks included 24 samples (walk, turnarounds,
actions and both transformation facings). The selected images matched full
sheet frames. Editing previous-form SVG bytes while retaining the same
mtime changed the Fia preview. This is a useful invalidation witness, not a
reason to treat all single-frame requests as dependency-free.

## Shared evaluation and cost tradeoffs

- Shared scalar track sampling: three runs of jab/walk bake plans for
  Pointed Polygon and Officer, median 604 to 63 ms, same sample times;
  8,205 editor/rig poses matched to six decimals, 593 checked images matched.
  Robot v3's 41 strikes reduced pose sampling from 648 to 324 by sharing
  evaluated poses across facings.
- Aquatic projection: Octopus arm paths per frame 16 to 8. Across four
  sampled Mantis Shrimp poses, arm solves 4 to 2, abdomen evaluations 5 to 1,
  camera setups 9 to 1. All 120 publication files and 64 maintained variants
  matched. Dealer's Hand used 39 rather than 193 digit solves for 39 identical
  frames.
- Weighted limb solver: 34,972 solves in 43 looks, largest joint difference
  below 1e-12 px and tips matched. 1,419 sampled frames matched. Useful as a
  behavior-preserving math consolidation witness, not a speed measurement.
- Stack Overflow's shared ground measurement removes a NumPy dependency.
  Three runs of 116 warm frames: median 1.58 s before (NumPy), 1.65 s after
  (Pillow and standard library). Keep the small reported time cost visible.
- The shared RON reader and comparison harness checked 824 before/after
  publication frames with exact pixels for Roo, Raider and Card Shark.
  Roo's 1.98 MB part table took a median 0.66 s over three reads, versus 0.12 s
  before. The reported increase was below 10% of a full Roo build; do not
  interpret the reader consolidation as a read-speed improvement.

## Effects and conditional cache work

The early exploratory profile (snapshot plus overlays) of 12 Chlorine idle
frames attributed about 43% of render time to Gaussian blur and 38% to
Bézier evaluation. A prototype bounded Bézier cache reduced the median of
37 representative frames from 3.36 to 2.82 s with about 99% hits and identical
pixels. A separate Roo sample of 33 frames across four clips attributed
about 26% of part-build time to Pillow transforms. Later Chlorine source
spent 14% of the profile in cubic evaluation in the first 12 idle frames.
That later idle result did not justify a cache. Reopen only with substantial
repeated-control cost in a current production profile.

The Gram Reaper/Dealer's Hand bounded-blur experiment (2026-12-01) has a more
specific acceptance record. `cProfile` sampled the first and middle frame
of each row: 20 Gram Reaper frames made 528 `paint_blurred_overlay` calls
(46% of profile; color blur 32% of total). The same function accounted for
10% of the profile of ten Dealer's Hand frames. The trial required exact
pixels, at least a 20% direct Gram Reaper saving, at most a 5% Dealer's Hand
regression, and at least a 10% forced-publication median saving with exact
bundle/tier output. The bounded region keeps the support of all three box
passes ([Pillow 12.2 source](https://github.com/python-pillow/Pillow/blob/12.2.0/src/libImaging/BoxBlur.c)).

| Workload | Median before | Median after | Method |
|---|---:|---:|---|
| Gram Reaper direct, 20 frames | 44.76 s | 26.49 s | Three unprofiled runs, Python 3.12/Pillow 12.2, medium quality |
| Dealer's Hand direct, 10 frames | 2.51 s | 2.32 s | Same method |
| Gram Reaper forced publication | 237.63 s | 140.07 s | Three single-worker forced builds per version |

Gram Reaper direct blur samples fell from 1,047 million to 28 million
raster pixels. Peak process RSS for publication was 236–242 MiB. All 30
direct frames and all 18 Gram Reaper files across the six builds matched;
both alpha modes matched over transparent color and at clipped edges. The
reported trial met its stated exit criteria. These were CPU authoring
measurements, not native GPU/Android measurements.

## Geometry and part publication

The first recording of Train Robber's transformation contained 95 tracks.
Its retry joined parts at shared pivots/angles; named geometry recovery
matched 1,288 first-recording samples. Fukuzawa recovered 667 head, near-hand
and feet samples; the far hand kept its own draw. Selective preservation
added 41 KB to Fukuzawa's full part table; saving every joined canonical track
in the trial added 660 KB. Draw counts and atlas area did not change.

A later Train Robber assembly cut recorded 76 parent links and matched all
1,394 saved geometry samples. It preserved the 19,836 draws and 2,002,944
full-resolution atlas texels; all 216 keyframes retained their visible
bounds and passed replay. All 72 files across the train, robot and
transformation matched during a separate family-art sharing cut. These
are separate verification scopes, not one combined before/after sample.

Hermit Crab's rigid attachment merge saved a draw per frame with surviving
placements matching across 180 tween and 1,728 transition samples. Naga
retained 4,342 draws and its atlas area. Their reported changed replay
frames passed the existing tolerance; the 717 authored frames matched.

### Spline sampling on a part cache hit

Call each registered target's sheet renderer in a new Python process per
revision. Use `cProfile` and count calls to `catmull_rom_path` for each
sheet build. Renderer `7d86f20b` moves contour and stroke sampling into
the part scene. The scene samples when it paints a raster. Local commit
`8ed3d5c5` also applies the operation to the flight birds and bears.

| Target | Calls before | Calls after |
| --- | ---: | ---: |
| Green Iguana | 5,397 | 349 |
| Winged Kobold | 18,486 | 181 |
| Andean Condor | 15,104 | 671 |
| Cave Bear | 1,296 | 241 |

Strict parity matched all 98 files from 14 targets. The files included
canonical previews, part pages, part tables, and sheet and actor metadata.
The quality publisher prepared Green Iguana and Winged Kobold in an
isolated store. The freshness check found complete evidence for both.

## Motion and attachment correctness

Values are reported maxima in frame pixels (px) unless otherwise specified.
Use the same fixture and sample phases when comparing them; they are not
new universal tolerances or guarantees for an entire character family.

| Customer and sample | Before | After / result | Cost or scope note |
|---|---|---|---|
| Roo endpoint-offset error, 2,064 walking link samples, both facings | 8.55 px | Rounding noise | 806 source frames matched; other five compared targets' summed full atlas area +3.3%; Kernel Guide's largest keyframe replay difference above 12 channel levels covered 2.11% of visible bounds |
| Train Robber linkage, 624 offline blends | 0.78 px | 0.29 px | Draws and full atlas texels unchanged |
| Mechanical Bull linkage, 576 adjacent-key offline blends | 0.62 px | 0.32 px | 16,280 draws unchanged; full atlas 811,008 to 864,256 texels; 200 keys passed replay |
| Fia coat socket, 72 samples | 0.354 px | Rounding noise | Full atlas area +2.3%; 108 transformation frames matched |
| SVG mite knee gap, 144 walk/run samples | 3.83 px | 0.33 px | Floor within 1 px at checked keys/quarter frames; draw counts and atlas sizes unchanged |
| Fukuzawa foot position, canonical walk | 7.16 px | 1.07 px | Sole height within 1 px of source |
| Port Wren foot position, canonical walk | 7.07 px | 1.25 px | Sole height within 2 px; 96 native foot samples matched authoring replay across both residents |
| Iron Mary wrist | 0.49 px | 0.10 px | Grip angle within 0.003 degrees of authored angle; 26 rather than 28 draws/frame; 72 quarter-frame walk samples kept foot transforms |
| Tilda steam socket, 328 samples | 1.70 px | 0.38 px | Cup within 0.43 px; 18 published frames exceed standard pixel tolerance for the deliberate equipment change; sheet contract matched |

Mount-change and release witnesses:

- Anne Druid staff: Rust and offline samplers agreed at 294 in-between poses
  and 15 blends. Maximum carried grip error 0.190 px; floor error zero;
  map within 0.446 px of socket. Draws 8,330 to 7,838, with no frame gaining
  draws; five of 260 direct frames changed with arm length.
- Both Marshal Gallus looks: Rust/offline agreement at 168 samples,
  including 28 transfers; mounted grip error zero, muzzle flash within
  0.225 px. Quickdraw draws 12–13 modern or 11–12 first-look parts, with
  a full atlas of about 1.1 million texels each plus tiers. Other clips use
  baked sheets. Three of 24 quickdraw key replays had edge differences,
  largest changed area below 0.012%.
- Anne's Voyager record and Marie Curry's toss: Rust/offline agreement
  at 175 poses; maximum Voyager grip/path/wake errors 0.195/0.154/0.138 px.
  Seven of 470 direct frames changed in Voyager and toss; draw counts kept.

## Facing and transform interpolation

For the paired-facing policy, 11 one-sided Chargen residents acquired
19 opposite-facing tween rows. Maximum opposite-facing walk foot error
fell from 8.54 to 1.31 px. All 152 new midpoints passed the existing
held-frame comparison; ten quarter-frame samples had greater image
difference than held frames, but the worst difference decreased in each
of those clips. All 1,824 foot samples matched the native reader. The 13
bundles preserved 5,674 keyframes, draw counts and atlas bytes.

For `SmoothPose`, the separate 39-row experiment compared 936 samples.
Linear playback exceeded the margin in 20 samples; cubic phase for feet
alone still exceeded it in 14. Cubic transform phase for positions, angles
and scales passed all 936 samples, reducing maximum foot error from 3.76 to
0.56 px. Tint and opacity still use linear time and raster choice steps at
keys. All 12 checked Chargen bundles retained keyframes, rasters and draw
counts. Use the existing oracle's `--phase` mode when measuring intermediate
phases. These checks are specific to the selected rows.

## Lineage review and package cost

Warm reuse, one worker, three Alice/Robot looks (one reported run): cold
3.76 s, warm 1.53 s; no render workers started on reuse, and PNG/report
timestamps stayed unchanged. Later route resolution accounted for 1.80 s
of a 2.69 s profiled warm run. Three warm requests for eight Fia/Alice/admiral
looks after source-local resolution: median 1.71 to 0.55 s, median peak
memory 132 to 41 MiB. Human admiral recorded 38 rather than 85 inputs.
An unrelated edit kept its still; a palette edit made it stale.

At handoff: eight audited lineages, 25 visual eras from 41 milestones,
66 maintained current-source looks. All 66 rendered with the archive absent.
The Mockingbird/ninja audit covered seven eras in 13 milestones; eight
checked published looks used 11.40 MB of target-owned runtime files
(Full 7.26, Half 2.15, Quarter 1.21, Potato 0.77 MB, rounded). This excludes
review files and shared atlases, and is not a measured shipped-skin package
cost. The audit added no runtime skin rows.

Keep the known historical comparison exceptions distinct from regressions:

| Look | Historical comparison |
|---|---|
| Stochastic Parrot SVG / procedural | SVG matched `f0ada62` exactly; procedural canvas matched `8f5f2f3dce`, but 22.67% of visible bounds differed above tolerance, already present before shared-motion changes |
| Ninja Heavy, dark dojo | 2.72% of visible bounds differed against the 2% tolerance, already present before the change |
| Moon Steel | Archived crop 105 × 128, reference `5b54832769cd`; 98.5% union mask agreement at alpha 32, raster differences exceeded standard tolerance |
| Iron Lotus | Archived crop 175 × 217, reference `73efbd5`; 99.3% union mask agreement at alpha 32, 7.4% of visible bounds exceeded raster tolerance; other idle keys at least 98% mask overlap |
| Human Roo | 570 archived poses from `ffb6038e7615` raster-equivalent with archived pose values; at most 0.89% of combined visible bounds above edge tolerance. Current motion uses an 11 × 20 ms turn vs archive's 5 × 44 ms turn; do not infer identity of motion sampling |
| Fia | Three historical stills rendered from `957d29d`, 1–2 px wider at equal height than current stills. Bespoke art first appears at `5750934`; requested torso loft supplied in `957d29d` |

Artwork, era decisions, reference commits and authorship remain in the
renderer design-history/catalog records. These numbers do not replace those
records. A maintained source can preserve a look without reproducing every
archived pixel. Routine migration/frame/file counts not needed for a future
comparison remain available in the original handoff in Git.
