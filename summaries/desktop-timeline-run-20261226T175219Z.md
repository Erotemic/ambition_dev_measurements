# Profiling bundle

## What this measured

| fact | value |
| --- | --- |
| git commit | `4e2fa84b8c82` on `main` |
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

Observed span of the game's own log: **120.5s**.

## Frame time

110 census windows at 1 Hz. Worst windows by max frame:

```text
        t  frames    mean     p50     p95     p99      max
     16.3       1  1379.3  1379.3  1379.3  1379.3   1379.3
     12.9      36    49.8    17.3    30.2  1164.5   1164.5
     13.9      46    36.0    16.5    54.1   707.6    707.6
     59.2      41    34.5    25.4    30.8   423.4    423.4
     18.3      23    44.2    22.9    59.2   391.4    391.4
     14.9       6    61.8    47.0   145.8   145.8    145.8
     94.6      31    36.0    32.5    55.2   134.4    134.4
      4.0      52    19.4    16.8    23.7    29.2    127.5
```

Full series: `frame_times.csv`.

60 frames over the 33.4ms spike threshold. Worst, with the
wall-clock second to look up in the other CSVs:

```text
   20.976s    1374.7 ms
   17.530s    1164.5 ms
   19.229s     703.5 ms
   22.488s     391.3 ms
   18.472s     188.4 ms
   19.455s     145.8 ms
    7.850s     125.4 ms
    7.725s     119.5 ms
    7.605s      93.7 ms
   21.104s      91.4 ms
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
    8      102     True  central_hub_complex -> primeval_trailhead
    9       50     True  primeval_trailhead -> primeval_treetops
   10       54     True  primeval_treetops -> primeval_canopy
   11        0     True  primeval_canopy -> primeval_tyrant_hall
   12        0     True  primeval_tyrant_hall -> primeval_canopy
   13       57     True  primeval_canopy -> primeval_treetops
   14       73     True  primeval_treetops -> primeval_trailhead
   15        0     True  primeval_trailhead -> central_hub_complex
   16        0     True  central_hub_complex -> character_gallery_foyer
   17        0     True  character_gallery_foyer -> hall_of_characters_passage
   18        0     True  hall_of_characters_passage -> hall_of_characters
```

Frames over 33.4 ms AFTER the last transition was logged (t=114.542s): **0**.

The hall entry hitched for nine such frames on 2026-09-01, the worst well over a third of a second, all AFTER the cover lifted. Under the cover they are cover time, which is what a cover is for.

⛔ **THE SPIKE LOG HIT ITS 60-LINE CAP, so this count is a FLOOR, not a total.** Percentile summaries continued; the per-frame lines did not.

## Boot population (what decoded before the first room)

⚠ SAMPLE, NOT POPULATION: `[image]` prints only decodes >= 1.0 MP. This run decoded 1823 images / 624.4 MP in total; 177 were notable enough to print.

```text
ordered by: frame
before central_hub_complex: 16 image(s), 69.1 MP
  character-sheet          5    41.8 MP
  parallax                 4     9.7 MP
  fx-sheet                 3     6.6 MP
  character-parts          1     5.1 MP
  vanity-card              2     4.9 MP
  unknown                  1     1.0 MP
```

## Cameras and views

```text
        t  cameras  active  world  offscr  views
      1.9        5       3      1       0      1
      7.1        5       3      1       0      1
     12.9        5       3      1       0      1
     18.3        8       5      1       2      1
     23.4        6       3      1       0      1
     28.4       10       3      1       0      1
     33.5       10       3      1       0      1
     38.6       10       7      1       4      1
     43.6        8       5      1       2      1
     48.6        6       3      1       0      1
     53.7        7       4      1       1      1
     59.2        6       3      1       0      1
     64.2        6       3      1       0      1
     69.3        6       3      1       0      1
     74.4        6       3      1       0      1
     79.4        6       3      1       0      1
     84.5        6       3      1       0      1
     89.5        8       5      1       2      1
     94.6        9       4      1       1      1
     99.7        7       4      1       1      1
    104.8        6       3      1       0      1
    109.9       10       7      1       4      1
    114.9       10       3      1       0      1
```

Peak world-rendering cameras: **1** at t=1.9s.

The world was drawn **once** per frame throughout: one active
world-rendering camera, no portal capture and no second view. Repeated
world rendering is not what this run's frame cost is.

Distinct cameras seen, by role:

```text
             hud  Front HUD Camera
      local_view  Card view camera, Main Camera
       offscreen  rigged impostor camera, rigged impostor unpremultiply camera, room front field camera
           other  Cube pause camera, Cube scrim display camera, Developer Panel Camera
```

Per-sample rows: `camera_views.csv`.

## Portal and offscreen workload

Peak active portal capture rigs: **0** of 0 at t=1.9s.

```text
        t  rigs  active  budget
      1.9     0       0  captures<=2
     11.1     0       0  captures<=2
     21.3     0       0  captures<=2
     30.5     0       0  captures<=2
     39.6     0       0  captures<=2
     48.6     0       0  captures<=2
     57.8     0       0  captures<=2
     67.3     0       0  captures<=2
     76.4     0       0  captures<=2
     85.5     0       0  captures<=2
     94.6     0       0  captures<=2
    103.8     0       0  captures<=2
    112.9     0       0  captures<=2
```

Full series: `portal_activity.csv`.

Peak offscreen image render targets: **4** (largest dimension 576px) at t=27.4s.

Full series: `render_target_census.csv`. ⚠ `cpu_bytes` there is the CPU-side copy an image still holds; a target uploaded and dropped reports 0 and is still costing VRAM.

## Scene and ECS workload

```text
             entities  archetypes   bodies  players
     start       4096        2362        0        0
       end       4096        3489      129        1
      peak       4096        3489      129        1
```

Peak sprites: **145** (21 visible), text2d 80, per-view projections 45 at t=51.7s. Full series: `draw_census.csv`.

Peak registered systems across visible schedules: **5613** in 38 schedules.

## Render passes

Mean and max over the sampled frames, from Bevy's `RenderDiagnosticsPlugin`.

Pass time, milliseconds:

```text
          mean            max  samples  diagnostic (ms)
        12.136         21.498       99  render/main_transparent_pass_3d/elapsed_gpu
         1.025          1.313      109  render/msaa_writeback/elapsed_gpu
         0.653          3.904      109  render/ui/elapsed_gpu
         0.436          0.555      109  render/upscaling/elapsed_gpu
         0.204          0.666       99  render/main_transparent_pass_3d/elapsed_cpu
         0.103          0.481      109  render/main_opaque_pass_2d/elapsed_gpu
         0.037          0.126      109  render/ui/elapsed_cpu
         0.025          0.056      109  render/main_opaque_pass_2d/elapsed_cpu
         0.014          0.032       99  render/early_mesh_preprocessing/elapsed_gpu
         0.006          0.017      109  render/msaa_writeback/elapsed_cpu
         0.006          0.054       99  render/early_mesh_preprocessing/elapsed_cpu
         0.005          0.033      109  render/upscaling/elapsed_cpu
         0.005          0.027       99  render/bin_unpacking/elapsed_cpu
         0.003          0.007       99  render/main_opaque_pass_3d/elapsed_cpu
         0.002          0.003       99  render/bin_unpacking/elapsed_gpu
         0.002          0.007      109  render/main_transparent_pass_2d/elapsed_cpu
         0.001          0.003       99  render/main_opaque_pass_3d/elapsed_gpu
         0.001          0.002      109  render/main_transparent_pass_2d/elapsed_gpu
```

Pipeline statistics, counts per frame:

```text
          mean            max  samples  diagnostic (count)
   8043432.848   12755440.000       99  render/main_transparent_pass_3d/fragment_shader_invocations
   1016224.624    4775992.000      109  render/ui/fragment_shader_invocations
     77122.055      95008.000      109  render/main_opaque_pass_2d/fragment_shader_invocations
      2048.556       3699.000       99  render/main_transparent_pass_3d/vertex_shader_invocations
      1023.626       1849.000       99  render/main_transparent_pass_3d/clipper_invocations
       824.354       1602.000       99  render/main_transparent_pass_3d/clipper_primitives_out
       665.486       1942.000      109  render/ui/vertex_shader_invocations
       331.743        970.000      109  render/ui/clipper_primitives_out
       331.743        970.000      109  render/ui/clipper_invocations
       128.000        320.000       99  render/early_mesh_preprocessing/compute_shader_invocations
         3.908          4.000      109  render/main_opaque_pass_2d/vertex_shader_invocations
         1.908          2.000      109  render/main_opaque_pass_2d/clipper_invocations
         1.908          2.000      109  render/main_opaque_pass_2d/clipper_primitives_out
         0.000          0.000      109  render/main_transparent_pass_2d/clipper_invocations
         0.000          0.000      109  render/main_transparent_pass_2d/vertex_shader_invocations
         0.000          0.000      109  render/main_transparent_pass_2d/fragment_shader_invocations
         0.000          0.000      109  render/main_transparent_pass_2d/clipper_primitives_out
         0.000          0.000       99  render/main_opaque_pass_3d/fragment_shader_invocations
         0.000          0.000       99  render/main_opaque_pass_3d/vertex_shader_invocations
         0.000          0.000       99  render/main_opaque_pass_3d/clipper_primitives_out
         0.000          0.000       99  render/bin_unpacking/compute_shader_invocations
         0.000          0.000       99  render/main_opaque_pass_3d/clipper_invocations
```

- CPU pass timings: **measured** (9 spans).
- GPU pass timings: **measured** (9 spans).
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

Mean milliseconds per frame over 4495 frames, summing to 25.15ms:

```text
   11.82 ms   47.0%  outside
    5.93 ms   23.6%  PreUpdate
    4.00 ms   15.9%  Update
    2.45 ms    9.7%  PostUpdate
    0.64 ms    2.5%  Last
    0.14 ms    0.5%  First
    0.09 ms    0.4%  RunFixedMainLoop
    0.05 ms    0.2%  SpawnScene
    0.03 ms    0.1%  StateTransition
```

Wall against CPU, per phase. `cpu/wall` is roughly how many cores the phase kept busy: near zero is a STALL (wall time with nothing running), around one is serial work, above one is parallel work.

⛔ NOT `wall - cpu`. The census reads `CLOCK_PROCESS_CPUTIME_ID`, which sums EVERY THREAD, so that difference goes negative on any parallel phase and is not a stall. This table printed it as one until 2026-09-02.

```text
    wall      cpu  cpu/wall   phase
   11.82    19.29     1.63   outside
    5.93    12.42     2.09   PreUpdate
    4.00     6.92     1.73   Update
    2.45     4.90     2.00   PostUpdate
    0.64     1.10     1.73   Last
    0.14     0.25     1.83   First
    0.09     0.18     1.98   RunFixedMainLoop
    0.05     0.09     1.73   SpawnScene
    0.03     0.05     1.65   StateTransition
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
  98.3%  the game itself
   1.7%  audio
```

```text
profiler (Tracy) overhead :  0.0%
codegen inside the capture:  0.0%   (rustc / LLVM / linker threads)
build launcher            :  0.0%   (cargo and shell; NOT a compile)
the game itself           : 98.3%
native attribution        : CLEAN
```

Neither the profiler nor a compile took a share worth correcting for, so
the native symbol ranking and the DSO split below stand on their own.

## Where the native time went

```text
  78.5%  game binary + its Rust/C deps
  19.6%  kernel
   1.4%  GPU driver / graphics stack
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
     1.83%  ambition_game_b  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.66%  Compute Task Po  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     1.42%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::single_threaded::SingleThreadedExecutor as bevy_ecs::schedule::executor::SystemExecutor>::run            
     1.37%  Compute Task Po  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     1.30%  Compute Task Po  [unknown]                      [.] 0000000000000000                                                                                                                        
     1.28%  ambition_game_b  libc.so.6                      [.] __memcmp_avx2_movbe                                                                                                                     
     1.25%  Compute Task Po  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     1.09%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     1.05%  IO Task Pool (0  ambition_game_bin              [.] <symphonia_codec_vorbis::residue::Residue>::read_residue                                                                                
     0.85%  IO Task Pool (0  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read                                                                                              
     0.84%  ambition_game_b  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.77%  ambition_game_b  [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.71%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::skip_ws                                                                                                           
     0.70%  Async Compute T  ambition_game_bin              [.] <ambition_geometry::spatial::range::RangeGrid>::near                                                                                    
     0.70%  Async Compute T  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.63%  ambition_game_b  ambition_game_bin              [.] <fixedbitset::FixedBitSet>::is_disjoint                                                                                                 
     0.62%  IO Task Pool (1  ambition_game_bin              [.] <fdeflate::decompress::Decompressor>::read                                                                                              
     0.57%  ambition_game_b  ambition_game_bin              [.] <ron::parse::Parser>::next_chars_while_from_len                                                                                         
     0.56%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_codec_vorbis::floor::Floor1 as symphonia_codec_vorbis::floor::Floor>::synthesis                                              
     0.55%  threaded-ml      [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.55%  ambition_game_b  [kernel.kallsyms]              [k] clear_page_erms                                                                                                                         
     0.54%  IO Task Pool (1  ambition_game_bin              [.] <symphonia_core::dsp::mdct::Imdct>::imdct                                                                                               
     0.52%  ambition_game_b  ambition_game_bin              [.] _mi_page_malloc_zero                                                                                                                    
     0.52%  ambition_game_b  ambition_game_bin              [.] blake3_hash_many_avx2                                                                                                                   
     0.52%  ambition_game_b  ambition_game_bin              [.] <bevy_ecs::schedule::executor::multi_threaded::Context>::tick_executor                                                                  
     0.50%  IO Task Pool (0  ambition_game_bin              [.] symphonia_core::dsp::fft::no_simd::transform                                                                                            
     0.49%  cpal_alsa_out    libm.so.6                      [.] __powf_fma                                                                                                                              
     0.46%  Compute Task Po  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.46%  content-look     [kernel.kallsyms]              [k] __d_lookup_rcu                                                                                                                          
     0.46%  threaded-ml      [kernel.kallsyms]              [k] rt_mutex_slowlock_block.constprop.0                                                                                                     
     0.43%  content-look     [kernel.kallsyms]              [k] syscall_return_via_sysret                                                                                                               
     0.43%  IO Task Pool (1  libc.so.6                      [.] __memmove_avx_unaligned_erms                                                                                                            
     0.43%  Compute Task Po  [kernel.kallsyms]              [k] entry_SYSCALL_64_after_hwframe                                                                                                          
     0.43%  IO Task Pool (0  ambition_game_bin              [.] <symphonia_codec_vorbis::floor::Floor1 as symphonia_codec_vorbis::floor::Floor>::synthesis                                              
     0.42%  IO Task Pool (0  ambition_game_bin              [.] <symphonia_core::dsp::mdct::Imdct>::imdct                                                                                               
```

## Assets and render resources

- Decoded images: 52 → 1823 (624.4 MP, 2497.6 MB of decode work).
- Images resident at end: 511.
- **Resident image BYTES at end: 2497.6 MB.** This is the number a residency budget is chosen against; a room-to-room walk gives its shape, and the hall was 2153 MB before sheets went render-world-only.

Decode counts only ever rise. A rise with no new room is the same asset
being decoded again; `image_decodes.csv` names which.

⚠ 36 of those images had their bytes DERIVED from the texture descriptor rather than measured, because their CPU copy was dropped. The decode still happened; the total is no longer purely measured.

- Busiest arrival window: **342 images (94.9 MP)** at 20.1s. Each is extracted into the render world once, so this is what a frame spike is made of.

✔ FIRST ROOM: no notable decode landed in the second after the first `room-loaded` (frame 508) with a LATER frame stamp — the first room's art, the player's sheet included, was in before the route activated.

⚠ 140 decode(s) landed WITHIN 3s of a `room-loaded` — a room still arriving. Expected, and the reason "during gameplay" alone is not the contract.

⛔ **10 of 177 notable decodes landed during SETTLED play** (13.8 MP) — more than 3s after the last room finished loading. Each was decoded during play (observed timing, not a measured stall).

Worst offenders by megapixels:

```text
   2.4MP  at 98.847s  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   1.9MP  at 98.847s  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   1.6MP  at 55.678s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_near_background.png
   1.6MP  at 58.761s  content://ambition_shared/backgrounds/parallax_layers/full/primeval_near_background.png
   1.3MP  at 98.847s  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
   1.0MP  at 55.652s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_far_backplate.png
   1.0MP  at 55.652s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_sky.png
   1.0MP  at 55.678s  content://ambition_shared/backgrounds/parallax_layers/full/eclipse_foreground.png
   1.0MP  at 58.731s  content://ambition_shared/backgrounds/parallax_layers/full/primeval_far_backplate.png
   1.0MP  at 58.731s  content://ambition_shared/backgrounds/parallax_layers/full/primeval_sky.png
```

Textures decoded more than once:

```text
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_far_backplate.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_near_background.png
   3x  content://ambition_shared/__art/bundles/c5b70207631c175a459081b89c60ee20e98010e08cfd56034a939ffa7e751ae0/runtime/full/sprites/full/alice_v2_parts.png
   3x  content://ambition_shared/__art/bundles/97f162b27cd7a8767a1d72278837953071e29da2d769041ea06b289e1798db78/runtime/full/sprites/full/goblin_brute_hammer_parts.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/hobford_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/boss_foreground.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_far_backplate.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_sky.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_foreground.png
   3x  content://ambition_shared/backgrounds/parallax_layers/full/basement_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_sky.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_far_backplate.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_near_background.png
   2x  content://ambition_shared/backgrounds/parallax_layers/full/hub_foreground.png
   2x  content://ambition_shared/__art/bundles/9e2c9173aca1cf1023fe42d04159d496acbd67b603bfb6bde8cd5d46728f715a/runtime/full/sprites/full/bad_apple_spritesheet.png
   2x  content://ambition_shared/__art/bundles/bcb746c74c41f414a12ee513330133d284859fb21dc03a33c4d71fcdadbc217e/runtime/full/sprites/full/black_caiman_parts.png
   2x  content://ambition_shared/__art/bundles/eccf917eb4fc99255ae2166acb7ed7ceec3d52586cebbac98cce70c877339fff/runtime/full/sprites/full/brainstorm_spritesheet.png
   2x  content://ambition_shared/__art/bundles/adb8bcdf1beb7108e76fd2a4aee498ef1809cf7613e9dc438b5ad5c36a9d710b/runtime/full/sprites/full/anchoring_bias_spritesheet.png
   2x  content://ambition_shared/__art/bundles/5bcf3c00005f827d54a474a4467106890f84ecf7a1181b2ac9586317ef08fbe5/runtime/full/sprites/full/elephant_parts.png
```

## Collection status

- `warm-build`: 0
- `perf-record`: 124
- `perf_report`: 0
- `perf-report-by-dso`: 0
- `perf.data`: 968636 bytes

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

