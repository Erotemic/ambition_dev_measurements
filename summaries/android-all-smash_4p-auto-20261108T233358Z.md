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
- perf.data bytes: 4392493

## Interesting record stderr
- simpleperf I cmd_record.cpp:891] Samples recorded: 9325. Samples lost: 0.

## Top simpleperf report lines
```text
2.62%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c2e4]
1.30%     android_main     /data/app/~~bu0EmNQ1wRZyN2AEjYJx8w==/org.erotemic.ambition.sandbox-e7SM8voqPphWcv75F2J8Jg==/lib/arm64/libambition_app.so  libambition_app.so[+342519bc]
1.20%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c2e4]
0.87%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.87%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!d96d9ec5e29c21949f3f32f251c2b5!4783c89!
0.56%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memcmp_aarch64
0.51%     AudioTrack       /apex/com.android.runtime/lib64/bionic/libm.so                                                                            __powf_finite
0.51%     android_main     /data/app/~~bu0EmNQ1wRZyN2AEjYJx8w==/org.erotemic.ambition.sandbox-e7SM8voqPphWcv75F2J8Jg==/lib/arm64/libambition_app.so  libambition_app.so[+3d4b9890]
0.46%     Compute Task Po  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.46%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            memset
0.44%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa487b29cd0]
0.35%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            scudo::Allocator<scudo::AndroidConfig, &(scudo_malloc_postinit)>::allocate(unsigned long, s
0.29%     android_main     /data/app/~~bu0EmNQ1wRZyN2AEjYJx8w==/org.erotemic.ambition.sandbox-e7SM8voqPphWcv75F2J8Jg==/lib/arm64/libambition_app.so  libambition_app.so[+3d4b9894]
0.29%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!940f66b05f2a8911c494435445d321!4783c89!
0.28%     IO Task Pool (0  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.28%     android_main     /data/app/~~bu0EmNQ1wRZyN2AEjYJx8w==/org.erotemic.ambition.sandbox-e7SM8voqPphWcv75F2J8Jg==/lib/arm64/libambition_app.so  libambition_app.so[+3d512c08]
0.27%     android_main     /data/app/~~bu0EmNQ1wRZyN2AEjYJx8w==/org.erotemic.ambition.sandbox-e7SM8voqPphWcv75F2J8Jg==/lib/arm64/libambition_app.so  libambition_app.so[+3d4b988c]
0.26%     android_main     /data/app/~~bu0EmNQ1wRZyN2AEjYJx8w==/org.erotemic.ambition.sandbox-e7SM8voqPphWcv75F2J8Jg==/lib/arm64/libambition_app.so  libambition_app.so[+3d4b96fc]
0.26%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa4879435f0]
```

## Frame times (`[frame-census]`, the last 12 windows of 5 s)
```text
[frame-census]  136.603s-141.610s frames=238 p50=19.6ms p95=36.1ms p99=40.9ms max=49.7ms archetypes=2067 (+0) entities=1969
[frame-census]  141.610s-146.620s frames=231 p50=20.5ms p95=40.0ms p99=42.8ms max=46.7ms archetypes=2067 (+0) entities=1950
[frame-census]  146.620s-151.630s frames=229 p50=20.4ms p95=38.8ms p99=45.0ms max=46.1ms archetypes=2067 (+0) entities=2095
[frame-census]  151.630s-156.645s frames=224 p50=22.0ms p95=40.1ms p99=47.6ms max=53.1ms archetypes=2067 (+0) entities=2171
[frame-census]  156.645s-161.651s frames=254 p50=18.8ms p95=34.7ms p99=40.8ms max=43.5ms archetypes=2067 (+0) entities=1963
[frame-census]  161.651s-166.662s frames=251 p50=18.7ms p95=35.5ms p99=40.8ms max=44.2ms archetypes=2067 (+0) entities=1948
[frame-census]  166.662s-171.672s frames=245 p50=19.1ms p95=37.9ms p99=42.5ms max=45.8ms archetypes=2067 (+0) entities=2035
[frame-census]  171.672s-176.679s frames=239 p50=20.5ms p95=36.8ms p99=43.5ms max=47.3ms archetypes=2067 (+0) entities=1939
[frame-census]  176.679s-181.687s frames=247 p50=19.6ms p95=34.5ms p99=40.5ms max=46.2ms archetypes=2067 (+0) entities=1951
[frame-census]  181.687s-186.711s frames=233 p50=21.1ms p95=38.5ms p99=46.4ms max=47.5ms archetypes=2067 (+0) entities=2023
[frame-census]  186.711s-191.719s frames=245 p50=19.9ms p95=34.5ms p99=40.3ms max=42.7ms archetypes=2067 (+0) entities=1946
[frame-census]  191.719s-196.726s frames=251 p50=19.6ms p95=32.8ms p99=37.1ms max=41.2ms archetypes=2067 (+0) entities=1981
```

- hub games: all

## simpleperf stat excerpt
```text
Performance counter statistics:
#            count  event_name         # count / runtime
  93646.592268(ms)  cpu-clock          #            
           913,580  context-switches   # 9.722 K/sec
           106,711  page-faults        # 1.136 K/sec
Total test time: 60.001122 seconds.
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
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/deps/libambition_app.so
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_jni_libs/debug/mergeDebugJniLibFolders/out/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/merged_native_libs/debug/mergeDebugNativeLibs/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/build/intermediates/stripped_native_libs/debug/stripDebugDebugSymbols/out/lib/arm64-v8a/libambition_app.so
/home/joncrall/code/ambition/target/android/ambition_platformer2d_actor_monolith_android/app/src/main/jniLibs/arm64-v8a/libambition_app.so
```
