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
     17.7      65    15.3    15.2    18.5    34.8    187.8
      5.6      11    27.5     5.6   152.3   152.3    152.3
     15.6     117     8.7     6.8    17.9    27.1    142.2
      9.6     137     7.3     6.7     9.6    11.5     63.4
     18.7      91    11.1    10.3    22.7    47.8     51.0
     37.7      91    11.1    10.3    18.1    28.8     36.5
     16.7      56    18.0    17.5    19.5    27.1     34.0
     38.8      94    10.8    11.0    13.5    25.6     26.3
```

Full series: `frame_times.csv`.

10 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   22.109s     187.7 ms
   10.210s     152.3 ms
   20.214s     151.6 ms
   10.057s      95.0 ms
   13.488s      63.4 ms
   22.405s      51.0 ms
   22.453s      47.8 ms
   42.117s      36.4 ms
   21.349s      34.8 ms
   20.340s      34.0 ms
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
    1       63     True  mary_o_1_1 -> mary_o_1_2
```

Frames over 33.4 ms AFTER the last transition was logged (t=42.140s): **0**.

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
     19.7        6       2      1       0      1
     24.7        6       2      1       0      1
     29.7        6       2      1       0      1
     34.7        6       2      1       0      1
     39.8        6       2      1       0      1
     44.8        6       2      1       0      1
     49.8        6       2      1       0      1
     54.8        6       2      1       0      1
     59.9        6       2      1       0      1
     64.9        6       2      1       0      1
     69.9        6       2      1       0      1
     74.9        6       2      1       0      1
     80.0        6       2      1       0      1
     85.0        6       2      1       0      1
     90.0        6       2      1       0      1
     95.1        6       2      1       0      1
    100.1        6       2      1       0      1
    105.1        6       2      1       0      1
    110.1        6       2      1       0      1
    115.2        6       2      1       0      1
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
     22.7     0       0  captures<=2
     31.7     0       0  captures<=2
     40.8     0       0  captures<=2
     49.8     0       0  captures<=2
     58.9     0       0  captures<=2
     67.9     0       0  captures<=2
     77.0     0       0  captures<=2
     86.0     0       0  captures<=2
     95.1     0       0  captures<=2
    104.1     0       0  captures<=2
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

Peak sprites: **637** (0 visible), text2d 35, per-view projections 37 at t=40.8s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5418** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         2.232          5.448       97  render/main_transparent_pass_3d/elapsed_gpu
         0.690          6.587      110  render/ui/elapsed_gpu
         0.499          0.824      109  render/upscaling/elapsed_gpu
         0.100          0.277       97  render/main_transparent_pass_3d/elapsed_cpu
         0.020          0.049      110  render/main_opaque_pass_2d/elapsed_cpu
         0.020          0.046      110  render/ui/elapsed_cpu
         0.017          0.054       97  render/early_mesh_preprocessing/elapsed_gpu
         0.010          0.017      110  render/main_opaque_pass_2d/elapsed_gpu
         0.004          0.043       97  render/bin_unpacking/elapsed_cpu
         0.004          0.024      109  render/upscaling/elapsed_cpu
         0.003          0.017       97  render/bin_unpacking/elapsed_gpu
         0.003          0.015       97  render/early_mesh_preprocessing/elapsed_cpu
         0.003          0.019       97  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.003       97  render/main_opaque_pass_3d/elapsed_gpu
         0.002          0.003      110  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.005      110  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   3959138.763    5246488.000       97  render/main_transparent_pass_3d/fragment_shader_invocations
    897797.527    4776080.000      110  render/ui/fragment_shader_invocations
     22258.505      25123.000       97  render/main_transparent_pass_3d/vertex_shader_invocations
     11128.753      12561.000       97  render/main_transparent_pass_3d/clipper_invocations
       401.649        874.000       97  render/main_transparent_pass_3d/clipper_primitives_out
       400.673        502.000      110  render/ui/vertex_shader_invocations
       199.345        250.000      110  render/ui/clipper_primitives_out
       199.345        250.000      110  render/ui/clipper_invocations
       119.423        256.000       97  render/early_mesh_preprocessing/compute_shader_invocations
         2.973          3.000      110  render/main_opaque_pass_2d/vertex_shader_invocations
         0.991          1.000      110  render/main_opaque_pass_2d/clipper_invocations
         0.991          1.000      110  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      110  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      110  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      110  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      110  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      110  render/main_opaque_pass_2d/fragment_shader_invocations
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

Mean milliseconds per frame over 11576 frames, summing to 9.55ms:

```text
    2.55 ms   26.7%  Update
    2.34 ms   24.5%  outside
    2.12 ms   22.2%  PostUpdate
    2.06 ms   21.5%  PreUpdate
    0.28 ms    3.0%  Last
    0.10 ms    1.0%  First
    0.05 ms    0.5%  RunFixedMainLoop
    0.04 ms    0.4%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    2.55     5.64     2.21   Update
    2.34     6.13     2.62   outside
    2.12     3.66     1.73   PostUpdate
    2.06     6.48     3.15   PreUpdate
    0.28     0.36     1.27   Last
    0.10     0.24     2.48   First
    0.05     0.14     2.73   RunFixedMainLoop
    0.04     0.07     1.73   SpawnScene
    0.02     0.05     2.39   StateTransition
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
  99.3%  the game itself
   0.7%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.3%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  74.3%  game binary + its Rust/C deps
  23.1%  kernel
   2.0%  GPU driver / graphics stack
   0.5%  audio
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
     2.82%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     2.63%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     2.20%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     2.16%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     1.55%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.52%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.21%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     1.19%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.84%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.75%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     0.65%  ambition_game_b  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.63%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.60%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.59%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.59%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.57%  Compute Task Po  ambition_game_bin              [.] async_executor::steal::<async_task::runnable::Runnable>                                                                                 
     0.56%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.55%  Async Compute T  ambition_game_bin              [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                    
     0.52%  content-look     [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.47%  threaded-ml      [kernel.kallsyms]              [k] rt_mutex_slowlock_block.constprop.0                                                                                                     
     0.46%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.45%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.45%  ambition_game_b  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.45%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.44%  Compute Task Po  ambition_game_bin              [.] <async_executor::Ticker>::sleep                                                                                                         
     0.42%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.41%  Compute Task Po  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.41%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.39%  Compute Task Po  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.39%  Compute Task Po  [kernel.kallsyms]              [k] update_curr                                                                                                                             
     0.39%  Compute Task Po  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::run_unsafe                                                                  
     0.35%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     0.33%  Compute Task Po  ambition_game_bin              [.] <std::sys::sync::mutex::futex::Mutex>::lock_contended                                                                                   
     0.32%  Compute Task Po  [kernel.kallsyms]              [k] do_syscall_64                                                                                                                           
     0.32%  content-look     [kernel.kallsyms]              [k] inode_permission                                                                                                                        
```

## Assets and render resources

- Decoded images: 82 → 222 (54.2 MP, 217.0 MB of decode work).
- Images resident at end: 186.
- **Resident image BYTES at end: 217.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

- Busiest arrival window: **82 images (23.9 MP)** at 6.5s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 1644) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⛔ **3 of 18 notable decodes landed during SETTLED play** (3.6 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   1.6MP  at 38.505s  content://ambition_shared/backgrounds/parallax_layers/full/starless_near_background.png
   1.0MP  at 38.479s  content://ambition_shared/backgrounds/parallax_layers/full/starless_sky.png
   1.0MP  at 38.493s  content://ambition_shared/backgrounds/parallax_layers/full/starless_far_backplate.png
```

18 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1290576 bytes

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

