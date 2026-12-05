# Ignition rendering and authoring witness

The final source includes `792da3683c` and the standalone guest fix
`0074893b84`. The Linux desktop captures used Medium at 864 × 480 unless stated
otherwise. The renderer used the llvmpipe software adapter. The game reads
the same body pose for its ordinary view, portal capture and side-on view.

- The Mockingbird shows warm and cold fire at the two cuts set by its
  conductor. In the fight with three delivered blows, the killing blow was
  visible at tick 452. One overlay faded until tick 500. At tick 512 no
  ignition overlay remained. A first rig pass showed bands above the rotor
  blades. The shorter tongues kept the hull fire and reduced the bands.
- The horse changed direction and walked on the Sandbox floor. Its eight
  body snapshots matched at the same ticks with and without ignition.
  Color changed while it moved and the overlay kept the same entity.
- A Bridge Warden copy wore the published Cosmic Mary-O appearance. The
  one fire overlay used a composed robot pose, baked transformation frames,
  then the composed cosmic pose. The same project ran on its authored green
  fire without a preview or script request.
- A Bridge Warden shark copy used `Mixed`, with the shark's published
  `head` track as its generic source. The red fin and tail art remained
  visible with green fire around the head. The shipped shark showed no
  additional overlay after a high-strength cold request.
- The native reload witness published pink fire at 1.31 in place of the
  green look at 0.84. The host re-prepared the local room as usual. The
  invalid `reach = 4.0` edit named the field and `ignition.ron`. The live
  room and the pink look at 1.31 stayed until the last frame.
- A temporary stronger native request won over the Bridge Warden binding,
  then a zero request exposed the binding again. The same overlay entity
  drew all seven frames.
- In the Sandbox portal lab, a crossing body kept one ignition owner. At
  tick 66, two windows showed the same blue fire through different views
  while the near side showed the body and fire up to the cut. The carry
  family used one 262,144-byte target. The zero-byte budget used the
  shared material proxy with zero target storage.
- The rider in the introductory workshop cart stayed behind the near rail
  with its monochrome fire. The damage flash drew above the ignition on
  the Sandbox player. The Gravity Lab wall walk turned the flame with
  gravity. Split screen showed the same cold crate in both viewports.
  The side-on camera drew it with the same material and frame sample.

## Repeat selected shots

Use `target/debug/capture_scene` built with `--features game`. Set
`AMBITION_QUALITY_PROFILE=medium`. These captures use the normal camera
scale.

```bash
target/debug/capture_scene mockingbird_sky 205,325 cold.png 864x480 \
  --player-at 350,255@12 --boss-hp 0.20 --at-tick 600 --art-snapshot
target/debug/capture_scene intro_wake_room 795,245 rider.png 864x480 \
  --player-at 800,242@120 --ignition player:ambition.void_fire:1.6 --at-tick 190
target/debug/capture_scene portal_lab 420,720 two-panes.png 864x480 \
  --ignition player:cold_fire:1.4 --portal-at 20:0:328,737:-1,0:65 \
  --portal-at 20:1:552,737:1,0:65 --portal-at 21:0:392,635:-1,0:46 \
  --portal-at 21:1:286,721:1,0:46 --portal-convention reflection \
  --player-at 292,735@60:240,0 --player-holds right@60 --at-tick 66 --art-snapshot
```

## Live preview and room changes

The desktop preview selected Scout and switched warm fire to cold fire,
then raised the intent to 1.50. The **Frame / Time Control** inspector
froze simulation at tick 3574. The 175 × 217 pixel area around Scout and
the flame was identical in two held shots. One manual advance changed it
at tick 3575. Disabling the preview and resuming retired the flame.

The normal System → Video screen changed Medium to Low and back in the
same room and with the same request. The F3 panel reported a composed
sample with 18 alpha steps, a part sample with nine steps, then a composed
sample with 18 steps again. Two Sandbox resets kept the preview on Scout
as the shared player visual re-entered the room. Selecting the terracotta
pot moved the preview to its baked sprite. On travel into the basement,
the pot and its fire retired. The preview showed no active subject or
draw. On return, the new pot placement had no former preview source.

In the Bridge Warden yard, an authored cold-fire binding selected the
wood crate kind at 0.8. Two placements drew two baked overlays with
different owners. The runner still drew the same pack's green look.
The Sandbox crate loop then used warm, cold and warm requests. Each
rise used one draw. Each release reached zero draws before the next rise.

## Headless and scope checks

The app test ran the real boss threshold and death rule on each host. It
compared gameplay traces with and without the flame requests. It rewound
across ignition and retraction, then checked the restored request set.
The technique fixture checked the request on the press and release cuts
of an ordinary move. The Bridge Warden runner completed the separate
authored project.

All 35 workspace policy tests passed. The lease tests checked replacement, bounded refresh, zero retraction,
and room scope. They restored one live room while its peer retained its
source. The renderer tests checked upright and reflected gravity axes.
The pack fixture checked default intensity, defined prop names and
refusal of bad look names, targets, ranges and duplicate keys.

## Renderer cost

The Linux capture tool used llvmpipe at 864 × 480 and recorded ticks
132 through 252. Medium was active unless the case names a different
preset. The constrained runs pinned the process to two host CPUs and
gave llvmpipe two worker threads. The CPU column is the median of the
last five whole-Update process-CPU samples. The GPU column uses the
same statistic for the main transparent pass timestamps. All time
columns are milliseconds. RSS is peak process memory. Counts come from
the last capture's render world and its rig target images.

| Case | Wall p50 | Wall p95 | Update CPU | Transparent GPU | Peak RSS MiB | Fire draws | Rig pages |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| quiet | 28.45 | 35.06 | 11.31 | 5.49 | 2847 | 0 | 0 |
| crate | 28.65 | 43.78 | 14.87 | 5.32 | 2920 | 1 | 0 |
| group-off | 29.01 | 33.87 | 13.07 | 5.37 | 2904 | 0 | 0 |
| group-on | 28.84 | 33.79 | 25.68 | 7.48 | 2898 | 5 | 2 |
| boss-off | 28.82 | 37.10 | 10.40 | 4.76 | 2641 | 0 | 0 |
| boss-on | 32.97 | 42.61 | 17.88 | 7.05 | 2712 | 1 | 2 |
| boss-low | 31.29 | 39.68 | 10.74 | 3.94 | 2664 | 1 | 0 |
| hall-dry | 53.50 | 66.22 | 40.54 | 4.77 | 3465 | 0 | 6 |
| hall-lit | 51.26 | 70.24 | 47.56 | 5.38 | 3620 | 6 | 8 |
| constrained-low | 31.93 | 43.29 | 20.64 | 14.93 | 2600 | 1 | 0 |
| constrained-potato | 31.66 | 45.24 | 18.63 | 10.69 | 2520 | 1 | 0 |

The dry Hall had 443 bodies and six rig targets. The first run with six
full fire silhouettes used ten 1152 × 1152 RGBA8 targets. It added
20.25 MiB over the dry room. With the four-request limit, all six effects
drew. Four used the full sample and two used a part with nine alpha
steps. The capped Hall used eight rig targets and added 10.13 MiB.
Its Update cost rose by 7.02 ms and its transparent pass by 0.61 ms
over the dry Hall. Whole-frame variation covered the median difference.

The same live boss at full health used a 439 × 250 effect quad at Medium
room units with 18 alpha steps. Low used a 195 × 123 part quad with nine
steps and
no rig target demand from ignition. The constrained Potato run used
five steps. Dry shots had zero fire draws. The repeat test retired every
crate overlay before the next request began.

## Browser and Android

The linked WebStatic debug module exceeded wasm-bindgen's raw function
limit. Binaryen removed debug data, duplicate functions, and dead code
with `--strip-debug --duplicate-function-elimination --dce`.
Then wasm-bindgen 0.2.127 packaged the module. Chromium rendered the cold-fire
fixture at 1280 × 720 with the Low preset, WebGL 2.0 and SwiftShader.
The fixture changed the authored look in the Wasm data section and kept
the program code. It used the staged assets and had missing decoration
requests outside the fire witness.

The final arm64 debug APK passed its ZIP asset check with 41,308 entries
under `assets/`. The library in the ZIP matched the final staged library
(SHA-256 `3cbf348cffd31fbc2d274f5f13557829a98e369f5fe59d1fbf244f1b8d6619da`). The Android device list was empty. Physical-device runtime and cost
remain unverified. The constrained software runs measure lower presets
on this host.

The linked extensions used ordinary host symbols. The standalone WASM
guest built with `wasm_guest`, exported its ABI and returned its
26,011-byte descriptor when Node called `amb_prepare` and `amb_describe`.
