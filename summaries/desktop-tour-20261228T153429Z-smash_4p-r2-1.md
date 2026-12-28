# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `ef64e5de52d8` on `main` |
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

Observed span of the game's own log: **70.4s**.

## Frame time

62 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     15.4     128     8.7     6.5    11.2    63.9    128.3
      3.3      29    10.4     4.0    89.4   100.7    100.7
     16.4     104     9.7     9.2    17.9    23.6     78.4
     42.5     130     7.7     6.2    11.9    13.3     18.0
     18.4     138     7.3     6.2    10.6    13.4     17.3
     60.6     138     7.3     6.3    11.2    12.1     16.5
     20.4     137     7.3     6.1    11.0    12.2     16.2
     59.6     130     7.7     6.6    12.1    12.6     16.1
```

Full series: `frame_times.csv`.

6 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   20.645s     128.3 ms
    8.390s     100.6 ms
    8.290s      89.1 ms
   21.122s      78.4 ms
   20.299s      64.2 ms
   20.174s      47.8 ms
```

Full list: `frame_spikes.csv`.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 223 images / 73.1 MP in total; 24 were notable enough to print.

```text
ordered by: frame
before smash_stage: 23 image(s), 50.2 MP
  portrait                11    16.3 MP
  character-parts          2    11.7 MP
  parallax                 4     9.7 MP
  fx-sheet                 3     6.6 MP
  vanity-card              2     4.9 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      2.3        5       2      1       0      1
      5.3        5       2      1       0      1
      8.3        5       2      1       0      1
     11.3        5       2      1       0      1
     14.3        5       2      1       0      1
     17.4        5       2      1       0      1
     20.4        5       2      1       0      1
     23.5        5       2      1       0      1
     26.5        5       2      1       0      1
     29.5        5       2      1       0      1
     32.5        5       2      1       0      1
     35.5        5       2      1       0      1
     38.5        5       2      1       0      1
     41.5        6       2      1       0      1
     44.5        7       2      1       0      1
     47.5        7       2      1       0      1
     50.5        7       2      1       0      1
     53.6        7       2      1       0      1
     56.6        8       2      1       0      1
     59.6        8       2      1       0      1
     62.6        9       2      1       0      1
```

Peak world-rendering cameras: **1** at t=2.3s.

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

Peak active portal capture rigs: **0** of 0 at t=2.3s.

```text
        t  rigs  active  budget
      2.3     0       0  captures<=2
      7.3     0       0  captures<=2
     12.3     0       0  captures<=2
     17.4     0       0  captures<=2
     22.4     0       0  captures<=2
     27.5     0       0  captures<=2
     32.5     0       0  captures<=2
     37.5     0       0  captures<=2
     42.5     0       0  captures<=2
     47.5     0       0  captures<=2
     52.6     0       0  captures<=2
     57.6     0       0  captures<=2
     62.6     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **4** (largest dimension 192px) at t=60.6s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2414        0        0
       end       4096        3002        5        0
      peak       4096        3002        5        0
```

Peak sprites: **376** (0 visible), text2d 25, per-view projections 8 at t=58.6s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5573** in 42 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         0.954          4.239       62  render/ui/elapsed_gpu
         0.899          1.495       49  render/main_transparent_pass_3d/elapsed_gpu
         0.482          0.692       62  render/upscaling/elapsed_gpu
         0.414          1.829       49  render/main_opaque_pass_3d/elapsed_gpu
         0.178          0.398       49  render/main_transparent_pass_3d/elapsed_cpu
         0.038          0.083       62  render/main_opaque_pass_2d/elapsed_cpu
         0.023          0.306       62  render/main_opaque_pass_2d/elapsed_gpu
         0.021          0.046       49  render/early_mesh_preprocessing/elapsed_gpu
         0.021          0.058       49  render/main_opaque_pass_3d/elapsed_cpu
         0.021          0.056       62  render/ui/elapsed_cpu
         0.005          0.029       49  render/bin_unpacking/elapsed_cpu
         0.004          0.020       49  render/early_mesh_preprocessing/elapsed_cpu
         0.003          0.024       62  render/upscaling/elapsed_cpu
         0.003          0.021       49  render/bin_unpacking/elapsed_gpu
         0.002          0.020       62  render/main_transparent_pass_2d/elapsed_cpu
         0.001          0.002       62  render/main_transparent_pass_2d/elapsed_gpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   3334712.082    4904980.000       49  render/main_transparent_pass_3d/fragment_shader_invocations
   1484304.408    1597828.000       49  render/main_opaque_pass_3d/fragment_shader_invocations
   1124979.226    5083284.000       62  render/ui/fragment_shader_invocations
     16876.061      18815.000       49  render/main_transparent_pass_3d/vertex_shader_invocations
     16165.161      83520.000       62  render/main_opaque_pass_2d/fragment_shader_invocations
      8437.531       9407.000       49  render/main_transparent_pass_3d/clipper_invocations
      5072.000       5072.000       49  render/main_opaque_pass_3d/vertex_shader_invocations
      2536.000       2536.000       49  render/main_opaque_pass_3d/clipper_invocations
      2099.388       4123.000       49  render/main_transparent_pass_3d/clipper_primitives_out
       418.581       3026.000       62  render/ui/vertex_shader_invocations
       313.306        750.000       49  render/main_opaque_pass_3d/clipper_primitives_out
       280.816        512.000       49  render/early_mesh_preprocessing/compute_shader_invocations
       208.290       1512.000       62  render/ui/clipper_primitives_out
       208.290       1512.000       62  render/ui/clipper_invocations
         3.194          4.000       62  render/main_opaque_pass_2d/vertex_shader_invocations
         1.194          2.000       62  render/main_opaque_pass_2d/clipper_invocations
         0.823          2.000       62  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       62  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       62  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       62  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       62  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       49  render/bin_unpacking/compute_shader_invocations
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

Mean milliseconds per frame over 8826 frames, summing to 7.06ms:

```text
    2.16 ms   30.5%  Update
    1.61 ms   22.7%  PreUpdate
    1.55 ms   22.0%  PostUpdate
    1.08 ms   15.3%  outside
    0.21 ms    3.0%  Last
    0.13 ms    1.8%  AfterFirst
    0.13 ms    1.8%  First
    0.09 ms    1.2%  AfterUpdate
    0.05 ms    0.6%  SpawnScene
    0.04 ms    0.6%  RunFixedMainLoop
    0.02 ms    0.3%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    2.16     3.83     1.78   Update
    1.61     3.15     1.96   PreUpdate
    1.55     2.39     1.54   PostUpdate
    1.08     1.34     1.24   outside
    0.21     0.28     1.31   Last
    0.13     0.18     1.42   AfterFirst
    0.13     0.17     1.31   First
    0.09     0.14     1.60   AfterUpdate
    0.05     0.06     1.40   SpawnScene
    0.04     0.07     1.73   RunFixedMainLoop
    0.02     0.03     1.43   StateTransition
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
  78.3%  game binary + its Rust/C deps
  18.7%  kernel
   2.5%  GPU driver / graphics stack
   0.4%  audio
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
     2.86%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.44%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.30%  ambition_game_b  ambition_game_bin              [.] <bevy_system_sleep::Gate as bevy_ecs::system::system::System>::run                                                                      
     1.30%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     1.29%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     1.07%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.92%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     0.86%  content-look     [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.81%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.70%  ambition_game_b  [kernel.kallsyms]              [k] update_curr                                                                                                                             
     0.69%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     0.64%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.64%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.57%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.56%  threaded-ml      [kernel.kallsyms]              [k] rt_mutex_slowlock_block.constprop.0                                                                                                     
     0.55%  ambition_game_b  ambition_game_bin              [.] bevy_render::view::prepare_view_targets                                                                                                 
     0.52%  ambition_game_b  ambition_game_bin              [.] <wgpu_hal::vulkan::Device as wgpu_hal::dynamic::device::DynDevice>::destroy_buffer                                                      
     0.51%  WSI swapchain q  [kernel.kallsyms]              [k] __check_object_size.part.0                                                                                                              
     0.47%  content-look     [kernel.kallsyms]              [k] inode_permission                                                                                                                        
     0.46%  ambition_game_b  [kernel.kallsyms]              [k] copy_user_enhanced_fast_string                                                                                                          
     0.44%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::skip_ws                                                                                                           
     0.42%  IO Task Pool (0  ambition_game_bin              [.] <regex_syntax::hir::translate::TranslatorI as regex_syntax::ast::visitor::Visitor>::visit_post                                          
     0.40%  content-look     [kernel.kallsyms]              [k] link_path_walk.part.0.constprop.0                                                                                                       
     0.38%  content-look     [kernel.kallsyms]              [k] ext4_getattr                                                                                                                            
     0.37%  ambition_game_b  ambition_game_bin              [.] _RNvXs3_NtNtCsc36rpYXAlPq_4core4hash3sipINtB5_6HasherNtB5_11Sip13RoundsENtB7_6Hasher5writeCsg4wEmxwrNWD_15ambition_render.llvm.380180665
     0.37%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.36%  ambition_game_b  ambition_game_bin              [.] <std::hash::random::RandomState as core::hash::BuildHasher>::hash_one::<&glam::u32::uvec2::UVec2>                                       
     0.36%  threaded-ml      [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.36%  ambition_game_b  ambition_game_bin              [.] <&mut bevy_ui_render::gradient::queue_gradient as core::ops::function::FnMut<(bevy_ecs::change_detection::params::ResMut<bevy_ui_render:
     0.35%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                          
     0.33%  ambition_game_b  libc.so.6                      [.] __libc_calloc                                                                                                                           
     0.33%  Async Compute T  [kernel.kallsyms]              [k] entry_SYSCALL_64                                                                                                                        
     0.31%  ambition_game_b  ambition_game_bin              [.] bevy_ecs::schedule::executor::__rust_begin_short_backtrace::readonly_run::<bool>                                                        
     0.31%  ambition_game_b  ambition_game_bin              [.] <hashbrown::map::HashMap<bevy_ecs::entity::Entity, bevy_ecs::entity::Entity, bevy_platform::hash::FixedHasher>>::retain::<<ambition_rend
     0.31%  ambition_game_b  ambition_game_bin              [.] <alloc::vec::into_iter::IntoIter<(bevy_asset::id::AssetId<ambition_render::rendering::shifted_image::ShiftedImage>, ambition_render::ren
```

## Assets and render resources

- Decoded images: 77 → 224 (73.5 MP, 294.3 MB of decode work).
- Images resident at end: 182.
- **Resident image BYTES at end: 292.4 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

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
- `perf.data`: 650440 bytes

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

