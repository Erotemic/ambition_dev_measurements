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
| Tracy game RAM limit (MiB) | 29208 |
| Tracy collector RAM limit (MiB) | 14605 |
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

183 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      6.2      45    71.0     8.8    68.2  2143.3   2143.3
      3.7       1  1540.0  1540.0  1540.0  1540.0   1540.0
     80.3      13    76.8    42.4   157.1   343.4    343.4
     81.3      27    37.7    28.5    63.7   232.3    232.3
      9.4      31    31.6    17.5   106.2   176.6    176.6
    180.6       9   114.9   113.8   143.2   143.2    143.2
     12.4      51    20.3    14.3    55.4   136.3    136.3
    181.6      11    94.1    90.7   130.4   130.4    130.4
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   18.163s    2140.5 ms
   14.928s    1535.7 ms
   16.022s     507.6 ms
   18.425s     176.6 ms
   22.028s     136.1 ms
   18.546s     106.0 ms
   18.630s      84.0 ms
   22.112s      83.6 ms
   18.849s      72.4 ms
   15.515s      68.0 ms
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

Frames over 33.4 ms AFTER the last transition was logged (t=22.099s): **42**, worst 83.6 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 773 images / 369.5 MP in total; 80 were notable enough to print.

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
      2.3        5       3      1       0      1
     13.4        6       3      1       0      1
     22.5        6       3      1       0      1
     31.6        6       3      1       0      1
     40.7        6       3      1       0      1
     49.8        6       3      1       0      1
     59.0        6       3      1       0      1
     68.1        6       3      1       0      1
     77.2        6       3      1       0      1
     86.4        6       3      1       0      1
     95.5        6       3      1       0      1
    104.6        6       3      1       0      1
    113.7        6       3      1       0      1
    122.8        6       3      1       0      1
    131.9        6       3      1       0      1
    141.0        6       3      1       0      1
    150.2        6       3      1       0      1
    159.3        6       3      1       0      1
    168.4        6       3      1       0      1
    177.5        6       3      1       0      1
    186.6        6       3      1       0      1
```

Peak world-rendering cameras: **1** at t=2.3s.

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

Peak active portal capture rigs: **0** of 0 at t=2.3s.

```text
        t  rigs  active  budget
      2.3     0       0  captures<=2
     19.5     0       0  captures<=4
     34.6     0       0  captures<=4
     49.8     0       0  captures<=4
     65.1     0       0  captures<=4
     80.3     0       0  captures<=4
     95.5     0       0  captures<=4
    110.7     0       0  captures<=4
    125.9     0       0  captures<=4
    141.0     0       0  captures<=4
    156.2     0       0  captures<=4
    171.4     0       0  captures<=4
    186.6     0       0  captures<=4
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **2** (largest dimension 288px) at t=12.4s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2387        0        0
       end      16384        3177       76        1
      peak      16384        3177       76        1
```

Entity count rose by 12288 and then held flat at 16384 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **1679** (0 visible), text2d 462, per-view projections 177 at t=111.7s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5623** in 39 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.256          0.430      180  render/main_transparent_pass_3d/elapsed_gpu
         0.164          2.953      180  render/main_transparent_pass_3d/elapsed_cpu
         0.080          1.146      181  render/msaa_writeback/elapsed_gpu
         0.066          0.776      181  render/ui/elapsed_gpu
         0.045          0.154      180  render/main_opaque_pass_3d/elapsed_cpu
         0.043          0.140      181  render/ui/elapsed_cpu
         0.033          0.059      181  render/upscaling/elapsed_gpu
         0.027          0.063      180  render/main_opaque_pass_3d/elapsed_gpu
         0.026          0.036      180  render/early_mesh_preprocessing/elapsed_gpu
         0.024          0.056      181  render/main_opaque_pass_2d/elapsed_cpu
         0.012          0.016      180  render/bin_unpacking/elapsed_gpu
         0.007          0.007      181  render/main_opaque_pass_2d/elapsed_gpu
         0.007          0.062      180  render/bin_unpacking/elapsed_cpu
         0.006          0.038      180  render/early_mesh_preprocessing/elapsed_cpu
         0.005          0.058      181  render/msaa_writeback/elapsed_cpu
         0.004          0.032      181  render/main_transparent_pass_2d/elapsed_gpu
         0.003          0.052      181  render/upscaling/elapsed_cpu
         0.001          0.010      181  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   6758041.717    8368591.000      180  render/main_transparent_pass_3d/fragment_shader_invocations
    901007.872    2009903.000      180  render/main_opaque_pass_3d/fragment_shader_invocations
    226690.050    3985727.000      181  render/ui/fragment_shader_invocations
     80652.729      82944.000      181  render/main_opaque_pass_2d/fragment_shader_invocations
      3655.117       5527.000      180  render/main_transparent_pass_3d/vertex_shader_invocations
      1827.061       2763.000      180  render/main_transparent_pass_3d/clipper_invocations
       630.972        846.000      181  render/ui/vertex_shader_invocations
       608.917       1492.000      180  render/main_transparent_pass_3d/clipper_primitives_out
       314.486        422.000      181  render/ui/clipper_primitives_out
       314.486        422.000      181  render/ui/clipper_invocations
       161.778        320.000      180  render/early_mesh_preprocessing/compute_shader_invocations
       121.256       2363.000      180  render/main_opaque_pass_3d/vertex_shader_invocations
        60.544       1179.000      180  render/main_opaque_pass_3d/clipper_invocations
        17.083         36.000      180  render/main_opaque_pass_3d/clipper_primitives_out
         3.972          4.000      181  render/main_opaque_pass_2d/vertex_shader_invocations
         1.972          2.000      181  render/main_opaque_pass_2d/clipper_invocations
         1.972          2.000      181  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      181  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      181  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      181  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      181  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      180  render/bin_unpacking/compute_shader_invocations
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
  188073.3         1 188073257.8 188073257.8   100%  bevy_app
  187862.1         1 187862112.5 187862112.5   100%  render thread
  187027.2      1917   97562.4 2100568.0     1%  update
  176909.9      1917   92284.8 1975928.4     1%  main app
  176890.7      1917   92274.7 1975918.7     1%  schedule{name=Main}
  118349.1      1917   61736.6 1871618.8     2%  schedule{name=PreUpdate}
  112097.7      1917   58475.6 1867941.6     2%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
  110871.2      7279   15231.7 1834215.7     2%  ggrs{name="HandleRequests"}
  110731.0      7279   15212.4 1834197.5     2%  schedule{name="AdvanceWorld"}
  110602.3      7279   15194.7 1834148.9     2%  schedule{name=AdvanceWorld}
  110088.7      7279   15124.2 1833857.2     2%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
  109992.3      7279   15110.9 1833845.5     2%  schedule{name=GgrsSchedule}
   32517.2      1917   16962.5 1533846.8     5%  schedule{name=Update}
   31832.9      1917   16605.6  236528.3     1%  sub app{name=RenderApp}
   31800.7      1917   16588.8  236518.1     1%  schedule{name=RenderRecovery}
   31635.6      1917   16502.7  236396.5     1%  system{name="bevy_render::run_render_schedule"}
   31549.5      1917   16457.8  236325.2     1%  schedule{name=Render}
   18005.5      1917    9392.5   89624.5     0%  schedule{name=PostUpdate}
   12080.2   1593860       7.6    7576.7     0%  multithreaded executor
   10862.2      1917    5666.3   34889.5     0%  system{name="bevy_render::renderer::render_system"}
   10853.1      1917    5661.5   34886.4     0%  main_render_schedule
   10149.0      1917    5294.2   28580.9     0%  schedule{name=RenderGraph}
   10076.8      1917    5256.5  174197.7     2%  sub app{name=RenderExtractApp}
    9419.6      1917    4913.7   52780.2     1%  schedule{name=ExtractSchedule}
    8876.6         1 8876635.5 8876635.5   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
    7253.3      1917    3783.6   26631.8     0%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    6655.0      7226     921.0   10247.2     0%  system{name="ambition_platformer2d_actor::body::actors::update::integrate_sim_bodies"}
    5518.0     36260     152.2    5934.3     0%  par_for_each{query="(bevy_ecs::entity::Entity, &mut ambition_geometry::geometry::CenteredA
    4382.4      1917    2286.1   38721.6     1%  schedule{name=Last}
    3515.7      3930     894.6   23972.2     1%  schedule{name=Core2d}
    3483.3      1898    1835.3   11334.9     0%  camera_schedule{camera="Camera 0 (628v0)"}
    3454.4      1898    1820.0   11308.9     0%  schedule{name=Core3d}
    2140.3      1917    1116.5   11221.5     1%  system{name="bevy_pbr::render::mesh::extract_meshes_for_gpu_building"}
    1876.8         1 1876756.7 1876756.7   100%  plugin build{plugin="ambition_content::provider::AmbitionExperiencePlugin"}
    1795.5      1916     937.1    7242.2     0%  camera_schedule{camera="Camera 7 (627v0)"}
    1721.5      1917     898.0   14470.6     1%  system{name="bevy_core_pipeline::schedule::submit_pending_command_buffers"}
    1682.6      1916     878.2   23983.0     1%  camera_schedule{camera="Camera 9 (626v0)"}
    1563.4      1858     841.4    7554.8     0%  queue_submit{count=13}
    1220.7      1917     636.8    5963.6     0%  system{name="bevy_camera::visibility::check_visibility_cpu_culling"}
    1185.5         1 1185469.9 1185469.9   100%  plugin build{plugin="ambition_platformer2d_runtime::extension_composition::ExtensionCompos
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
  184926.6      96517.0      1917   24941.4  update
  174934.0      91301.6      1917   20802.9  main app
  174914.8      91291.6      1917   20798.1  schedule{name=Main}
  116477.4      60792.0      1917    1772.5  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 7530 frames, summing to 24.88ms:

```text
    9.48 ms   38.1%  PreUpdate
    6.69 ms   26.9%  Update
    4.30 ms   17.3%  PostUpdate
    3.42 ms   13.8%  outside
    0.56 ms    2.3%  Last
    0.19 ms    0.8%  First
    0.12 ms    0.5%  RunFixedMainLoop
    0.06 ms    0.2%  SpawnScene
    0.05 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    9.48    15.65     1.65   PreUpdate
    6.69     9.15     1.37   Update
    4.30     5.00     1.16   PostUpdate
    3.42     4.18     1.22   outside
    0.56     0.57     1.01   Last
    0.19     0.32     1.66   First
    0.12     0.19     1.56   RunFixedMainLoop
    0.06     0.06     1.08   SpawnScene
    0.05     0.07     1.25   StateTransition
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
  81.6%  game binary + its Rust/C deps
  15.4%  kernel
   2.9%  GPU driver / graphics stack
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
     2.04%  ambition_game_b  libc.so.6                              [.] __memcmp_evex_movbe                                                                                                             
     1.97%  ambition_game_b  ambition_game_bin                      [.] _RNvXNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor15single_threadedNtB2_22SingleThreadedExecutorNtB4_14SystemExecutor3run     
     1.73%  ambition_game_b  ambition_game_bin                      [.] _mi_page_malloc_zero                                                                                                            
     1.08%  Compute Task Po  ambition_game_bin                      [.] _RNvMs1_NtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                             
     0.84%  Compute Task Po  ambition_game_bin                      [.] _RNvMs0_CskcALTNMK4HP_11fixedbitsetNtB5_11FixedBitSet11is_disjoint                                                              
     0.82%  Compute Task Po  ambition_game_bin                      [.] _RNvMNtNtNtNtCsh0g7Hz38UNf_3std3sys4sync5mutex5futexNtB2_5Mutex14lock_contended                                                 
     0.73%  ambition_game_b  libc.so.6                              [.] __memmove_evex_unaligned_erms                                                                                                   
     0.59%  Compute Task Po  ambition_game_bin                      [.] _mi_page_malloc_zero                                                                                                            
     0.57%  ambition_game_b  ambition_game_bin                      [.] _RNvXs3_NtNtCs8uuN1nrGffB_4core4hash3sipINtB5_6HasherNtB5_11Sip13RoundsENtB7_6Hasher5writeCslyUbX9aQZqR_15ambition_render.llvm.1
     0.54%  ambition_game_b  ambition_game_bin                      [.] _RNvMs1_NtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                             
     0.53%  ambition_game_b  ambition_game_bin                      [.] _RNCINvMNtNtCsc10A0e2eof2_8bevy_ecs5query8par_iterINtB5_12QueryParIterTNtNtB9_6entity6EntityRNtNtCsibNVnGni8J3_11bevy_camera10vi
     0.50%  ambition_game_b  ambition_game_bin                      [.] mi_free                                                                                                                         
     0.47%  ambition_game_b  ambition_game_bin                      [.] _RNvMs0_CskcALTNMK4HP_11fixedbitsetNtB5_11FixedBitSet11is_disjoint                                                              
     0.42%  ambition_game_b  ambition_game_bin                      [.] _RINvYINtNtNtNtCs8uuN1nrGffB_4core4iter8adapters7flatten7FlatMapINtNtB8_3zip3ZipINtNtB8_6copied6CopiedINtNtNtBc_5slice4iter4Iter
     0.41%  ambition_game_b  ambition_game_bin                      [.] _RNvXs1_NtNtNtCs8uuN1nrGffB_4core3ops8function5implsQNvNtNtNtCslyUbX9aQZqR_15ambition_render9rendering9card_view10world_mesh20re
     0.40%  Compute Task Po  libc.so.6                              [.] __memmove_evex_unaligned_erms                                                                                                   
     0.39%  ambition_game_b  ambition_game_bin                      [.] _RNvNtNtCslyUbX9aQZqR_15ambition_render9rendering9card_view20realize_card_scenery.llvm.13976814227557569109                     
     0.36%  ambition_game_b  ambition_game_bin                      [.] _RNvMs2_NtNtCsc10A0e2eof2_8bevy_ecs5world17unsafe_world_cellNtB5_15UnsafeWorldCell23get_resource_with_ticks                     
     0.35%  ambition_game_b  [kernel.kallsyms]                      [k] isolate_migratepages_block                                                                                                      
     0.31%  ambition_game_b  [kernel.kallsyms]                      [k] isolate_freepages_block                                                                                                         
     0.30%  ambition_game_b  ambition_game_bin                      [.] _RINvNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace12readonly_runbEB8_                          
     0.30%  IO Task Pool (0  ambition_game_bin                      [.] _RNvMs_NtCs7XWftHES68M_8fdeflate10decompressNtB4_12Decompressor4read                                                            
     0.30%  ambition_game_b  ambition_game_bin                      [.] _RNvMs2_NtNtCsc10A0e2eof2_8bevy_ecs5world17unsafe_world_cellNtB5_15UnsafeWorldCell23get_resource_with_ticks                     
     0.30%  Compute Task Po  ambition_game_bin                      [.] _mi_page_free_collect                                                                                                           
     0.28%  Compute Task Po  [kernel.kallsyms]                      [k] psi_group_change                                                                                                                
     0.28%  ambition_game_b  ambition_game_bin                      [.] _RNvMs0_NtNtCsc10A0e2eof2_8bevy_ecs5query5stateINtB5_10QueryStateNtNtB9_6entity6EntityINtNtB7_6filter4WithNtNtCseTFWV9XnriB_16be
     0.26%  ambition_game_b  ambition_game_bin                      [.] _RINvMs_NtNtCsc10A0e2eof2_8bevy_ecs5query4iterINtB5_9QueryIterTNtNtB9_6entity6EntityRNtNtCsibNVnGni8J3_11bevy_camera10visibility
     0.26%  ambition_game_b  ambition_game_bin                      [.] _RNvMs3_NtNtCscNO7BUugVRC_35ambition_platformer2d_shared_tangle9lifecycle13room_instanceNtB5_9LiveRooms2of                      
     0.26%  Compute Task Po  ambition_game_bin                      [.] _RNvNtNtNtCsc10A0e2eof2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace10run_unsafe                                  
```

## Assets and render resources

- Decoded images: 24 → 773 (369.5 MP, 1478.0 MB of decode work).
- Images resident at end: 755.
- **Resident image BYTES at end: 1478.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 2 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **673 images (310.6 MP)** at 11.2s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 45) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 15 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **5 of 80 notable decodes landed during SETTLED play** (41.8 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
  13.3MP  at 26.176s  content://ambition_shared/__art/bundles/a74938ca1cc6a9737ec458a95bfe823e7bfd6ec1c92466711dec2bddd68fdaf5/runtime/full/sprites/full/triangle_gate_ring_spritesheet.png
  12.6MP  at 26.244s  content://ambition_shared/__art/bundles/a74938ca1cc6a9737ec458a95bfe823e7bfd6ec1c92466711dec2bddd68fdaf5/runtime/full/sprites/full/triangle_gate_ring_spritesheet.1.png
  12.4MP  at 26.278s  content://ambition_shared/__art/bundles/a74938ca1cc6a9737ec458a95bfe823e7bfd6ec1c92466711dec2bddd68fdaf5/runtime/full/sprites/full/triangle_gate_ring_spritesheet.2.png
   2.0MP  at 26.308s  content://ambition_shared/__art/bundles/a74938ca1cc6a9737ec458a95bfe823e7bfd6ec1c92466711dec2bddd68fdaf5/runtime/full/sprites/full/triangle_gate_ring_spritesheet.3.png
   1.5MP  at 26.108s  content://ambition_shared/__art/bundles/a74938ca1cc6a9737ec458a95bfe823e7bfd6ec1c92466711dec2bddd68fdaf5/runtime/full/sprites/full/triangle_gate_portal_spritesheet.png
```

80 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1400488 bytes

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

