# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `dc289d119bed` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `<none>` |
| executable | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app` / `ambition_game_bin` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.98.0 (88d9e12ae 2026-08-18)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin ` |
| host | `calculex` |
| kernel | `Linux calculex 5.15.0-202-generic #212-Ubuntu SMP Thu Oct 15 16:49:38 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `ambition-autoplay` |

**Tracy-first paired capture.** The primary frame, census, and native
`perf` reports come from a separate build **without Tracy**. The
`tracy_diagnostic/` directory is the first launch built with the `profile`
feature for per-system zone analysis. Do not combine their absolute
frame-time or CPU percentages as if they were the same run.
No native recorder remains active during Tracy shutdown/export.
If the primary pass lacks GPU/render diagnostics, inspect the Tracy
pass at `tracy_diagnostic/render_diagnostics.csv`.

- Tracy diagnostic build/launch status: `139`.

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz
- logical_cpus=8
- MemTotal:       32393480 kB

## Frame pacing

| observed frame cap | observed present mode |
| --- | --- |
| `Off` | `Immediate` |

VSync and frame cap were off in all sampled rows.

## Renderer

```text
AdapterInfo { name: "Intel(R) HD Graphics 630 (KBL GT2)", vendor: 32902, device: 22811, device_type: IntegratedGpu, device_pci_bus_id: "0000:00:02.0", driver: "Intel open-source Mesa driver", driver_info: "Mesa 23.2.1-1ubuntu3.1~22.04.4", backend: Vulkan, subgroup_min_size: 8, subgroup_max_size: 32, transient_saves_memory: false }
```

Hardware rendering was available and used.

## Session

Observed span of the game's own log: **300.7s**.

## Frame time

277 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     13.8      23   155.9    16.9    40.1  3197.2   3197.2
     22.4      35    37.8    16.8    68.8   622.7    622.7
     27.5      18    67.5    17.4   216.1   608.5    608.5
     21.2      44    29.5    16.1    20.9   601.6    601.6
     15.8      60    25.6    16.3    18.6    19.3    574.8
    116.0       4   291.4   300.2   349.4   349.4    349.4
    129.3       8    98.2    56.1   324.3   324.3    324.3
    189.8       5   262.8   248.7   319.1   319.1    319.1
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   17.273s    3165.4 ms
   25.892s     622.6 ms
   30.940s     608.7 ms
   24.612s     601.6 ms
   19.791s     550.0 ms
   27.857s     272.1 ms
   31.400s     251.5 ms
   31.815s     246.5 ms
   33.061s     245.9 ms
   32.228s     245.6 ms
```

Full list: `frame_spikes.csv`.

## Room reveal

Placeholder rectangles drawn (an actor resolved no sprite), counted over the whole run. The hall reveal fired one hundred and eleven of these on 2026-09-01 and they were the campaign's main evidence:

```text
  never materialized      0   nothing decoded its sheet
  retired                 0   decoded, then dropped by a quality change — a re-realization owed, not art nobody asked for
  undeclared              0   no loaded content declares the name (typo, or art not published)
  total                   0
```

Room transitions, and how long the cover held for art:

```text
  seq  wait_ms  covered  move
    1       17     True  central_hub_complex -> hall_of_characters
    2      139     True  hall_of_characters -> central_hub_complex
    3      114     True  central_hub_complex -> primeval_trailhead
    4       80     True  primeval_trailhead -> primeval_treetops
    5       57     True  primeval_treetops -> primeval_canopy
    6       18     True  primeval_canopy -> primeval_tyrant_hall
    7       24     True  primeval_tyrant_hall -> primeval_canopy
    8       52     True  primeval_canopy -> primeval_treetops
    9       89     True  primeval_treetops -> primeval_trailhead
   10       14     True  primeval_trailhead -> central_hub_complex
   11      535     True  central_hub_complex -> hall_of_characters
   12      246     True  hall_of_characters -> central_hub_complex
   13      119     True  central_hub_complex -> primeval_trailhead
   14       50     True  primeval_trailhead -> primeval_treetops
   15       73     True  primeval_treetops -> primeval_canopy
   16       16     True  primeval_canopy -> primeval_tyrant_hall
   17       20     True  primeval_tyrant_hall -> primeval_canopy
   18       78     True  primeval_canopy -> primeval_treetops
   19      100     True  primeval_treetops -> primeval_trailhead
   20       20     True  primeval_trailhead -> central_hub_complex
   21      938     True  central_hub_complex -> hall_of_characters
   22      242     True  hall_of_characters -> central_hub_complex
   23       93     True  central_hub_complex -> primeval_trailhead
   24       50     True  primeval_trailhead -> primeval_treetops
   25       64     True  primeval_treetops -> primeval_canopy
   26       19     True  primeval_canopy -> primeval_tyrant_hall
   27       25     True  primeval_tyrant_hall -> primeval_canopy
   28       49     True  primeval_canopy -> primeval_treetops
   29       50     True  primeval_treetops -> primeval_trailhead
   30       18     True  primeval_trailhead -> central_hub_complex
   31     1079     True  central_hub_complex -> hall_of_characters
   32      179     True  hall_of_characters -> central_hub_complex
   33       98     True  central_hub_complex -> primeval_trailhead
   34       79     True  primeval_trailhead -> primeval_treetops
   35       53     True  primeval_treetops -> primeval_canopy
   36       15     True  primeval_canopy -> primeval_tyrant_hall
   37       21     True  primeval_tyrant_hall -> primeval_canopy
   38       74     True  primeval_canopy -> primeval_treetops
   39       78     True  primeval_treetops -> primeval_trailhead
   40       17     True  primeval_trailhead -> central_hub_complex
```

Frames over 33.4 ms AFTER the last transition was logged (t=296.183s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 4383 images / 1519.5 MP in total; 364 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 5 image(s), 24.4 MP
  unknown                  2    17.7 MP
  vanity-card              1     3.0 MP
  boss-sheet               1     2.5 MP
  fx-sheet                 1     1.2 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      4.0        4       3      1       0      1
     19.8        4       3      1       0      1
     34.3       11       7      1       4      1
     48.6       11       7      1       4      1
     62.7       11       7      1       4      1
     75.9        7       3      1       0      1
     89.0        7       3      1       0      1
    102.1        7       5      1       2      1
    116.0       11       9      1       6      1
    130.3        6       4      1       1      1
    143.4        7       3      1       0      1
    156.5        7       3      1       0      1
    169.7        6       4      1       1      1
    183.9       11       7      1       4      1
    197.9        7       5      1       2      1
    211.0        7       3      1       0      1
    224.1        7       5      1       2      1
    238.1       11       9      1       6      1
    252.2        6       4      1       1      1
    265.4        7       3      1       0      1
    278.5        5       3      1       0      1
    291.6        5       3      1       0      1
```

Peak world-rendering cameras: **1** at t=4.0s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Main Camera
       offscreen  rigged impostor camera, rigged impostor unpremultiply camera, room front field camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=4.0s.

```text
        t  rigs  active  budget
      4.0     0       0  captures<=2
     30.8     0       0  captures<=2
     56.2     0       0  captures<=2
     79.9     0       0  captures<=2
    103.1     0       0  captures<=2
    128.3     0       0  captures<=2
    151.5     0       0  captures<=2
    175.1     0       0  captures<=2
    199.9     0       0  captures<=2
    223.1     0       0  captures<=2
    247.9     0       0  captures<=2
    271.4     0       0  captures<=2
    294.7     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **6** (largest dimension 576px) at t=27.5s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1736        0        0
       end      32768        2718       18        1
      peak      32768        2718      538        1
```

Entity count rose by 30720 and then held flat at 32768 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **16466** (305 visible), text2d 35, per-view projections 12 at t=111.4s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **4151** in 37 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.115          2.147      276  render/msaa_writeback/elapsed_gpu
         0.544          5.312      276  render/ui/elapsed_gpu
         0.481          0.754      276  render/upscaling/elapsed_gpu
         0.237          1.228      262  render/main_opaque_pass_2d/elapsed_gpu
         0.026          0.092      276  render/ui/elapsed_cpu
         0.022          0.062      262  render/main_opaque_pass_2d/elapsed_cpu
         0.006          0.056      276  render/msaa_writeback/elapsed_cpu
         0.005          0.026      276  render/upscaling/elapsed_cpu
         0.002          0.013      276  render/main_transparent_pass_2d/elapsed_cpu
         0.001          0.003      276  render/main_transparent_pass_2d/elapsed_gpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
    630806.406    4781904.000      276  render/ui/fragment_shader_invocations
    163069.802     332928.000      262  render/main_opaque_pass_2d/fragment_shader_invocations
       723.696       2358.000      276  render/ui/vertex_shader_invocations
       360.848       1178.000      276  render/ui/clipper_primitives_out
       360.848       1178.000      276  render/ui/clipper_invocations
         4.000          4.000      262  render/main_opaque_pass_2d/vertex_shader_invocations
         2.000          2.000      262  render/main_opaque_pass_2d/clipper_invocations
         2.000          2.000      262  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      276  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      276  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      276  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      276  render/main_transparent_pass_2d/clipper_primitives_out
```

- CPU pass timings: **measured** (5 spans).
- GPU pass timings: **measured** (5 spans).
- Pipeline statistics: **measured** (12 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)

UNAVAILABLE — no Tracy capture:

```text
tracy-capture produced no trace (no trace; tracy-capture said: Connecting to 127.0.0.1:8086...)
```

Without it there are no per-Bevy-system or per-render-pass zone timings;
`perf` reports native symbols, which cannot be mapped back to a system.

## Which phase of the frame owned the time

Mean milliseconds per frame over 10875 frames, summing to 26.83ms:

```text
   13.18 ms   49.1%  PreUpdate
    6.17 ms   23.0%  outside
    3.53 ms   13.2%  Update
    2.12 ms    7.9%  PostUpdate
    0.99 ms    3.7%  Last
    0.54 ms    2.0%  RunFixedMainLoop
    0.20 ms    0.7%  First
    0.06 ms    0.2%  SpawnScene
    0.04 ms    0.1%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   13.18    33.86     2.57   PreUpdate
    6.17    10.00     1.62   outside
    3.53     7.34     2.08   Update
    2.12     4.62     2.18   PostUpdate
    0.99     1.10     1.11   Last
    0.54     1.29     2.40   RunFixedMainLoop
    0.20     0.40     2.00   First
    0.06     0.11     1.81   SpawnScene
    0.04     0.07     1.90   StateTransition
```

⛔⛔ **THIS SPLIT IS NOT CPU WORK.** The game emitted `untrustworthy=render_blocking` for this run: the census attributes wall time between markers, so time spent BLOCKED on the GPU lands in whichever phase brackets it. A phase at 30% here may be waiting, not working, and nothing in the numbers distinguishes the two.

Use it for the frame TOTAL and for comparing one run against another taken the same way. To attribute CPU cost to a phase, take a run with no rendering — or get per-system zones, which need Tracy to actually connect.
```text
```

From `[census] phases`, which needs no profiler and works on every
platform that can write to stderr. `outside` is the gap between the end
of `Last` and the next `First`: present/vsync wait when windowed, the
runner loop when headless. A phase with no mark of its own is charged to
the phase before it, so these are frame shares rather than schedule
totals. Full series: `schedule_phases.csv`.

## Observer effect (what the profiler itself cost)

```text
  99.3%  the game itself
   0.8%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.3%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  88.8%  game binary + its Rust/C deps
   9.7%  kernel
   1.4%  GPU driver / graphics stack
   0.1%  audio
```

From `perf-report-by-dso.txt`, SELF time (`--no-children`), so the rows
partition the capture. If the top bucket is not the game binary, ranking
game symbols is ranking the wrong machine layer.

If present, active-match native reports exclude startup and results
screen time; see `match-window.json` for the selected interval.

This split is by SHARED OBJECT, not by thread: statically linked
profiler, allocator, and runtime code all report as the game binary.
Read it together with the observer-effect section above.

Top native symbols:

```text
     2.45%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::ledge_grab::runtime::probe_ledge_grab_in_frame
     2.13%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::layered::Grid>::near
     1.97%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     1.67%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::integration::integrate_velocity_clusters
     1.54%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells
     1.43%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe
     1.27%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms
     1.21%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::closest_polygons
     1.21%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero
     1.19%  ambition_game_b  ambition_game_bin              [.] ambition_combat::targeting::select_actor_targets
     1.19%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms
     1.16%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::validate_volume_bounds
     1.12%  Async Compute T  ambition_game_bin              [.] <alloc::vec::into_iter::IntoIter<glam::f64::dvec3::DVec3> as core::iter::traits::iterator::Iterator>::try_fold::<core::option::Option<(g
     1.05%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::collision::hazard_contact_on_path
     1.05%  Async Compute T  ambition_game_bin              [.] _mi_page_malloc_zero
     0.97%  IO Task Pool (0  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     0.96%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     0.95%  ambition_game_b  [unknown]                      [.] 0000000000000000
     0.94%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::kernel::apply_world_hazard_gate
     0.84%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run
     0.83%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::kernel::step_world_motion
     0.80%  Compute Task Po  [unknown]                      [.] 0000000000000000
     0.77%  Async Compute T  ambition_game_bin              [.] mi_free
     0.72%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::from_wide_translation
     0.71%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::primitive_cast
     0.69%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::collision::material_axis_hits
     0.67%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret
     0.66%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::admits_resolution
     0.56%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     0.55%  Async Compute T  ambition_game_bin              [.] floorf
     0.55%  Async Compute T  ambition_game_bin              [.] <alloc::vec::Vec<glam::f64::dvec3::DVec3> as alloc::vec::spec_from_iter_nested::SpecFromIterNested<glam::f64::dvec3::DVec3, core::iter::
     0.53%  Async Compute T  ambition_game_bin              [.] mi_theap_malloc_aligned
     0.53%  ambition_game_b  ambition_game_bin              [.] mi_free
     0.51%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::validate_volume_map
     0.51%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::at
```

## Assets and render resources

- Decoded images: 120 → 4676 (1620.2 MP, 6480.8 MB of decode work).
- Images resident at end: 659.
- **Resident image BYTES at end: 6078.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 166 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **733 images (337.2 MP)** at 25.2s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 700) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 190 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **78 of 364 notable decodes landed during SETTLED play** (238.3 MP) — more than 3s after the last room finished loading. Each one cost a frame.

Worst offenders by megapixels:

```text
  16.3MP  at 110.458s  content://ambition_shared/__art/bundles/e08158b5fb662d763cf69e1ccb144c9dbb69a997c69f24e899319df5394515e9/runtime/full/sprites/gnu_ton_scholar_fighter_spritesheet.png
  16.3MP  at 171.250s  content://ambition_shared/__art/bundles/e08158b5fb662d763cf69e1ccb144c9dbb69a997c69f24e899319df5394515e9/runtime/full/sprites/gnu_ton_scholar_fighter_spritesheet.png
  15.5MP  at 110.480s  content://ambition_shared/__art/bundles/1e268dd77c85dbb473c7908e599c8ab6b15ff6577c75d862f3a086814aca696d/runtime/full/sprites/wolfenstein_parts.png
  15.5MP  at 170.978s  content://ambition_shared/__art/bundles/1e268dd77c85dbb473c7908e599c8ab6b15ff6577c75d862f3a086814aca696d/runtime/full/sprites/wolfenstein_parts.png
  15.5MP  at 231.872s  content://ambition_shared/__art/bundles/1e268dd77c85dbb473c7908e599c8ab6b15ff6577c75d862f3a086814aca696d/runtime/full/sprites/wolfenstein_parts.png
   8.6MP  at 110.582s  content://ambition_shared/__art/bundles/0b7fb3d19edca7acaf7deccfb69a979787912c59f6ac19877f985b6d0c159faa/runtime/full/sprites/perfect_cellular_automaton_parts.png
   8.6MP  at 171.301s  content://ambition_shared/__art/bundles/0b7fb3d19edca7acaf7deccfb69a979787912c59f6ac19877f985b6d0c159faa/runtime/full/sprites/perfect_cellular_automaton_parts.png
   8.6MP  at 232.450s  content://ambition_shared/__art/bundles/0b7fb3d19edca7acaf7deccfb69a979787912c59f6ac19877f985b6d0c159faa/runtime/full/sprites/perfect_cellular_automaton_parts.png
   7.0MP  at 110.184s  content://ambition_shared/__art/bundles/09b10bb4d2ee35491a309e1e9ffbedde05f12e8dbd39699471793b93248bdb0d/runtime/full/sprites/flying_spaghetti_monster_boss_parts.png
   7.0MP  at 170.482s  content://ambition_shared/__art/bundles/09b10bb4d2ee35491a309e1e9ffbedde05f12e8dbd39699471793b93248bdb0d/runtime/full/sprites/flying_spaghetti_monster_boss_parts.png
```

Textures decoded more than once:

```text
   9x  content://ambition_shared/backgrounds/parallax_layers/boss_sky.png
   9x  content://ambition_shared/backgrounds/parallax_layers/boss_far_backplate.png
   9x  content://ambition_shared/backgrounds/parallax_layers/boss_near_background.png
   9x  content://ambition_shared/backgrounds/parallax_layers/boss_foreground.png
   9x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_sky.png
   9x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_far_backplate.png
   9x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_near_background.png
   9x  content://ambition_shared/backgrounds/parallax_layers/basement_far_backplate.png
   9x  content://ambition_shared/backgrounds/parallax_layers/basement_sky.png
   9x  content://ambition_shared/backgrounds/parallax_layers/basement_foreground.png
   9x  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
   8x  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
   8x  content://ambition_shared/backgrounds/parallax_layers/military_tower_sky.png
   8x  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   8x  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   8x  content://ambition_shared/backgrounds/parallax_layers/alarm_sky.png
   8x  content://ambition_shared/backgrounds/parallax_layers/alarm_foreground.png
   8x  content://ambition_shared/backgrounds/parallax_layers/alarm_far_backplate.png
   8x  content://ambition_shared/backgrounds/parallax_layers/alarm_near_background.png
   8x  content://ambition_shared/backgrounds/parallax_layers/lab_sky.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 2643436 bytes

## Files in the local capture directory and shareable archive

Raw `perf.data` and `tracy.trace` are retained in the local capture
directory but omitted from the default shareable archive. Use
`--include-raw-data` to include them in the archive.

| file | contents | local | archived |
| --- | --- | --- | --- |
| `summary.md` | this file | yes | yes |
| `metadata.txt / metadata.json` | build, commit, host, and capture settings | yes | yes |
| `host-environment.txt` | CPU, GPU, DRM nodes, Vulkan ICDs, graphics env overrides | yes | yes |
| `timeline.md` | per-window perf symbols labelled with the game's own log markers | yes | yes |
| `frame_times.csv` | per-census-window frame-time percentiles | yes | yes |
| `frame_spikes.csv` | every frame over 33.4ms, with its wall-clock second | yes | yes |
| `frame_windows.csv` | the always-on 5s frame census | yes | yes |
| `camera_views.csv` | one row per camera per sample: role, target, size, layers | yes | yes |
| `view_totals.csv` | camera/active/world-rendering/offscreen counts per sample | yes | yes |
| `runtime_census.csv` | entity, archetype, component, body, and player counts | yes | yes |
| `draw_census.csv` | sprite/text/projection population and visibility | yes | yes |
| `render_target_census.csv` | offscreen image targets and their bytes | yes | yes |
| `render_diagnostics.csv` | Bevy per-pass CPU/GPU times and pipeline statistics | yes | yes |
| `portal_activity.csv` | portal capture rigs and the budget bounding them | yes | yes |
| `asset_activity.csv` | cumulative decode work and resident images | yes | yes |
| `image_decodes.csv` | every notable texture decode, with its path | yes | yes |
| `image_arrivals.csv` | images reaching Assets<Image> per census window | yes | yes |
| `world_events.csv` | room loads and session starts/ends, with game time | yes | yes |
| `schedule_census.csv` | registered system counts per sample | yes | yes |
| `schedule_phases.csv` | per-frame milliseconds in each main-schedule phase | yes | yes |
| `tracy_summary.md / tracy_zones.csv` | per-Bevy-system and per-render-pass zones | no | no |
| `tracy_zone_windows.csv` | the same zones bucketed into time windows | no | no |
| `tracy.trace` | the raw Tracy trace, for the GUI | no | no |
| `alloc_by_span.csv` | perf_probe: allocations per Bevy system / tracing span | no | no |
| `churn_by_site.csv` | perf_probe: spawns, despawns, inserts, removes per source line | no | no |
| `changes_by_site.csv` | perf_probe: component and resource values marked changed, per source line | no | no |
| `perf_windows/` | one flat perf report per time slice | yes | yes |
| `perf_report.txt` | whole-run flat perf report | yes | yes |
| `perf-report-active.txt` | native symbols restricted to the live-match interval | no | no |
| `perf-report-active-by-dso.txt` | live-match-only shared-object CPU proportions | no | no |
| `perf-report-active-by-thread.txt` | live-match-only thread CPU proportions | no | no |
| `match-window.json` | primary pass live-start/end markers and native filter bounds | no | no |
| `tracy_diagnostic` | second launch: Tracy build, stderr, and diagnostic metadata | yes | yes |
| `perf-report-by-dso.txt` | which shared object owned the CPU | yes | yes |
| `game-stderr-stamped.txt` | the game's own log, stamped with seconds since launch | yes | yes |
| `perf.data` | the raw perf capture | yes | no |
