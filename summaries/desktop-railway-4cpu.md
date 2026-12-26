# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `74fb668e9a4f` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `<none>` |
| executable | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app` / `ambition_game_bin` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.100.0 (0ef1bc386 2026-11-09)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin --start-room frontier_siding_rail_station ` |
| host | `toothbrush` |
| kernel | `Linux toothbrush 6.8.0-155-generic #155-Ubuntu SMP PREEMPT_DYNAMIC Wed Dec  2 12:32:28 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `ambition-autoplay:railway` |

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

- model name	: 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz
- logical_cpus=4
- MemTotal:       131727464 kB

## Profiling resources

| setting | value |
| --- | --- |
| build jobs | <cargo default> |
| memory scope | disabled |
| scope RAM limit (MiB) | 0 |
| Tracy runtime budget (MiB) | auto |
| Tracy game RAM limit (MiB) | 31028 |
| Tracy collector RAM limit (MiB) | 15515 |
| collector save threshold | 9% of system RAM |
| exporter RAM limit (MiB) | auto |

Tracy runtime scopes, when enabled, cover the launched game and collector
separately after compilation. Attached games are outside these scopes.
Limits and scope results are in `tracy-runtime-memory.txt`; host memory
snapshots are in `memory-*.txt`.

## Frame pacing

| observed frame cap | observed present mode |
| --- | --- |
| `Off` | `Immediate` |

VSync and frame cap were off in all sampled rows.

## Renderer

```text
AdapterInfo { name: "NVIDIA GeForce RTX 3090", vendor: 4318, device: 8708, device_type: DiscreteGpu, device_pci_bus_id: "0000:01:00.0", driver: "NVIDIA", driver_info: "595.112.07", backend: Vulkan, subgroup_min_size: 32, subgroup_max_size: 32, transient_saves_memory: false }
```

Hardware rendering was available and used.

## Session

Observed span of the game's own log: **200.3s**.

## Frame time

188 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      5.6      26    80.8    16.7   172.3  1489.2   1489.2
      3.5       2   637.0  1243.2  1243.2  1243.2   1243.2
      6.6      34    29.7    17.9    72.9   230.8    230.8
      9.7      52    19.4    16.7    22.6    53.2     99.2
     98.5      59    17.9    16.8    24.2    45.4     46.4
     43.0      51    19.7    18.3    28.7    45.9     45.9
    193.3      56    17.9    16.7    24.3    25.3     45.0
     87.3      57    17.8    16.7    23.6    26.6     42.4
```

Full series: `frame_times.csv`.

34 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   11.990s    1489.2 ms
    9.871s    1242.2 ms
   12.256s     233.1 ms
   10.500s     172.3 ms
   15.865s      99.0 ms
   12.729s      76.0 ms
   12.473s      73.0 ms
   12.400s      59.8 ms
   15.918s      53.5 ms
   12.653s      53.1 ms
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
    1        0     True  frontier_siding_rail_station -> frontier_siding_rail_station
    2        0     True  frontier_siding_rail_station -> frontier_belt
```

Frames over 33.4 ms AFTER the last transition was logged (t=15.909s): **22**, worst 53.5 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 778 images / 327.7 MP in total; 75 were notable enough to print.

```text
ordered by: frame
before frontier_siding_rail_station: 12 image(s), 28.3 MP
  parallax                 5    13.0 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  unknown                  2     2.3 MP
  character-sheet          1     1.3 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      1.5        5       3      1       0      1
     12.7        6       3      1       0      1
     21.8        6       3      1       0      1
     30.9        6       3      1       0      1
     39.9        6       3      1       0      1
     49.0        6       3      1       0      1
     58.1        6       3      1       0      1
     67.2        6       3      1       0      1
     76.2        6       3      1       0      1
     85.3        6       3      1       0      1
     94.4        6       3      1       0      1
    103.5        6       3      1       0      1
    112.6        6       3      1       0      1
    121.7        6       3      1       0      1
    130.8        6       3      1       0      1
    139.9        6       3      1       0      1
    148.9        6       3      1       0      1
    158.1        6       3      1       0      1
    167.1        6       3      1       0      1
    176.2        6       3      1       0      1
    185.3        6       3      1       0      1
```

Peak world-rendering cameras: **1** at t=1.5s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
       offscreen  rigged impostor camera, rigged impostor unpremultiply camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=1.5s.

```text
        t  rigs  active  budget
      1.5     0       0  captures<=2
     18.7     0       0  captures<=4
     33.9     0       0  captures<=4
     49.0     0       0  captures<=4
     64.2     0       0  captures<=4
     79.3     0       0  captures<=4
     94.4     0       0  captures<=4
    109.6     0       0  captures<=4
    124.7     0       0  captures<=4
    139.9     0       0  captures<=4
    155.0     0       0  captures<=4
    170.2     0       0  captures<=4
    185.3     0       0  captures<=4
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **2** (largest dimension 288px) at t=9.7s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2387        0        0
       end      16384        3176       76        1
      peak      16384        3176       76        1
```

Entity count rose by 12288 and then held flat at 16384 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **1633** (0 visible), text2d 157, per-view projections 116 at t=21.8s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5623** in 39 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.861          1.776      186  render/main_transparent_pass_3d/elapsed_gpu
         0.281          2.227      187  render/msaa_writeback/elapsed_gpu
         0.198          0.335      187  render/ui/elapsed_gpu
         0.109          0.356      186  render/main_opaque_pass_3d/elapsed_gpu
         0.092          0.280      186  render/main_transparent_pass_3d/elapsed_cpu
         0.071          0.109      187  render/upscaling/elapsed_gpu
         0.047          0.062      186  render/early_mesh_preprocessing/elapsed_gpu
         0.041          0.042      187  render/main_opaque_pass_2d/elapsed_cpu
         0.031          0.032      187  render/main_opaque_pass_2d/elapsed_gpu
         0.027          0.077      186  render/main_opaque_pass_3d/elapsed_cpu
         0.025          0.051      187  render/ui/elapsed_cpu
         0.022          0.029      186  render/bin_unpacking/elapsed_gpu
         0.008          0.009      187  render/main_transparent_pass_2d/elapsed_gpu
         0.004          0.009      186  render/bin_unpacking/elapsed_cpu
         0.003          0.010      186  render/early_mesh_preprocessing/elapsed_cpu
         0.002          0.014      187  render/msaa_writeback/elapsed_cpu
         0.002          0.020      187  render/upscaling/elapsed_cpu
         0.001          0.003      187  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   6799802.694    8491524.000      186  render/main_transparent_pass_3d/fragment_shader_invocations
    935784.296    2058688.000      186  render/main_opaque_pass_3d/fragment_shader_invocations
    206803.834    3986090.000      187  render/ui/fragment_shader_invocations
     81169.797      82944.000      187  render/main_opaque_pass_2d/fragment_shader_invocations
      3687.065       5803.000      186  render/main_transparent_pass_3d/vertex_shader_invocations
      1843.032       2901.000      186  render/main_transparent_pass_3d/clipper_invocations
       632.717        858.000      187  render/ui/vertex_shader_invocations
       614.828       1502.000      186  render/main_transparent_pass_3d/clipper_primitives_out
       315.358        428.000      187  render/ui/clipper_primitives_out
       315.358        428.000      187  render/ui/clipper_invocations
       161.032        320.000      186  render/early_mesh_preprocessing/compute_shader_invocations
       144.366       2367.000      186  render/main_opaque_pass_3d/vertex_shader_invocations
        72.075       1181.000      186  render/main_opaque_pass_3d/clipper_invocations
        17.484         36.000      186  render/main_opaque_pass_3d/clipper_primitives_out
         3.979          4.000      187  render/main_opaque_pass_2d/vertex_shader_invocations
         1.979          2.000      187  render/main_opaque_pass_2d/clipper_invocations
         1.979          2.000      187  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      187  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      187  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      187  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      187  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      186  render/bin_unpacking/compute_shader_invocations
```

- CPU pass timings: **measured** (9 spans).
- GPU pass timings: **measured** (9 spans).
- Pipeline statistics: **measured** (22 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)


`perf` cannot produce this: a Bevy system is not a native symbol, and a
render pass is a graph node rather than a function. Counts matter as much
as totals -- a cheap zone entered ten thousand times is a scheduling
problem, not a slow function.

## Whole session, ranked by total time

```text
  total_ms     count   mean_us    max_us  worst  zone
  183012.2         1 183012240.3 183012240.3   100%  bevy_app
  182352.1         1 182352055.0 182352055.0   100%  render thread
  181453.6      2014   90096.1 2480765.9     1%  update
  171850.2      2014   85327.8 2475588.0     1%  main app
  171830.2      2014   85317.9 2475571.1     1%  schedule{name=Main}
  113256.6      2014   56234.7 2401612.4     2%  schedule{name=PreUpdate}
  107190.9      2014   53222.9 2378189.3     2%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
  106004.7      7423   14280.6 2341138.9     2%  ggrs{name="HandleRequests"}
  105845.0      7423   14259.1 2341124.1     2%  schedule{name="AdvanceWorld"}
  105718.6      7423   14242.0 2341081.2     2%  schedule{name=AdvanceWorld}
  105218.1      7423   14174.6 2340879.7     2%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
  105124.9      7423   14162.1 2340869.0     2%  schedule{name=GgrsSchedule}
   33119.7      2014   16444.7 1798565.0     5%  schedule{name=Update}
   29999.6      2014   14895.5  417508.7     1%  sub app{name=RenderApp}
   29967.4      2014   14879.6  417494.5     1%  schedule{name=RenderRecovery}
   29804.2      2014   14798.5  417317.0     1%  system{name="bevy_render::run_render_schedule"}
   29720.8      2014   14757.1  417234.0     1%  schedule{name=Render}
   17805.0      2014    8840.6  139418.4     1%  schedule{name=PostUpdate}
   15130.9         1 15130914.4 15130914.4   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
   10421.6      2014    5174.6   63100.7     1%  system{name="bevy_render::renderer::render_system"}
   10412.0      2014    5169.8   63096.2     1%  main_render_schedule
   10377.7   1672013       6.2    7317.4     0%  multithreaded executor
    9782.8      2014    4857.4   62726.2     1%  schedule{name=RenderGraph}
    9564.4      2014    4748.9  223844.9     2%  sub app{name=RenderExtractApp}
    8937.5      2014    4437.7  127062.3     1%  schedule{name=ExtractSchedule}
    6994.1      2014    3472.7   61244.3     1%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    6051.2      7406     817.1   16506.7     0%  system{name="ambition_platformer2d_actor::body::actors::update::integrate_sim_bodies"}
    5444.5     37612     144.8   15938.5     0%  par_for_each{query="(bevy_ecs::entity::Entity, &mut ambition_geometry::geometry::CenteredA
    4077.6      2014    2024.6   33196.5     1%  schedule{name=Last}
    3413.5      1984    1720.5   31545.5     1%  camera_schedule{camera="Camera 0 (628v0)"}
    3384.0      1984    1705.7   31525.0     1%  schedule{name=Core3d}
    3326.6      4129     805.7   51125.5     2%  schedule{name=Core2d}
    2082.9      2014    1034.2   11448.1     1%  system{name="bevy_pbr::render::mesh::extract_meshes_for_gpu_building"}
    1760.2      2014     874.0   26062.9     1%  system{name="bevy_core_pipeline::schedule::submit_pending_command_buffers"}
    1657.3      2013     823.3   51143.6     3%  camera_schedule{camera="Camera 7 (627v0)"}
    1622.3      1947     833.2   25870.8     2%  queue_submit{count=13}
    1613.7      2013     801.7    7250.2     0%  camera_schedule{camera="Camera 9 (626v0)"}
    1382.7         1 1382675.4 1382675.4   100%  plugin build{plugin="ambition_content::provider::AmbitionExperiencePlugin"}
    1252.6         1 1252593.2 1252593.2   100%  plugin build{plugin="ambition_platformer2d_runtime::extension_composition::ExtensionCompos
    1196.6         1 1196575.3 1196575.3   100%  system{name="ambition_content::world_preparation::ensure_ambition_world"}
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
  178972.9      88908.5      2014   19505.6  update
  169374.6      84140.4      2014   13105.8  main app
  169354.6      84130.5      2014   13100.2  schedule{name=Main}
  110855.0      55069.5      2014    1249.1  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 11187 frames, summing to 17.15ms:

```text
    6.36 ms   37.1%  outside
    3.91 ms   22.8%  Update
    3.81 ms   22.2%  PreUpdate
    2.55 ms   14.8%  PostUpdate
    0.27 ms    1.6%  Last
    0.11 ms    0.7%  First
    0.07 ms    0.4%  RunFixedMainLoop
    0.04 ms    0.2%  SpawnScene
    0.02 ms    0.1%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    6.36     7.08     1.11   outside
    3.91     4.78     1.22   Update
    3.81     5.17     1.36   PreUpdate
    2.55     3.14     1.23   PostUpdate
    0.27     0.28     1.04   Last
    0.11     0.17     1.52   First
    0.07     0.09     1.19   RunFixedMainLoop
    0.04     0.04     1.02   SpawnScene
    0.02     0.03     1.05   StateTransition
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
  99.5%  the game itself
   0.5%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.5%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  83.0%  game binary + its Rust/C deps
  13.5%  kernel
   3.4%  GPU driver / graphics stack
   0.1%  audio
   0.0%  software rasterizer (CPU emulating a GPU)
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
     2.16%  ambition_game_b  libc.so.6                         [.] __memcmp_evex_movbe                                                                                                                  
     1.94%  ambition_game_b  ambition_game_bin                 [.] _RNvXNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor15single_threadedNtB2_22SingleThreadedExecutorNtB4_14SystemExecutor3run          
     1.44%  Compute Task Po  ambition_game_bin                 [.] _RNvMs1_NtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                                  
     1.33%  ambition_game_b  ambition_game_bin                 [.] _mi_page_malloc_zero                                                                                                                 
     0.90%  Compute Task Po  ambition_game_bin                 [.] _RNvMs0_CskcALTNMK4HP_11fixedbitsetNtB5_11FixedBitSet11is_disjoint                                                                   
     0.82%  Compute Task Po  ambition_game_bin                 [.] _RNvMs2_NtCs3wCsBetZv8L_9wgpu_core8registryINtB5_8RegistryINtNtCs3BN1jqgSbDf_5alloc4sync3ArcNtNtNtB7_6device5queue5QueueEE3getB7_    
     0.73%  ambition_game_b  libc.so.6                         [.] __memmove_evex_unaligned_erms                                                                                                        
     0.69%  ambition_game_b  ambition_game_bin                 [.] _RNvXs3_NtNtCs8uuN1nrGffB_4core4hash3sipINtB5_6HasherNtB5_11Sip13RoundsENtB7_6Hasher5writeCslyUbX9aQZqR_15ambition_render.llvm.155836
     0.66%  Compute Task Po  libc.so.6                         [.] __memmove_evex_unaligned_erms                                                                                                        
     0.63%  ambition_game_b  ambition_game_bin                 [.] _RNvXs1_NtNtNtCs8uuN1nrGffB_4core3ops8function5implsQNvNtNtNtCslyUbX9aQZqR_15ambition_render9rendering9card_view10world_mesh20realize
     0.63%  ambition_game_b  ambition_game_bin                 [.] _RNvMs1_NtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                                  
     0.60%  Compute Task Po  ambition_game_bin                 [.] _mi_page_malloc_zero                                                                                                                 
     0.51%  ambition_game_b  ambition_game_bin                 [.] _RNCINvMNtNtCsc10A0e2eof2_8bevy_ecs5query8par_iterINtB5_12QueryParIterTNtNtB9_6entity6EntityRNtNtCsibNVnGni8J3_11bevy_camera10visibil
     0.50%  ambition_game_b  ambition_game_bin                 [.] _RINvYINtNtNtNtCs8uuN1nrGffB_4core4iter8adapters7flatten7FlatMapINtNtB8_3zip3ZipINtNtB8_6copied6CopiedINtNtNtBc_5slice4iter4IteryEEIN
     0.49%  ambition_game_b  ambition_game_bin                 [.] _RNvNtNtCslyUbX9aQZqR_15ambition_render9rendering9card_view20realize_card_scenery.llvm.13976814227557569109                          
     0.43%  ambition_game_b  ambition_game_bin                 [.] mi_free                                                                                                                              
     0.42%  ambition_game_b  ambition_game_bin                 [.] _RNvMs0_CskcALTNMK4HP_11fixedbitsetNtB5_11FixedBitSet11is_disjoint                                                                   
     0.34%  ambition_game_b  ambition_game_bin                 [.] _RINvNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace12readonly_runbEB8_                               
     0.32%  Compute Task Po  ambition_game_bin                 [.] _mi_page_free_collect                                                                                                                
     0.32%  Compute Task Po  ambition_game_bin                 [.] _RNvNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace10run_unsafe                                       
     0.31%  Compute Task Po  ambition_game_bin                 [.] _RNvXs5_NtCs69OBigtrrxB_12futures_lite6futureINtB5_2OrIBH_NCNCNCNCNCNvMs0_NtCsgj6DOFt7Q3u_10bevy_tasks9task_poolNtB19_8TaskPool12new_
     0.31%  ambition_game_b  [kernel.kallsyms]                 [k] isolate_freepages_block                                                                                                              
     0.31%  ambition_game_b  ambition_game_bin                 [.] _RNvMs0_NtNtCsc10A0e2eof2_8bevy_ecs5query5stateINtB5_10QueryStateNtNtB9_6entity6EntityINtNtB7_6filter4WithNtNtCseTFWV9XnriB_16bevy_ya
     0.30%  ambition_game_b  ambition_game_bin                 [.] _RINvMs_NtNtCsc10A0e2eof2_8bevy_ecs5query4iterINtB5_9QueryIterTNtNtB9_6entity6EntityRNtNtCsibNVnGni8J3_11bevy_camera10visibility19Inh
     0.29%  ambition_game_b  [kernel.kallsyms]                 [k] copy_page                                                                                                                            
     0.27%  IO Task Pool (0  ambition_game_bin                 [.] _RNvMs_NtCs7XWftHES68M_8fdeflate10decompressNtB4_12Decompressor4read                                                                 
     0.26%  ambition_game_b  [kernel.kallsyms]                 [k] psi_group_change                                                                                                                     
```

## Assets and render resources

- Decoded images: 27 → 778 (327.7 MP, 1310.9 MB of decode work).
- Images resident at end: 749.
- **Resident image BYTES at end: 1310.9 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 2 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **529 images (274.4 MP)** at 11.4s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 25) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 15 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

✔ No notable texture decoded while gameplay was live.

75 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1180852 bytes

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

