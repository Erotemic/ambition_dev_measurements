# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `a0360d5ddbfc` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `<none>` |
| executable | `/home/joncrall/code/ambition/target/profiling/smash_match_profile` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app_tools` / `smash_match_profile` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.99.1 (58cf8f9c3 2026-10-13)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/smash_match_profile --window --fighters 4 --cast mixed-v1 --stocks 40 --seconds 90 ` |
| host | `toothbrush` |
| kernel | `Linux toothbrush 6.8.0-147-generic #147-Ubuntu SMP PREEMPT_DYNAMIC Thu Sep 24 11:33:16 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `smash-match-4p-mixed-v1-40stocks` |

**Two-pass timed Smash capture.** The primary frame, census, and native
`perf` reports come from a separate build **without Tracy**. The
`tracy_diagnostic/` directory is a second launch built with the `profile`
feature for per-system zone analysis. Do not combine their absolute
frame-time or CPU percentages as if they were the same run.
No native recorder remains active during Tracy shutdown/export.
If the primary pass lacks GPU/render diagnostics, inspect the second
pass at `tracy_diagnostic/render_diagnostics.csv`.

- Active match in primary capture: **9.0–99.0s** (90.0s).
- The `perf-report-active*.txt` tables exclude startup and post-match samples using an approximate perf time filter.
- Match ended early: **no**.

- Tracy diagnostic build/launch status: `0`.

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

## Smash match coverage

- Entered live match: **yes**.
- All-CPU roster in log: **yes**.
- Completed measured window: **yes**.

- model name	: 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz
- logical_cpus=16
- MemTotal:       131727480 kB

## Frame pacing

| observed frame cap | observed present mode |
| --- | --- |
| `Off` | `Immediate` |

VSync and frame cap were off in all sampled rows.

## Renderer

```text
AdapterInfo { name: "NVIDIA GeForce RTX 3090", vendor: 4318, device: 8708, device_type: DiscreteGpu, device_pci_bus_id: "0000:01:00.0", driver: "NVIDIA", driver_info: "595.99.02", backend: Vulkan, subgroup_min_size: 32, subgroup_max_size: 32, transient_saves_memory: false }
```

Hardware rendering was available and used.

## Session

Observed span of the game's own log: **99.5s**.

## Frame time

91 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      4.2      47    21.6    16.6    18.2   260.3    260.3
      3.2       2   197.0   198.1   198.1   198.1    198.1
      5.2      53    19.0    16.7    22.1    32.1    158.2
     77.9      57    17.8    16.7    17.6    19.6     97.3
     83.9      60    16.8    16.6    17.8    18.2     24.5
     22.4      61    16.8    16.6    17.2    18.6     24.5
     62.8      60    16.7    16.6    19.1    19.4     22.1
     70.8      60    16.7    16.7    17.6    18.1     22.1
```

Full series: `frame_times.csv`.

6 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
    7.372s     270.1 ms
    8.313s     260.3 ms
    7.571s     199.5 ms
    8.838s     158.2 ms
   81.743s      97.3 ms
    7.623s      51.5 ms
```

Full list: `frame_spikes.csv`.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1239 images / 552.1 MP in total; 188 were notable enough to print.

```text
ordered by: frame
before smash_stage: 11 image(s), 29.6 MP
  unknown                  5    21.3 MP
  parallax                 4     4.6 MP
  boss-sheet               1     2.5 MP
  fx-sheet                 1     1.2 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      2.1        4       3      1       0      1
      6.2       10       7      1       4      1
     10.3       10       3      1       0      1
     14.3       10       4      1       1      1
     18.4       12       5      1       2      1
     22.4       12       3      1       0      1
     26.4       10       5      1       2      1
     30.5       13       7      1       4      1
     34.5        9       3      1       0      1
     38.5        9       3      1       0      1
     42.6       13       5      1       2      1
     46.6       15       7      1       4      1
     50.7        9       3      1       0      1
     54.7       11       3      1       0      1
     58.7       12       5      1       2      1
     62.8       14       5      1       2      1
     66.8       14       5      1       2      1
     70.8       12       3      1       0      1
     74.9       16       5      1       2      1
     78.9       12       3      1       0      1
     82.9       12       3      1       0      1
     87.0       12       5      1       2      1
     91.0       14       5      1       2      1
```

Peak world-rendering cameras: **1** at t=2.1s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Main Camera
       offscreen  Cast bubble camera, rigged impostor camera, rigged impostor unpremultiply camera
           other  Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=2.1s.

```text
        t  rigs  active  budget
      2.1     0       0  captures<=2
      9.2     0       0  captures<=2
     16.3     0       0  captures<=2
     23.4     0       0  captures<=2
     30.5     0       0  captures<=2
     37.5     0       0  captures<=2
     44.6     0       0  captures<=2
     51.7     0       0  captures<=2
     58.7     0       0  captures<=2
     65.8     0       0  captures<=2
     72.8     0       0  captures<=2
     79.9     0       0  captures<=2
     87.0     0       0  captures<=2
     94.0     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **12** (largest dimension 1152px) at t=59.8s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1695        0        0
       end       4096        2150        4        0
      peak       4096        2150        5        0
```

Entity count rose by 2048 and then held flat at 4096 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **407** (287 visible), text2d 30, per-view projections 8 at t=32.5s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **3870** in 36 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.031          0.067       90  render/msaa_writeback/elapsed_gpu
         0.027          0.127       90  render/ui/elapsed_gpu
         0.015          0.025       90  render/upscaling/elapsed_gpu
         0.013          0.027       90  render/ui/elapsed_cpu
         0.011          0.077       89  render/main_opaque_pass_2d/elapsed_cpu
         0.008          0.023       89  render/main_opaque_pass_2d/elapsed_gpu
         0.004          0.031       90  render/main_transparent_pass_2d/elapsed_gpu
         0.002          0.007       90  render/upscaling/elapsed_cpu
         0.002          0.005       90  render/msaa_writeback/elapsed_cpu
         0.001          0.005       90  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
    497801.506    1327104.000       89  render/main_opaque_pass_2d/fragment_shader_invocations
    293511.311   13364857.000       90  render/ui/fragment_shader_invocations
       478.789       8682.000       90  render/main_transparent_pass_2d/fragment_shader_invocations
       281.378        918.000       90  render/ui/vertex_shader_invocations
       139.689        458.000       90  render/ui/clipper_primitives_out
       139.689        458.000       90  render/ui/clipper_invocations
         7.708         70.000       89  render/main_opaque_pass_2d/vertex_shader_invocations
         5.483         64.000       89  render/main_opaque_pass_2d/clipper_invocations
         5.483         64.000       89  render/main_opaque_pass_2d/clipper_primitives_out
         1.778         32.000       90  render/main_transparent_pass_2d/vertex_shader_invocations
         1.667         30.000       90  render/main_transparent_pass_2d/clipper_invocations
         1.667         30.000       90  render/main_transparent_pass_2d/clipper_primitives_out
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
   93184.1         1 93184052.4 93184052.4   100%  bevy_app
   93104.0         1 93103966.0 93103966.0   100%  render thread
   91747.5      5127   17895.0 1153890.6     1%  update
   85119.5      5127   16602.2 1075627.5     1%  main app
   85089.6      5127   16596.4 1075621.5     1%  schedule{name=Main}
   36379.2      5127    7095.6  104401.7     0%  schedule{name=PreUpdate}
   32673.2      5127    6372.8  201804.0     1%  sub app{name=RenderApp}
   32621.6      5127    6362.7  201796.0     1%  schedule{name=RenderRecovery}
   32388.2      5127    6317.2  201709.7     1%  system{name="bevy_render::run_render_schedule"}
   32228.1      5127    6286.0  201656.3     1%  schedule{name=Render}
   28915.6      5127    5639.9  103527.8     0%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
   28504.7      5421    5258.2  103409.2     0%  ggrs{name="HandleRequests"}
   28424.2      5421    5243.4  103401.5     0%  schedule{name="AdvanceWorld"}
   28357.7      5421    5231.1  103377.3     0%  schedule{name=AdvanceWorld}
   28081.6      5421    5180.1  103275.8     0%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
   28031.1      5421    5170.8  103271.0     0%  schedule{name=GgrsSchedule}
   24129.3      5127    4706.3  492961.1     2%  schedule{name=Update}
   13834.5      5127    2698.4   33690.2     0%  system{name="bevy_render::renderer::render_system"}
   13816.4      5127    2694.8   33688.5     0%  main_render_schedule
   13097.3      5127    2554.6   23093.8     0%  schedule{name=PostUpdate}
   12848.3      5127    2506.0   33548.2     0%  schedule{name=RenderGraph}
    9136.3      5127    1782.0   10866.2     0%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    8635.9     22396     385.6    4542.0     0%  schedule{name=Core2d}
    6565.6      5127    1280.6  166091.9     3%  sub app{name=RenderExtractApp}
    5824.6      5127    1136.1   49575.4     1%  schedule{name=ExtractSchedule}
    5414.4      5127    1056.1    6760.9     0%  schedule{name=RunFixedMainLoop}
    5291.2   2615789       2.0    4912.9     0%  multithreaded executor
    4906.8      5127     957.0    6572.4     0%  system{name="bevy_time::fixed::run_fixed_main_schedule"}
    4836.6      5853     826.3    5189.3     0%  schedule{name=FixedMain}
    4422.5      5853     755.6    4212.6     0%  schedule{name=FixedPostUpdate}
    3065.5      5853     523.8    3850.0     0%  system{name="avian2d::schedule::run_physics_schedule"}
    3010.9      3100     971.3    3834.3     0%  schedule{name=PhysicsSchedule}
    2798.9      5127     545.9   31636.5     1%  system{name="bevy_core_pipeline::schedule::submit_pending_command_buffers"}
    2456.7         1 2456727.0 2456727.0   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
    2454.3      5126     478.8    3033.6     0%  camera_schedule{camera="Camera 0 (500v0)"}
    2252.7      5127     439.4    6285.6     0%  schedule{name=Last}
    2031.9      5126     396.4    4555.3     0%  camera_schedule{camera="Camera 9 (501v0)"}
    1819.6     22396      81.2    1535.9     0%  RenderContextState::apply{system=bevy_core_pipeline::core_2d::main_transparent_pass_2d_nod
    1622.7      5127     316.5     910.6     0%  system{name="bevy_render::extract_plugin::apply_extract_commands"}
    1587.0      5126     309.6    3908.6     0%  camera_schedule{camera="Camera 7 (502v0)"}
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
   90593.6      17673.4      5127    5953.2  update
   84043.8      16395.6      5127    5147.5  main app
   84013.9      16389.8      5127    5144.6  schedule{name=Main}
   36274.8       7076.6      5127     772.9  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 5441 frames, summing to 16.91ms:

```text
   13.10 ms   77.5%  outside
    1.40 ms    8.3%  PreUpdate
    1.13 ms    6.7%  Update
    0.76 ms    4.5%  PostUpdate
    0.24 ms    1.4%  RunFixedMainLoop
    0.15 ms    0.9%  Last
    0.08 ms    0.5%  First
    0.03 ms    0.2%  SpawnScene
    0.02 ms    0.1%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   13.10     7.26     0.55   outside
    1.40     1.65     1.18   PreUpdate
    1.13     1.46     1.29   Update
    0.76     1.18     1.55   PostUpdate
    0.24     0.40     1.64   RunFixedMainLoop
    0.15     0.17     1.14   Last
    0.08     0.13     1.63   First
    0.03     0.03     1.10   SpawnScene
    0.02     0.02     1.06   StateTransition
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
  98.8%  the game itself
   1.2%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 98.8%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  79.5%  game binary + its Rust/C deps
  15.3%  kernel
   5.0%  GPU driver / graphics stack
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
     4.23%  sprite-sheet-wa  libc.so.6                         [.] __memcmp_evex_movbe                                                                                                                  
     2.04%  sprite-sheet-wa  smash_match_profile               [.] _RINvMs_NtNtNtCsgFX3jaOk65H_5alloc11collections5btree6searchINtNtB7_4node7NodeRefNtNtBY_6marker3MutNtNtBb_6string6StringINtNtB7_3map8
     1.97%  smash_match_pro  smash_match_profile               [.] _RNvXNtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor15single_threadedNtB2_22SingleThreadedExecutorNtB4_14SystemExecutor3run           
     1.11%  smash_match_pro  smash_match_profile               [.] _mi_page_malloc_zero                                                                                                                 
     1.10%  sprite-sheet-wa  smash_match_profile               [.] _RNvMsi_NtNtNtCsgFX3jaOk65H_5alloc11collections5btree3mapINtB5_8BTreeMapNtNtBb_6string6StringB17_E6insertCs2mynKJEWxKj_21ambition_pla
     1.09%  sprite-sheet-wa  [kernel.kallsyms]                 [k] _copy_to_iter                                                                                                                        
     1.08%  Compute Task Po  libc.so.6                         [.] __memmove_evex_unaligned_erms                                                                                                        
     1.01%  Compute Task Po  smash_match_profile               [.] _RNvMs1_NtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                                   
     0.76%  Compute Task Po  smash_match_profile               [.] _RNvXs5_NtCscJLDsxKi8GJ_12futures_lite6futureINtB5_2OrIBH_NCNCNCNCNCNvMs0_NtCs28NoSLtwhar_10bevy_tasks9task_poolNtB19_8TaskPool12new_
     0.62%  smash_match_pro  libc.so.6                         [.] __memmove_evex_unaligned_erms                                                                                                        
     0.58%  Compute Task Po  smash_match_profile               [.] _mi_page_malloc_zero                                                                                                                 
     0.56%  sprite-sheet-wa  smash_match_profile               [.] _RNvMs1_NtNtCs2mynKJEWxKj_21ambition_platformer2d7content13sprite_reloadNtB5_7Scanner4look                                           
     0.55%  Compute Task Po  smash_match_profile               [.] _RNvMs2_Cs5qfZyUtJKxp_16concurrent_queueINtB5_15ConcurrentQueueNtNtCs9Rcz90M69zT_10async_task8runnable8RunnableE3popCs28NoSLtwhar_10b
     0.47%  sprite-sheet-wa  smash_match_profile               [.] _RNvXsk_NtNtNtCsgFX3jaOk65H_5alloc11collections5btree3mapINtB5_4IterNtNtBb_6string6StringNtCs9b0itq4e6HQ_23ambition_entity_catalog15H
     0.45%  Compute Task Po  smash_match_profile               [.] _RNvMsd_CsjFFWrCkEdj5_14async_executorNtB5_6Ticker5sleep                                                                             
     0.44%  smash_match_pro  libc.so.6                         [.] __memcmp_evex_movbe                                                                                                                  
     0.43%  cpal_alsa_out    smash_match_profile               [.] _RNvXs_NtNtNtCsbRCzrSQZqZg_4kira5sound12static_sound5soundNtB4_11StaticSoundNtB8_5Sound7process                                      
     0.42%  smash_match_pro  smash_match_profile               [.] mi_free                                                                                                                              
     0.41%  Compute Task Po  smash_match_profile               [.] _mi_page_free_collect                                                                                                                
     0.41%  Compute Task Po  smash_match_profile               [.] _RNvMNtCs5qfZyUtJKxp_16concurrent_queue7boundedINtB2_7BoundedNtNtCs9Rcz90M69zT_10async_task8runnable8RunnableE3popCs28NoSLtwhar_10bev
     0.41%  sprite-sheet-wa  smash_match_profile               [.] _RNvXsi_NtCs8ZKwes1zzDd_3std4pathNtB5_10ComponentsNtNtNtNtCskADBYZwJmSU_4core4iter6traits8iterator8Iterator4next                     
     0.40%  Compute Task Po  smash_match_profile               [.] _RNvMs0_CsiQd8IESJLk0_11fixedbitsetNtB5_11FixedBitSet11is_disjoint                                                                   
     0.37%  Compute Task Po  smash_match_profile               [.] _RNvNtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace10run_unsafe                                        
     0.36%  sprite-sheet-wa  smash_match_profile               [.] _mi_page_malloc_zero                                                                                                                 
     0.35%  Compute Task Po  [kernel.kallsyms]                 [k] psi_group_change                                                                                                                     
     0.32%  smash_match_pro  smash_match_profile               [.] _RINvNtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace12readonly_runbEB8_                                
     0.32%  Compute Task Po  [kernel.kallsyms]                 [k] futex_wake                                                                                                                           
     0.31%  Compute Task Po  smash_match_profile               [.] _RNvMNtCs5qfZyUtJKxp_16concurrent_queue7boundedINtB2_7BoundedINtNtCs9Rcz90M69zT_10async_task4task12FallibleTaskINtNtCskADBYZwJmSU_4co
     0.28%  smash_match_pro  smash_match_profile               [.] _RNvMs_NtNtCsC5QvuQdLl2_8bevy_ecs6bundle6insertNtNtB6_4info10BundleInfo28insert_bundle_into_archetype                                
     0.28%  sprite-sheet-wa  smash_match_profile               [.] _RNvMs4_NtNtNtNtCsgFX3jaOk65H_5alloc11collections5btree3map5entryINtB5_11VacantEntryNtNtBd_6string6StringB1j_E12insert_entryCs2mynKJE
     0.28%  smash_match_pro  [kernel.kallsyms]                 [k] psi_group_change                                                                                                                     
     0.26%  sprite-sheet-wa  smash_match_profile               [.] _RNvXNtNtCsgFX3jaOk65H_5alloc3vec21spec_from_iter_nestedINtB4_3VecNtNtB6_6string6StringEINtB2_18SpecFromIterNestedB11_INtNtNtNtCskADB
     0.25%  smash_match_pro  smash_match_profile               [.] _RNvMs2_NtNtCsC5QvuQdLl2_8bevy_ecs5world17unsafe_world_cellNtB5_15UnsafeWorldCell23get_resource_with_ticks                           
     0.25%  Compute Task Po  smash_match_profile               [.] _RNvMNtNtNtNtCs8ZKwes1zzDd_3std3sys4sync5mutex5futexNtB2_5Mutex14lock_contended                                                      
     0.25%  smash_match_pro  smash_match_profile               [.] _RNvMs1_NtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                                   
```

## Assets and render resources

- Decoded images: 137 → 1233 (550.6 MP, 2202.6 MB of decode work).
- Images resident at end: 853.
- **Resident image BYTES at end: 2208.6 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **450 images (228.0 MP)** at 10.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ 86 GENERATED image(s) were allocated during gameplay (111.8 MP) — atlases or render targets, not content. Real cost, but nothing to demand earlier.

⚠ FIRST ROOM: 42 notable decode(s) (99.2 MP) landed AFTER the first `room-loaded` (frame 54) within a second — in the open. The neighbour PREFETCH is expected here (one ration per neighbouring room, by design; the hub's basement brings `ai_slop`); the player's own sheet or one of the room's placed characters is NOT — that is the first-room cover failing:

```text
   1.4MP  f     60  content://ambition_shared/__art/bundles/a88b44bfc129aed8facb53f1fb3b4398f538948e3d64cee7318841daf676c48f/runtime/full/sprites/amber_vault_room_spritesheet.png
   3.2MP  f     62  content://ambition_shared/__art/bundles/209ec031f774c0e3f012064b094e2d82ebc1a32f731c6009d4735bbd3858aee3/runtime/full/sprites/point_lighthouse_spritesheet.png
   2.6MP  f     63  content://ambition_shared/__art/bundles/70e42d70e190b3e4e0987176cec6bf77c5ab33b051b1c2c8d269a76956108a45/runtime/full/sprites/port_brig_spritesheet.png
   2.5MP  f     66  content://ambition_shared/__art/bundles/e071a6f3a91ff0a75b02a342ab5f723ac4ba596bd0d45e20671996be4dd22efd/runtime/full/sprites/port_gantry_spritesheet.png
   4.5MP  f     67  content://ambition_shared/__art/bundles/167477b208f69439124209c24609036f5a6061d929977ba79e41415218a70f0c/runtime/full/sprites/terminus_hall_spritesheet.png
   1.4MP  f     67  content://ambition_shared/__art/bundles/7a59d69edda556320ba6919d1b2bbf378d920d03529cc5facde52c5807138f87/runtime/full/sprites/port_harbour_house_spritesheet.png
   1.2MP  f     69  content://ambition_shared/__art/bundles/49d4b5422eedc5d3c904e775294e57384f026d16c0977d4c17e5df33f3812ae5/runtime/full/sprites/port_tavern_front_spritesheet.png
   1.4MP  f     70  content://ambition_shared/__art/bundles/d62b73e891247880a6344b9a51711468a6cd2a889877bbd586694cf339b695dc/runtime/full/sprites/bakery_room_spritesheet.png
```

⚠ 91 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

✔ No notable texture decoded while gameplay was live.

Textures decoded more than once:

```text
  87x  <runtime-generated>
```

## Collection status

- `warm-build`: 0
- `perf-record`: 0
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 35551104 bytes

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
| `perf-report-active.txt` | native symbols restricted to the live-match interval | yes | yes |
| `perf-report-active-by-dso.txt` | live-match-only shared-object CPU proportions | yes | yes |
| `perf-report-active-by-thread.txt` | live-match-only thread CPU proportions | yes | yes |
| `match-window.json` | primary pass live-start/end markers and native filter bounds | yes | yes |
| `tracy_diagnostic` | second launch: Tracy build, stderr, and diagnostic metadata | yes | yes |
| `perf-report-by-dso.txt` | which shared object owned the CPU | yes | yes |
| `game-stderr-stamped.txt` | the game's own log, stamped with seconds since launch | yes | yes |
| `perf.data` | the raw perf capture | yes | no |

