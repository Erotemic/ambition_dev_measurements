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
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin --start-room portal_lab ` |
| host | `calculex` |
| kernel | `Linux calculex 5.15.0-204-generic #214-Ubuntu SMP Fri Nov 6 00:52:52 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `ambition-autoplay:portal_profile` |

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

Observed span of the game's own log: **120.6s**.

## Frame time

111 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      6.3      39    59.0     9.4    94.2  1629.7   1629.7
      3.0       2   220.9   301.5   301.5   301.5    301.5
      4.0      98    10.6     7.2    17.6    59.2    186.8
     23.4      58    17.5    15.5    20.9    24.7    135.4
     22.4      52    19.2    15.4    33.2    54.8    114.0
     32.5      77    12.9    10.5    23.8    82.2    100.9
     33.5      77    13.1    12.3    17.4    47.3     58.9
     15.4      87    11.5    11.8    16.9    26.0     41.3
```

Full series: `frame_times.csv`.

19 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   11.074s    1627.9 ms
    7.735s     305.1 ms
    8.012s     186.7 ms
    7.430s     137.9 ms
   28.057s     135.4 ms
    9.011s     133.6 ms
   26.811s     102.5 ms
   36.428s     100.9 ms
    9.409s      94.1 ms
   36.721s      82.2 ms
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
    1        0     True  portal_lab -> central_hub_complex
    2        0     True  central_hub_complex -> character_gallery_foyer
    3        0     True  character_gallery_foyer -> hall_of_characters_passage
    4        0     True  hall_of_characters_passage -> hall_of_characters
```

Frames over 33.4 ms AFTER the last transition was logged (t=37.409s): **1**, worst 47.3 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 802 images / 334.4 MP in total; 90 were notable enough to print.

```text
ordered by: frame
before portal_lab: 9 image(s), 17.3 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  parallax                 4     4.6 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      1.9        5       2      1       0      1
      8.3       36       4      1       2      1
     13.4       36       2      1       0      1
     18.4       37       3      2       1      1
     23.4        9       3      1       1      1
     28.4        8       2      1       0      1
     33.5       12       6      1       4      1
     38.5       12       6      1       4      1
     43.5       12       2      1       0      1
     48.6       12       2      1       0      1
     53.6       12       2      1       0      1
     58.6       12       2      1       0      1
     63.6       12       2      1       0      1
     68.6       12       2      1       0      1
     73.7       12       2      1       0      1
     78.7       12       2      1       0      1
     83.7       12       2      1       0      1
     88.7       12       2      1       0      1
     93.8       12       2      1       0      1
     98.8       12       2      1       0      1
    103.8       12       2      1       0      1
    108.8       12       2      1       0      1
    113.9       12       2      1       0      1
```

Peak world-rendering cameras: **2** at t=15.4s.

⭐ **The world was drawn 2 times in one frame at peak.** Only
cameras that draw the SIMULATED WORLD are counted — main gameplay, a
split-screen local view, a portal capture rig — so the HUD is not one of
these. Each is a full pass over the visible population. Check
`camera_views.csv` for which roles were live together and at what
resolution each drew.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
       offscreen  Portal carry camera 0, Portal carry camera 1, rigged impostor camera, rigged impostor unpremultiply 
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
  portal_capture  Portal view capture (c128), Portal view capture (c129), Portal view capture (c130), Portal view capt
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **1** of 26 at t=15.4s.

```text
        t  rigs  active  budget
      1.9     0       0  captures<=2
     12.4    26       0  captures<=2
     21.4    26       0  captures<=2
     30.5     0       0  captures<=2
     39.5     0       0  captures<=2
     48.6     0       0  captures<=2
     57.6     0       0  captures<=2
     66.6     0       0  captures<=2
     75.7     0       0  captures<=2
     84.7     0       0  captures<=2
     93.8     0       0  captures<=2
    102.8     0       0  captures<=2
    111.9     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **6** (largest dimension 900px) at t=15.4s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2403        0        0
       end       8192        3245      134        1
      peak       8192        3245      134        1
```

⚠ Entity count rose by 4096 over the session and was **still
climbing in the second half** (+4096 after t=59.6s). Growth that never falls across room
transitions is the shape of a lifecycle leak; check `runtime_census.csv`
against the room markers in `timeline.md`.

Peak sprites: **145** (0 visible), text2d 100, per-view projections 44 at t=22.4s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5429** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         2.329          9.859      109  render/main_transparent_pass_3d/elapsed_gpu
         0.554          0.960      110  render/upscaling/elapsed_gpu
         0.482          3.857      110  render/ui/elapsed_gpu
         0.150          0.270      109  render/main_transparent_pass_3d/elapsed_cpu
         0.111          0.472      110  render/main_opaque_pass_2d/elapsed_gpu
         0.027          0.061      110  render/ui/elapsed_cpu
         0.022          0.067      109  render/early_mesh_preprocessing/elapsed_gpu
         0.012          0.028      110  render/main_opaque_pass_2d/elapsed_cpu
         0.004          0.025      109  render/bin_unpacking/elapsed_gpu
         0.004          0.023      110  render/upscaling/elapsed_cpu
         0.003          0.012      109  render/bin_unpacking/elapsed_cpu
         0.003          0.016      109  render/early_mesh_preprocessing/elapsed_cpu
         0.002          0.016      109  render/main_opaque_pass_3d/elapsed_gpu
         0.002          0.005      109  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.019      110  render/main_transparent_pass_2d/elapsed_gpu
         0.001          0.009      110  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   5653681.248    9956388.000      109  render/main_transparent_pass_3d/fragment_shader_invocations
    283861.891    4437096.000      110  render/ui/fragment_shader_invocations
     79712.000      95008.000      110  render/main_opaque_pass_2d/fragment_shader_invocations
     19574.835      22629.000      109  render/main_transparent_pass_3d/vertex_shader_invocations
      9785.092      11301.000      109  render/main_transparent_pass_3d/clipper_invocations
      1588.642       3804.000      109  render/main_transparent_pass_3d/clipper_primitives_out
       621.018        762.000      110  render/ui/vertex_shader_invocations
       309.509        380.000      110  render/ui/clipper_primitives_out
       309.509        380.000      110  render/ui/clipper_invocations
       123.890        192.000      109  render/early_mesh_preprocessing/compute_shader_invocations
         3.873          4.000      110  render/main_opaque_pass_2d/vertex_shader_invocations
         1.927          2.000      110  render/main_opaque_pass_2d/clipper_invocations
         1.927          2.000      110  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      110  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      110  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      110  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      110  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000      109  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000      109  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000      109  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000      109  render/bin_unpacking/compute_shader_invocations
         0.000          0.000      109  render/main_opaque_pass_3d/clipper_invocations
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

Mean milliseconds per frame over 9479 frames, summing to 11.92ms:

```text
    3.90 ms   32.7%  Update
    2.86 ms   24.0%  PreUpdate
    2.56 ms   21.5%  outside
    2.06 ms   17.3%  PostUpdate
    0.30 ms    2.5%  Last
    0.10 ms    0.8%  First
    0.07 ms    0.6%  RunFixedMainLoop
    0.04 ms    0.3%  SpawnScene
    0.02 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    3.90     7.25     1.86   Update
    2.86     8.89     3.10   PreUpdate
    2.56     6.88     2.69   outside
    2.06     3.55     1.72   PostUpdate
    0.30     0.43     1.41   Last
    0.10     0.21     2.06   First
    0.07     0.16     2.44   RunFixedMainLoop
    0.04     0.05     1.22   SpawnScene
    0.02     0.05     2.29   StateTransition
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
  77.4%  game binary + its Rust/C deps
  19.8%  kernel
   2.2%  GPU driver / graphics stack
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
     1.95%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.94%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     1.88%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     1.80%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     1.66%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     1.45%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.29%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     0.99%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.87%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.85%  Async Compute T  ambition_game_bin              [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                    
     0.68%  Compute Task Po  ambition_game_bin              [.] <futures_lite::future::Or<futures_lite::future::Or<<bevy_tasks::task_pool::TaskPool>::new_internal::{closure#0}::{closure#0}::{closure#0
     0.65%  Compute Task Po  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.65%  Compute Task Po  ambition_game_bin              [.] <gpu_allocator::allocator::free_list_allocator::FreeListAllocator as gpu_allocator::allocator::SubAllocator>::allocate                  
     0.58%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.56%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.53%  threaded-ml      [kernel.kallsyms]              [k] rt_mutex_slowlock_block.constprop.0                                                                                                     
     0.51%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.44%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.43%  Compute Task Po  ambition_game_bin              [.] _mi_page_free_collect                                                                                                                   
     0.43%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.41%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.40%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     0.38%  Compute Task Po  ambition_game_bin              [.] <concurrent_queue::ConcurrentQueue<async_task::runnable::Runnable>>::pop                                                                
     0.36%  Compute Task Po  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::run_unsafe                                                                  
     0.34%  ambition_game_b  ambition_game_bin              [.] <async_task::task::FallibleTask<core::result::Result<(), alloc::boxed::Box<dyn core::any::Any + core::marker::Send>>> as core::future::f
     0.34%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.34%  Compute Task Po  ambition_game_bin              [.] mi_theap_malloc_aligned                                                                                                                 
     0.32%  Async Compute T  ambition_game_bin              [.] <ambition_platformer2d_core::frame::material_cast::MaterialCast>::cells                                                                 
     0.31%  IO Task Pool (0  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read                                                                                              
     0.31%  content-look     [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.30%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::intersection                                                                                                
     0.30%  Compute Task Po  ambition_game_bin              [.] <event_listener::InnerListener<(), alloc::sync::Arc<event_listener::Inner<()>>>>::poll_internal                                         
     0.29%  Async Compute T  ambition_game_bin              [.] ambition_platformer2d_core::frame::thread::validate_volume_bounds                                                                       
     0.29%  Compute Task Po  ambition_game_bin              [.] <async_executor::Ticker>::sleep                                                                                                         
     0.28%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
```

## Assets and render resources

- Decoded images: 80 → 802 (334.4 MP, 1337.7 MB of decode work).
- Images resident at end: 470.
- **Resident image BYTES at end: 1337.7 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 29 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **199 images (83.7 MP)** at 25.1s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 98) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 56 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **11 of 90 notable decodes landed during SETTLED play** (14.8 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   2.4MP  at 27.355s  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   1.9MP  at 27.386s  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   1.6MP  at 26.418s  content://ambition_shared/backgrounds/parallax_layers/full/boss_near_background.png
   1.6MP  at 26.762s  content://ambition_shared/backgrounds/parallax_layers/full/alarm_near_background.png
   1.3MP  at 27.324s  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
   1.0MP  at 26.418s  content://ambition_shared/backgrounds/parallax_layers/full/boss_sky.png
   1.0MP  at 26.435s  content://ambition_shared/backgrounds/parallax_layers/full/boss_foreground.png
   1.0MP  at 26.435s  content://ambition_shared/backgrounds/parallax_layers/full/boss_far_backplate.png
   1.0MP  at 26.729s  content://ambition_shared/backgrounds/parallax_layers/full/alarm_sky.png
   1.0MP  at 26.729s  content://ambition_shared/backgrounds/parallax_layers/full/alarm_far_backplate.png
```

90 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 1242216 bytes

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

