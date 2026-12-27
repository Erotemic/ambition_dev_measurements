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
| scenario | `ambition-autoplay:smash_4p` |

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
      5.5      10    34.6     6.2   154.8   154.8    154.8
     17.6     122     8.7     7.0    12.4    44.4    100.1
     18.6      92    11.0    10.1    16.8    24.5     87.5
     96.0      82    12.2    11.4    18.6    20.4     70.3
      9.5     141     7.1     6.6     8.0    12.7     61.5
     99.0      69    14.7    13.1    22.0    36.4     60.9
     83.9      76    13.2    11.9    15.7    45.2     55.4
     69.9      69    14.7    12.4    31.2    45.7     52.5
```

Full series: `frame_times.csv`.

24 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   10.166s     154.8 ms
   10.011s     139.5 ms
   22.307s     100.0 ms
   22.833s      87.4 ms
  100.349s      70.2 ms
   13.441s      61.4 ms
  103.634s      60.9 ms
   88.126s      55.3 ms
   73.925s      52.4 ms
   56.135s      48.8 ms
```

Full list: `frame_spikes.csv`.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 360 images / 109.4 MP in total; 27 were notable enough to print.

```text
ordered by: frame
before smash_stage: 26 image(s), 56.2 MP
  portrait                14    22.3 MP
  character-parts          2    11.7 MP
  parallax                 4     9.7 MP
  fx-sheet                 3     6.6 MP
  vanity-card              2     4.9 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      4.5        5       2      1       0      1
      9.5        5       2      1       0      1
     14.5        5       2      1       0      1
     19.6        5       2      1       0      1
     24.6        5       2      1       0      1
     29.6        5       2      1       0      1
     34.6        5       2      1       0      1
     39.7        5       2      1       0      1
     44.7        5       2      1       0      1
     49.7        7       3      1       1      1
     54.8        8       2      1       0      1
     59.8        9       2      1       0      1
     64.8        9       2      1       0      1
     69.9        9       2      1       0      1
     74.9        9       2      1       0      1
     79.9       11       2      1       0      1
     84.9        9       2      1       0      1
     90.0        9       2      1       0      1
     95.0        9       2      1       0      1
    100.0       11       4      1       2      1
    105.1        9       2      1       0      1
    110.1        9       2      1       0      1
    115.1        9       2      1       0      1
```

Peak world-rendering cameras: **1** at t=4.5s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
       offscreen  Cast bubble camera, rigged impostor camera, rigged impostor unpremultiply camera
           other  Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=4.5s.

```text
        t  rigs  active  budget
      4.5     0       0  captures<=2
     13.5     0       0  captures<=2
     22.6     0       0  captures<=2
     31.6     0       0  captures<=2
     40.7     0       0  captures<=2
     49.7     0       0  captures<=2
     58.8     0       0  captures<=2
     67.8     0       0  captures<=2
     76.9     0       0  captures<=2
     86.0     0       0  captures<=2
     95.0     0       0  captures<=2
    104.1     0       0  captures<=2
    113.1     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **6** (largest dimension 288px) at t=78.9s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2379        0        0
       end       4096        2978        4        0
      peak       4096        2978        4        0
```

Peak sprites: **512** (0 visible), text2d 20, per-view projections 8 at t=73.9s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5418** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.625          3.059       97  render/main_transparent_pass_3d/elapsed_gpu
         0.856          4.210      110  render/ui/elapsed_gpu
         0.487          0.763      109  render/upscaling/elapsed_gpu
         0.261          1.074       97  render/main_transparent_pass_3d/elapsed_cpu
         0.032          0.573      110  render/main_opaque_pass_2d/elapsed_gpu
         0.025          0.513       97  render/early_mesh_preprocessing/elapsed_gpu
         0.023          0.089      110  render/ui/elapsed_cpu
         0.020          0.050      110  render/main_opaque_pass_2d/elapsed_cpu
         0.004          0.012       97  render/bin_unpacking/elapsed_cpu
         0.004          0.017       97  render/bin_unpacking/elapsed_gpu
         0.003          0.015       97  render/early_mesh_preprocessing/elapsed_cpu
         0.003          0.008      109  render/upscaling/elapsed_cpu
         0.002          0.005       97  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.004       97  render/main_opaque_pass_3d/elapsed_gpu
         0.002          0.010      110  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.006      110  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   4977970.639    6913768.000       97  render/main_transparent_pass_3d/fragment_shader_invocations
    821534.291    5609500.000      110  render/ui/fragment_shader_invocations
     18981.818      83520.000      110  render/main_opaque_pass_2d/fragment_shader_invocations
     18822.134      21399.000       97  render/main_transparent_pass_3d/vertex_shader_invocations
      9410.567      10699.000       97  render/main_transparent_pass_3d/clipper_invocations
      2249.474       4061.000       97  render/main_transparent_pass_3d/clipper_primitives_out
       390.818       2982.000      110  render/ui/vertex_shader_invocations
       214.433        640.000       97  render/early_mesh_preprocessing/compute_shader_invocations
       194.418       1490.000      110  render/ui/clipper_primitives_out
       194.418       1490.000      110  render/ui/clipper_invocations
         3.200          4.000      110  render/main_opaque_pass_2d/vertex_shader_invocations
         1.218          2.000      110  render/main_opaque_pass_2d/clipper_invocations
         0.800          2.000      110  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      110  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      110  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      110  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      110  render/main_transparent_pass_2d/clipper_primitives_out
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

Mean milliseconds per frame over 10804 frames, summing to 10.24ms:

```text
    3.36 ms   32.7%  outside
    2.42 ms   23.7%  PreUpdate
    2.17 ms   21.2%  Update
    1.79 ms   17.4%  PostUpdate
    0.27 ms    2.6%  Last
    0.13 ms    1.2%  First
    0.06 ms    0.6%  RunFixedMainLoop
    0.04 ms    0.4%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    3.36     7.22     2.15   outside
    2.42     6.30     2.60   PreUpdate
    2.17     5.43     2.50   Update
    1.79     3.95     2.21   PostUpdate
    0.27     0.39     1.47   Last
    0.13     0.30     2.38   First
    0.06     0.15     2.53   RunFixedMainLoop
    0.04     0.07     2.02   SpawnScene
    0.02     0.05     2.26   StateTransition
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
  79.9%  game binary + its Rust/C deps
  15.8%  kernel
   4.1%  GPU driver / graphics stack
   0.2%  audio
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
     2.80%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     2.22%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     2.18%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     2.16%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     1.83%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     1.55%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.51%  Compute Task Po  ambition_game_bin              [.] <gpu_allocator::allocator::free_list_allocator::FreeListAllocator as gpu_allocator::allocator::SubAllocator>::allocate                  
     1.36%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     1.02%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     0.89%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.86%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.68%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.67%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.66%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.62%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.61%  Compute Task Po  ambition_game_bin              [.] _mi_page_free_collect                                                                                                                   
     0.58%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.55%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.55%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.50%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64                                                                                                                        
     0.46%  Compute Task Po  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.43%  Compute Task Po  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::run_unsafe                                                                  
     0.43%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.39%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::unbounded::Unbounded<async_task::runnable::Runnable>>::pop                                                           
     0.38%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.32%  Compute Task Po  ambition_game_bin              [.] mi_theap_malloc_aligned                                                                                                                 
     0.32%  Compute Task Po  [kernel.kallsyms]              [k] try_to_wake_up                                                                                                                          
     0.30%  Compute Task Po  ambition_game_bin              [.] <async_executor::Ticker>::sleep                                                                                                         
     0.30%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::skip_ws                                                                                                           
     0.29%  Compute Task Po  [kernel.kallsyms]              [k] psi_group_change                                                                                                                        
     0.29%  Compute Task Po  [kernel.kallsyms]              [k] futex_wake                                                                                                                              
     0.28%  ambition_game_b  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.28%  Compute Task Po  [kernel.kallsyms]              [k] mark_wake_futex                                                                                                                         
     0.27%  Compute Task Po  ambition_game_bin              [.] <bevy_pbr::mesh_material::MeshMaterial3d<ambition_render::rendering::card_view::flat_material::FlatCardMaterial> as bevy_render::erased_
     0.26%  Compute Task Po  ambition_game_bin              [.] mi_free                                                                                                                                 
```

## Assets and render resources

- Decoded images: 82 → 366 (111.0 MP, 444.1 MB of decode work).
- Images resident at end: 313.
- **Resident image BYTES at end: 437.8 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 22 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **87 images (49.1 MP)** at 21.4s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ FIRST ROOM: 1 notable decode(s) (1.3 MP) landed AFTER the first `room-loaded` (frame 1868) within a second — in the open. The neighbour PREFETCH is expected here (one ration per neighbouring room, by design; the hub's basement brings `ai_slop`); the player's own sheet or one of the room's placed characters is NOT — that is the first-room cover failing:

```text
   1.3MP  f   1872  content://ambition_shared/__art/bundles/28e5e9aa75ff07da0fd845393495917200d14c5f7bb7f8493a8d7f16775097bc/runtime/full/sprites/full/player_robot_v3_portraits.png
```

⚠ 1 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

✔ No notable texture decoded while gameplay was live.

Textures decoded more than once:

```text
   2x  content://ambition_shared/__art/bundles/28e5e9aa75ff07da0fd845393495917200d14c5f7bb7f8493a8d7f16775097bc/runtime/full/sprites/full/player_robot_v3_portraits.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1158396 bytes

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

