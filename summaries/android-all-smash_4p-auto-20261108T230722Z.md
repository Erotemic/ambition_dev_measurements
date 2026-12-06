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
- perf.data bytes: 6709596

## Interesting record stderr
- simpleperf I cmd_record.cpp:891] Samples recorded: 17488. Samples lost: 0.

## Top simpleperf report lines
```text
6.58%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c2e4]
1.42%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c2e4]
1.21%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!d96d9ec5e29c21949f3f32f251c2b5!4783c89!
1.03%     android_main     /data/app/~~x-sZmQ-rKVHJudq7b21OTQ==/org.erotemic.ambition.sandbox-fDoK5cuGvv2A9oHbgrBLjQ==/lib/arm64/libambition_app.so  libambition_app.so[+342519bc]
0.71%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.46%     android_main     /data/app/~~x-sZmQ-rKVHJudq7b21OTQ==/org.erotemic.ambition.sandbox-fDoK5cuGvv2A9oHbgrBLjQ==/lib/arm64/libambition_app.so  libambition_app.so[+3d4b9890]
0.44%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memcmp_aarch64
0.39%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            scudo::Allocator<scudo::AndroidConfig, &(scudo_malloc_postinit)>::deallocate(void*, scudo::
0.36%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            memset
0.35%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa4879435f0]
0.33%     Compute Task Po  /data/app/~~x-sZmQ-rKVHJudq7b21OTQ==/org.erotemic.ambition.sandbox-fDoK5cuGvv2A9oHbgrBLjQ==/lib/arm64/libambition_app.so  libambition_app.so[+3d512bec]
0.32%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!940f66b05f2a8911c494435445d321!4783c89!
0.30%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796c370]
0.28%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48892b8a4]
0.27%     Compute Task Po  /data/app/~~x-sZmQ-rKVHJudq7b21OTQ==/org.erotemic.ambition.sandbox-fDoK5cuGvv2A9oHbgrBLjQ==/lib/arm64/libambition_app.so  libambition_app.so[+342519bc]
0.27%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa48796e324]
0.27%     android_main     /data/app/~~x-sZmQ-rKVHJudq7b21OTQ==/org.erotemic.ambition.sandbox-fDoK5cuGvv2A9oHbgrBLjQ==/lib/arm64/libambition_app.so  libambition_app.so[+3d50ee24]
0.26%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!260addb415166054346467f72a0679!4783c89!
0.26%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa4878eb050]
0.25%     AudioTrack       /apex/com.android.runtime/lib64/bionic/libm.so                                                                            __powf_finite
0.25%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            scudo::Allocator<scudo::AndroidConfig, &(scudo_malloc_postinit)>::allocate(unsigned long, s
```

## Frame times (`[frame-census]`, the last 12 windows of 5 s)
```text
[frame-census]  181.425s-186.435s frames=299 p50=16.6ms p95=26.0ms p99=28.9ms max=31.3ms archetypes=2066 (+0) entities=2001
[frame-census]  186.435s-191.439s frames=285 p50=17.2ms p95=27.0ms p99=29.9ms max=34.4ms archetypes=2066 (+0) entities=2147
[frame-census]  191.439s-196.448s frames=274 p50=17.6ms p95=28.0ms p99=31.8ms max=41.5ms archetypes=2067 (+1) entities=2018
[frame-census]  196.448s-201.453s frames=285 p50=17.0ms p95=27.6ms p99=30.8ms max=37.5ms archetypes=2067 (+0) entities=1945
[frame-census]  201.453s-206.455s frames=293 p50=16.8ms p95=25.9ms p99=29.8ms max=36.0ms archetypes=2067 (+0) entities=1938
[frame-census]  206.455s-211.456s frames=283 p50=17.2ms p95=27.4ms p99=31.1ms max=35.5ms archetypes=2067 (+0) entities=2207
[frame-census]  211.456s-216.458s frames=273 p50=18.0ms p95=26.7ms p99=30.9ms max=34.4ms archetypes=2068 (+1) entities=2005
[frame-census]  216.458s-221.468s frames=275 p50=17.7ms p95=26.6ms p99=34.1ms max=36.5ms archetypes=2068 (+0) entities=1978
[frame-census]  221.468s-226.481s frames=280 p50=17.6ms p95=26.4ms p99=31.0ms max=34.3ms archetypes=2068 (+0) entities=2085
[frame-census]  226.481s-231.494s frames=283 p50=17.2ms p95=27.4ms p99=29.1ms max=38.1ms archetypes=2068 (+0) entities=2305
[frame-census]  231.494s-236.499s frames=274 p50=17.9ms p95=27.5ms p99=34.4ms max=38.0ms archetypes=2068 (+0) entities=1941
[frame-census]  236.499s-241.513s frames=279 p50=17.8ms p95=26.8ms p99=29.6ms max=32.8ms archetypes=2068 (+0) entities=1972
```

- hub games: all

## simpleperf stat excerpt
```text
Performance counter statistics:
#             count  event_name         # count / runtime
  179919.780497(ms)  cpu-clock          #             
          1,864,609  context-switches   # 10.287 K/sec
            173,574  page-faults        # 957.647 /sec
Total test time: 90.031841 seconds.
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
