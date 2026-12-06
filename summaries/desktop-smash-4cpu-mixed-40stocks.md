# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `4f934e87e297` on `main` |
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

- Active match in primary capture: **5.2–95.2s** (90.0s).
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

Observed span of the game's own log: **95.6s**.

## Frame time

91 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      2.3      79     9.3     2.6    13.5   140.6    167.8
      3.3     241     4.1     2.9     9.4    16.6     22.0
     43.4     303     3.3     3.1     4.4     5.5     14.1
     19.3     317     3.2     2.9     4.4     6.5     13.9
     45.4     304     3.3     3.0     4.5     5.4     13.5
     75.4     311     3.2     3.0     4.7     5.8     12.6
     47.4     320     3.1     2.9     4.2     5.5     12.2
      8.3     326     3.1     2.8     4.3     6.4     11.5
```

Full series: `frame_times.csv`.

4 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
    4.726s     167.7 ms
    5.024s     140.6 ms
    4.487s     131.7 ms
    4.356s      58.5 ms
```

Full list: `frame_spikes.csv`.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1453 images / 627.6 MP in total; 210 were notable enough to print.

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
      1.2        4       3      1       0      1
      5.3       10       3      1       0      1
      9.3        6       3      1       0      1
     13.3        8       3      1       0      1
     17.3        8       3      1       0      1
     21.3        6       3      1       0      1
     25.3        8       3      1       0      1
     29.3       11       3      1       0      1
     33.3       11       3      1       0      1
     37.3        9       3      1       0      1
     41.3        9       5      1       2      1
     45.4       11       4      1       1      1
     49.4        9       3      1       0      1
     53.4       15       5      1       2      1
     57.4       10       3      1       0      1
     61.4       12       3      1       0      1
     65.4        8       3      1       0      1
     69.4       12       5      1       2      1
     73.4       10       3      1       0      1
     77.4       10       3      1       0      1
     81.4       14       3      1       0      1
     85.4       12       3      1       0      1
     89.4        8       3      1       0      1
```

Peak world-rendering cameras: **1** at t=1.2s.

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

Peak active portal capture rigs: **0** of 0 at t=1.2s.

```text
        t  rigs  active  budget
      1.2     0       0  captures<=2
      8.3     0       0  captures<=2
     15.3     0       0  captures<=2
     22.3     0       0  captures<=2
     29.3     0       0  captures<=2
     36.3     0       0  captures<=2
     43.4     0       0  captures<=2
     50.4     0       0  captures<=2
     57.4     0       0  captures<=2
     64.4     0       0  captures<=2
     71.4     0       0  captures<=2
     78.4     0       0  captures<=2
     85.4     0       0  captures<=2
     92.4     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **11** (largest dimension 1152px) at t=53.4s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       2048        1694        0        0
       end       4096        2154        4        0
      peak       4096        2154        5        0
```

Entity count rose by 2048 and then held flat at 4096 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **399** (289 visible), text2d 15, per-view projections 8 at t=30.3s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **3870** in 36 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.024          0.028       91  render/msaa_writeback/elapsed_gpu
         0.020          0.130       91  render/ui/elapsed_gpu
         0.014          0.035       91  render/ui/elapsed_cpu
         0.013          0.082       90  render/main_opaque_pass_2d/elapsed_cpu
         0.012          0.040       91  render/upscaling/elapsed_gpu
         0.006          0.026       90  render/main_opaque_pass_2d/elapsed_gpu
         0.003          0.004       91  render/main_transparent_pass_2d/elapsed_gpu
         0.002          0.009       91  render/msaa_writeback/elapsed_cpu
         0.001          0.004       91  render/upscaling/elapsed_cpu
         0.001          0.005       91  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
    347552.122    1327104.000       90  render/main_opaque_pass_2d/fragment_shader_invocations
    292098.121   13365348.000       91  render/ui/fragment_shader_invocations
       289.253        926.000       91  render/ui/vertex_shader_invocations
       284.769       8683.000       91  render/main_transparent_pass_2d/fragment_shader_invocations
       143.626        462.000       91  render/ui/clipper_primitives_out
       143.626        462.000       91  render/ui/clipper_invocations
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
   92130.7         1 92130684.8 92130684.8   100%  bevy_app
   92050.2         1 92050195.3 92050195.3   100%  render thread
   91139.9      5033   18108.5  678366.3     1%  update
   84820.0      5033   16852.8  634647.2     1%  main app
   84790.9      5033   16847.0  634639.1     1%  schedule{name=Main}
   36766.0      5033    7305.0   91010.3     0%  schedule{name=PreUpdate}
   32393.7      5033    6436.3  164885.6     1%  sub app{name=RenderApp}
   32340.8      5033    6425.7  164876.1     1%  schedule{name=RenderRecovery}
   32115.0      5033    6380.9  164766.6     1%  system{name="bevy_render::run_render_schedule"}
   31952.9      5033    6348.7  164713.1     1%  schedule{name=Render}
   29228.9      5033    5807.4   90094.9     0%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
   28815.5      5421    5315.5   89984.4     0%  ggrs{name="HandleRequests"}
   28729.0      5421    5299.6   89976.2     0%  schedule{name="AdvanceWorld"}
   28661.3      5421    5287.1   89954.6     0%  schedule{name=AdvanceWorld}
   28379.9      5421    5235.2   89872.4     0%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
   28331.3      5421    5226.2   89867.0     0%  schedule{name=GgrsSchedule}
   23743.7      5033    4717.6  355475.2     1%  schedule{name=Update}
   13771.5      5033    2736.2   11073.5     0%  system{name="bevy_render::renderer::render_system"}
   13753.8      5033    2732.7   11068.8     0%  main_render_schedule
   13065.8      5033    2596.0   23269.0     0%  schedule{name=PostUpdate}
   12776.4      5033    2538.5   10625.5     0%  schedule{name=RenderGraph}
    9057.7      5033    1799.7    6362.3     0%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    8564.2     22159     386.5    4293.9     0%  schedule{name=Core2d}
    6255.9      5033    1243.0  140355.8     2%  sub app{name=RenderExtractApp}
    5587.1      5033    1110.1   44045.7     1%  schedule{name=ExtractSchedule}
    5462.6      5033    1085.4    5285.7     0%  schedule{name=RunFixedMainLoop}
    5033.6   2587886       1.9    2417.4     0%  multithreaded executor
    4948.8      5033     983.3    5098.4     0%  system{name="bevy_time::fixed::run_fixed_main_schedule"}
    4876.9      5844     834.5    4485.5     0%  schedule{name=FixedMain}
    4466.2      5844     764.2    4381.7     0%  schedule{name=FixedPostUpdate}
    3093.9      5844     529.4    3102.2     0%  system{name="avian2d::schedule::run_physics_schedule"}
    3036.9      3097     980.6    3082.6     0%  schedule{name=PhysicsSchedule}
    2816.3      5033     559.6    2559.9     0%  system{name="bevy_core_pipeline::schedule::submit_pending_command_buffers"}
    2394.8      5032     475.9    4310.4     0%  camera_schedule{camera="Camera 0 (500v0)"}
    2238.9      5033     444.8    6033.0     0%  schedule{name=Last}
    2021.9      5032     401.8    4121.2     0%  camera_schedule{camera="Camera 9 (501v0)"}
    1847.4     22159      83.4    1804.2     0%  RenderContextState::apply{system=bevy_core_pipeline::core_2d::main_transparent_pass_2d_nod
    1620.2      5033     321.9     929.0     0%  system{name="bevy_render::extract_plugin::apply_extract_commands"}
    1553.2      5032     308.7    2260.3     0%  camera_schedule{camera="Camera 7 (502v0)"}
    1549.4      3097     500.3    2436.3     0%  system{name="avian2d::dynamics::solver::schedule::run_substep_schedule"}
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
   90461.5      17977.3      5033    6109.4  update
   84185.3      16730.0      5033    5416.4  main app
   84156.3      16724.2      5033    5411.1  schedule{name=Main}
   36675.0       7288.4      5033     736.5  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 28823 frames, summing to 3.17ms:

```text
    1.05 ms   33.2%  Update
    0.71 ms   22.4%  PostUpdate
    0.59 ms   18.8%  outside
    0.56 ms   17.6%  PreUpdate
    0.09 ms    2.7%  RunFixedMainLoop
    0.08 ms    2.6%  Last
    0.04 ms    1.3%  First
    0.03 ms    0.9%  SpawnScene
    0.01 ms    0.5%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    1.05     2.92     2.78   Update
    0.71     1.58     2.22   PostUpdate
    0.59     1.55     2.61   outside
    0.56     1.81     3.24   PreUpdate
    0.09     0.29     3.29   RunFixedMainLoop
    0.08     0.12     1.38   Last
    0.04     0.07     1.85   First
    0.03     0.06     1.95   SpawnScene
    0.01     0.04     2.38   StateTransition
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
   0.4%  audio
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
  16.5%  kernel
   5.9%  GPU driver / graphics stack
   0.0%  software rasterizer (CPU emulating a GPU)
   0.0%  audio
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
     2.00%  smash_match_pro  smash_match_profile               [.] _RNvXNtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor15single_threadedNtB2_22SingleThreadedExecutorNtB4_14SystemExecutor3run           
     1.48%  Compute Task Po  smash_match_profile               [.] _RNvMs1_NtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                                   
     1.31%  smash_match_pro  smash_match_profile               [.] _mi_page_malloc_zero                                                                                                                 
     1.24%  sprite-sheet-wa  libc.so.6                         [.] __memcmp_evex_movbe                                                                                                                  
     0.96%  Compute Task Po  smash_match_profile               [.] _RNvXs5_NtCscJLDsxKi8GJ_12futures_lite6futureINtB5_2OrIBH_NCNCNCNCNCNvMs0_NtCs28NoSLtwhar_10bevy_tasks9task_poolNtB19_8TaskPool12new_
     0.86%  Compute Task Po  smash_match_profile               [.] _mi_page_malloc_zero                                                                                                                 
     0.71%  Compute Task Po  smash_match_profile               [.] _RNvMs2_Cs5qfZyUtJKxp_16concurrent_queueINtB5_15ConcurrentQueueNtNtCs9Rcz90M69zT_10async_task8runnable8RunnableE3popCs28NoSLtwhar_10b
     0.70%  Compute Task Po  smash_match_profile               [.] _RNvMNtCs5qfZyUtJKxp_16concurrent_queue7boundedINtB2_7BoundedNtNtCs9Rcz90M69zT_10async_task8runnable8RunnableE3popCs28NoSLtwhar_10bev
     0.67%  Compute Task Po  smash_match_profile               [.] _RNvNtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace10run_unsafe                                        
     0.63%  sprite-sheet-wa  smash_match_profile               [.] _RINvMs_NtNtNtCsgFX3jaOk65H_5alloc11collections5btree6searchINtNtB7_4node7NodeRefNtNtBY_6marker3MutNtNtBb_6string6StringINtNtB7_3map8
     0.61%  Compute Task Po  libc.so.6                         [.] __memmove_evex_unaligned_erms                                                                                                        
     0.59%  Compute Task Po  smash_match_profile               [.] _RNvMNtNtNtNtCs8ZKwes1zzDd_3std3sys4sync5mutex5futexNtB2_5Mutex14lock_contended                                                      
     0.59%  smash_match_pro  libc.so.6                         [.] __memmove_evex_unaligned_erms                                                                                                        
     0.58%  Compute Task Po  smash_match_profile               [.] _RNvMs0_CsiQd8IESJLk0_11fixedbitsetNtB5_11FixedBitSet11is_disjoint                                                                   
     0.57%  Compute Task Po  smash_match_profile               [.] _RNvMsd_CsjFFWrCkEdj5_14async_executorNtB5_6Ticker5sleep                                                                             
     0.53%  Compute Task Po  [kernel.kallsyms]                 [k] try_to_wake_up                                                                                                                       
     0.51%  Compute Task Po  smash_match_profile               [.] _mi_page_free_collect                                                                                                                
     0.49%  Compute Task Po  [kernel.kallsyms]                 [k] futex_wake                                                                                                                           
     0.47%  Compute Task Po  [kernel.kallsyms]                 [k] psi_group_change                                                                                                                     
     0.46%  smash_match_pro  smash_match_profile               [.] _RNvMs1_NtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor14multi_threadedNtB5_7Context13tick_executor                                   
     0.45%  smash_match_pro  smash_match_profile               [.] mi_free                                                                                                                              
     0.44%  smash_match_pro  libc.so.6                         [.] __memcmp_evex_movbe                                                                                                                  
     0.42%  smash_match_pro  smash_match_profile               [.] _RINvNtNtNtCsC5QvuQdLl2_8bevy_ecs8schedule8executor28___rust_begin_short_backtrace12readonly_runbEB8_                                
     0.39%  sprite-sheet-wa  [kernel.kallsyms]                 [k] _copy_to_iter                                                                                                                        
     0.34%  smash_match_pro  [kernel.kallsyms]                 [k] psi_group_change                                                                                                                     
     0.33%  Compute Task Po  [kernel.kallsyms]                 [k] _raw_spin_lock                                                                                                                       
     0.33%  Compute Task Po  smash_match_profile               [.] _RNvMNtCs5qfZyUtJKxp_16concurrent_queue7boundedINtB2_7BoundedINtNtCs9Rcz90M69zT_10async_task4task12FallibleTaskINtNtCskADBYZwJmSU_4co
     0.32%  smash_match_pro  smash_match_profile               [.] _RNvMs0_NtCs6y8RcMu9aQ3_21ambition_sprite_sheet6framesNtB7_11SheetRecord18flat_index_in_page                                         
     0.32%  Compute Task Po  [kernel.kallsyms]                 [k] clear_bhb_loop                                                                                                                       
     0.31%  sprite-sheet-wa  smash_match_profile               [.] _RNvMsi_NtNtNtCsgFX3jaOk65H_5alloc11collections5btree3mapINtB5_8BTreeMapNtNtBb_6string6StringB17_E6insertCs2mynKJEWxKj_21ambition_pla
     0.31%  Compute Task Po  smash_match_profile               [.] _RNvMsb_CsjFFWrCkEdj5_14async_executorNtB5_5State6active                                                                             
     0.30%  Compute Task Po  smash_match_profile               [.] _RNvMs1_NtCs9Rcz90M69zT_10async_task3rawINtB5_7RawTaskINtCsjFFWrCkEdj5_14async_executor15AsyncCallOnDropINtNtCscJLDsxKi8GJ_12futures_
     0.29%  Compute Task Po  smash_match_profile               [.] _RINvCsjFFWrCkEdj5_14async_executor5stealNtNtCs9Rcz90M69zT_10async_task8runnable8RunnableECs28NoSLtwhar_10bevy_tasks                 
     0.28%  smash_match_pro  smash_match_profile               [.] _RNvMs0_NtCs5qfZyUtJKxp_16concurrent_queue9unboundedINtB5_9UnboundedINtNtCs9Rcz90M69zT_10async_task4task12FallibleTaskINtNtCskADBYZwJ
     0.25%  smash_match_pro  smash_match_profile               [.] _RNvXs8_NtCs9Rcz90M69zT_10async_task4taskINtB5_12FallibleTaskINtNtCskADBYZwJmSU_4core6result6ResultuINtNtCsgFX3jaOk65H_5alloc5boxed3B
```

## Assets and render resources

- Decoded images: 139 → 1453 (627.6 MP, 2510.5 MB of decode work).
- Images resident at end: 854.
- **Resident image BYTES at end: 2510.5 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **834 images (374.1 MP)** at 5.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ 108 GENERATED image(s) were allocated during gameplay (140.4 MP) — atlases or render targets, not content. Real cost, but nothing to demand earlier.

⚠ FIRST ROOM: 90 notable decode(s) (224.4 MP) landed AFTER the first `room-loaded` (frame 76) within a second — in the open. The neighbour PREFETCH is expected here (one ration per neighbouring room, by design; the hub's basement brings `ai_slop`); the player's own sheet or one of the room's placed characters is NOT — that is the first-room cover failing:

```text
   2.4MP  f     79  content://ambition_shared/__art/bundles/48d101a50c2a45a674358860dcf34cf8eedcebbbd9ff253d2d3abbc444bd85ac/runtime/full/sprites/catacombs_east_spritesheet.png
   4.1MP  f     79  content://ambition_shared/__art/bundles/c3bb3e114f14bf51680fc3db1f9e41af05c66e05cc6445b5cf61529692431ef2/runtime/full/sprites/hanoi_temple_spritesheet.png
   2.6MP  f     79  content://ambition_shared/__art/bundles/f45d089756d7bd5c1063e7c81561eacc9e9e82dcf374887bff8ea241526326a3/runtime/full/sprites/catacombs_west_spritesheet.png
   1.4MP  f     79  content://ambition_shared/__art/bundles/d62b73e891247880a6344b9a51711468a6cd2a889877bbd586694cf339b695dc/runtime/full/sprites/bakery_room_spritesheet.png
   1.8MP  f     79  content://ambition_shared/__art/bundles/6a3532230602c226a3c430262a0d45ddd79d228769e0672be71804af8116b09c/runtime/full/sprites/hill_east_spritesheet.png
   1.6MP  f     79  content://ambition_shared/__art/bundles/111c06cf11ae5067bd28e6003d7d00b16b1b43b595ff6ef2bb006ad46f25ac35/runtime/full/sprites/hill_west_spritesheet.png
   1.3MP  f     79  content://ambition_shared/__art/bundles/7b2e18c59fd353969aa1ef3a7dab32478b27a46fb01246109215292bfac1350c/runtime/full/sprites/castle_cells_room_spritesheet.png
   3.5MP  f     79  content://ambition_shared/__art/bundles/9c264330e3e9c5343c522c0f0240f84b5efe60fc3c2fa0a5eaa62e200d6530ae/runtime/full/sprites/cellars_vault_spritesheet.png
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
- `perf.data`: 105640572 bytes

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

