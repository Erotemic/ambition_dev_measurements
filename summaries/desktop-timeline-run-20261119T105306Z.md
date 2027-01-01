# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `53e4f694dc07` on `main` |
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

Observed span of the game's own log: **100.8s**.

## Frame time

86 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     14.0      58   105.5    14.0    16.5    18.6   5325.7
     22.5      66    19.3    10.6    37.0    51.0    484.7
     21.2      48    24.2    16.0    18.4   423.6    423.6
     27.7      15    81.9    40.2   209.3   287.7    287.7
      3.8       5    59.0    31.0   184.4   184.4    184.4
     28.8      10   110.4   105.5   160.2   160.2    160.2
     64.0      41    23.7    17.1    48.2   159.7    159.7
     50.4       9   111.8    94.1   153.4   153.4    153.4
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   17.210s    5320.8 ms
   25.673s     484.8 ms
   24.422s     423.6 ms
   30.286s     287.7 ms
   30.609s     209.3 ms
   30.885s     192.3 ms
    7.006s     185.7 ms
   31.139s     170.2 ms
   27.056s     142.4 ms
   31.372s     137.8 ms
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
    2       80     True  hall_of_characters -> central_hub_complex
    3       94     True  central_hub_complex -> primeval_trailhead
    4       48     True  primeval_trailhead -> primeval_treetops
    5       46     True  primeval_treetops -> primeval_canopy
    6       15     True  primeval_canopy -> primeval_tyrant_hall
    7       14     True  primeval_tyrant_hall -> primeval_canopy
    8       45     True  primeval_canopy -> primeval_treetops
```

Frames over 33.4 ms AFTER the last transition was logged (t=99.677s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1263 images / 467.6 MP in total; 100 were notable enough to print.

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
      2.8        4       3      1       0      1
      6.8        4       3      1       0      1
     16.0        4       3      1       0      1
     20.0        4       3      1       0      1
     24.5        6       4      1       1      1
     28.8       11       9      1       6      1
     32.9       11       5      1       2      1
     37.0       11       5      1       2      1
     41.1       11       7      1       4      1
     45.2       11       7      1       4      1
     49.4       11       7      1       4      1
     53.6       11       7      1       4      1
     57.7       11       7      1       4      1
     61.9       11       7      1       4      1
     66.0        8       6      1       3      1
     70.1        7       3      1       0      1
     74.1        7       5      1       2      1
     78.1        7       3      1       0      1
     82.2        7       3      1       0      1
     86.2        7       5      1       2      1
     90.3        5       3      1       0      1
     94.3        7       3      1       0      1
```

Peak world-rendering cameras: **1** at t=2.8s.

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

Peak active portal capture rigs: **0** of 0 at t=2.8s.

```text
        t  rigs  active  budget
      2.8     0       0  captures<=2
     15.0     0       0  captures<=2
     22.5     0       0  captures<=2
     29.8     0       0  captures<=2
     37.0     0       0  captures<=2
     44.2     0       0  captures<=2
     51.5     0       0  captures<=2
     58.7     0       0  captures<=2
     66.0     0       0  captures<=2
     73.1     0       0  captures<=2
     80.2     0       0  captures<=2
     87.2     0       0  captures<=2
     94.3     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **6** (largest dimension 576px) at t=27.7s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1751        0        0
       end      32768        2732       13        1
      peak      32768        2732      538        1
```

Entity count rose by 30720 and then held flat at 32768 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **16461** (354 visible), text2d 110, per-view projections 27 at t=51.5s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **4192** in 37 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.328          2.073       85  render/msaa_writeback/elapsed_gpu
         0.859          3.515       86  render/ui/elapsed_gpu
         0.547          0.815       85  render/upscaling/elapsed_gpu
         0.400          0.889       72  render/main_opaque_pass_2d/elapsed_gpu
         0.020          0.058       86  render/ui/elapsed_cpu
         0.015          0.041       72  render/main_opaque_pass_2d/elapsed_cpu
         0.004          0.023       85  render/msaa_writeback/elapsed_cpu
         0.003          0.012       85  render/upscaling/elapsed_cpu
         0.002          0.003       86  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.005       86  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
    942625.674    4782172.000       86  render/ui/fragment_shader_invocations
    209340.889     332928.000       72  render/main_opaque_pass_2d/fragment_shader_invocations
       693.419       2462.000       86  render/ui/vertex_shader_invocations
       345.721       1230.000       86  render/ui/clipper_primitives_out
       345.721       1230.000       86  render/ui/clipper_invocations
         4.000          4.000       72  render/main_opaque_pass_2d/vertex_shader_invocations
         2.000          2.000       72  render/main_opaque_pass_2d/clipper_invocations
         2.000          2.000       72  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       86  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       86  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       86  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       86  render/main_transparent_pass_2d/clipper_primitives_out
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
   84807.0         1 84806986.7 84806986.7   100%  bevy_app
   84721.2         1 84721204.9 84721204.9   100%  render thread
   81542.7      1118   72936.2 1487678.6     2%  update
   78973.6      1118   70638.3 1396964.0     2%  main app
   78963.9      1118   70629.6 1396954.0     2%  schedule{name=Main}
   58305.1      1118   52151.2  687502.0     1%  schedule{name=PreUpdate}
   55896.5      1118   49996.9  659558.7     1%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
   55505.4      2954   18789.9  360119.3     1%  ggrs{name="HandleRequests"}
   55468.0      2954   18777.2  360109.0     1%  schedule{name="AdvanceWorld"}
   55431.8      2954   18765.0  360087.4     1%  schedule{name=AdvanceWorld}
   55265.0      2954   18708.5  360033.7     1%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
   55235.8      2954   18698.7  360026.5     1%  schedule{name=GgrsSchedule}
   15453.1      2954    5231.2   21929.7     0%  system{name="ambition_platformer2d_actor_monolith::body::actors::update::integrate_sim_bod
   11235.3      1118   10049.5  794023.4     7%  schedule{name=Update}
   10849.9      1118    9704.8  206745.0     2%  sub app{name=RenderApp}
   10830.8      1118    9687.6  206731.9     2%  schedule{name=RenderRecovery}
   10715.9      1118    9584.9  206574.1     2%  system{name="bevy_render::run_render_schedule"}
   10673.2      1118    9546.7  206504.3     2%  schedule{name=Render}
    6572.6         1 6572580.7 6572580.7   100%  plugin build{plugin="ambition_content::provider::AmbitionExperiencePlugin"}
    5750.0         1 5750047.3 5750047.3   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
    4932.2      1118    4411.7   34656.5     1%  schedule{name=PostUpdate}
    4412.1      1118    3946.4   93627.6     2%  system{name="bevy_render::renderer::render_system"}
    4407.5      1118    3942.3   93624.1     2%  main_render_schedule
    4132.4      1118    3696.2   93063.2     2%  schedule{name=RenderGraph}
    3969.4         1 3969437.7 3969437.7   100%  plugin build{plugin="ambition_content::plugin::AmbitionContentPlugin"}
    2690.3         1 2690290.2 2690290.2   100%  plugin cleanup
    2686.8         1 2686838.9 2686838.9   100%  plugin cleanup{plugin="bevy_rich_text3d::Text3dPlugin"}
    2554.3      1118    2284.7  185912.1     7%  sub app{name=RenderExtractApp}
    2452.8      1118    2193.9   17469.3     1%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    2395.5      2954     810.9    3979.5     0%  system{name="ambition_platformer2d_actor_monolith::body::perception::collect_perception_pe
    2333.4      4422     527.7   12732.1     1%  schedule{name=Core2d}
    2083.4    571306       3.6   10793.0     1%  multithreaded executor
    2015.7      2954     682.4    3112.1     0%  system{name="ambition_combat::targeting::select_actor_targets"}
    1892.2      1118    1692.5   31910.0     2%  schedule{name=ExtractSchedule}
    1817.4      2954     615.2    2850.0     0%  system{name="ambition_platformer2d_actor_monolith::body::actors::update::tick_actor_brains
    1631.4      2954     552.3    4287.3     0%  system{name="ambition_combat::extension::contact::facts::queue_body_contacts"}
    1577.8         1 1577773.6 1577773.6   100%  plugin build{plugin="ambition_content::presentation::AmbitionPresentationPlugin"}
    1569.7         1 1569703.4 1569703.4   100%  plugin build{plugin="ambition_demo_sanic::provider::SanicExperiencePlugin"}
    1545.0      1118    1381.9   23353.8     2%  schedule{name=Last}
    1499.7        22   68166.3 1499127.4   100%  plugin build{plugin="ambition_platformer2d::content::live_reload::EmbeddedPackReloadPlugin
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
   80055.0      71669.6      1118   10863.6  update
   77576.6      69450.9      1118    9191.8  main app
   77567.0      69442.2      1118    9186.8  schedule{name=Main}
   57617.6      51582.4      1118     998.6  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 3797 frames, summing to 24.63ms:

```text
   12.23 ms   49.7%  PreUpdate
    6.12 ms   24.8%  outside
    3.25 ms   13.2%  Update
    1.82 ms    7.4%  PostUpdate
    0.49 ms    2.0%  Last
    0.42 ms    1.7%  RunFixedMainLoop
    0.20 ms    0.8%  First
    0.06 ms    0.2%  SpawnScene
    0.04 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   12.23    27.19     2.22   PreUpdate
    6.12     9.36     1.53   outside
    3.25     6.08     1.87   Update
    1.82     4.29     2.36   PostUpdate
    0.49     0.89     1.81   Last
    0.42     0.73     1.73   RunFixedMainLoop
    0.20     0.49     2.45   First
    0.06     0.09     1.61   SpawnScene
    0.04     0.09     1.94   StateTransition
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
  99.4%  the game itself
   0.6%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.4%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  88.7%  game binary + its Rust/C deps
   9.5%  kernel
   1.4%  GPU driver / graphics stack
   0.3%  audio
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
     3.06%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::layered::Grid>::near
     1.80%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::ledge_grab::runtime::probe_ledge_grab_in_frame
     1.75%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe
     1.44%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero
     1.40%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     1.29%  Compute Task Po  [unknown]                      [.] 0000000000000000
     1.29%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells
     1.22%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms
     1.13%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms
     1.04%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run
     1.01%  Async Compute T  ambition_game_bin              [.] _mi_page_malloc_zero
     0.98%  ambition_game_b  ambition_game_bin              [.] ambition_combat::targeting::select_actor_targets
     0.95%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret
     0.94%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::update_body_with_frame_clusters
     0.93%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::validate_volume_bounds
     0.92%  Async Compute T  ambition_game_bin              [.] mi_free
     0.90%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::closest_polygons
     0.88%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::bounds
     0.77%  IO Task Pool (0  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     0.71%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint
     0.71%  ambition_game_b  [unknown]                      [.] 0000000000000000
     0.69%  Async Compute T  ambition_game_bin              [.] floorf
     0.68%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read
     0.67%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::material_cast::primitive_cast
     0.63%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCastCells>::polygon_axis_contact
     0.61%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret
     0.58%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::similarity::Sim2>::from_wide_translation
     0.55%  ambition_game_b  ambition_game_bin              [.] mi_free
     0.55%  Compute Task Po  libc.so.6                      [.] __memmove_avx_unaligned_erms
     0.54%  ambition_game_b  ambition_game_bin              [.] <ambition_platformer2d_core::world::SurfaceChain as ambition_platformer2d_core::layered::Spatial>::swept_bounds
     0.54%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::validate_volume_map
     0.52%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::movement::collision::material_axis_hits
     0.47%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::at
     0.46%  ambition_game_b  ambition_game_bin              [.] <ambition_entity_catalog::MoveSpec>::strike_reach
     0.45%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor
```

## Assets and render resources

- Decoded images: 114 → 1268 (468.0 MP, 1872.1 MB of decode work).
- Images resident at end: 310.
- **Resident image BYTES at end: 1870.4 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 40 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **659 images (305.8 MP)** at 24.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ FIRST ROOM: 18 notable decode(s) (43.3 MP) landed AFTER the first `room-loaded` (frame 975) within a second — in the open. The neighbour PREFETCH is expected here (one ration per neighbouring room, by design; the hub's basement brings `ai_slop`); the player's own sheet or one of the room's placed characters is NOT — that is the first-room cover failing:

```text
   4.2MP  f    978  content://ambition_shared/__art/bundles/e5046756ac3998dbc29cb2859f1df84669fa33b4069bddf98f94ad203d944b8d/runtime/full/sprite_packs/full/ultrapack_0.png
   1.7MP  f    978  content://ambition_shared/__art/bundles/083043c3464124161c069efa866bfd7458fef6d4b7bb87e12692017c1311109b/runtime/full/sprites/interdimensional_gate_portal_spritesheet.png
   2.5MP  f    978  content://ambition_shared/__art/bundles/e5046756ac3998dbc29cb2859f1df84669fa33b4069bddf98f94ad203d944b8d/runtime/full/sprite_packs/full/ultrapack_1.png
   4.4MP  f    978  content://ambition_shared/__art/bundles/083043c3464124161c069efa866bfd7458fef6d4b7bb87e12692017c1311109b/runtime/full/sprites/interdimensional_gate_ring_spritesheet.png
   2.3MP  f    978  content://ambition_shared/__art/bundles/696c7b02e7b18060634fcd34cd127a2c2a419838b8af406da1190528e3c8b9ae/runtime/full/sprites/jungle_arch_ring_spritesheet.png
   1.2MP  f    978  content://ambition_shared/__art/bundles/54727fa235e85b1f727c6a5707bf512f006c5b5adf43eb51eceb98aff561f6f4/runtime/full/sprites/history_congo_steamer_spritesheet.png
   1.0MP  f    978  content://ambition_shared/backgrounds/parallax_layers/boss_sky.png
   3.1MP  f    978  content://ambition_shared/__art/bundles/a91a145f2e041ad1a5c84686c42719195d0d0b4111e75e266e5fed4ba7c07630/runtime/full/sprites/shadow_dojo_hall_spritesheet.png
```

⚠ 71 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **15 of 100 notable decodes landed during SETTLED play** (17.4 MP) — more than 3s after the last room finished loading. Each one cost a frame.

Worst offenders by megapixels:

```text
   1.6MP  at 25.753s  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   1.6MP  at 25.814s  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
   1.6MP  at 66.550s  content://ambition_shared/backgrounds/parallax_layers/eclipse_near_background.png
   1.6MP  at 69.352s  content://ambition_shared/backgrounds/parallax_layers/primeval_near_background.png
   1.0MP  at 25.753s  content://ambition_shared/backgrounds/parallax_layers/military_tower_sky.png
   1.0MP  at 25.774s  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   1.0MP  at 25.775s  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
   1.0MP  at 25.792s  content://ambition_shared/backgrounds/parallax_layers/basement_foreground.png
   1.0MP  at 25.792s  content://ambition_shared/backgrounds/parallax_layers/basement_sky.png
   1.0MP  at 25.792s  content://ambition_shared/backgrounds/parallax_layers/basement_far_backplate.png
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
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/military_tower_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/basement_near_background.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 813556 bytes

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
