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
| run command | `/home/joncrall/code/ambition/target/profiling/ambition_game_bin --start-room frontier_capital_lower_wards ` |
| host | `calculex` |
| kernel | `Linux calculex 5.15.0-204-generic #214-Ubuntu SMP Fri Nov 6 00:52:52 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux` |
| workload census | on at 1 Hz |
| headless | no |
| scenario | `ambition-autoplay:railway_road` |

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

Observed span of the game's own log: **70.7s**.

## Frame time

57 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
      5.2       2   310.8   525.0   525.0   525.0    525.0
      6.2     123     8.1     6.0     8.5    57.7    189.6
      8.2      86    11.7     7.5    20.0    75.8    185.9
      7.2      77    13.1     7.1    36.3    83.6    170.0
     11.2      71    14.2    11.4    22.6    62.5    117.2
     12.2      72    14.0    12.9    19.2    27.0     81.6
     14.2      85    11.9    12.6    15.5    18.4     24.5
     50.5      81    12.5    12.8    16.3    21.7     24.4
```

Full series: `frame_times.csv`.

14 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   12.950s     524.8 ms
   13.235s     189.6 ms
   15.796s     185.9 ms
   14.316s     170.0 ms
   18.460s     117.2 ms
   12.426s      96.1 ms
   14.558s      84.7 ms
   19.845s      81.7 ms
   15.458s      75.9 ms
   14.944s      73.5 ms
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
    1        0     True  frontier_capital_lower_wards -> frontier_belt
```

Frames over 33.4 ms AFTER the last transition was logged (t=18.484s): **2**, worst 81.7 ms.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 787 images / 323.1 MP in total; 76 were notable enough to print.

```text
ordered by: frame
before frontier_capital_lower_wards: 12 image(s), 23.3 MP
  character-sheet          6     9.3 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  parallax                 1     1.3 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      4.0        5       2      1       0      1
      6.2        5       2      1       0      1
      8.2        6       2      1       0      1
     10.2        8       4      1       2      1
     12.2        6       2      1       0      1
     14.2        6       2      1       0      1
     16.2        6       2      1       0      1
     18.2        6       2      1       0      1
     20.2        6       2      1       0      1
     22.3        6       2      1       0      1
     24.3        6       2      1       0      1
     26.3        6       2      1       0      1
     28.3        6       2      1       0      1
     30.3        6       2      1       0      1
     32.3        6       2      1       0      1
     34.3        6       2      1       0      1
     36.4        6       2      1       0      1
     38.4        6       2      1       0      1
     40.4        6       2      1       0      1
     42.4        6       2      1       0      1
     44.4        6       2      1       0      1
     46.4        6       2      1       0      1
     48.4        6       2      1       0      1
     50.5        6       2      1       0      1
     52.5        6       2      1       0      1
     54.5        6       2      1       0      1
     56.5        6       2      1       0      1
     58.5        6       2      1       0      1
     60.5        6       2      1       0      1
```

Peak world-rendering cameras: **1** at t=4.0s.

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

Peak active portal capture rigs: **0** of 0 at t=4.0s.

```text
        t  rigs  active  budget
      4.0     0       0  captures<=2
      8.2     0       0  captures<=2
     12.2     0       0  captures<=2
     16.2     0       0  captures<=2
     20.2     0       0  captures<=2
     24.3     0       0  captures<=2
     28.3     0       0  captures<=2
     32.3     0       0  captures<=2
     36.4     0       0  captures<=2
     40.4     0       0  captures<=2
     44.4     0       0  captures<=2
     48.4     0       0  captures<=2
     52.5     0       0  captures<=2
     56.5     0       0  captures<=2
     60.5     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **2** (largest dimension 288px) at t=10.2s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2430        0        0
       end      16384        3258       85        1
      peak      16384        3258       85        1
```

Entity count rose by 12288 and then held flat at 16384 for the rest of the session — the shape of a scene
spawning once, not a leak.

Peak sprites: **1518** (0 visible), text2d 352, per-view projections 137 at t=26.3s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5576** in 42 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
         3.735          6.853       55  render/main_transparent_pass_3d/elapsed_gpu
         1.166          2.717       55  render/main_opaque_pass_3d/elapsed_gpu
         0.486          0.665       56  render/upscaling/elapsed_gpu
         0.342          1.727       56  render/ui/elapsed_gpu
         0.144          0.343       55  render/main_transparent_pass_3d/elapsed_cpu
         0.132          0.144       56  render/main_opaque_pass_2d/elapsed_gpu
         0.050          0.124       55  render/main_opaque_pass_3d/elapsed_cpu
         0.030          0.060       56  render/ui/elapsed_cpu
         0.023          0.070       56  render/main_opaque_pass_2d/elapsed_cpu
         0.017          0.036       55  render/early_mesh_preprocessing/elapsed_gpu
         0.008          0.024       55  render/early_mesh_preprocessing/elapsed_cpu
         0.007          0.025       55  render/bin_unpacking/elapsed_cpu
         0.006          0.024       56  render/upscaling/elapsed_cpu
         0.003          0.006       55  render/bin_unpacking/elapsed_gpu
         0.002          0.004       56  render/main_transparent_pass_2d/elapsed_cpu
         0.001          0.002       56  render/main_transparent_pass_2d/elapsed_gpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   5596141.236    7397080.000       55  render/main_transparent_pass_3d/fragment_shader_invocations
   1875184.655    2895500.000       55  render/main_opaque_pass_3d/fragment_shader_invocations
    334909.000    4436708.000       56  render/ui/fragment_shader_invocations
     76062.857      83520.000       56  render/main_opaque_pass_2d/fragment_shader_invocations
      4144.673       6411.000       55  render/main_transparent_pass_3d/vertex_shader_invocations
      2076.091       3295.000       55  render/main_transparent_pass_3d/clipper_invocations
       871.091       1912.000       55  render/main_transparent_pass_3d/clipper_primitives_out
       641.143        834.000       56  render/ui/vertex_shader_invocations
       453.509       2485.000       55  render/main_opaque_pass_3d/vertex_shader_invocations
       319.571        416.000       56  render/ui/clipper_primitives_out
       319.571        416.000       56  render/ui/clipper_invocations
       264.145        448.000       55  render/early_mesh_preprocessing/compute_shader_invocations
       226.782       1243.000       55  render/main_opaque_pass_3d/clipper_invocations
        74.418        256.000       55  render/main_opaque_pass_3d/clipper_primitives_out
         3.911          4.000       56  render/main_opaque_pass_2d/vertex_shader_invocations
         1.911          2.000       56  render/main_opaque_pass_2d/clipper_invocations
         1.911          2.000       56  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000       56  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000       56  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000       56  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000       56  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       55  render/bin_unpacking/compute_shader_invocations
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

Mean milliseconds per frame over 4666 frames, summing to 12.33ms:

```text
    4.35 ms   35.2%  Update
    3.52 ms   28.6%  PreUpdate
    2.60 ms   21.1%  PostUpdate
    1.14 ms    9.2%  outside
    0.26 ms    2.1%  Last
    0.12 ms    1.0%  First
    0.11 ms    0.9%  AfterUpdate
    0.10 ms    0.8%  AfterFirst
    0.05 ms    0.4%  SpawnScene
    0.05 ms    0.4%  RunFixedMainLoop
    0.03 ms    0.2%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
    4.35     6.73     1.55   Update
    3.52     7.27     2.06   PreUpdate
    2.60     4.35     1.67   PostUpdate
    1.14     1.84     1.62   outside
    0.26     0.36     1.36   Last
    0.12     0.18     1.52   First
    0.11     0.15     1.40   AfterUpdate
    0.10     0.15     1.55   AfterFirst
    0.05     0.07     1.36   SpawnScene
    0.05     0.09     1.62   RunFixedMainLoop
    0.03     0.04     1.46   StateTransition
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
  85.9%  game binary + its Rust/C deps
  11.2%  kernel
   2.5%  GPU driver / graphics stack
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
     2.52%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     1.83%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.33%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     1.29%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.27%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     1.13%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     1.04%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.87%  ambition_game_b  ambition_game_bin              [.] mi_free                                                                                                                                 
     0.86%  ambition_game_b  ambition_game_bin              [.] <antlr_rust::atn_config::ATNConfig>::cloned                                                                                             
     0.78%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.74%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read                                                                                              
     0.65%  IO Task Pool (1  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.64%  yarn-precompile  ambition_game_bin              [.] <antlr_rust::parser_atn_simulator::ParserATNSimulator>::closure_work::<antlr_rust::parser::BaseParser<yarnspinner_compiler::parser::gene
     0.59%  IO Task Pool (0  ambition_game_bin              [.] png::filter::paeth::unfilter                                                                                                            
     0.52%  ambition_game_b  libvulkan_intel.so             [.] 0x0000000000090baf                                                                                                                      
     0.52%  IO Task Pool (0  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read                                                                                              
     0.51%  ambition_game_b  ambition_game_bin              [.] ambition_sprite_sheet::published_cache::derived::<ambition_sprite_part_format::parts::Published, ambition_sprite_sheet::baked_part_flipb
     0.51%  ambition_game_b  ambition_game_bin              [.] ambition_sprite_sheet::character::rigged::art_overhang                                                                                  
     0.50%  ambition_game_b  ambition_game_bin              [.] __rustc::__rust_dealloc                                                                                                                 
     0.49%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::query::par_iter::QueryParIter<(bevy_ecs::entity::Entity, &bevy_camera::visibility::InheritedVisibility, &mut bevy_camera::vis
     0.49%  Async Compute T  [kernel.kallsyms]              [k] clear_page_erms                                                                                                                         
     0.49%  ambition_game_b  [kernel.kallsyms]              [k] _raw_spin_lock_irqsave                                                                                                                  
     0.47%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::world::unsafe_world_cell::UnsafeWorldCell>::get_resource_with_ticks                                                          
     0.47%  ambition_game_b  ambition_game_bin              [.] <bevy_system_sleep::Gate as bevy_ecs::system::system::System>::run                                                                      
     0.47%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::query::par_iter::QueryParIter<(bevy_ecs::entity::Entity, &bevy_camera::visibility::InheritedVisibility, &mut bevy_camera::vis
     0.44%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     0.44%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::query::iter::QueryIter<(bevy_ecs::entity::Entity, &bevy_camera::visibility::InheritedVisibility, &mut bevy_camera::visibility
     0.43%  Async Compute T  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.42%  cpal_alsa_out    ambition_game_bin              [.] cpal::host::alsa::poll_for_period                                                                                                       
     0.40%  ambition_game_b  ambition_game_bin              [.] mi_theap_malloc_aligned                                                                                                                 
     0.40%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::check_str                                                                                                         
     0.39%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::skip_ws                                                                                                           
     0.38%  ambition_game_b  ambition_game_bin              [.] <ambition_sprite_sheet::character::rigged::hierarchy::Hierarchy>::overhang                                                              
     0.37%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_core::dsp::mdct::Imdct>::imdct                                                                                               
     0.37%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::query::iter::QueryIter<(bevy_ecs::entity::Entity, &mut ambition_geometry::geometry::CenteredAabb, &mut ambition_characters::a
```

## Assets and render resources

- Decoded images: 80 → 787 (323.1 MP, 1292.3 MB of decode work).
- Images resident at end: 761.
- **Resident image BYTES at end: 1292.3 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 2 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **611 images (244.1 MP)** at 10.9s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 159) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 21 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **1 of 76 notable decodes landed during SETTLED play** (1.2 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   1.2MP  at 58.793s  sprites/full/entities/flame_tongues.png
```

76 notable texture decodes, none repeated.

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 529796 bytes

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

