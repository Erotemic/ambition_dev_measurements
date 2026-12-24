# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `1ef5df8ac18e` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `profile` |
| executable | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app` / `ambition_game_bin` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.100.0 (0ef1bc386 2026-11-09)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin ` |
| host | `toothbrush` |
| kernel | `Linux toothbrush 6.8.0-155-generic #155-Ubuntu SMP PREEMPT_DYNAMIC Wed Dec  2 12:32:28 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `n/a` |

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: 11th Gen Intel(R) Core(TM) i9-11900K @ 3.50GHz
- logical_cpus=16
- MemTotal:       131727464 kB

## Profiling resources

| setting | value |
| --- | --- |
| build jobs | <cargo default> |
| memory scope | disabled |
| scope RAM limit (MiB) | 0 |
| Tracy runtime budget (MiB) | auto |
| Tracy game RAM limit (MiB) | 26454 |
| Tracy collector RAM limit (MiB) | 13227 |
| collector save threshold | 8% of system RAM |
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

Observed span of the game's own log: **113.2s**.

## Frame time

94 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     12.6      15   311.2    21.3   135.4  4116.0   4116.0
    103.9       3  1412.3   165.1  3974.8  3974.8   3974.8
     28.9      11   151.0    58.1  1078.6  1078.6   1078.6
      8.1      23    44.2    16.9    29.4   616.8    616.8
     34.4       4   275.0   213.3   497.3   497.3    497.3
     13.7       7   141.8   174.7   266.1   266.1    266.1
     35.4       5   208.5   215.8   243.8   243.8    243.8
     32.3       7   182.9   174.5   240.2   240.2    240.2
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   17.891s    4116.0 ms
   13.234s     616.7 ms
   18.467s     266.0 ms
   18.689s     184.5 ms
   18.951s     180.2 ms
   18.201s     174.7 ms
    7.925s     150.8 ms
   18.026s     135.5 ms
   19.130s     108.7 ms
    7.775s     104.6 ms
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
    1     4551     True  central_hub_complex -> hobford_lower_meadow
    2        0     True  hobford_lower_meadow -> intro_hobford
    3      308     True  central_hub_complex -> hobford_lower_meadow
```

Frames over 33.4 ms AFTER the last transition was logged (t=111.137s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 2313 images / 310.2 MP in total; 63 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 21 image(s), 78.8 MP
  character-sheet          5    41.8 MP
  unknown                  6    11.0 MP
  parallax                 4     9.7 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  vanity-card              2     4.6 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      2.0        5       3      1       0      1
      6.1        5       3      1       0      1
     13.7        6       3      1       0      1
     17.8        6       3      1       0      1
     22.0        6       3      1       0      1
     26.2        6       3      1       0      1
     31.1        6       3      1       0      1
     35.4        6       4      1       0      1
     39.6        6       4      1       0      1
     43.7        6       4      1       0      1
     47.9        6       4      1       0      1
     52.2        6       4      1       0      1
     56.5        6       4      1       0      1
     60.6        6       4      1       0      1
     64.8        6       4      1       0      1
     68.9        6       4      1       0      1
     72.9        6       4      1       0      1
     77.0        6       4      1       0      1
     81.2        6       4      1       0      1
     85.3        6       4      1       0      1
     89.5        6       4      1       0      1
     93.6        6       4      1       0      1
     97.7        6       3      1       0      1
    104.9        6       4      1       1      1
```

Peak world-rendering cameras: **1** at t=2.0s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
       offscreen  room front field camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=2.0s.

```text
        t  rigs  active  budget
      2.0     0       0  captures<=2
     12.6     0       0  captures<=4
     19.9     0       0  captures<=4
     27.2     0       0  captures<=4
     35.4     0       0  captures<=4
     42.7     0       0  captures<=4
     50.0     0       0  captures<=4
     57.5     0       0  captures<=4
     64.8     0       0  captures<=4
     71.9     0       0  captures<=4
     79.1     0       0  captures<=4
     86.4     0       0  captures<=4
     93.6     0       0  captures<=4
    103.9     0       0  captures<=4
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **1** (largest dimension 341px) at t=12.6s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2302        0        0
       end       4096        3257        3        1
      peak       4096        3257       18        1
```

Peak sprites: **115** (0 visible), text2d 75, per-view projections 44 at t=12.6s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5387** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.166          1.571       87  render/clustering/elapsed_gpu
         0.141          0.489       87  render/main_transparent_pass_3d/elapsed_cpu
         0.106          0.227       87  render/main_opaque_pass_3d/elapsed_cpu
         0.083          0.396       87  render/main_transparent_pass_3d/elapsed_gpu
         0.075          0.144       87  render/main_opaque_pass_3d/elapsed_gpu
         0.056          0.123       94  render/msaa_writeback/elapsed_gpu
         0.052          0.161       94  render/ui/elapsed_gpu
         0.041          0.087       94  render/ui/elapsed_cpu
         0.041          0.061       94  render/main_opaque_pass_2d/elapsed_cpu
         0.038          0.089       87  render/clustering/elapsed_cpu
         0.033          0.626       94  render/upscaling/elapsed_gpu
         0.032          0.398       87  render/early_mesh_preprocessing/elapsed_gpu
         0.013          0.020       94  render/main_opaque_pass_2d/elapsed_gpu
         0.012          0.014       87  render/bin_unpacking/elapsed_gpu
         0.007          0.041       87  render/early_mesh_preprocessing/elapsed_cpu
         0.007          0.023       94  render/msaa_writeback/elapsed_cpu
         0.005          0.027       87  render/bin_unpacking/elapsed_cpu
         0.004          0.040       94  render/main_transparent_pass_2d/elapsed_gpu
         0.004          0.009       94  render/upscaling/elapsed_cpu
         0.002          0.008       94  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   2457537.161   11614143.000       87  render/main_transparent_pass_3d/fragment_shader_invocations
   2146721.862    4047962.000       87  render/main_opaque_pass_3d/fragment_shader_invocations
    673269.489   13264449.000       94  render/ui/fragment_shader_invocations
     87107.362      94116.000       94  render/main_opaque_pass_2d/fragment_shader_invocations
      1337.506       2937.000       87  render/main_transparent_pass_3d/vertex_shader_invocations
       681.872       1094.000       94  render/ui/vertex_shader_invocations
       666.701       1467.000       87  render/main_transparent_pass_3d/clipper_invocations
       581.172       1103.000       87  render/main_transparent_pass_3d/clipper_primitives_out
       339.936        546.000       94  render/ui/clipper_primitives_out
       339.936        546.000       94  render/ui/clipper_invocations
       193.287        232.000       87  render/main_opaque_pass_3d/vertex_shader_invocations
       155.218        256.000       87  render/early_mesh_preprocessing/compute_shader_invocations
        96.644        116.000       87  render/main_opaque_pass_3d/clipper_invocations
        95.448        120.000       87  render/main_opaque_pass_3d/clipper_primitives_out
         3.926          4.000       94  render/main_opaque_pass_2d/vertex_shader_invocations
         1.926          2.000       94  render/main_opaque_pass_2d/clipper_invocations
         1.926          2.000       94  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       94  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       94  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       94  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       94  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       87  render/bin_unpacking/compute_shader_invocations
```

- CPU pass timings: **measured** (10 spans).
- GPU pass timings: **measured** (10 spans).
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
  107591.6         1 107591601.3 107591601.3   100%  bevy_app
  107104.6         1 107104617.4 107104617.4   100%  render thread
  105573.2      1687   62580.5 4110933.8     4%  update
   99843.6      1687   59184.1 4106436.3     4%  main app
   99829.2      1687   59175.6 4106430.3     4%  schedule{name=Main}
   64045.2      1687   37964.0 3982646.9     6%  schedule{name=PreUpdate}
   59875.9      1687   35492.5 3978029.3     7%  system{name="bevy_ggrs::schedule_systems::run_ggrs_schedules<bevy_ggrs::GgrsConfig<ambitio
   59394.1      5438   10922.0 3922039.0     7%  ggrs{name="HandleRequests"}
   59297.5      5438   10904.3 3922014.9     7%  schedule{name="AdvanceWorld"}
   59205.7      5438   10887.4 3921962.6     7%  schedule{name=AdvanceWorld}
   58881.8      5438   10827.8 3921787.0     7%  system{name="<bevy_ggrs::GgrsPlugin<bevy_ggrs::GgrsConfig<ambition_platformer2d_rollback_g
   58819.4      5438   10816.4 3921776.0     7%  schedule{name=GgrsSchedule}
   22265.1      1687   13198.0 3863412.2    17%  schedule{name=Update}
   20359.4      1687   12068.4  250915.4     1%  sub app{name=RenderApp}
   20335.6      1687   12054.3  250909.3     1%  schedule{name=RenderRecovery}
   20208.0      1687   11978.6  250870.5     1%  system{name="bevy_render::run_render_schedule"}
   20145.7      1687   11941.7  250846.9     1%  schedule{name=Render}
    9838.0      1687    5831.7   43049.5     0%  system{name="bevy_render::renderer::render_system"}
    9830.5      1687    5827.2   43045.3     0%  main_render_schedule
    9392.9      1687    5567.8   42900.3     0%  schedule{name=RenderGraph}
    9370.1      1687    5554.3   66483.9     1%  schedule{name=PostUpdate}
    7003.1      1687    4151.2   41447.2     1%  system{name="bevy_core_pipeline::schedule::camera_driver"}
    5699.2      1687    3378.3  127696.8     2%  sub app{name=RenderExtractApp}
    5197.8      1687    3081.1   29311.0     1%  schedule{name=ExtractSchedule}
    4568.7      1687    2708.2 3524469.0    77%  system{name="ambition_content::content_watch::watch_content_sources"}
    4507.3   1289682       3.5   14080.8     0%  multithreaded executor
    4405.4      2366    1862.0   29693.3     1%  schedule{name=Core3d}
    4059.4         1 4059395.8 4059395.8   100%  plugin build{plugin="ambition_app::app::plugins::AmbitionGameSimulationPlugin"}
    3670.3      5438     674.9    6437.3     0%  system{name="ambition_cutscene_playback::trigger_cutscenes_on_conditions"}
    3661.8         4  915448.8 2880974.4    79%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="audio/music/g
    3592.1         4  898037.3 2816428.7    78%  asset loading{loader="bevy_kira_audio::source::ogg_loader::OggLoader" asset="content://amb
    2851.7      1371    2080.0   29706.8     1%  camera_schedule{camera="Camera 0 (614v0)"}
    2376.8      3699     642.6   38368.2     2%  schedule{name=Core2d}
    1849.5      1687    1096.3   22605.7     1%  schedule{name=Last}
    1843.1      1687    1092.5   13662.0     1%  system{name="bevy_core_pipeline::schedule::submit_pending_command_buffers"}
    1580.9       995    1588.8    7550.3     0%  camera_schedule{camera="Camera 8 (651v83)"}
    1314.8       995    1321.4    4646.6     0%  queue_submit{count=22}
    1313.8      5438     241.6    3411.1     0%  system{name="ambition_platformer2d_runtime::live_presence::answer_live_presence"}
    1263.3      5438     232.3    7246.8     1%  system{name="ambition_platformer2d_actor::body::actors::update::integrate_sim_bodies"}
    1116.7      1686     662.3   38387.8     3%  camera_schedule{camera="Camera 9 (612v0)"}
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
  101462.3      60179.3      1687   11001.8  update
   95737.1      56783.6      1687    8935.5  main app
   95722.8      56775.1      1687    8930.8  schedule{name=Main}
   60062.6      35624.3      1687    1143.8  schedule{name=PreUpdate}

Full report: `tracy_summary.md`. Raw `tracy.trace`: local capture directory only.

## Which phase of the frame owned the time

Mean milliseconds per frame over 1670 frames, summing to 62.90ms:

```text
   38.07 ms   60.5%  PreUpdate
   13.35 ms   21.2%  Update
    5.61 ms    8.9%  PostUpdate
    3.72 ms    5.9%  outside
    1.14 ms    1.8%  Last
    0.43 ms    0.7%  RunFixedMainLoop
    0.35 ms    0.6%  First
    0.13 ms    0.2%  StateTransition
    0.10 ms    0.2%  SpawnScene
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   38.07    91.14     2.39   PreUpdate
   13.35    24.88     1.86   Update
    5.61    11.33     2.02   PostUpdate
    3.72    10.41     2.80   outside
    1.14     2.12     1.86   Last
    0.43     0.84     1.93   RunFixedMainLoop
    0.35     1.16     3.26   First
    0.13     0.26     1.98   StateTransition
    0.10     0.18     1.73   SpawnScene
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
  90.1%  profiler (Tracy)
   9.8%  the game itself
   0.1%  audio
```

```text
profiler (Tracy) overhead : 90.1%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           :  9.8%
native attribution        : PROFILER-CONTAMINATED
```

⚠⚠ **The native profile below is PROFILER-CONTAMINATED and must not be quoted.**

⚠ The game's own census is NOT a way around this. `frame_times.csv`,
`frame_spikes.csv` and `runtime_census.csv` are recorded by a process the
profiler is running inside, so they carry the same inflation the native
profile does. Only RATIOS between them survive.

**Tracy cost 90% of sampled cycles.** Its symbol-resolution and
compression threads compete with the game for the same cores, so every frame
time, zone duration and plugin-build number here is inflated too.

Zone RATIOS remain usable — the instrumentation is uniform across systems.
Absolute per-frame costs are not. For an honest frame time, re-run:

```bash
scripts/measure/profile_desktop.sh --no-tracy
```

which drops `--features profile` (and with it the per-system zones), and
compare its frame census against this one to size the gap.

## Where the native time went

```text
  51.9%  game binary + its Rust/C deps
  47.8%  kernel
   0.3%  GPU driver / graphics stack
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
    26.53%  Tracy Profiler   ambition_game_bin                 [.] tracy::Profiler::Dequeue(tracy::moodycamel::ConsumerToken&)                                                                          
     8.91%  Tracy Profiler   [kernel.kallsyms]                 [k] do_sys_poll                                                                                                                          
     5.63%  Tracy Profiler   [kernel.kallsyms]                 [k] clear_bhb_loop                                                                                                                       
     4.55%  Tracy Profiler   [kernel.kallsyms]                 [k] _copy_from_user                                                                                                                      
     4.27%  Tracy Profiler   libc.so.6                         [.] __poll                                                                                                                               
     2.85%  Tracy Profiler   [kernel.kallsyms]                 [k] __fdget                                                                                                                              
     2.47%  Tracy Profiler   [kernel.kallsyms]                 [k] entry_SYSRETQ_unsafe_stack                                                                                                           
     2.46%  Tracy Profiler   [kernel.kallsyms]                 [k] do_poll.constprop.0                                                                                                                  
     2.42%  Tracy Profiler   libc.so.6                         [.] __GI___pthread_disable_asynccancel                                                                                                   
     1.88%  Tracy Profiler   [kernel.kallsyms]                 [k] tcp_poll                                                                                                                             
     1.86%  Tracy Profiler   [kernel.kallsyms]                 [k] do_syscall_64                                                                                                                        
     1.76%  Tracy Profiler   libc.so.6                         [.] pthread_mutex_trylock@@GLIBC_2.34                                                                                                    
     1.70%  Tracy Profiler   libc.so.6                         [.] pthread_mutex_unlock@@GLIBC_2.2.5                                                                                                    
     1.43%  Tracy Profiler   libc.so.6                         [.] __GI___pthread_enable_asynccancel                                                                                                    
     1.39%  Tracy Profiler   [kernel.kallsyms]                 [k] fput                                                                                                                                 
     1.35%  Tracy Profiler   [kernel.kallsyms]                 [k] arch_exit_to_user_mode_prepare.isra.0                                                                                                
     1.05%  Tracy Profiler   [kernel.kallsyms]                 [k] __x64_sys_poll                                                                                                                       
     0.87%  Tracy Profiler   ambition_game_bin                 [.] tracy::Profiler::DequeueSerial()                                                                                                     
     0.86%  Tracy Profiler   [kernel.kallsyms]                 [k] sock_poll                                                                                                                            
     0.81%  Tracy Profiler   [kernel.kallsyms]                 [k] syscall_return_via_sysret                                                                                                            
     0.78%  Tracy Profiler   [kernel.kallsyms]                 [k] its_return_thunk                                                                                                                     
     0.76%  Tracy Profiler   ambition_game_bin                 [.] tracy::LZ4_compress_fast_continue(tracy::LZ4_stream_u*, char const*, char*, int, int, int)                                           
     0.73%  Tracy Profiler   [kernel.kallsyms]                 [k] entry_SYSCALL_64_after_hwframe                                                                                                       
     0.70%  Tracy Profiler   [kernel.kallsyms]                 [k] entry_SYSCALL_64                                                                                                                     
     0.66%  Tracy Profiler   [kernel.kallsyms]                 [k] check_stack_object                                                                                                                   
     0.61%  Tracy Profiler   [kernel.kallsyms]                 [k] syscall_exit_to_user_mode                                                                                                            
     0.59%  Tracy Profiler   [kernel.kallsyms]                 [k] tcp_stream_memory_free                                                                                                               
     0.58%  Tracy Profiler   [kernel.kallsyms]                 [k] __check_object_size.part.0                                                                                                           
     0.53%  Tracy Profiler   ambition_game_bin                 [.] tracy::Profiler::Worker()                                                                                                            
     0.48%  Tracy Profiler   ambition_game_bin                 [.] tracy::Socket::HasData()                                                                                                             
     0.45%  Tracy Profiler   [kernel.kallsyms]                 [k] poll_freewait                                                                                                                        
     0.44%  Tracy Profiler   [kernel.kallsyms]                 [k] x64_sys_call                                                                                                                         
     0.43%  Tracy Profiler   [kernel.kallsyms]                 [k] poll_select_set_timeout                                                                                                              
     0.41%  Tracy Profiler   [kernel.kallsyms]                 [k] fpregs_assert_state_consistent                                                                                                       
     0.34%  Tracy Profiler   ambition_game_bin                 [.] tracy::rpmalloc(unsigned long)                                                                                                       
```

## Assets and render resources

- Decoded images: 51 → 2477 (343.5 MP, 1374.0 MB of decode work).
- Images resident at end: 2059.
- **Resident image BYTES at end: 1241.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **1846 images (193.4 MP)** at 18.8s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 315) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 6 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **1 of 63 notable decodes landed during SETTLED play** (1.6 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   1.6MP  at 14.357s  content://ambition_shared/__art/bundles/f3d262767369ea9dd753604e3327e9ad8a3f80d89b861fe51bb15e704875d3de/runtime/full/sprites/full/goblin_brute_hammer_parts.png
```

Textures decoded more than once:

```text
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/boss_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/boss_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/boss_foreground.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/boss_sky.png
   2x  content://ambition_shared/__art/bundles/0703f9858191c6980d5b8b713f3259372e1058083fc43c5d4c8f8990ad17d2e7/runtime/full/sprites/full/bob_parts.png
   2x  content://ambition_shared/__art/bundles/f3d262767369ea9dd753604e3327e9ad8a3f80d89b861fe51bb15e704875d3de/runtime/full/sprites/full/goblin_brute_hammer_parts.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 141
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 8007892 bytes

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
| `tracy_diagnostic` | second launch: Tracy build, stderr, and diagnostic metadata | no | no |
| `perf-report-by-dso.txt` | which shared object owned the CPU | yes | yes |
| `game-stderr-stamped.txt` | the game's own log, stamped with seconds since launch | yes | yes |
| `perf.data` | the raw perf capture | yes | no |

