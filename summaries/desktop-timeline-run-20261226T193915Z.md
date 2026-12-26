# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `bbe81233af1e` on `main` |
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
| scenario | `ambition-autoplay` |

Release-level optimization with symbols and line tables kept, so this
is representative of shipped runtime performance and still attributable.

- model name	: Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz
- logical_cpus=8
- MemTotal:       32393468 kB

## Profiling resources

| setting | value |
| --- | --- |
| build jobs | <cargo default> |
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

Observed span of the game's own log: **120.3s**.

## Frame time

112 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     17.0      35    28.7     9.0    40.6   533.1    533.1
     19.1      68    14.8    10.1    14.2    19.4    349.7
     16.0     110     9.1     6.9     9.2    21.0    227.1
      3.0       2    97.5   111.4   111.4   111.4    111.4
     21.1      98    10.3     9.8    12.3    17.2     66.8
     29.1     104     9.7     9.5    11.7    15.2     58.0
     31.1      95    10.6     9.7    16.3    31.1     48.6
     93.4      90    11.5    10.6    20.8    32.7     43.7
```

Full series: `frame_times.csv`.

15 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   21.527s     533.1 ms
   23.209s     349.7 ms
   20.327s     227.1 ms
    7.749s     110.7 ms
    7.639s      84.3 ms
   25.584s      66.7 ms
   33.438s      58.0 ms
   35.359s      48.5 ms
   98.111s      43.6 ms
   20.953s      41.0 ms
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
    1        0     True  central_hub_complex -> central_hub_complex
    2        0     True  central_hub_complex -> character_gallery_foyer
    3        0     True  character_gallery_foyer -> hall_of_characters_passage
    4        0     True  hall_of_characters_passage -> hall_of_characters
    5        0     True  hall_of_characters -> hall_of_characters_passage
    6        0     True  hall_of_characters_passage -> character_gallery_foyer
    7        0     True  character_gallery_foyer -> central_hub_complex
    8       27     True  central_hub_complex -> primeval_trailhead
    9       24     True  primeval_trailhead -> primeval_treetops
   10       20     True  primeval_treetops -> primeval_canopy
   11        0     True  primeval_canopy -> primeval_tyrant_hall
   12        0     True  primeval_tyrant_hall -> primeval_canopy
   13       21     True  primeval_canopy -> primeval_treetops
   14       22     True  primeval_treetops -> primeval_trailhead
   15        0     True  primeval_trailhead -> central_hub_complex
   16        0     True  central_hub_complex -> character_gallery_foyer
   17        0     True  character_gallery_foyer -> hall_of_characters_passage
   18        0     True  hall_of_characters_passage -> hall_of_characters
```

Frames over 33.4 ms AFTER the last transition was logged (t=119.232s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1534 images / 37.7 MP in total; 3 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 3 image(s), 5.9 MP
  vanity-card              2     4.9 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      1.9        5       3      1       0      1
      7.0        5       3      1       0      1
     12.0        5       3      1       0      1
     17.0        6       3      1       0      1
     22.1        6       3      1       0      1
     27.1        6       3      1       0      1
     32.1       10       3      1       0      1
     37.1       10       3      1       0      1
     42.2       10       3      1       0      1
     47.2        6       3      1       0      1
     52.2        6       3      1       0      1
     57.2        6       3      1       0      1
     62.3        6       3      1       0      1
     67.3        6       3      1       0      1
     72.3        6       3      1       0      1
     77.3        6       3      1       0      1
     82.4        6       3      1       0      1
     87.4        6       3      1       0      1
     92.4        6       3      1       0      1
     97.4        8       5      1       2      1
    102.5        6       3      1       0      1
    107.5        6       3      1       0      1
    112.5        8       5      1       2      1
```

Peak world-rendering cameras: **1** at t=1.9s.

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

Peak active portal capture rigs: **0** of 0 at t=1.9s.

```text
        t  rigs  active  budget
      1.9     0       0  captures<=1
     11.0     0       0  captures<=1
     20.1     0       0  captures<=1
     29.1     0       0  captures<=1
     38.1     0       0  captures<=1
     47.2     0       0  captures<=1
     56.2     0       0  captures<=1
     65.3     0       0  captures<=1
     74.3     0       0  captures<=1
     83.4     0       0  captures<=1
     92.4     0       0  captures<=1
    101.5     0       0  captures<=1
    110.5     0       0  captures<=1
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **4** (largest dimension 576px) at t=31.1s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2368        0        0
       end       4096        3436      129        1
      peak       4096        3436      129        1
```

Peak sprites: **148** (0 visible), text2d 47, per-view projections 20 at t=17.0s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5624** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         3.585          6.653       98  render/main_transparent_pass_3d/elapsed_gpu
         0.552          2.825      111  render/ui/elapsed_gpu
         0.475          0.691      111  render/upscaling/elapsed_gpu
         0.126          0.335       98  render/main_transparent_pass_3d/elapsed_cpu
         0.058          0.123      111  render/main_opaque_pass_2d/elapsed_gpu
         0.025          0.063      111  render/ui/elapsed_cpu
         0.016          0.040      111  render/main_opaque_pass_2d/elapsed_cpu
         0.013          0.032       98  render/early_mesh_preprocessing/elapsed_gpu
         0.003          0.009       98  render/bin_unpacking/elapsed_cpu
         0.003          0.022      111  render/upscaling/elapsed_cpu
         0.003          0.009       98  render/early_mesh_preprocessing/elapsed_cpu
         0.002          0.003       98  render/bin_unpacking/elapsed_gpu
         0.002          0.007       98  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.014       98  render/main_opaque_pass_3d/elapsed_gpu
         0.001          0.007      111  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.004      111  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   2432064.531    3484856.000       98  render/main_transparent_pass_3d/fragment_shader_invocations
    753092.396    4776364.000      111  render/ui/fragment_shader_invocations
     70640.432      83520.000      111  render/main_opaque_pass_2d/fragment_shader_invocations
      1666.673       3411.000       98  render/main_transparent_pass_3d/vertex_shader_invocations
       832.837       1705.000       98  render/main_transparent_pass_3d/clipper_invocations
       674.153       1519.000       98  render/main_transparent_pass_3d/clipper_primitives_out
       634.288       1670.000      111  render/ui/vertex_shader_invocations
       316.144        834.000      111  render/ui/clipper_primitives_out
       316.144        834.000      111  render/ui/clipper_invocations
       113.633        256.000       98  render/early_mesh_preprocessing/compute_shader_invocations
         3.847          4.000      111  render/main_opaque_pass_2d/vertex_shader_invocations
         1.847          2.000      111  render/main_opaque_pass_2d/clipper_invocations
         1.847          2.000      111  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      111  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      111  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      111  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      111  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       98  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000       98  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000       98  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000       98  render/bin_unpacking/compute_shader_invocations
         0.000          0.000       98  render/main_opaque_pass_3d/clipper_invocations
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

Mean milliseconds per frame over 11759 frames, summing to 9.58ms:

```text
    2.68 ms   28.0%  Update
    2.50 ms   26.1%  PreUpdate
    2.34 ms   24.4%  outside
    1.57 ms   16.4%  PostUpdate
    0.25 ms    2.6%  Last
    0.11 ms    1.1%  First
    0.06 ms    0.7%  RunFixedMainLoop
    0.04 ms    0.4%  SpawnScene
    0.03 ms    0.3%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    2.68     6.38     2.38   Update
    2.50     7.06     2.82   PreUpdate
    2.34     6.22     2.66   outside
    1.57     3.23     2.06   PostUpdate
    0.25     0.37     1.47   Last
    0.11     0.27     2.50   First
    0.06     0.17     2.59   RunFixedMainLoop
    0.04     0.06     1.83   SpawnScene
    0.03     0.06     2.30   StateTransition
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
  98.9%  the game itself
   1.1%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 98.9%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  75.1%  game binary + its Rust/C deps
  22.2%  kernel
   2.1%  GPU driver / graphics stack
   0.6%  audio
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
     2.86%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     2.70%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     2.12%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     1.80%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.44%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.39%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.10%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.94%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     0.76%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.70%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.67%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.66%  Compute Task Po  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.64%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.63%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.57%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.57%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.55%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.49%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.45%  IO Task Pool (0  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.45%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.44%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.44%  Compute Task Po  [kernel.kallsyms]              [k] select_task_rq_fair                                                                                                                     
     0.43%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.42%  Async Compute T  ambition_game_bin              [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                    
     0.41%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.41%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64                                                                                                                        
     0.41%  Compute Task Po  ambition_game_bin              [.] <std::sys::sync::mutex::futex::Mutex>::lock_contended                                                                                   
     0.41%  ambition_game_b  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.40%  content-look     [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.38%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::unbounded::Unbounded<async_task::runnable::Runnable>>::pop                                                           
     0.37%  threaded-ml      [kernel.kallsyms]              [k] rt_mutex_slowlock_block.constprop.0                                                                                                     
     0.35%  Compute Task Po  ambition_game_bin              [.] <async_executor::Ticker>::sleep                                                                                                         
     0.34%  Compute Task Po  ambition_game_bin              [.] _RNvMs1_NtCs14YtULSvDw6_10async_task3rawINtB5_7RawTaskINtCs5qQLzTMshYY_14async_executor15AsyncCallOnDropINtNtCsl3tN2pGYYNh_12futures_lit
     0.33%  content-look     [kernel.kallsyms]              [k] inode_permission                                                                                                                        
     0.33%  Compute Task Po  [kernel.kallsyms]              [k] futex_wake                                                                                                                              
```

## Assets and render resources

- Decoded images: 75 → 1540 (38.6 MP, 154.3 MB of decode work).
- Images resident at end: 500.
- **Resident image BYTES at end: 150.7 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 36 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **365 images (7.5 MP)** at 20.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ No notable texture decoded while gameplay was live.

3 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1323656 bytes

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

