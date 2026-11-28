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
- perf.data bytes: 4831127

## Interesting record stderr
- simpleperf I cmd_record.cpp:891] Samples recorded: 11481. Samples lost: 0.

## Top simpleperf report lines
```text
4.11%     Compute Task Po  [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa25316c2e4]
2.44%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memcmp_aarch64
1.36%     android_main     [kernel.kallsyms]                                                                                                         [kernel.kallsyms][+ffffffa25316c2e4]
0.97%     android_main     /vendor/lib64/hw/vulkan.adreno.so                                                                                         !!!0000!d96d9ec5e29c21949f3f32f251c2b5!4783c89!
0.68%     Compute Task Po  /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.64%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            __memmove_aarch64_simd
0.53%     android_main     /data/app/~~S624VGiBB1eRKpIBK16omg==/org.erotemic.ambition.sandbox-MhPYXUXAI24noOTC-QOZlg==/lib/arm64/libambition_app.so  libambition_app.so[+5795e260]
0.33%     Compute Task Po  /data/app/~~S624VGiBB1eRKpIBK16omg==/org.erotemic.ambition.sandbox-MhPYXUXAI24noOTC-QOZlg==/lib/arm64/libambition_app.so  libambition_app.so[+5795e260]
0.30%     android_main     /data/app/~~S624VGiBB1eRKpIBK16omg==/org.erotemic.ambition.sandbox-MhPYXUXAI24noOTC-QOZlg==/lib/arm64/libambition_app.so  libambition_app.so[+5d6e511c]
0.27%     Compute Task Po  /data/app/~~S624VGiBB1eRKpIBK16omg==/org.erotemic.ambition.sandbox-MhPYXUXAI24noOTC-QOZlg==/lib/arm64/libambition_app.so  libambition_app.so[+5d6e61e4]
0.27%     Compute Task Po  /data/app/~~S624VGiBB1eRKpIBK16omg==/org.erotemic.ambition.sandbox-MhPYXUXAI24noOTC-QOZlg==/lib/arm64/libambition_app.so  libambition_app.so[+5f79bd94]
0.26%     Compute Task Po  /data/app/~~S624VGiBB1eRKpIBK16omg==/org.erotemic.ambition.sandbox-MhPYXUXAI24noOTC-QOZlg==/lib/arm64/libambition_app.so  libambition_app.so[+5f79c910]
0.25%     Compute Task Po  /data/app/~~S624VGiBB1eRKpIBK16omg==/org.erotemic.ambition.sandbox-MhPYXUXAI24noOTC-QOZlg==/lib/arm64/libambition_app.so  libambition_app.so[+5f79e608]
0.25%     android_main     /apex/com.android.runtime/lib64/bionic/libc.so                                                                            memset
```

## Frame times (`[frame-census]`, the last 12 windows of 5 s)
```text
[frame-census]  112.810s-117.860s frames=70 p50=70.6ms p95=89.7ms p99=90.9ms max=101.4ms archetypes=2731 (+0) entities=6643 sim_ticks=304
[frame-census]  117.860s-122.911s frames=79 p50=63.1ms p95=81.1ms p99=83.7ms max=89.1ms archetypes=2731 (+0) entities=6548 sim_ticks=302
[frame-census]  122.911s-127.953s frames=80 p50=63.8ms p95=76.1ms p99=81.9ms max=82.5ms archetypes=2731 (+0) entities=6448 sim_ticks=304
[frame-census]  127.953s-133.004s frames=80 p50=63.2ms p95=78.3ms p99=79.9ms max=80.1ms archetypes=2731 (+0) entities=6358 sim_ticks=304
[frame-census]  133.004s-138.030s frames=79 p50=62.0ms p95=78.1ms p99=85.9ms max=92.8ms archetypes=2731 (+0) entities=6388 sim_ticks=301
[frame-census]  138.030s-143.093s frames=81 p50=62.6ms p95=81.9ms p99=87.8ms max=89.1ms archetypes=2731 (+0) entities=6533 sim_ticks=303
[frame-census]  143.093s-148.111s frames=76 p50=65.7ms p95=84.9ms p99=90.7ms max=95.6ms archetypes=2731 (+0) entities=6553 sim_ticks=301
[frame-census]  148.111s-153.166s frames=75 p50=67.5ms p95=81.1ms p99=86.4ms max=89.1ms archetypes=2731 (+0) entities=6608 sim_ticks=303
[frame-census]  153.166s-158.167s frames=78 p50=64.4ms p95=79.0ms p99=90.5ms max=91.0ms archetypes=2731 (+0) entities=6593 sim_ticks=301
[frame-census]  158.167s-163.173s frames=75 p50=67.6ms p95=81.0ms p99=89.0ms max=96.3ms archetypes=2731 (+0) entities=6583 sim_ticks=300
[frame-census]  163.173s-168.192s frames=77 p50=64.2ms p95=84.3ms p99=87.4ms max=99.4ms archetypes=2731 (+0) entities=6448 sim_ticks=301
[frame-census]  168.192s-173.213s frames=83 p50=60.5ms p95=76.3ms p99=80.9ms max=82.3ms archetypes=2731 (+0) entities=6358 sim_ticks=303
```

- hub games: all

## simpleperf stat excerpt
```text
Performance counter statistics:
#             count  event_name         # count / runtime
  116123.189999(ms)  cpu-clock          #
            585,307  context-switches   # 5.018 K/sec
             57,998  page-faults        # 497.201 /sec
Total test time: 60.057284 seconds.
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
/home/joncrall/code/ambition/target/aarch64-linux-android/android-profile/build/ambition_app/c9bb821ea5f2e85a/out/libambition_app.so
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
