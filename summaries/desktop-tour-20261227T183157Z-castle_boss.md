# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `05ccd1ca465f` on `main` |
| working tree | DIRTY — the binary is not this commit alone |
| cargo profile | `profiling` (`target/profiling`) |
| cargo features | `<none>` |
| executable | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin` |
| capture target | `direct-built-binary` |
| package / bin | `ambition_app` / `ambition_game_bin` |
| rust target | `x86_64-unknown-linux-gnu` |
| rustc | `rustc 1.98.0 (88d9e12ae 2026-08-18)` |
| capture mode | `timeline-run` |
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin --start-room castle_godwin_throne ` |
| host | `calculex` |
| kernel | `Linux calculex 5.15.0-204-generic #214-Ubuntu SMP Fri Nov 6 00:52:52 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `ambition-autoplay:wolfenstein` |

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

Observed span of the game's own log: **120.4s**.

## Frame time

107 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      9.5      75    72.1     7.3    17.4    51.5   4736.6
      3.1       2   203.1   326.2   326.2   326.2    326.2
      4.1      78    12.8     7.5    18.9   110.9    190.8
     10.5      70    14.3    13.3    22.7    29.9    121.2
     65.0      70    14.5    15.0    19.9    23.0     36.9
     83.1      62    16.5    16.5    20.3    25.4     36.2
     82.1      59    17.3    17.1    23.8    26.4     35.2
     60.9      58    17.4    17.0    23.7    31.3     35.1
```

Full series: `frame_times.csv`.

14 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   14.200s    4735.4 ms
    7.797s     327.6 ms
    8.058s     190.7 ms
   14.345s     125.0 ms
    8.460s     110.8 ms
    7.469s      79.2 ms
    8.675s      67.4 ms
    9.381s      51.3 ms
    9.420s      39.4 ms
   69.392s      36.9 ms
```

Full list: `frame_spikes.csv`.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 311 images / 153.7 MP in total; 26 were notable enough to print.

```text
ordered by: frame
before castle_godwin_throne: 16 image(s), 113.6 MP
  character-parts          7    93.5 MP
  fx-sheet                 4    12.5 MP
  character-sheet          3     5.6 MP
  unknown                  1     1.0 MP
  parallax                 1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      1.9        5       2      1       0      1
     11.5        6       2      1       0      1
     16.5        6       2      1       0      1
     21.6        6       2      1       0      1
     26.6        6       2      1       0      1
     31.7        6       2      1       0      1
     36.7        6       2      1       0      1
     41.8        6       2      1       0      1
     46.8        8       4      1       2      1
     51.8        8       4      1       2      1
     56.9        8       4      1       2      1
     61.9        8       4      1       2      1
     67.0        8       4      1       2      1
     72.0        8       4      1       2      1
     77.0        8       4      1       2      1
     82.1        8       4      1       2      1
     87.2        8       2      1       0      1
     92.2        6       2      1       0      1
     97.2        6       2      1       0      1
    102.2        6       2      1       0      1
    107.3        6       2      1       0      1
    112.3        6       2      1       0      1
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
      1.9     0       0  captures<=2
     15.5     0       0  captures<=2
     24.6     0       0  captures<=2
     33.7     0       0  captures<=2
     42.8     0       0  captures<=2
     51.8     0       0  captures<=2
     60.9     0       0  captures<=2
     70.0     0       0  captures<=2
     79.1     0       0  captures<=2
     88.2     0       0  captures<=2
     97.2     0       0  captures<=2
    106.3     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **4** (largest dimension 1152px) at t=79.1s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2403        0        0
       end       8192        3160        3        1
      peak       8192        3160        4        1
```

Entity count rose by 4096 and then held flat at 8192 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **411** (36 visible), text2d 15, per-view projections 24 at t=57.9s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5429** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         3.301          6.737      105  render/main_transparent_pass_3d/elapsed_gpu
         2.292          3.229      106  render/main_opaque_pass_2d/elapsed_gpu
         0.515          0.853      106  render/upscaling/elapsed_gpu
         0.426          3.386      106  render/ui/elapsed_gpu
         0.158          0.399      105  render/main_transparent_pass_3d/elapsed_cpu
         0.031          0.164      106  render/ui/elapsed_cpu
         0.030          0.055      106  render/main_opaque_pass_2d/elapsed_cpu
         0.018          0.046      105  render/early_mesh_preprocessing/elapsed_gpu
         0.003          0.008      105  render/bin_unpacking/elapsed_cpu
         0.003          0.012      106  render/upscaling/elapsed_cpu
         0.003          0.017      105  render/bin_unpacking/elapsed_gpu
         0.003          0.005      105  render/early_mesh_preprocessing/elapsed_cpu
         0.002          0.004      105  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.003      105  render/main_opaque_pass_3d/elapsed_gpu
         0.002          0.003      106  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.005      106  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   8337383.657   10665772.000      105  render/main_transparent_pass_3d/fragment_shader_invocations
   1292571.170    1329408.000      106  render/main_opaque_pass_2d/fragment_shader_invocations
    300111.434    4436932.000      106  render/ui/fragment_shader_invocations
      2937.562       5026.000      105  render/main_transparent_pass_3d/vertex_shader_invocations
      1548.667       3649.000      105  render/main_transparent_pass_3d/clipper_invocations
       789.476       2449.000      105  render/main_transparent_pass_3d/clipper_primitives_out
       664.491        870.000      106  render/ui/vertex_shader_invocations
       331.245        434.000      106  render/ui/clipper_primitives_out
       331.245        434.000      106  render/ui/clipper_invocations
       121.295        320.000      105  render/early_mesh_preprocessing/compute_shader_invocations
         3.981          4.000      106  render/main_opaque_pass_2d/vertex_shader_invocations
         1.981          2.000      106  render/main_opaque_pass_2d/clipper_invocations
         1.981          2.000      106  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      106  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      106  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      106  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      106  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      105  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000      105  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000      105  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000      105  render/bin_unpacking/compute_shader_invocations
         0.000          0.000      105  render/main_opaque_pass_3d/clipper_invocations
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

Mean milliseconds per frame over 8017 frames, summing to 14.03ms:

```text
    4.76 ms   33.9%  PreUpdate
    3.43 ms   24.5%  Update
    3.08 ms   21.9%  outside
    2.16 ms   15.4%  PostUpdate
    0.33 ms    2.4%  Last
    0.12 ms    0.9%  First
    0.08 ms    0.6%  RunFixedMainLoop
    0.04 ms    0.3%  SpawnScene
    0.03 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    4.76    15.00     3.15   PreUpdate
    3.43     7.61     2.22   Update
    3.08     9.18     2.98   outside
    2.16     4.86     2.25   PostUpdate
    0.33     0.65     1.97   Last
    0.12     0.35     2.92   First
    0.08     0.20     2.40   RunFixedMainLoop
    0.04     0.07     1.62   SpawnScene
    0.03     0.05     1.79   StateTransition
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
  99.2%  the game itself
   0.8%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.2%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  82.9%  game binary + its Rust/C deps
  14.9%  kernel
   1.8%  GPU driver / graphics stack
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
     3.48%  Async Compute T  ambition_game_bin               [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                   
     2.78%  Async Compute T  libc.so.6                       [.] __memmove_avx_unaligned_erms                                                                                                           
     1.63%  Compute Task Po  [kernel.kallsyms]               [k] syscall_return_via_sysret                                                                                                              
     1.63%  Compute Task Po  ambition_game_bin               [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                
     1.50%  ambition_game_b  ambition_game_bin               [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run           
     1.16%  Compute Task Po  ambition_game_bin               [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                 
     1.05%  ambition_game_b  [unknown]                       [.] 0000000000000000                                                                                                                       
     1.04%  Compute Task Po  [unknown]                       [.] 0000000000000000                                                                                                                       
     0.90%  ambition_game_b  ambition_game_bin               [.] _mi_page_malloc_zero                                                                                                                   
     0.87%  Async Compute T  ambition_game_bin               [.] ambition_platformer2d_core::movement::update_body_with_frame_clusters                                                                  
     0.87%  ambition_game_b  libc.so.6                       [.] __memcmp_avx2_movbe                                                                                                                    
     0.86%  Async Compute T  ambition_game_bin               [.] ambition_platformer2d_core::frame::thread::validate_volume_bounds                                                                      
     0.83%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells::{closure#3}                                                   
     0.81%  Async Compute T  ambition_game_bin               [.] floorf                                                                                                                                 
     0.75%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells                                                                
     0.66%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::world::World>::material_axis_contacts                                                                     
     0.66%  ambition_game_b  [kernel.kallsyms]               [k] syscall_return_via_sysret                                                                                                              
     0.62%  Async Compute T  ambition_game_bin               [.] ambition_platformer2d_core::movement::integration::integrate_velocity_clusters                                                         
     0.61%  ambition_game_b  libc.so.6                       [.] __memmove_avx_unaligned_erms                                                                                                           
     0.59%  Compute Task Po  ambition_game_bin               [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#
     0.55%  Compute Task Po  ambition_game_bin               [.] _mi_page_malloc_zero                                                                                                                   
     0.53%  threaded-ml      [kernel.kallsyms]               [k] rt_mutex_slowlock_block.constprop.0                                                                                                    
     0.52%  Compute Task Po  ambition_game_bin               [.] <fixedbitset::FixedBitSet>::intersection                                                                                               
     0.51%  Async Compute T  ambition_game_bin               [.] ambition_platformer2d_core::movement::collision::sweep_player_axis_clusters                                                            
     0.49%  Compute Task Po  [kernel.kallsyms]               [k] entry_SYSCALL_64_after_hwframe                                                                                                         
     0.48%  ambition_game_b  ambition_game_bin               [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                 
     0.48%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::bounds                                                         
     0.47%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::layered::Layered<ambition_platformer2d_core::world::Block>>::near_items                                   
     0.46%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::frame::similarity::Sim2>::admits_resolution                                                               
     0.45%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::world::World>::first_material_contact::<ambition_platformer2d_core::movement::collision::sweep_player_axis
     0.43%  Compute Task Po  ambition_game_bin               [.] _mi_page_free_collect                                                                                                                  
     0.43%  Async Compute T  ambition_game_bin               [.] _mi_page_malloc_zero                                                                                                                   
     0.42%  Async Compute T  ambition_game_bin               [.] mi_theap_umalloc                                                                                                                       
     0.40%  ambition_game_b  ambition_game_bin               [.] <ron::parse::Parser>::skip_ws                                                                                                          
     0.40%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::layered::Layered<ambition_platformer2d_core::world::SurfaceChain>>::indexed_candidates                    
```

## Assets and render resources

- Decoded images: 80 → 311 (153.7 MP, 615.0 MB of decode work).
- Images resident at end: 287.
- **Resident image BYTES at end: 615.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 8 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **154 images (54.5 MP)** at 5.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ 2 GENERATED image(s) were allocated during gameplay (2.6 MP) — atlases or render targets, not content. Real cost, but nothing to demand earlier.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 151) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⛔ **1 of 26 notable decodes landed during SETTLED play** (4.4 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   4.4MP  at 80.066s  content://ambition_shared/__art/bundles/36de13d3559313d58c29767403801af234fa870ae7a0d57115952b94849a4c79/runtime/full/sprites/full/ninja_morinu_parts.png
```

Textures decoded more than once:

```text
   5x  <runtime-generated>
```

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1378552 bytes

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

