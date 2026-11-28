# Android profile summary

## Status
- profile-build: 0
- simpleperf-record: 0
- adb-pull-perf: 0
- simpleperf-device-callgraph: 0
- simpleperf-device-flat-comm-dso-symbol: 0
- simpleperf-host-callgraph: 127
- simpleperf-host-flat-comm-dso-symbol: 127
- simpleperf-stat: 0
- gfxinfo-after-record: 0
- gfxinfo-framestats-after-record: 0
- perf.data bytes: 4652169

## Interesting record stderr
- simpleperf I cmd_record.cpp:891] Samples recorded: 10475. Samples lost: 0.

## Top simpleperf report lines
```text
3.47%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memcmp_aarch64
3.10%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa25316c2e4]
1.06%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa25316c2e4]
0.95%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!d96d9ec5e29c21949f3f32f251c2b5!4783c89!
0.64%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.55%     android_main     /data/app/~~yFpNlpL-qSiE5ZAA02W_GQ==/org.erotemic.ambition.sandbox-ZolbHi8l4qT5xZlAAdWT_w==/lib/arm64/libambition_app.so  libambition_app.so[+4a9a8190]
0.43%     Compute Task Po  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.35%     android_main     /data/app/~~yFpNlpL-qSiE5ZAA02W_GQ==/org.erotemic.ambition.sandbox-ZolbHi8l4qT5xZlAAdWT_w==/lib/arm64/libambition_app.so  libambition_app.so[+4e965570]
0.34%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            memset
0.34%     android_main     /data/app/~~yFpNlpL-qSiE5ZAA02W_GQ==/org.erotemic.ambition.sandbox-ZolbHi8l4qT5xZlAAdWT_w==/lib/arm64/libambition_app.so  libambition_app.so[+55530e00]
0.32%     android_main     /data/app/~~yFpNlpL-qSiE5ZAA02W_GQ==/org.erotemic.ambition.sandbox-ZolbHi8l4qT5xZlAAdWT_w==/lib/arm64/libambition_app.so  libambition_app.so[+4d5339f8]
0.30%     Compute Task Po  /data/app/~~yFpNlpL-qSiE5ZAA02W_GQ==/org.erotemic.ambition.sandbox-ZolbHi8l4qT5xZlAAdWT_w==/lib/arm64/libambition_app.so  libambition_app.so[+523f63d8]
0.30%     android_main     /data/app/~~yFpNlpL-qSiE5ZAA02W_GQ==/org.erotemic.ambition.sandbox-ZolbHi8l4qT5xZlAAdWT_w==/lib/arm64/libambition_app.so  libambition_app.so[+5556ac90]
0.29%     Compute Task Po  /data/app/~~yFpNlpL-qSiE5ZAA02W_GQ==/org.erotemic.ambition.sandbox-ZolbHi8l4qT5xZlAAdWT_w==/lib/arm64/libambition_app.so  libambition_app.so[+4a9a8190]
0.27%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!260addb415166054346467f72a0679!4783c89!
0.27%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa2531435f0]
0.26%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa25316e324]
```

## Frame times (`[frame-census]`, the last 12 windows of 5 s)
```text
[frame-census]  122.377s-127.429s frames=83 p50=58.1ms p95=88.9ms p99=126.1ms max=156.6ms archetypes=2572 (+0) entities=5893 sim_ticks=302
[frame-census]  127.429s-132.492s frames=85 p50=55.7ms p95=94.9ms p99=121.9ms max=212.0ms archetypes=2572 (+0) entities=5848 sim_ticks=309
[frame-census]  132.492s-137.520s frames=98 p50=47.7ms p95=71.4ms p99=88.9ms max=123.6ms archetypes=2572 (+0) entities=5878 sim_ticks=303
[frame-census]  137.520s-142.560s frames=109 p50=46.7ms p95=63.9ms p99=67.7ms max=74.4ms archetypes=2572 (+0) entities=5928 sim_ticks=303
[frame-census]  142.560s-147.601s frames=111 p50=44.8ms p95=59.3ms p99=69.1ms max=75.6ms archetypes=2572 (+0) entities=5943 sim_ticks=302
[frame-census]  147.601s-152.635s frames=91 p50=54.6ms p95=78.4ms p99=85.4ms max=86.9ms archetypes=2572 (+0) entities=5988 sim_ticks=300
[frame-census]  152.635s-157.672s frames=93 p50=49.4ms p95=88.7ms p99=97.8ms max=116.0ms archetypes=2572 (+0) entities=5963 sim_ticks=302
[frame-census]  157.672s-162.719s frames=87 p50=57.1ms p95=84.5ms p99=90.6ms max=101.0ms archetypes=2572 (+0) entities=5958 sim_ticks=303
[frame-census]  162.719s-167.760s frames=90 p50=56.6ms p95=88.8ms p99=95.1ms max=105.7ms archetypes=2572 (+0) entities=5883 sim_ticks=305
[frame-census]  167.760s-172.767s frames=113 p50=44.5ms p95=58.8ms p99=62.0ms max=71.8ms archetypes=2572 (+0) entities=5853 sim_ticks=300
[frame-census]  172.767s-177.782s frames=128 p50=39.2ms p95=49.3ms p99=52.4ms max=53.0ms archetypes=2572 (+0) entities=5913 sim_ticks=302
[frame-census]  177.782s-182.802s frames=129 p50=39.0ms p95=55.4ms p99=62.2ms max=63.3ms archetypes=2572 (+0) entities=5953 sim_ticks=300
```

- hub games: all

## simpleperf stat excerpt
```text
Performance counter statistics:
#             count  event_name         # count / runtime
  106943.846360(ms)  cpu-clock          #
            532,055  context-switches   # 4.953 K/sec
             68,039  page-faults        # 633.319 /sec
Total test time: 60.015214 seconds.
```

## gfxinfo excerpt
```text
Total frames rendered: 0
Janky frames: 0 (0.00%)
Janky frames (legacy): 0 (0.00%)
50th percentile: 4950ms
90th percentile: 4950ms
95th percentile: 4950ms
99th percentile: 4950ms
Number Missed Vsync: 0
HISTOGRAM: 5ms=0 6ms=0 7ms=0 8ms=0 9ms=0 10ms=0 11ms=0 12ms=0 13ms=0 14ms=0 15ms=0 16ms=0 17ms=0 18ms=0 19ms=0 20ms=0 21ms=0 22ms=0 23ms=0 24ms=0 25ms=0 26ms=0 27ms=0 28ms=0 29ms=0 30ms=0 31ms=0 32ms=0 34ms=0 36ms=0 38ms=0 40ms=0 42ms=0 44ms=0 46ms=0 48ms=0 53ms=0 57ms=0 61ms=0 65ms=0 69ms=0 73ms=0 77ms=0 81ms=0 85ms=0 89ms=0 93ms=0 97ms=0 101ms=0 105ms=0 109ms=0 113ms=0 117ms=0 121ms=0 125ms=0 129ms=0 133ms=0 150ms=0 200ms=0 250ms=0 300ms=0 350ms=0 400ms=0 450ms=0 500ms=0 550ms=0 600ms=0 650ms=0 700ms=0 750ms=0 800ms=0 850ms=0 900ms=0 950ms=0 1000ms=0 1050ms=0 1100ms=0 1150ms=0 1200ms=0 1250ms=0 1300ms=0 1350ms=0 1400ms=0 1450ms=0 1500ms=0 1550ms=0 1600ms=0 1650ms=0 1700ms=0 1750ms=0 1800ms=0 1850ms=0 1900ms=0 1950ms=0 2000ms=0 2050ms=0 2100ms=0 2150ms=0 2200ms=0 2250ms=0 2300ms=0 2350ms=0 2400ms=0 2450ms=0 2500ms=0 2550ms=0 2600ms=0 2650ms=0 2700ms=0 2750ms=0 2800ms=0 2850ms=0 2900ms=0 2950ms=0 3000ms=0 3050ms=0 3100ms=0 3150ms=0 3200ms=0 3250ms=0 3300ms=0 3350ms=0 3400ms=0 3450ms=0 3500ms=0 3550ms=0 3600ms=0 3650ms=0 3700ms=0 3750ms=0 3800ms=0 3850ms=0 3900ms=0 3950ms=0 4000ms=0 4050ms=0 4100ms=0 4150ms=0 4200ms=0 4250ms=0 4300ms=0 4350ms=0 4400ms=0 4450ms=0 4500ms=0 4550ms=0 4600ms=0 4650ms=0 4700ms=0 4750ms=0 4800ms=0 4850ms=0 4900ms=0 4950ms=0
GPU HISTOGRAM: 1ms=0 2ms=0 3ms=0 4ms=0 5ms=0 6ms=0 7ms=0 8ms=0 9ms=0 10ms=0 11ms=0 12ms=0 13ms=0 14ms=0 15ms=0 16ms=0 17ms=0 18ms=0 19ms=0 20ms=0 21ms=0 22ms=0 23ms=0 24ms=0 25ms=0 4950ms=0
```

## Symbol candidates
```text
# libambition_app.so candidates
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/3911651e2916e11f/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/61eba655d6eb88b8/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/811a2b7dddfdba81/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/fa262d1af7d268d1/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/build/ambition_app/788f7b5257578e69/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/build/ambition_app/9c777d1a6351610b/out/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/release/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/build/intermediates/merged_jni_libs/debug/mergeDebugJniLibFolders/out/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/build/intermediates/merged_native_libs/debug/mergeDebugNativeLibs/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/build/intermediates/stripped_native_libs/debug/stripDebugDebugSymbols/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_android/app/src/main/jniLibs/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_jni_libs/debug/mergeDebugJniLibFolders/out/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_native_libs/debug/mergeDebugNativeLibs/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/stripped_native_libs/debug/stripDebugDebugSymbols/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/src/main/jniLibs/arm64-v8a/libambition_app.so
```
