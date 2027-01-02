# Cost of a room script call

Run `cargo run --release -p ambition_extension_rhai --example time_actor_think`
at `f56c6a7bd1`. The VM reports an Intel Xeon E5-2620 v4. Another build was active.
Five runs of the compiled example took 170.231, 141.029, 133.298, 110.767 and
107.065 ms. Each run used 20 entries in the actor phase on one room record
for 600 ticks. Each entry added one to the count. The final count was 12000.

The median was 0.011108 ms per call and 0.2222 ms per tick. This includes
the input and output codecs, the Rhai call and the record update. It excludes
source preparation, ECS observation queries and request execution.
