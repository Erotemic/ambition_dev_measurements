# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `f692ffd4f417` on `main` |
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

Observed span of the game's own log: **256.8s**.

## Frame time

230 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     17.2      23    43.3    16.3    24.5   658.9    658.9
     19.2       5   195.5    82.4   654.9   654.9    654.9
     20.5      32    43.0    21.5    35.8   643.4    643.4
     24.8      33    42.3    16.6   132.9   522.8    522.8
    233.4       5   245.3   251.4   335.9   335.9    335.9
     47.9       4   276.8   261.0   330.4   330.4    330.4
    251.1       5   240.0   232.3   319.1   319.1    319.1
    234.6       4   300.1   310.9   311.6   311.6    311.6
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   22.504s     660.6 ms
   20.463s     658.9 ms
   24.195s     635.2 ms
   28.290s     522.8 ms
   31.066s     261.6 ms
   28.775s     258.6 ms
   32.932s     256.7 ms
   34.296s     252.2 ms
   33.387s     251.9 ms
   30.149s     249.8 ms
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
    1       16     True  central_hub_complex -> hall_of_characters
```

Frames over 33.4 ms AFTER the last transition was logged (t=28.265s): **30**, worst 522.8 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 963 images / 385.8 MP in total; 63 were notable enough to print.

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
      2.9        4       3      1       0      1
     14.2        4       3      1       0      1
     25.9       11       9      1       6      1
     38.2       11       7      1       4      1
     50.0       11       7      1       4      1
     62.3       11       9      1       6      1
     74.2       11       7      1       4      1
     85.9       11       7      1       4      1
     97.8       11       7      1       4      1
    109.7       11       7      1       4      1
    121.2       11       7      1       4      1
    132.9       11       7      1       4      1
    144.8       11       7      1       4      1
    156.8       11       7      1       4      1
    168.8       11       7      1       4      1
    181.1       11       7      1       4      1
    193.1       11       7      1       4      1
    205.2       11       7      1       4      1
    217.1       11       7      1       4      1
    229.2       11       7      1       4      1
    241.3       11       7      1       4      1
```

Peak world-rendering cameras: **1** at t=2.9s.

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

Peak active portal capture rigs: **0** of 0 at t=2.9s.

```text
        t  rigs  active  budget
      2.9     0       0  captures<=2
     22.6     0       0  captures<=2
     43.6     0       0  captures<=2
     64.4     0       0  captures<=2
     84.9     0       0  captures<=2
    105.3     0       0  captures<=2
    125.3     0       0  captures<=2
    145.9     0       0  captures<=2
    166.6     0       0  captures<=2
    187.7     0       0  captures<=2
    208.5     0       0  captures<=2
    229.2     0       0  captures<=2
    250.0     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **6** (largest dimension 576px) at t=24.8s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1733        0        0
       end      32768        2447      538        1
      peak      32768        2447      538        1
```

Entity count rose by 30720 and then held flat at 32768 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **16464** (303 visible), text2d 35, per-view projections 12 at t=24.8s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **4129** in 36 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.082          1.816      229  render/msaa_writeback/elapsed_gpu
         0.458          0.705      229  render/upscaling/elapsed_gpu
         0.434          3.053      229  render/ui/elapsed_gpu
         0.403          1.228      215  render/main_opaque_pass_2d/elapsed_gpu
         0.020          0.088      229  render/ui/elapsed_cpu
         0.010          0.075      215  render/main_opaque_pass_2d/elapsed_cpu
         0.004          0.024      229  render/upscaling/elapsed_cpu
         0.003          0.015      229  render/msaa_writeback/elapsed_cpu
         0.001          0.017      229  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.019      229  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
    430331.563    4780140.000      229  render/ui/fragment_shader_invocations
    326234.940     332928.000      215  render/main_opaque_pass_2d/fragment_shader_invocations
       678.245        826.000      229  render/ui/vertex_shader_invocations
       338.122        412.000      229  render/ui/clipper_primitives_out
       338.122        412.000      229  render/ui/clipper_invocations
         4.000          4.000      215  render/main_opaque_pass_2d/vertex_shader_invocations
         2.000          2.000      215  render/main_opaque_pass_2d/clipper_invocations
         2.000          2.000      215  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      229  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      229  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      229  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      229  render/main_transparent_pass_2d/clipper_primitives_out
```

- CPU pass timings: **measured** (5 spans).
- GPU pass timings: **measured** (5 spans).
- Pipeline statistics: **measured** (12 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)

UNAVAILABLE — no Tracy capture:

```text
--no-tracy was passed; no per-system or per-render-pass timings were collected
```

Without it there are no per-Bevy-system or per-render-pass zone timings;
`perf` reports native symbols, which cannot be mapped back to a system.

## Which phase of the frame owned the time

Mean milliseconds per frame over 2257 frames, summing to 110.57ms:

```text
   96.29 ms   87.1%  PreUpdate
    5.54 ms    5.0%  outside
    4.20 ms    3.8%  Update
    2.80 ms    2.5%  PostUpdate
    1.35 ms    1.2%  Last
    0.15 ms    0.1%  First
    0.15 ms    0.1%  RunFixedMainLoop
    0.05 ms    0.0%  SpawnScene
    0.03 ms    0.0%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   96.29   130.72     1.36   PreUpdate
    5.54    10.36     1.87   outside
    4.20     7.48     1.78   Update
    2.80     6.42     2.29   PostUpdate
    1.35     2.05     1.52   Last
    0.15     0.32     2.07   First
    0.15     0.34     2.24   RunFixedMainLoop
    0.05     0.11     2.25   SpawnScene
    0.03     0.07     2.23   StateTransition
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
  99.6%  the game itself
   0.4%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.6%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  92.0%  game binary + its Rust/C deps
   7.2%  kernel
   0.7%  GPU driver / graphics stack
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
     4.33%  ambition_game_b  ambition_game_bin              [.] ambition_combat::targeting::select_actor_targets
     3.09%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe
     2.81%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero
     2.69%  ambition_game_b  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::map_volume
     2.58%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms
     2.01%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     1.86%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::map_volume
     1.63%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::world::SurfaceChain as ambition_platformer2d_core::layered::Spatial>::swept_bounds
     1.62%  ambition_game_b  ambition_game_bin              [.] <ambition_entity_catalog::MoveSpec>::strike_reach
     1.47%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::layered::Grid>::near
     1.41%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::from_wide_translation
     1.05%  ambition_game_b  ambition_game_bin              [.] mi_free
     1.03%  ambition_game_b  ambition_game_bin              [.] ambition_platformer2d_actor_monolith::body::actors::update::integrate_sim_bodies
     0.95%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::ledge_grab::runtime::probe_ledge_grab_in_frame
     0.90%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::layered::Grid>::near
     0.83%  ambition_game_b  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::affine::build
     0.83%  ambition_game_b  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::closest_polygons
     0.81%  ambition_game_b  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::primitive_cast
     0.77%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     0.77%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::from_wide_translation
     0.76%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells
     0.76%  ambition_game_b  ambition_game_bin              [.] mi_theap_malloc_aligned
     0.71%  ambition_game_b  ambition_game_bin              [.] ambition_platformer2d_actor_monolith::body::actors::update::tick_actor_brains
     0.70%  ambition_game_b  ambition_game_bin              [.] <alloc::vec::into_iter::IntoIter<glam::f64::dvec3::DVec3> as core::iter::traits::iterator::Iterator>::try_fold::<core::option::Option<(g
     0.68%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::admits_resolution
     0.67%  ambition_game_b  ambition_game_bin              [.] ambition_platformer2d_core::movement::update_body_with_frame_clusters
     0.66%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_shared_tangle::lifecycle::room_instance::LiveRooms>::of
     0.64%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::update_body_with_frame_clusters
     0.62%  ambition_game_b  ambition_game_bin              [.] _mi_strnicmp
     0.58%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms
     0.54%  ambition_game_b  ambition_game_bin              [.] ambition_platformer2d_core::movement::collision::hazard_contact_on_path
     0.52%  ambition_game_b  ambition_game_bin              [.] <ambition_entity_catalog::MovesetContract>::move_for_directional_verb
     0.52%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::closest_polygons
     0.51%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::admits_resolution
     0.49%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells
```

## Assets and render resources

- Decoded images: 115 → 963 (385.8 MP, 1543.2 MB of decode work).
- Images resident at end: 840.
- **Resident image BYTES at end: 1543.2 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 6 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **420 images (168.5 MP)** at 20.6s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 770) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⛔ **8 of 63 notable decodes landed during SETTLED play** (9.2 MP) — more than 3s after the last room finished loading. Each one cost a frame.

Worst offenders by megapixels:

```text
   1.6MP  at 23.189s  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   1.6MP  at 23.249s  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
   1.0MP  at 23.144s  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   1.0MP  at 23.144s  content://ambition_shared/backgrounds/parallax_layers/military_tower_sky.png
   1.0MP  at 23.214s  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
   1.0MP  at 23.225s  content://ambition_shared/backgrounds/parallax_layers/basement_far_backplate.png
   1.0MP  at 23.225s  content://ambition_shared/backgrounds/parallax_layers/basement_sky.png
   1.0MP  at 23.249s  content://ambition_shared/backgrounds/parallax_layers/basement_foreground.png
```

63 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 0
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1492344 bytes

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
| `tracy_diagnostic` | second launch: Tracy build, stderr, and diagnostic metadata | no | no |
| `perf-report-by-dso.txt` | which shared object owned the CPU | yes | yes |
| `game-stderr-stamped.txt` | the game's own log, stamped with seconds since launch | yes | yes |
| `perf.data` | the raw perf capture | yes | no |
