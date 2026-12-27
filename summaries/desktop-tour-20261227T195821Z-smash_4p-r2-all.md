# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `8a794a031fc1` on `main` |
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

Observed span of the game's own log: **70.5s**.

## Frame time

62 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      3.0      23    12.9     4.5    92.0   105.6    105.6
     16.0      85    11.9     9.8    19.2    80.5    104.8
     53.2      78    13.0    12.2    19.0    20.7     72.5
     15.0     123     8.2     6.5    10.9    63.6     65.5
     17.0     106     9.5     9.4    15.7    18.7     31.2
     30.1      97    10.3    10.3    15.7    18.5     26.9
     26.1      90    11.1    11.6    16.0    21.0     26.1
     58.3      82    12.4    12.2    17.9    22.0     24.4
```

Full series: `frame_times.csv`.

7 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
    7.636s     108.9 ms
   19.896s     104.8 ms
    7.527s      90.4 ms
   20.379s      80.4 ms
   57.563s      72.5 ms
   19.514s      65.4 ms
   19.425s      63.5 ms
```

Full list: `frame_spikes.csv`.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 362 images / 114.4 MP in total; 27 were notable enough to print.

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
      2.0        5       2      1       0      1
      5.0        5       2      1       0      1
      8.0        5       2      1       0      1
     11.0        5       2      1       0      1
     14.0        5       2      1       0      1
     17.0        5       2      1       0      1
     20.1        5       2      1       0      1
     23.1        5       2      1       0      1
     26.1        5       2      1       0      1
     29.1        5       2      1       0      1
     32.1        5       2      1       0      1
     35.1        5       2      1       0      1
     38.2        5       2      1       0      1
     41.2        6       2      1       0      1
     44.2        7       2      1       0      1
     47.2        7       2      1       0      1
     50.2        7       2      1       0      1
     53.2        7       2      1       0      1
     56.2        8       2      1       0      1
     59.3        8       2      1       0      1
     62.3        9       2      1       0      1
```

Peak world-rendering cameras: **1** at t=2.0s.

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

Peak active portal capture rigs: **0** of 0 at t=2.0s.

```text
        t  rigs  active  budget
      2.0     0       0  captures<=2
      7.0     0       0  captures<=2
     12.0     0       0  captures<=2
     17.0     0       0  captures<=2
     22.1     0       0  captures<=2
     27.1     0       0  captures<=2
     32.1     0       0  captures<=2
     37.1     0       0  captures<=2
     42.2     0       0  captures<=2
     47.2     0       0  captures<=2
     52.2     0       0  captures<=2
     57.2     0       0  captures<=2
     62.3     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **4** (largest dimension 192px) at t=60.3s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2390        0        0
       end       4096        2977        5        0
      peak       4096        2977        5        0
```

Peak sprites: **368** (0 visible), text2d 25, per-view projections 8 at t=58.3s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5440** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         1.389          3.349       49  render/main_transparent_pass_3d/elapsed_gpu
         0.974          4.498       62  render/ui/elapsed_gpu
         0.484          0.617       61  render/upscaling/elapsed_gpu
         0.243          0.508       49  render/main_transparent_pass_3d/elapsed_cpu
         0.030          0.052       62  render/main_opaque_pass_2d/elapsed_cpu
         0.026          0.075       62  render/ui/elapsed_cpu
         0.024          0.227       62  render/main_opaque_pass_2d/elapsed_gpu
         0.017          0.076       49  render/early_mesh_preprocessing/elapsed_gpu
         0.005          0.024       49  render/early_mesh_preprocessing/elapsed_cpu
         0.005          0.022       61  render/upscaling/elapsed_cpu
         0.005          0.025       49  render/bin_unpacking/elapsed_cpu
         0.003          0.023       49  render/main_opaque_pass_3d/elapsed_cpu
         0.003          0.016       49  render/bin_unpacking/elapsed_gpu
         0.002          0.018       49  render/main_opaque_pass_3d/elapsed_gpu
         0.002          0.015       62  render/main_transparent_pass_2d/elapsed_gpu
         0.002          0.006       62  render/main_transparent_pass_2d/elapsed_cpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   5109983.510    6863316.000       49  render/main_transparent_pass_3d/fragment_shader_invocations
   1134002.903    5609476.000       62  render/ui/fragment_shader_invocations
     18941.939      20527.000       49  render/main_transparent_pass_3d/vertex_shader_invocations
     16165.161      83520.000       62  render/main_opaque_pass_2d/fragment_shader_invocations
      9470.469      10263.000       49  render/main_transparent_pass_3d/clipper_invocations
      2263.735       4433.000       49  render/main_transparent_pass_3d/clipper_primitives_out
       414.226       2982.000       62  render/ui/vertex_shader_invocations
       218.122        512.000       49  render/early_mesh_preprocessing/compute_shader_invocations
       206.129       1490.000       62  render/ui/clipper_primitives_out
       206.129       1490.000       62  render/ui/clipper_invocations
         3.194          4.000       62  render/main_opaque_pass_2d/vertex_shader_invocations
         1.194          2.000       62  render/main_opaque_pass_2d/clipper_invocations
         0.823          2.000       62  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       62  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       62  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       62  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       62  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       49  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000       49  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000       49  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000       49  render/bin_unpacking/compute_shader_invocations
         0.000          0.000       49  render/main_opaque_pass_3d/clipper_invocations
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

Mean milliseconds per frame over 6852 frames, summing to 9.09ms:

```text
    2.29 ms   25.2%  Update
    2.20 ms   24.2%  outside
    2.16 ms   23.8%  PreUpdate
    1.91 ms   21.0%  PostUpdate
    0.27 ms    2.9%  Last
    0.13 ms    1.5%  First
    0.06 ms    0.7%  RunFixedMainLoop
    0.04 ms    0.5%  SpawnScene
    0.03 ms    0.3%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    2.29     4.56     1.99   Update
    2.20     2.81     1.28   outside
    2.16     4.00     1.85   PreUpdate
    1.91     4.07     2.14   PostUpdate
    0.27     0.41     1.56   Last
    0.13     0.17     1.30   First
    0.06     0.12     1.81   RunFixedMainLoop
    0.04     0.08     1.97   SpawnScene
    0.03     0.04     1.57   StateTransition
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
  77.6%  game binary + its Rust/C deps
  16.6%  kernel
   4.8%  GPU driver / graphics stack
   1.0%  audio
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
     2.36%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     2.25%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     2.14%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.21%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     1.16%  ambition_game_b  ambition_game_bin              [.] <gpu_allocator::allocator::free_list_allocator::FreeListAllocator as gpu_allocator::allocator::SubAllocator>::allocate                  
     1.14%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     1.14%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     0.97%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     0.80%  content-look     [kernel.kallsyms]              [k] link_path_walk.part.0.constprop.0                                                                                                       
     0.61%  ambition_game_b  ambition_game_bin              [.] <antlr_rust::atn_state::BaseATNState as antlr_rust::atn_state::ATNState>::get_state_number                                              
     0.60%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.59%  Compute Task Po  ambition_game_bin              [.] async_executor::steal::<async_task::runnable::Runnable>                                                                                 
     0.58%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     0.57%  content-look     [kernel.kallsyms]              [k] inode_permission                                                                                                                        
     0.54%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::query::state::QueryState<&bevy_render::view::visibility::RenderShadowMapVisibleEntities>>::update_archetypes_unsafe_world_cel
     0.51%  ambition_game_b  libc.so.6                      [.] __memset_avx2_unaligned_erms                                                                                                            
     0.51%  ambition_game_b  libvulkan_intel.so             [.] 0x00000000003ff6b0                                                                                                                      
     0.50%  threaded-ml      [kernel.kallsyms]              [k] rt_mutex_slowlock_block.constprop.0                                                                                                     
     0.50%  content-look     [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.48%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                          
     0.44%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.42%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::skip_ws                                                                                                           
     0.41%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                          
     0.39%  content-look     [kernel.kallsyms]              [k] security_inode_getattr                                                                                                                  
     0.39%  ambition_game_b  ambition_game_bin              [.] ambition_sprite_sheet::character::rigged::art_overhang                                                                                  
     0.37%  ambition_game_b  ambition_game_bin              [.] mi_theap_malloc_aligned                                                                                                                 
     0.37%  threaded-ml      [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.36%  threaded-ml      libpulsecommon-15.99.so        [.] pa_pdispatch_run                                                                                                                        
     0.35%  Compute Task Po  ambition_game_bin              [.] <std::sys::sync::condvar::futex::Condvar>::wait                                                                                         
     0.33%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_mut_by_id                                                           
     0.33%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.31%  content-look     [kernel.kallsyms]              [k] entry_SYSCALL_64                                                                                                                        
     0.29%  ambition_game_b  ambition_game_bin              [.] <&mut bevy_sprite_render::mesh2d::material::queue_material2d_meshes<ambition_content::presentation::optical_camouflage::OpticalCamouflag
     0.29%  IO Task Pool (0  ambition_game_bin              [.] <alloc::collections::btree::map::Iter<alloc::string::String, ambition_asset_manager::content_library::LibraryFile> as core::iter::traits
     0.29%  content-look     [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
```

## Assets and render resources

- Decoded images: 77 → 363 (114.9 MP, 459.7 MB of decode work).
- Images resident at end: 316.
- **Resident image BYTES at end: 457.8 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 8 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **132 images (14.1 MP)** at 5.0s. Each is extracted into the render world once, so this is what a frame spike is made of.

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
- `perf.data`: 663388 bytes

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

