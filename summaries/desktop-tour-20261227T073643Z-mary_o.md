# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `cc5b6f60205f` on `main` |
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
| kernel | `Linux calculex 5.15.0-204-generic #214-Ubuntu SMP Fri Nov 6 00:52:52 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `ambition-autoplay:mary_o` |

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz
- logical_cpus=8
- MemTotal:       32393468 kB

## Profiling resources

| setting | value |
| --- | --- |
| build jobs | 4 |
| memory scope | disabled |
| scope RAM limit (MiB) | 0 |
| Tracy runtime budget (MiB) | auto |
| Tracy game RAM limit (MiB) | ? |
| Tracy collector RAM limit (MiB) | ? |
| collector save threshold | 10% of system RAM |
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
AdapterInfo { name: "Intel(R) HD Graphics 630 (KBL GT2)", vendor: 32902, device: 22811, device_type: IntegratedGpu, device_pci_bus_id: "0000:00:02.0", driver: "Intel open-source Mesa driver", driver_info: "Mesa 23.2.1-1ubuntu3.1~22.04.4", backend: Vulkan, subgroup_min_size: 8, subgroup_max_size: 32, transient_saves_memory: false }
```

Hardware rendering was available and used.

## Session

Observed span of the game's own log: **120.5s**.

## Frame time

110 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      6.6     145     6.8     5.7     6.8     9.5    151.9
     17.6     128     7.8     6.7     8.4    12.8    133.4
      5.6       1    85.7    85.7    85.7    85.7     85.7
      9.6     148     6.8     6.4     7.7    10.8     61.4
     18.6      95    10.6     9.7    17.7    39.8     44.9
     38.7      85    11.9    11.8    17.7    27.6     40.9
     39.7      95    10.6    10.7    13.1    16.6     29.4
     13.6     145     6.9     6.7     8.1    11.4     23.9
```

Full series: `frame_times.csv`.

7 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   10.552s     152.0 ms
   22.384s     133.4 ms
   10.400s      85.7 ms
   13.831s      61.4 ms
   22.710s      44.9 ms
   42.872s      40.8 ms
   22.665s      39.7 ms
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
    1       62     True  mary_o_1_1 -> mary_o_1_2
```

Frames over 33.4 ms AFTER the last transition was logged (t=42.895s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 222 images / 54.2 MP in total; 18 were notable enough to print.

```text
ordered by: frame
before mary_o_1_1: 13 image(s), 25.8 MP
  parallax                 7    13.3 MP
  fx-sheet                 3     6.6 MP
  vanity-card              2     4.9 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      4.6        5       2      1       0      1
      9.6        5       2      1       0      1
     14.6        5       2      1       0      1
     19.6        6       2      1       0      1
     24.6        6       2      1       0      1
     29.7        6       2      1       0      1
     34.7        6       2      1       0      1
     39.7        6       2      1       0      1
     44.7        6       2      1       0      1
     49.8        6       2      1       0      1
     54.8        6       2      1       0      1
     59.8        6       2      1       0      1
     64.8        6       2      1       0      1
     69.9        6       2      1       0      1
     74.9        6       2      1       0      1
     79.9        6       2      1       0      1
     85.0        6       2      1       0      1
     90.0        6       2      1       0      1
     95.0        6       2      1       0      1
    100.0        6       2      1       0      1
    105.1        6       2      1       0      1
    110.1        6       2      1       0      1
    115.1        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=4.6s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=4.6s.

```text
        t  rigs  active  budget
      4.6     0       0  captures<=2
     13.6     0       0  captures<=2
     22.6     0       0  captures<=2
     31.7     0       0  captures<=2
     40.7     0       0  captures<=2
     49.8     0       0  captures<=2
     58.8     0       0  captures<=2
     67.9     0       0  captures<=2
     76.9     0       0  captures<=2
     86.0     0       0  captures<=2
     95.0     0       0  captures<=2
    104.0     0       0  captures<=2
    113.1     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **0** (largest dimension 0px) at t=4.6s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2379        0        0
       end       8192        2972       27        1
      peak       8192        2972       28        1
```

Entity count rose by 4096 and then held flat at 8192 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **559** (0 visible), text2d 35, per-view projections 37 at t=46.7s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5418** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         2.309          5.193       97  render/main_transparent_pass_3d/elapsed_gpu
         0.650          2.863      109  render/ui/elapsed_gpu
         0.508          0.842      109  render/upscaling/elapsed_gpu
         0.099          0.352       97  render/main_transparent_pass_3d/elapsed_cpu
         0.019          0.038      109  render/ui/elapsed_cpu
         0.018          0.038      109  render/main_opaque_pass_2d/elapsed_cpu
         0.018          0.059       97  render/early_mesh_preprocessing/elapsed_gpu
         0.007          0.016      109  render/main_opaque_pass_2d/elapsed_gpu
         0.003          0.014       97  render/bin_unpacking/elapsed_cpu
         0.003          0.018       97  render/bin_unpacking/elapsed_gpu
         0.003          0.016      109  render/upscaling/elapsed_cpu
         0.003          0.016       97  render/early_mesh_preprocessing/elapsed_cpu
         0.003          0.005       97  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.018      109  render/main_transparent_pass_2d/elapsed_gpu
         0.002          0.003       97  render/main_opaque_pass_3d/elapsed_gpu
         0.001          0.004      109  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   4023565.361    5237232.000       97  render/main_transparent_pass_3d/fragment_shader_invocations
    868213.872    4776320.000      109  render/ui/fragment_shader_invocations
     22334.794      25195.000       97  render/main_transparent_pass_3d/vertex_shader_invocations
     11166.897      12597.000       97  render/main_transparent_pass_3d/clipper_invocations
       415.907        886.000       97  render/main_transparent_pass_3d/clipper_primitives_out
       399.578        502.000      109  render/ui/vertex_shader_invocations
       198.789        250.000      109  render/ui/clipper_primitives_out
       198.789        250.000      109  render/ui/clipper_invocations
       114.804        192.000       97  render/early_mesh_preprocessing/compute_shader_invocations
         3.000          3.000      109  render/main_opaque_pass_2d/vertex_shader_invocations
         1.000          1.000      109  render/main_opaque_pass_2d/clipper_invocations
         1.000          1.000      109  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      109  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      109  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      109  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      109  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      109  render/main_opaque_pass_2d/fragment_shader_invocations
         0.000          0.000       97  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000       97  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000       97  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000       97  render/bin_unpacking/compute_shader_invocations
         0.000          0.000       97  render/main_opaque_pass_3d/clipper_invocations
```

- CPU pass timings: **measured** (8 spans).
- GPU pass timings: **measured** (8 spans).
- Pipeline statistics: **measured** (22 diagnostics).

Full series: `render_diagnostics.csv`.

## Bevy systems and zones (Tracy)

UNAVAILABLE — no Tracy capture:

```text
--no-tracy was passed; no per-system or per-render-pass timings were collected
```

Without it there are no per-Bevy-system or per-render-pass zone timings;
`perf` reports native symbols, which cannot be mapped back to a system.

## Which phase of the frame owned the time

Mean milliseconds per frame over 11801 frames, summing to 9.37ms:

```text
    2.52 ms   26.9%  Update
    2.28 ms   24.3%  outside
    2.07 ms   22.1%  PostUpdate
    2.02 ms   21.6%  PreUpdate
    0.26 ms    2.8%  Last
    0.10 ms    1.1%  First
    0.05 ms    0.5%  RunFixedMainLoop
    0.04 ms    0.4%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    2.52     5.61     2.23   Update
    2.28     6.05     2.66   outside
    2.07     3.58     1.73   PostUpdate
    2.02     6.36     3.14   PreUpdate
    0.26     0.35     1.32   Last
    0.10     0.25     2.47   First
    0.05     0.14     2.85   RunFixedMainLoop
    0.04     0.06     1.52   SpawnScene
    0.02     0.05     2.47   StateTransition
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
  74.3%  game binary + its Rust/C deps
  22.8%  kernel
   2.2%  GPU driver / graphics stack
   0.8%  audio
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
     2.68%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     2.06%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     2.02%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.79%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     1.27%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.21%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.21%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.93%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.88%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.86%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.85%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     0.74%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.64%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.58%  Async Compute T  ambition_game_bin              [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                    
     0.55%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.50%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.49%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.48%  threaded-ml      [kernel.kallsyms]              [k] rt_mutex_slowlock_block.constprop.0                                                                                                     
     0.44%  content-look     [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.43%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.40%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.40%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64                                                                                                                        
     0.40%  ambition_game_b  ambition_game_bin              [.] mi_theap_malloc_aligned                                                                                                                 
     0.39%  threaded-ml      [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.39%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.36%  Compute Task Po  ambition_game_bin              [.] <async_executor::Ticker>::sleep                                                                                                         
     0.36%  ambition_game_b  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::readonly_run::<bool>                                                        
     0.35%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.34%  ambition_game_b  ambition_game_bin              [.] <&mut bincode::de::Deserializer<bincode::de::read::SliceReader, bincode::config::WithOtherLimit<bincode::config::WithOtherTrailing<binco
     0.32%  ambition_game_b  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.32%  ambition_game_b  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::run_unsafe                                                                  
     0.32%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     0.29%  Compute Task Po  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.29%  ambition_game_b  ambition_game_bin              [.] mi_malloc_aligned                                                                                                                       
     0.28%  Compute Task Po  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::run_unsafe                                                                  
```

## Assets and render resources

- Decoded images: 82 → 222 (54.2 MP, 217.0 MB of decode work).
- Images resident at end: 186.
- **Resident image BYTES at end: 217.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **82 images (23.9 MP)** at 6.8s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 1834) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⛔ **3 of 18 notable decodes landed during SETTLED play** (3.6 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   1.6MP  at 39.120s  content://ambition_shared/backgrounds/parallax_layers/full/starless_near_background.png
   1.0MP  at 39.093s  content://ambition_shared/backgrounds/parallax_layers/full/starless_sky.png
   1.0MP  at 39.107s  content://ambition_shared/backgrounds/parallax_layers/full/starless_far_backplate.png
```

18 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1308516 bytes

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

