# Breakable feel and severing

The desktop capture guest has 12 virtual CPUs, an Intel Core i9-11900K, and
the llvmpipe LLVM 20.1.2 software adapter. The visual captures use 864 × 480
pixels at the default 568 × 320 gameplay camera. The logs show the Medium
override. The dense route also ran on Low. The capture builds use the
unoptimized Dev profile. Capture frame times measure the desktop software
render and readback path. They provide no estimate for a shipping build,
Android, Web, or Steam Deck.

## Game witnesses

The files are under `target/breakable-feel/` in the Ambition checkout.
Numbered files are frames in capture order. The adjacent logs identify the
simulation ticks and the quality tier. The `.art.json` files retain body,
strike, portal, and draw data.

| Witness | Frames | Observed result |
| --- | --- | --- |
| Original heavy swipe | `baseline/pot.0000.png` through `pot.0011.png` | The swipe breaks the first two pots and the shelf bell. The visible pieces reach the floor quickly. |
| Wheat and grass | `draft/wheat.*.png`, `draft/cut-wheat.*.png` | The first run uses the forward smash and loses the plants without cut pieces. The second run marks the forward smash as a blade strike. Seed heads fall independently and the stems stay rooted. The final vegetation profile reduces gravity and adds drag. |
| Wild grass, fern, rye, sedge | `verified/fern-cut.*.png`, `final/rye_sedge.*.png` | Native swings cut the clusters in the room. The cut stalks retain their shape. The fern cut stays within the drawn leaves when the accepted volume extends above them. |
| Sign | `final/sign_low.*.png`, `final/sign_post_ramp.*.png`, `final/sign_post_east.*.png`, `final/sign_high.*.png`, `final/hobford.*.png` | Post strikes at two heights and from opposite sides leave the lower post. They drop the board with the CIDER lettering intact. A strike through the board leaves the part connected to the post. The street sign belongs to the Plough in Hobford. |
| Blunt strike and miss | `motion/noncut.*.png`, `dense-fixed/clear-whiff.*.png` | The rocket strike fractures the wood without a stump. The swing toward the west wall admits zero debris. |
| Long bones | `final/bone.*.png` | The scaled Barrows heap separates into complete bones at its shelf. The capture rolls the camera 12 degrees. The source-chart test applies rotation, reflection, and nonuniform scale to the source itself. |
| Normal and downward blade hits | `verified/normal-slash.*.png`, `verified/down.*.png` | An ordinary blade rise and the airborne down attack use their native one-damage shapes. The heavy swipe uses the four-damage forward smash. |
| Loaded platform | `final/collapse.*.png` | Dust appears on the shelf before collapse. A new hold on the existing stand timer triggers the warning. The platform breaks at the original threshold. |
| Progressive damage | `cracks/west.*.png`, `cracks/east.*.png`, `verified/crack-rewind.*.art.json` | A single hit from either side creates a crack overlay on the two-hit stone coffer. The last forced-rollback capture retains an overlay after 70 state loads. |
| Two seats and the card | `motion/split.*.png` | Two room views and the 3D card show the same cut wheat, clippings and glass shards. |
| Portal-carried blade | `motion/portal.*.png` | The strike data contains the admitted carried piece on path `[0]`. The grass beyond the source swipe range changes state. |
| Sign reset | `verified/sign-reset.*.art.json` | The intact sign hides at tick 36. A player death rebuilds the room. At tick 144 the new live room contains the whole sign and the old room's root is gone. |
| Upward gravity | `gravity/cut-up.*.png` | The capture uses a temporary native GravityZone at [434, 72] with size [112, 152]. The actor stays outside the zone. The cut grass and adjacent stone fragments rise after the hit. |
| Forced rewind | `cracks/rewind.*.art.json` | The game snapshot at tick 86 records 79 loads with check distance 6. |

The original pottery layout put several new samples over existing ones. The
revised row uses six existing samples and four added pots. Its stone and
crystal samples have a separate shelf. The raised sign stands above a clear
ramp. The dense route moved from x = 36 to x = 309 in four waves. Each wave
uses a real forward smash.

| Profile | Sources per wave | Pieces per wave | Retired for the final wave | Living cap |
| --- | --- | --- | ---: | ---: |
| Medium | 4 / 3 / 5 / 3 | 24 / 16 / 23 / 3 | 3 | 63 |
| Low | 4 / 3 / 5 / 3 | 16 / 12 / 14 / 3 | 3 | 42 |

The counts are from `dense-fixed/row-medium.log` and
`dense-fixed/row-low.log`. The sources include shelf clutter hit by the same
swipes. The last three sources each get a piece while the renderer retires
three resting pieces. `row-medium.0018.png` shows the cleared pot row.

## Frame timing and residency

The consecutive runs in `perf-baseline-quiet-host/` and
`perf-after-quiet-host/` each sample 170 frames from simulation tick 25
through tick 195. The actor stands at [151, 200] in both runs. The strike
case holds right and attack at tick 35 and releases both at tick 37. It
breaks two pots and the shelf bell. All times use the `capture_scene
--measure-from 25 --at-tick 195` clock.

| Run | p50 (ms) | p95 (ms) | p99 (ms) |
| --- | ---: | ---: | ---: |
| Baseline, quiet | 28.0 | 40.4 | 53.1 |
| Baseline, strike | 29.3 | 41.3 | 52.1 |
| Current, quiet | 34.5 | 49.0 | 56.3 |
| Current, strike | 34.5 | 45.7 | 56.2 |

The changed build records the extra debris counters. The quiet-run change
is larger than the difference between the two current runs. These Dev
captures include the room, rendering, and capture work. An optimized
comparison is still open.

The current strike admits 18 draws, 18 meshes, and 18 materials. They
sample three source pages. The run reaches 22 particle accents and four
simultaneous one-shot voices. The playback reader accepts six cues over
the run. At tick 195, all 18 pieces rest and no piece uses Avian. The
quiet run carries no fracture entities or fracture draws. Its whole-scene
asset counts stay at 299 images, 26 meshes, and 9 materials. The strike run
ends at 300 images, 44 meshes, and 27 materials. The cleanup capture at tick
380 is back to 26 meshes and 9 materials, with zero fracture draws. Its 300
images include one image loaded during the run.

The Potato run in `verified/potato-plant.log` admits six moving source
pieces across four bursts. It draws eight cut meshes over four source
pages, including the rooted remnants. Four short accents end by tick 59.

## Audio

The published bank has 890 entries and the asset coverage check passed.
`cue-audition.wav` contains rendered material attacks, the corresponding
landing cues, the leaf cut, the masonry warning, and a mix of overlapping
cues. The mixed sample peaks at −9.1 dBFS. The individual glass, ceramic and
wood landing cues have spectral centroids of approximately 2,765 Hz, 952 Hz
and 320 Hz. The game's native Kira output is in
`audio/device.wav`. That ALSA capture contains 501,760 stereo frames at
48 kHz. Its peak is 0.349 full scale and its RMS is 0.0252 full scale.
`audio/device-excerpt.wav` contains the impact and collapse portion.
The audio-input tool returned “audio content omitted because you do not
support audio input” for both the cue audition and the game recording.
The listening witness remains open.

## Source and initial checks

- Baseline plan checkout `7ab73107f5` and the existing December 3 capture
  binary. Shared portal geometry in `940b0d2a0f` and `44d01f0689`.
- Implementation `6040784349`. Sprite source `59c73ae9`, SFX source
  `7a4bb65`, map sources `54c7017` and `9aae46d`. The botanical source
  `32f98324` adds named root points. `e156e6fcd3` uses those points and
  lets an unsupported bone tip lower before the piece sleeps.
- `cargo test -p ambition_sprite_fx -p ambition_portal2d_presentation --lib`
  passed 103 portal and 19 sprite tests. A later run also passed the new
  authored crop test for 20 sprite tests. One GPU-only sprite test was
  ignored on both runs.
- Capture instrumentation and the device-audio option are in `f76eb907e7`.
- The visible-source bounds for cuts are in `d8b46a2ce9`.
  This source uses map pin `9aae46d0`, sprite pin `32f98324`, and SFX
  pin `7a4bb654`.
- `cargo build -p ambition_app_tools --features game --bin capture_scene`
  passed and ran the product captures. The runtime selected swept debris
  unless an explicit rigid preview requested Avian.
- The final eight art products passed
  `check_quality_variants_are_fresh.py`, with no conversion defects or
  missing conversion evidence. All seven tests in `tests/test_severable_art.py`
  passed. The LDtk semantic comparison found two new Hobford placements.
  The geometry and other rooms have the same authored values.
- `python3 scripts/checks/check_absence_contracts.py --check` reported 53
  contracts hold after an update to the isolated minimal fixture lockfile.
- `cargo test -p ambition_render -p ambition_breakables -p ambition_platformer2d_physics_debris -p ambition_vfx --features ambition_platformer2d_physics_debris/physics_debris --lib`
  passed 553 renderer, 9 breakable, 15 debris, and 5 VFX tests. Two
  renderer cases were ignored. The debris tests include rotated gravity,
  moving slope lane selection, support removal, the long-piece rest
  check, and the optional rigid adapter's admission and fallback.
  The renderer suite also keeps 12 live pieces when the visual profile
  changes to Potato, then removes them when the debris setting goes off.
- `cargo check -p ambition_app` passed.
- `cargo check -p ambition_app --no-default-features --features rl_sim`
  passed for the headless app. The existing unused imports and methods
  reported by this feature combination did not stop the build.
- `cargo test -p ambition_workspace_policy --test policy` passed all 35
  cases.
- `cargo test -p ambition_platformer2d_actor --lib player_slash_shatters_a_breakable`
  passed the native slash witness.
- `cargo test -p ambition_app --features rl_sim,physics_debris,card_view --test app_it -- breakable`
  passed 11 tests. One elemental-mine developer check was ignored. The
  passing cases include the combat and breakable forced-rollback oracle,
  separate live rooms, room replay, and native return behavior.
- The same `app_it` target passed all four `effect_quarantine` cases and
  all four `scripted_contact_consumption` cases. These include the
  exactly-once effect check and the paid-consumption replay and save check.
