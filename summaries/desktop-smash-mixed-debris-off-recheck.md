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
| run command | `/home/joncrall/code/ambition/target/profiling/smash_match_profile --window --fighters 4 --cast mixed-v1 --stocks 40 --debris off --seconds 90 ` |
| host | `toothbrush` |
| kernel | `Linux toothbrush 6.8.0-147-generic #147-Ubuntu SMP PREEMPT_DYNAMIC Thu Sep 24 11:33:16 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `smash-match-4p-mixed-v1-40stocks-no-debris` |

**Two-pass timed Smash capture.** The primary frame, census, and native
`perf` reports come from a separate build **without Tracy**. The
`tracy_diagnostic/` directory is a second launch built with the `profile`
feature for per-system zone analysis. Do not combine their absolute
frame-time or CPU percentages as if they were the same run.
No native recorder remains active during Tracy shutdown/export.
If the primary pass lacks GPU/render diagnostics, inspect the second
pass at `tracy_diagnostic/render_diagnostics.csv`.

- Active match in primary capture: **6.2–96.2s** (90.0s).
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

Observed span of the game's own log: **96.6s**.

## Frame time

91 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      2.4      81     8.9     2.4    14.6   140.2    162.8
     63.5     337     3.0     2.7     4.0     4.7     19.7
     69.5     350     2.9     2.6     4.0     4.8     19.0
      3.4     229     4.3     3.2    10.5    16.1     18.9
     74.5     338     3.0     2.7     4.2     5.3     17.0
     16.4     307     3.3     3.0     5.1     6.6     15.8
     14.4     321     3.1     2.8     4.4     5.8     15.6
     73.5     347     2.9     2.6     4.0     4.9     14.8
```

Full series: `frame_times.csv`.

4 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
    5.786s     162.8 ms
    5.549s     146.0 ms
    6.067s     123.1 ms
    5.403s      46.6 ms
```

Full list: `frame_spikes.csv`.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1463 images / 629.9 MP in total; 210 were notable enough to print.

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
      1.3        4       3      1       0      1
      5.4       10       3      1       0      1
      9.4        6       3      1       0      1
     13.4        8       3      1       0      1
     17.4        8       3      1       0      1
     21.4        6       3      1       0      1
     25.4        8       3      1       0      1
     29.4        9       3      1       0      1
     33.4       11       3      1       0      1
     37.4        9       3      1       0      1
     41.4        9       5      1       2      1
     45.5       11       4      1       1      1
     49.5        9       3      1       0      1
     53.5       15       5      1       2      1
     57.5       10       3      1       0      1
     61.5       12       3      1       0      1
     65.5        8       3      1       0      1
     69.5       12       3      1       0      1
     73.5       10       3      1       0      1
     77.5        8       3      1       0      1
     81.5       14       3      1       0      1
     85.5       12       3      1       0      1
     89.5        8       3      1       0      1
```

Peak world-rendering cameras: **1** at t=1.3s.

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

Peak active portal capture rigs: **0** of 0 at t=1.3s.

```text
        t  rigs  active  budget
      1.3     0       0  captures<=2
      8.4     0       0  captures<=2
     15.4     0       0  captures<=2
     22.4     0       0  captures<=2
     29.4     0       0  captures<=2
     36.4     0       0  captures<=2
     43.4     0       0  captures<=2
     50.5     0       0  captures<=2
     57.5     0       0  captures<=2
     64.5     0       0  captures<=2
     71.5     0       0  captures<=2
     78.5     0       0  captures<=2
     85.5     0       0  captures<=2
     92.5     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **11** (largest dimension 1152px) at t=53.5s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1695        0        0
       end       4096        2132        4        0
      peak       4096        2132        5        0
```

Entity count rose by 2048 and then held flat at 4096 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **386** (290 visible), text2d 15, per-view projections 8 at t=30.4s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **3864** in 36 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.024          0.030       91  render/msaa_writeback/elapsed_gpu
         0.020          0.090       91  render/ui/elapsed_gpu
         0.014          0.022       91  render/ui/elapsed_cpu
         0.012          0.065       90  render/main_opaque_pass_2d/elapsed_cpu
         0.011          0.012       91  render/upscaling/elapsed_gpu
         0.006          0.027       90  render/main_opaque_pass_2d/elapsed_gpu
         0.003          0.012       91  render/main_transparent_pass_2d/elapsed_gpu
         0.002          0.005       91  render/msaa_writeback/elapsed_cpu
         0.002          0.004       91  render/upscaling/elapsed_cpu
         0.001          0.005       91  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
    375200.133    1327104.000       90  render/main_opaque_pass_2d/fragment_shader_invocations
    241689.385    8777320.000       91  render/ui/fragment_shader_invocations
       283.648       8664.000       91  render/main_transparent_pass_2d/fragment_shader_invocations
       281.956        290.000       91  render/ui/vertex_shader_invocations
       139.978        144.000       91  render/ui/clipper_primitives_out
       139.978        144.000       91  render/ui/clipper_invocations
         6.933         70.000       90  render/main_opaque_pass_2d/vertex_shader_invocations
         4.756         64.000       90  render/main_opaque_pass_2d/clipper_invocations
         4.756         64.000       90  render/main_opaque_pass_2d/clipper_primitives_out
         1.055         32.000       91  render/main_transparent_pass_2d/vertex_shader_invocations
         0.989         30.000       91  render/main_transparent_pass_2d/clipper_invocations
         0.989         30.000       91  render/main_transparent_pass_2d/clipper_primitives_out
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
   94031.7         1 94031731.9 94031731.9   100%  bevy_app
   93949.8         1 93949780.5 93949780.5   100%  render thread
   92143.9      5070   18174.3 1436320.8     2%  update
   85225.8      5070   16809.8 1314050.5     2%  main app
   85194.2      5070   16803.6 1314044.3     2%  schedule{name=Main}
   38260.3      5070    7546.4  143956.3     0%  schedule{name=PreUpdate}
   34940.1      5070    6891.5  210766.2     1%  sub app{name=RenderApp}
   34882.9      5070    6880.2  210760.5     1%  schedule{name=RenderRecovery}
   34626.4      5070    6829.7  210671.2     1%  system{name="bevy_render::run_render_schedule"}
   34455.4      5070    6795.9  210620.2     1%  schedule{name=Render}
   30531.5      5070    6022.0  142147.2     0%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
   30099.4      5426    5547.2  141794.5     0%  ggrs{name="HandleRequests"}
   30015.5      5426    5531.8  141775.3     0%  schedule{name="AdvanceWorld"}
   29947.8      5426    5519.3  141739.6     0%  schedule{name=AdvanceWorld}
   29657.0      5426    5465.7  141542.3     0%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
   29604.7      5426    5456.1  141534.7     0%  schedule{name=GgrsSchedule}
   25087.4      5070    4948.2  624567.4     2%  schedule{name=Update}
   14879.8      5070    2934.9   18053.0     0%  system{name="bevy_render::renderer::render_system"}
   14861.2      5070    2931.2   18050.3     0%  main_render_schedule
   13793.2      5070    2720.5   17755.1     0%  schedule{name=RenderGraph}
   13700.2      5070    2702.2   32929.5     0%  schedule{name=PostUpdate}
    9842.8      5070    1941.4    8779.6     0%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    9304.7     22252     418.1    6221.2     0%  schedule{name=Core2d}
    6853.2      5070    1351.7  176122.1     3%  sub app{name=RenderExtractApp}
    6086.3      5070    1200.5   86246.8     1%  schedule{name=ExtractSchedule}
    5496.1   2603764       2.1    3838.5     0%  multithreaded executor
    2972.4      5070     586.3   16643.1     1%  system{name="bevy_core_pipeline::schedule::submit_pending_command_buffers"}
    2608.9      5069     514.7    3658.6     0%  camera_schedule{camera="Camera 0 (500v0)"}
    2348.6      5070     463.2   10515.6     0%  schedule{name=Last}
    2210.7      5069     436.1    3947.2     0%  camera_schedule{camera="Camera 9 (501v0)"}
    1965.0     22252      88.3    3573.1     0%  RenderContextState::apply{system=bevy_core_pipeline::core_2d::main_transparent_pass_2d_nod
    1893.8         1 1893775.0 1893775.0   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
    1765.5      5070     348.2    2592.9     0%  schedule{name=RunFixedMainLoop}
    1720.4      5069     339.4    4095.4     0%  camera_schedule{camera="Camera 7 (502v0)"}
    1701.6      5070     335.6    2661.4     0%  system{name="bevy_render::extract_plugin::apply_extract_commands"}
    1240.4      5070     244.7    2475.7     0%  system{name="bevy_time::fixed::run_fixed_main_schedule"}
    1220.3     10140     120.3    2012.1     0%  schedule{name=First}
    1169.6      5864     199.5    1336.9     0%  schedule{name=FixedMain}
    1153.3      2360     488.7   16620.6     1%  queue_submit{count=10}
    1119.7      5426     206.4    4576.7     0%  system{name="ambition_platformer2d_actor_monolith::body::actors::update::tick_actor_brains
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
   90707.6      17894.6      5070    6879.9  update
   83911.8      16553.9      5070    5976.9  main app
   83880.1      16547.7      5070    5973.5  schedule{name=Main}
   38116.3       7519.5      5070     825.4  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 30509 frames, summing to 2.99ms:

```text
    0.99 ms   33.2%  Update
    0.69 ms   23.1%  PostUpdate
    0.60 ms   20.1%  outside
    0.51 ms   17.1%  PreUpdate
    0.08 ms    2.7%  Last
    0.04 ms    1.2%  First
    0.03 ms    1.1%  RunFixedMainLoop
    0.03 ms    0.9%  SpawnScene
    0.01 ms    0.5%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    0.99     2.90     2.92   Update
    0.69     1.61     2.34   PostUpdate
    0.60     1.55     2.57   outside
    0.51     1.69     3.29   PreUpdate
    0.08     0.12     1.53   Last
    0.04     0.06     1.78   First
    0.03     0.09     2.74   RunFixedMainLoop
    0.03     0.06     2.09   SpawnScene
    0.01     0.04     2.53   StateTransition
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
  99.7%  the game itself
   0.3%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.7%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  77.5%  game binary + its Rust/C deps
  16.4%  kernel
   6.1%  GPU driver / graphics stack
   0.0%  audio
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
     2.03%  smash_match_pro  smash_match_profile               [.] _RNvXNtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor15single_threadedNtB2_22SingleThreadedExecutorNtB4_14SystemExecutor3run           
     1.70%  Compute Task Po  smash_match_profile               [.] _RNvMs1_NtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                                   
     1.28%  smash_match_pro  smash_match_profile               [.] _mi_page_malloc_zero                                                                                                                 
     1.26%  sprite-sheet-wa  libc.so.6                         [.] __memcmp_evex_movbe                                                                                                                  
     0.98%  Compute Task Po  smash_match_profile               [.] _RNvXs5_NtCscJLDsxKi8GJ_12futures_lite6futureINtB5_2OrIBH_NCNCNCNCNCNvMs0_NtCs28NoSLtwhar_10bevy_tasks9task_poolNtB19_8TaskPool12new_
     0.82%  Compute Task Po  smash_match_profile               [.] _RNvMNtCs5qfZyUtJKxp_16concurrent_queue7boundedINtB2_7BoundedNtNtCs9Rcz90M69zT_10async_task8runnable8RunnableE3popCs28NoSLtwhar_10bev
     0.78%  Compute Task Po  smash_match_profile               [.] _mi_page_malloc_zero                                                                                                                 
     0.76%  Compute Task Po  smash_match_profile               [.] _RNvMs2_Cs5qfZyUtJKxp_16concurrent_queueINtB5_15ConcurrentQueueNtNtCs9Rcz90M69zT_10async_task8runnable8RunnableE3popCs28NoSLtwhar_10b
     0.74%  Compute Task Po  libc.so.6                         [.] __memmove_evex_unaligned_erms                                                                                                        
     0.66%  Compute Task Po  smash_match_profile               [.] _RNvMs0_CsiQd8IESJLk0_11fixedbitsetNtB5_11FixedBitSet11is_disjoint                                                                   
     0.64%  Compute Task Po  smash_match_profile               [.] _RNvNtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace10run_unsafe                                        
     0.63%  Compute Task Po  smash_match_profile               [.] _RNvMsd_CsjFFWrCkEdj5_14async_executorNtB5_6Ticker5sleep                                                                             
     0.57%  smash_match_pro  libc.so.6                         [.] __memmove_evex_unaligned_erms                                                                                                        
     0.56%  sprite-sheet-wa  smash_match_profile               [.] _RINvMs_NtNtNtCsgFX3jaOk65H_5alloc11collections5btree6searchINtNtB7_4node7NodeRefNtNtBY_6marker3MutNtNtBb_6string6StringINtNtB7_3map8
     0.55%  Compute Task Po  smash_match_profile               [.] _mi_page_free_collect                                                                                                                
     0.54%  smash_match_pro  smash_match_profile               [.] _RINvNtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace12readonly_runbEB8_                                
     0.52%  Compute Task Po  [kernel.kallsyms]                 [k] psi_group_change                                                                                                                     
     0.48%  Compute Task Po  [kernel.kallsyms]                 [k] try_to_wake_up                                                                                                                       
     0.46%  Compute Task Po  smash_match_profile               [.] _RNvMNtNtNtNtCs8ZKwes1zzDd_3std3sys4sync5mutex5futexNtB2_5Mutex14lock_contended                                                      
     0.44%  smash_match_pro  smash_match_profile               [.] mi_free                                                                                                                              
     0.44%  smash_match_pro  libc.so.6                         [.] __memcmp_evex_movbe                                                                                                                  
     0.43%  Compute Task Po  [kernel.kallsyms]                 [k] futex_wake                                                                                                                           
     0.39%  Compute Task Po  smash_match_profile               [.] _RNvMs1_NtCs9Rcz90M69zT_10async_task3rawINtB5_7RawTaskINtCsjFFWrCkEdj5_14async_executor15AsyncCallOnDropINtNtCscJLDsxKi8GJ_12futures_
     0.37%  Compute Task Po  smash_match_profile               [.] _RNvMsb_CsjFFWrCkEdj5_14async_executorNtB5_5State6active                                                                             
     0.36%  smash_match_pro  smash_match_profile               [.] _RNvMs1_NtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                                   
     0.35%  Compute Task Po  smash_match_profile               [.] _RINvCsjFFWrCkEdj5_14async_executor5stealNtNtCs9Rcz90M69zT_10async_task8runnable8RunnableECs28NoSLtwhar_10bevy_tasks                 
     0.34%  Compute Task Po  smash_match_profile               [.] _RINvMNtCs5qfZyUtJKxp_16concurrent_queue7boundedINtB3_7BoundedNtNtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor14multi_threaded12Syste
     0.34%  smash_match_pro  smash_match_profile               [.] _RNvXs8_NtCs9Rcz90M69zT_10async_task4taskINtB5_12FallibleTaskINtNtCskADBYZwJmSU_4core6result6ResultuINtNtCsgFX3jaOk65H_5alloc5boxed3B
     0.31%  Compute Task Po  smash_match_profile               [.] _RNvMNtCs5qfZyUtJKxp_16concurrent_queue7boundedINtB2_7BoundedINtNtCs9Rcz90M69zT_10async_task4task12FallibleTaskINtNtCskADBYZwJmSU_4co
     0.31%  Compute Task Po  [kernel.kallsyms]                 [k] _raw_spin_lock                                                                                                                       
     0.30%  sprite-sheet-wa  smash_match_profile               [.] _RNvMsi_NtNtNtCsgFX3jaOk65H_5alloc11collections5btree3mapINtB5_8BTreeMapNtNtBb_6string6StringB17_E6insertCs2mynKJEWxKj_21ambition_pla
     0.29%  Compute Task Po  libc.so.6                         [.] syscall                                                                                                                              
     0.28%  sprite-sheet-wa  [kernel.kallsyms]                 [k] _copy_to_iter                                                                                                                        
     0.28%  Compute Task Po  [kernel.kallsyms]                 [k] clear_bhb_loop                                                                                                                       
     0.26%  Compute Task Po  [kernel.kallsyms]                 [k] native_write_msr                                                                                                                     
```

## Assets and render resources

- Decoded images: 139 → 1463 (629.9 MP, 2519.8 MB of decode work).
- Images resident at end: 854.
- **Resident image BYTES at end: 2519.8 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **832 images (371.5 MP)** at 5.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ 108 GENERATED image(s) were allocated during gameplay (140.4 MP) — atlases or render targets, not content. Real cost, but nothing to demand earlier.

⚠ FIRST ROOM: 90 notable decode(s) (224.4 MP) landed AFTER the first `room-loaded` (frame 77) within a second — in the open. The neighbour PREFETCH is expected here (one ration per neighbouring room, by design; the hub's basement brings `ai_slop`); the player's own sheet or one of the room's placed characters is NOT — that is the first-room cover failing:

```text
   1.4MP  f     81  content://ambition_shared/__art/bundles/d62b73e891247880a6344b9a51711468a6cd2a889877bbd586694cf339b695dc/runtime/full/sprites/bakery_room_spritesheet.png
   4.9MP  f     81  content://ambition_shared/__art/bundles/7625b5096634050b370f8eceacb54249d5569c5cd70fbce45582635b3c953be2/runtime/full/sprites/eureka_observatory_room_spritesheet.png
   1.1MP  f     81  content://ambition_shared/__art/bundles/e9b2b9177a17424f4d9bbe814290d8f3555e4969d9345fdb84aab56d14186d12/runtime/full/sprites/hoard_room_spritesheet.png
   1.3MP  f     81  content://ambition_shared/__art/bundles/7b2e18c59fd353969aa1ef3a7dab32478b27a46fb01246109215292bfac1350c/runtime/full/sprites/castle_cells_room_spritesheet.png
   2.2MP  f     81  content://ambition_shared/__art/bundles/3920363fd27f86e8aeecd4c31484c44d0eb651e370a37ba648ef60ffe20086d3/runtime/full/sprites/eureka_patent_room_spritesheet.png
   1.1MP  f     81  content://ambition_shared/__art/bundles/c4e6e4eed3b6b5dd19bc8ea687bb61e3e2e280cd78771c3899aeecddd2cc05c0/runtime/full/sprites/eureka_range_tower_spritesheet.png
   1.7MP  f     81  content://ambition_shared/__art/bundles/cae0fd7bc351b2c87cd37b630551ea98a1d6f9b3e01db40e58db4a7a57bcf11c/runtime/full/sprites/inn_room_spritesheet.png
   1.7MP  f     81  content://ambition_shared/__art/bundles/5bbbec296222fe797dcca2fb9b56cf7682229d9cb7cac1403c599e1574151f93/runtime/full/sprites/castle_guild_room_spritesheet.png
```

⚠ 90 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

✔ No notable texture decoded while gameplay was live.

Textures decoded more than once:

```text
 109x  <runtime-generated>
```

## Collection status

- `warm-build`: 0
- `perf-record`: 0
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 107495416 bytes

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

