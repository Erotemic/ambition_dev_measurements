# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `c82c2e6e82f8` on `main` |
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

Observed span of the game's own log: **120.5s**.

## Frame time

105 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     12.5      74    70.4     7.2    15.5    43.0   4559.8
      6.3       2   240.0   372.9   372.9   372.9    372.9
      7.3      83    12.0     7.6    21.6    69.7    184.6
     13.5      59    17.0    13.9    35.5    44.9    131.1
     90.0      59    17.2    16.8    24.8    37.9     44.8
     75.9      69    14.7    14.8    20.2    21.6     42.6
     96.1      58    17.4    16.9    22.8    24.7     36.9
     71.9      65    15.7    15.7    18.9    24.6     34.9
```

Full series: `frame_times.csv`.

18 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   17.159s    4559.5 ms
   10.954s     372.9 ms
   11.170s     184.5 ms
   17.314s     131.0 ms
   10.581s     107.1 ms
   11.530s      69.6 ms
   11.785s      67.7 ms
   17.534s      44.9 ms
   94.619s      44.8 ms
   12.512s      43.0 ms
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
    1        0     True  castle_godwin_throne -> castle_godwin_throne
```

Frames over 33.4 ms AFTER the last transition was logged (t=17.486s): **7**, worst 44.9 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 313 images / 162.7 MP in total; 30 were notable enough to print.

```text
ordered by: frame
before castle_godwin_throne: 20 image(s), 123.3 MP
  character-parts          7    93.5 MP
  fx-sheet                 4    12.5 MP
  parallax                 5    10.7 MP
  character-sheet          3     5.6 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      5.2        5       2      1       0      1
     14.5        6       2      1       0      1
     19.5        6       2      1       0      1
     24.5        6       2      1       0      1
     29.6        6       2      1       0      1
     34.6        6       2      1       0      1
     39.6        6       2      1       0      1
     44.7        6       2      1       0      1
     49.7        6       2      1       0      1
     54.7        6       2      1       0      1
     59.8        8       4      1       2      1
     64.8        8       2      1       0      1
     69.8        8       4      1       2      1
     74.9        8       2      1       0      1
     79.9        8       2      1       0      1
     85.0        8       2      1       0      1
     90.0       10       2      1       0      1
     95.1       10       6      1       4      1
    100.1        6       2      1       0      1
    105.1        6       2      1       0      1
    110.2        6       2      1       0      1
    115.2        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=5.2s.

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

Peak active portal capture rigs: **0** of 0 at t=5.2s.

```text
        t  rigs  active  budget
      5.2     0       0  captures<=2
     17.5     0       0  captures<=2
     25.5     0       0  captures<=2
     33.6     0       0  captures<=2
     41.6     0       0  captures<=2
     49.7     0       0  captures<=2
     57.7     0       0  captures<=2
     65.8     0       0  captures<=2
     73.9     0       0  captures<=2
     82.0     0       0  captures<=2
     90.0     0       0  captures<=2
     98.1     0       0  captures<=2
    106.1     0       0  captures<=2
    114.2     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **4** (largest dimension 1152px) at t=90.0s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2395        0        0
       end       8192        3219        3        1
      peak       8192        3219        4        1
```

⚠ Entity count rose by 4096 over the session and was **still
climbing in the second half** (+4096 after t=62.8s). Growth that never falls across room
transitions is the shape of a lifecycle leak; check `runtime_census.csv`
against the room markers in `timeline.md`.

Peak sprites: **383** (35 visible), text2d 15, per-view projections 24 at t=69.8s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5429** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         3.518          7.633      103  render/main_transparent_pass_3d/elapsed_gpu
         1.266          3.247      104  render/main_opaque_pass_2d/elapsed_gpu
         0.514          1.000      104  render/upscaling/elapsed_gpu
         0.442          3.413      104  render/ui/elapsed_gpu
         0.164          0.459      103  render/main_transparent_pass_3d/elapsed_cpu
         0.026          0.052      104  render/ui/elapsed_cpu
         0.026          0.265      104  render/main_opaque_pass_2d/elapsed_cpu
         0.019          0.050      103  render/early_mesh_preprocessing/elapsed_gpu
         0.003          0.016      103  render/bin_unpacking/elapsed_gpu
         0.003          0.007      103  render/bin_unpacking/elapsed_cpu
         0.003          0.027      103  render/early_mesh_preprocessing/elapsed_cpu
         0.003          0.006      104  render/upscaling/elapsed_cpu
         0.002          0.016      103  render/main_opaque_pass_3d/elapsed_gpu
         0.002          0.004      103  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.014      104  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.002      104  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   8497407.767   11157772.000      103  render/main_transparent_pass_3d/fragment_shader_invocations
   1291862.769    1329408.000      104  render/main_opaque_pass_2d/fragment_shader_invocations
    303055.692    4436540.000      104  render/ui/fragment_shader_invocations
      3075.602       5315.000      103  render/main_transparent_pass_3d/vertex_shader_invocations
      1632.155       3929.000      103  render/main_transparent_pass_3d/clipper_invocations
       851.029       2798.000      103  render/main_transparent_pass_3d/clipper_primitives_out
       671.538        874.000      104  render/ui/vertex_shader_invocations
       334.769        436.000      104  render/ui/clipper_primitives_out
       334.769        436.000      104  render/ui/clipper_invocations
       129.864        448.000      103  render/early_mesh_preprocessing/compute_shader_invocations
         3.981          4.000      104  render/main_opaque_pass_2d/vertex_shader_invocations
         1.981          2.000      104  render/main_opaque_pass_2d/clipper_invocations
         1.981          2.000      104  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      104  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      104  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      104  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      104  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      103  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000      103  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000      103  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000      103  render/bin_unpacking/compute_shader_invocations
         0.000          0.000      103  render/main_opaque_pass_3d/clipper_invocations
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

Mean milliseconds per frame over 7679 frames, summing to 14.33ms:

```text
    5.11 ms   35.6%  PreUpdate
    3.45 ms   24.1%  Update
    3.03 ms   21.1%  outside
    2.15 ms   15.0%  PostUpdate
    0.33 ms    2.3%  Last
    0.12 ms    0.8%  First
    0.07 ms    0.5%  RunFixedMainLoop
    0.04 ms    0.3%  SpawnScene
    0.03 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    5.11    16.66     3.26   PreUpdate
    3.45     8.14     2.36   Update
    3.03     9.39     3.10   outside
    2.15     5.17     2.41   PostUpdate
    0.33     0.69     2.06   Last
    0.12     0.38     3.11   First
    0.07     0.19     2.59   RunFixedMainLoop
    0.04     0.09     2.09   SpawnScene
    0.03     0.05     1.93   StateTransition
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
  99.1%  the game itself
   0.9%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 99.1%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  83.6%  game binary + its Rust/C deps
  14.5%  kernel
   1.7%  GPU driver / graphics stack
   0.3%  audio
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
     3.76%  Async Compute T  ambition_game_bin               [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                   
     3.47%  Async Compute T  libc.so.6                       [.] __memmove_avx_unaligned_erms                                                                                                           
     1.36%  Compute Task Po  ambition_game_bin               [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                 
     1.32%  ambition_game_b  [unknown]                       [.] 0000000000000000                                                                                                                       
     1.31%  ambition_game_b  ambition_game_bin               [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run           
     1.20%  Compute Task Po  [kernel.kallsyms]               [k] syscall_return_via_sysret                                                                                                              
     1.09%  ambition_game_b  libc.so.6                       [.] __memcmp_avx2_movbe                                                                                                                    
     1.09%  Compute Task Po  [unknown]                       [.] 0000000000000000                                                                                                                       
     1.07%  Compute Task Po  ambition_game_bin               [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                
     1.06%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells::{closure#3}                                                   
     0.93%  Async Compute T  ambition_game_bin               [.] floorf                                                                                                                                 
     0.93%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells                                                                
     0.88%  ambition_game_b  ambition_game_bin               [.] _mi_page_malloc_zero                                                                                                                   
     0.86%  Async Compute T  ambition_game_bin               [.] ambition_platformer2d_core::frame::thread::validate_volume_bounds                                                                      
     0.83%  Async Compute T  ambition_game_bin               [.] ambition_platformer2d_core::movement::update_body_with_frame_clusters                                                                  
     0.77%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::world::World>::material_axis_contacts                                                                     
     0.67%  ambition_game_b  libc.so.6                       [.] __memmove_avx_unaligned_erms                                                                                                           
     0.66%  Async Compute T  ambition_game_bin               [.] ambition_platformer2d_core::movement::integration::integrate_velocity_clusters                                                         
     0.64%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::layered::Layered<ambition_platformer2d_core::world::Block>>::near_items                                   
     0.62%  ambition_game_b  ambition_game_bin               [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                        
     0.61%  Async Compute T  ambition_game_bin               [.] ambition_platformer2d_core::movement::collision::sweep_player_axis_clusters                                                            
     0.57%  Async Compute T  ambition_game_bin               [.] _mi_page_malloc_zero                                                                                                                   
     0.57%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::world::World>::first_material_contact::<ambition_platformer2d_core::movement::collision::sweep_player_axis
     0.56%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::frame::similarity::Sim2>::admits_resolution                                                               
     0.52%  ambition_game_b  [kernel.kallsyms]               [k] syscall_return_via_sysret                                                                                                              
     0.50%  threaded-ml      [kernel.kallsyms]               [k] rt_mutex_slowlock_block.constprop.0                                                                                                    
     0.49%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::frame::material_cast::cell::MaterialCell>::bounds                                                         
     0.49%  Async Compute T  ambition_game_bin               [.] ambition_platformer2d_core::movement::collision::material_axis_hits                                                                    
     0.46%  Compute Task Po  ambition_game_bin               [.] <offset_allocator::Allocator>::with_max_allocs                                                                                         
     0.43%  Async Compute T  ambition_game_bin               [.] <ambition_platformer2d_core::frame::similarity::Sim2>::from_wide_translation                                                           
     0.42%  Compute Task Po  ambition_game_bin               [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#
     0.42%  Compute Task Po  ambition_game_bin               [.] _mi_page_malloc_zero                                                                                                                   
     0.41%  Async Compute T  ambition_game_bin               [.] ambition_platformer2d_core::frame::thread::validate_volume_map                                                                         
     0.41%  ambition_game_b  ambition_game_bin               [.] mi_free                                                                                                                                
     0.40%  Async Compute T  ambition_game_bin               [.] mi_free                                                                                                                                
```

## Assets and render resources

- Decoded images: 85 → 313 (162.7 MP, 651.0 MB of decode work).
- Images resident at end: 285.
- **Resident image BYTES at end: 651.0 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 8 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **194 images (125.7 MP)** at 13.7s. Each is extracted into the render world once, so this is what a frame spike is made of.

⚠ 2 GENERATED image(s) were allocated during gameplay (2.6 MP) — atlases or render targets, not content. Real cost, but nothing to demand earlier.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 155) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⛔ **1 of 30 notable decodes landed during SETTLED play** (4.4 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   4.4MP  at 91.185s  content://ambition_shared/__art/bundles/36de13d3559313d58c29767403801af234fa870ae7a0d57115952b94849a4c79/runtime/full/sprites/full/ninja_morinu_parts.png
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
- `perf.data`: 1440492 bytes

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

