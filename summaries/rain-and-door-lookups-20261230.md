# Surface rain and door lookup, 2026-12-30

These are CPU estimates on the development VM. They do not include a frame
of the game. The VM draws with llvmpipe. There is no hardware GPU result.

- Surface rain. A Rust probe with optimization ran the exposure, sort,
  retention and tag calculation 10,000 times. It used integer body IDs and
  standard hash maps. With 48 candidates it took 22 microseconds per pass.
  With 120 candidates it took 46 microseconds. Both drew up to 24 characters
  and 24 props. The probe excludes ECS access, cover, rig composition and
  drawing. The 12 extra rig limit still needs a hardware measurement.
- One open door. A Rust probe with optimization made 1,000 passes over 676
  prop records from the frontier belt. With a name search for each picture,
  one pass took 440 microseconds. With one scan for the door and a short list
  for the pictures it took 8.5 microseconds. Both gave eight matches in
  local coordinates. This comparison excludes room transforms, the live
  queries and drawing. See engine commit `2ec3f73cd2`.
