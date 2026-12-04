# Smash CPU test memory

Linux killed the Smash integration test binary at 01:01:41 and 03:03:23 UTC.
The binary held approximately 15 and 16 GiB of resident memory on a VM with
17 GiB of RAM and no swap. Systemd then stopped the session scope that
contained the test and Codex. The VM boot ID stayed the same.

The charge and tech test started 34 parallel matches. Each match built a
Bevy app. The test runner's thread limit did not control these threads.
Commit `41e5069497` runs the same seed sequence one match at a time. It
stops when the test has observed a charge, a tech, and a tumble.

A separate transient systemd service contained a 128 MiB allocation with
a 96 MiB memory limit. The service ended with `oom-kill`, and the Codex
session continued. The remaining verification uses separate scopes with
an 8 GiB memory limit.
