# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `0c4ba616483d` on `main` |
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

- Tracy diagnostic build/launch status: `137`.

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz
- logical_cpus=8
- MemTotal:       32393480 kB

## Profiling resources

| setting | value |
| --- | --- |
| build jobs | <cargo default> |
| memory scope | disabled |
| scope RAM limit (MiB) | 0 |
| collector RAM limit | 10% of system RAM |
| exporter RAM limit (MiB) | auto |

The scope covers profiler child processes. An attached game process
is outside this scope. Memory snapshots are in `memory-*.txt`.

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

Observed span of the game's own log: **100.9s**.

## Frame time

75 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     28.3      63    20.4    10.8    38.6    69.8    471.0
     27.0      51    23.8    16.2    19.9   401.0    401.0
     32.3      52    24.7    16.3    35.0    98.3    265.4
     33.5       7   141.6   111.5   222.6   222.6    222.6
     14.7       5    56.7    17.7   197.4   197.4    197.4
     34.6       9   121.3   114.8   153.8   153.8    153.8
     67.8      20    46.3    36.5    90.7   149.7    149.7
     35.6      10   108.3   108.9   137.8   137.8    137.8
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   36.763s     471.1 ms
   35.506s     401.1 ms
   41.071s     233.2 ms
   41.435s     222.6 ms
   23.188s     198.8 ms
   41.719s     193.7 ms
   41.983s     165.4 ms
   42.248s     160.8 ms
   41.212s     141.0 ms
   42.498s     139.6 ms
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
    2       54     True  hall_of_characters -> central_hub_complex
    3       92     True  central_hub_complex -> primeval_trailhead
    4       45     True  primeval_trailhead -> primeval_treetops
    5       47     True  primeval_treetops -> primeval_canopy
    6       14     True  primeval_canopy -> primeval_tyrant_hall
```

Frames over 33.4 ms AFTER the last transition was logged (t=96.251s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1248 images / 464.5 MP in total; 100 were notable enough to print.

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
     13.7        4       3      1       0      1
     16.7        4       3      1       0      1
     19.7        4       3      1       0      1
     22.8        4       3      1       0      1
     25.8        4       3      1       0      1
     29.3        6       4      1       1      1
     32.3        7       5      1       2      1
     35.6       11       9      1       6      1
     38.8       11       7      1       4      1
     41.9       11       7      1       4      1
     45.0       11       7      1       4      1
     48.2       11       5      1       2      1
     51.3       11       5      1       2      1
     54.4       11       5      1       2      1
     57.6       11       5      1       2      1
     60.7       11       7      1       4      1
     63.7       11       7      1       4      1
     66.8       11       9      1       6      1
     69.9        8       6      1       3      1
     72.9        6       4      1       1      1
     75.9        5       3      1       0      1
     78.9        7       3      1       0      1
     81.9        5       3      1       0      1
     85.0        7       3      1       0      1
     88.0        9       5      1       2      1
     91.0        7       5      1       2      1
```

Peak world-rendering cameras: **1** at t=13.7s.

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

Peak active portal capture rigs: **0** of 0 at t=13.7s.

```text
        t  rigs  active  budget
     13.7     0       0  captures<=2
     19.7     0       0  captures<=2
     25.8     0       0  captures<=2
     32.3     0       0  captures<=2
     38.8     0       0  captures<=2
     45.0     0       0  captures<=2
     51.3     0       0  captures<=2
     57.6     0       0  captures<=2
     63.7     0       0  captures<=2
     69.9     0       0  captures<=2
     75.9     0       0  captures<=2
     81.9     0       0  captures<=2
     88.0     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **6** (largest dimension 576px) at t=33.5s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1768        0        0
       end      32768        2746        2        1
      peak      32768        2746      538        1
```

Entity count rose by 30720 and then held flat at 32768 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **16463** (302 visible), text2d 35, per-view projections 12 at t=32.3s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **4199** in 37 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.369          1.882       74  render/msaa_writeback/elapsed_gpu
         0.842          3.603       75  render/ui/elapsed_gpu
         0.546          0.713       74  render/upscaling/elapsed_gpu
         0.445          0.759       61  render/main_opaque_pass_2d/elapsed_gpu
         0.020          0.046       75  render/ui/elapsed_cpu
         0.017          0.042       61  render/main_opaque_pass_2d/elapsed_cpu
         0.005          0.029       74  render/msaa_writeback/elapsed_cpu
         0.004          0.021       74  render/upscaling/elapsed_cpu
         0.002          0.003       75  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.004       75  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   1032206.773    4782172.000       75  render/ui/fragment_shader_invocations
    228129.574     332928.000       61  render/main_opaque_pass_2d/fragment_shader_invocations
       692.320       2378.000       75  render/ui/vertex_shader_invocations
       345.173       1188.000       75  render/ui/clipper_primitives_out
       345.173       1188.000       75  render/ui/clipper_invocations
         4.000          4.000       61  render/main_opaque_pass_2d/vertex_shader_invocations
         2.000          2.000       61  render/main_opaque_pass_2d/clipper_invocations
         2.000          2.000       61  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       75  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       75  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       75  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       75  render/main_transparent_pass_2d/clipper_primitives_out
```

- CPU pass timings: **measured** (5 spans).
- GPU pass timings: **measured** (5 spans).
- Pipeline statistics: **measured** (12 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)


`perf` cannot produce this: a Bevy system is not a native symbol, and a
render pass is a graph node rather than a function. Counts matter as much
as totals -- a cheap zone entered ten thousand times is a scheduling
problem, not a slow function.

## Whole session, ranked by total time

```text
  total_ms     count   mean_us    max_us  worst  zone
   89893.0         1 89893043.7 89893043.7   100%  bevy_app
   89724.9         1 89724886.0 89724886.0   100%  render thread
   87440.6       763  114601.1 23312058.0    27%  update
   62916.8       763   82459.7 2463757.4     4%  main app
   62910.8       763   82451.9 2463745.6     4%  schedule{name=Main}
   40834.5       763   53518.3 1048353.6     3%  schedule{name=PreUpdate}
   38222.9       763   50095.5 1004043.3     3%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
   37886.0      1699   22299.0  514984.5     1%  ggrs{name="HandleRequests"}
   37863.7      1699   22285.9  514972.6     1%  schedule{name="AdvanceWorld"}
   37839.0      1699   22271.3  514963.9     1%  schedule{name=AdvanceWorld}
   37739.4      1699   22212.7  514905.6     1%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
   37723.3      1699   22203.2  514895.3     1%  schedule{name=GgrsSchedule}
   24508.6       763   32121.4 22024054.6    90%  sub app{name=RenderExtractApp}
   23749.9       763   31127.0 21962719.4    92%  schedule{name=ExtractSchedule}
   12129.6       763   15897.3 1308385.2    11%  schedule{name=Update}
   11004.1      1699    6476.8   26535.0     0%  system{name="ambition_platformer2d_actor_monolith::body::actors::update::integrate_sim_bod
    9302.5    391052      23.8 2584259.8    28%  multithreaded executor
    8737.0       763   11450.8  422390.6     5%  sub app{name=RenderApp}
    8722.6       763   11431.9  420283.0     5%  schedule{name=RenderRecovery}
    8636.9       763   11319.7  418983.2     5%  system{name="bevy_render::run_render_schedule"}
    8606.0       763   11279.2  417360.6     5%  schedule{name=Render}
    5703.0         1 5703046.9 5703046.9   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
    4885.8       763    6403.4  453923.6     9%  schedule{name=PostUpdate}
    3213.7         1 3213739.6 3213739.6   100%  plugin build{plugin="ambition_content::provider::AmbitionExperiencePlugin"}
    3075.5       763    4030.8  135898.1     4%  system{name="bevy_render::renderer::render_system"}
    3072.3       763    4026.6  135892.7     4%  main_render_schedule
    2902.6       763    3804.2  134115.3     5%  schedule{name=RenderGraph}
    2780.5         2 1390266.5 2780526.2   100%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="audio/music/g
    2106.1       763    2760.3  399677.7    19%  schedule{name=Last}
    2029.9         1 2029927.8 2029927.8   100%  plugin build{plugin="ambition_content::plugin::AmbitionContentPlugin"}
    1941.6         1 1941610.7 1941610.7   100%  plugin cleanup
    1939.1         1 1939122.1 1939122.1   100%  plugin cleanup{plugin="bevy_rich_text3d::Text3dPlugin"}
    1933.0      1699    1137.7    3954.6     0%  system{name="ambition_combat::targeting::select_actor_targets"}
    1769.9         1 1769898.5 1769898.5   100%  plugin build{plugin="ambition_content::bosses::AmbitionBossContentPlugin"}
    1767.5         1 1767498.4 1767498.4   100%  plugin build{plugin="ambition_content::bosses::specials::BossSpecialContentPlugin"}
    1685.1       763    2208.5 1680272.3   100%  system{name="bevy_render::render_asset::extract_render_asset<bevy_sprite_render::mesh2d::m
    1615.0      1699     950.6    3532.2     0%  system{name="ambition_platformer2d_actor_monolith::body::perception::collect_perception_pe
    1560.5       763    2045.2   21752.0     1%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    1516.5       763    1987.6 1504571.8    99%  system{name="bevy_render::render_asset::extract_render_asset<bevy_sprite_render::mesh2d::m
    1470.6      2751     534.6   14799.3     1%  schedule{name=Core2d}
```

`worst` is the share of the zone's whole-session total spent in its single
slowest call. A zone at 90% is not a per-frame cost at all -- it is one
hitch that a total cannot distinguish from steady work. Rank those with the
steady-state table below, and find WHEN they hit in `frame_spikes.csv`.

## Steady state, ranked by recurring cost

The same zones with each one's SLOWEST call removed, so a one-time
compile/load/build cannot outrank work that recurs. `per_call_us` is what
the zone costs on an ordinary frame; multiply it by the frame count to see
what removing it would actually buy.

```text
 steady_ms  per_call_us     count    min_us  zone
   64128.6      84158.3       763   11337.2  update
   60453.0      79334.7       763    9759.6  main app
   60447.1      79326.9       763    9753.5  schedule{name=Main}
   39786.1      52212.7       763    1006.0  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 3060 frames, summing to 25.28ms:

```text
   13.50 ms   53.4%  PreUpdate
    5.34 ms   21.1%  outside
    3.33 ms   13.2%  Update
    1.92 ms    7.6%  PostUpdate
    0.52 ms    2.1%  Last
    0.36 ms    1.4%  RunFixedMainLoop
    0.20 ms    0.8%  First
    0.05 ms    0.2%  SpawnScene
    0.04 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   13.50    30.51     2.26   PreUpdate
    5.34    10.79     2.02   outside
    3.33     6.63     1.99   Update
    1.92     4.84     2.51   PostUpdate
    0.52     1.03     1.96   Last
    0.36     0.67     1.87   RunFixedMainLoop
    0.20     0.47     2.39   First
    0.05     0.10     1.89   SpawnScene
    0.04     0.09     1.97   StateTransition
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
  99.2%  the game itself
   0.8%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.2%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  90.2%  game binary + its Rust/C deps
   8.3%  kernel
   1.4%  GPU driver / graphics stack
   0.2%  audio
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
     3.40%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::layered::Grid>::near
     2.05%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::ledge_grab::runtime::probe_ledge_grab_in_frame
     1.75%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe
     1.52%  ambition_game_b  ambition_game_bin              [.] ambition_combat::targeting::select_actor_targets
     1.48%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells
     1.34%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero
     1.31%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms
     1.27%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms
     1.23%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::closest_polygons
     1.21%  Async Compute T  ambition_game_bin              [.] _mi_page_malloc_zero
     1.19%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     1.16%  ambition_game_b  [unknown]                      [.] 0000000000000000
     1.09%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::update_body_with_frame_clusters
     1.09%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::validate_volume_bounds
     1.07%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::bounds
     0.99%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run
     0.84%  IO Task Pool (0  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     0.74%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::primitive_cast
     0.71%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::from_wide_translation
     0.68%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     0.67%  Compute Task Po  [unknown]                      [.] 0000000000000000
     0.64%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::admits_resolution
     0.63%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::world::SurfaceChain as ambition_platformer2d_core::layered::Spatial>::swept_bounds
     0.63%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor
     0.59%  Async Compute T  ambition_game_bin              [.] mi_free
     0.57%  ambition_game_b  ambition_game_bin              [.] <ambition_entity_catalog::MoveSpec>::strike_reach
     0.57%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::at
     0.56%  Async Compute T  ambition_game_bin              [.] floorf
     0.56%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret
     0.55%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::validate_volume_map
     0.53%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::layered::Grid>::near
     0.52%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2
     0.52%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::collision::sweep_player_axis_clusters
     0.52%  ambition_game_b  ambition_game_bin              [.] mi_free
     0.51%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::collision::material_axis_hits
```

## Assets and render resources

- Decoded images: 121 → 1248 (464.5 MP, 1858.2 MB of decode work).
- Images resident at end: 308.
- **Resident image BYTES at end: 1858.2 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 28 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **573 images (262.9 MP)** at 29.5s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 912) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 28 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **15 of 100 notable decodes landed during SETTLED play** (17.4 MP) — more than 3s after the last room finished loading. Each one cost a frame.

Worst offenders by megapixels:

```text
   1.6MP  at 31.369s  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   1.6MP  at 31.384s  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
   1.6MP  at 70.963s  content://ambition_shared/backgrounds/parallax_layers/eclipse_near_background.png
   1.6MP  at 73.779s  content://ambition_shared/backgrounds/parallax_layers/primeval_near_background.png
   1.0MP  at 31.318s  content://ambition_shared/backgrounds/parallax_layers/military_tower_sky.png
   1.0MP  at 31.355s  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
   1.0MP  at 31.356s  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   1.0MP  at 31.384s  content://ambition_shared/backgrounds/parallax_layers/basement_sky.png
   1.0MP  at 31.384s  content://ambition_shared/backgrounds/parallax_layers/basement_far_backplate.png
   1.0MP  at 31.394s  content://ambition_shared/backgrounds/parallax_layers/basement_foreground.png
```

Textures decoded more than once:

```text
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/boss_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/creator_workshop_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_foreground.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 716192 bytes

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
| `tracy_summary.md / tracy_zones.csv` | per-Bevy-system and per-render-pass zones | yes | yes |
| `tracy_zone_windows.csv` | the same zones bucketed into time windows | yes | yes |
| `tracy.trace` | the raw Tracy trace, for the GUI | yes | no |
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
