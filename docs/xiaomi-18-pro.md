<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Xiaomi 18 Pro (HyperOS) tuning

This fork's notes for the Xiaomi 18 Pro (`hongkong`). iOS drawing goes
Metal → Vulkan translation on Adreno; the panel is 120 Hz LTPO. The usual
"it feels laggy" on this device is frame pacing, not raw throughput: at
Auto the guest beats at 120 Hz, HyperOS power/LTPO policy and the GPU
translation rarely sustain that, and frames repeat/drop unevenly.

## What this fork changes

- **Default refresh 60 Hz on the 18 Pro** when no choice is saved
  (`Gpu.RefreshMode.current`). 60 divides 120 evenly, halves guest/GPU
  frame work, and leaves thermal headroom. A saved Settings choice
  always wins; Auto is still there.
- **90 Hz option** in Settings → Refresh rate, between Auto and 60, for
  trying a smoother beat without full 120 Hz work. Applies from the
  next boot, like the other rates.
- **Placement fallbacks** in the GPU host (`gpu/host/gpu_perf.hpp`):
  HyperOS can refuse the frame threads' nice -8 (priority ceiling) and
  narrow the app's cpuset after the P-core plan is made, which used to
  leave those threads with no placement at all, retried every scan. The
  priority now walks down (-8 → -4 → -2) to what the ceiling takes, and
  a refused P-set pin retries with the part of the P set that may run
  now. The log says which fallback landed.
- **Roomier GPU socket buffers** (1 MiB each way on accepted client
  sockets): library-chunk and reflection replies exceed the default
  buffer, and a full one blocks the client's thread mid-frame.
- **Background GPU clients demoted.** A device log (v0.9, 2026-12-16)
  showed the real shape of the lag: true GPU rendering, placement not
  refused, but backboardd presenting a median ~40 fps with 25–100 ms
  tail frames (swap→picture median 13.9 ms against a 12.5 ms budget),
  while `cameracaptured` spent a median 464 ms/s of gpu-host CPU after
  boot and `intents_helper` 217–320 ms/s later. Every client thread
  had the frame threads' nice -8 P-core placement, so those daemons
  preempted the frame they were delaying. Their host threads now run
  at nice +10 off the P cores (`gpu-bg-` in the log); backboardd,
  SpringBoard and apps keep the frame placement. The same log says
  90 Hz (11.1 ms budget) is under the measured median — 60 Hz is the
  steady choice on this device, 90 Hz is for experimenting only.

## HyperOS settings worth doing once

- iDroid battery: **Unrestricted**; lock it in Recents (background lock).
- Game Turbo / performance mode for iDroid if available; battery saver
  off while using it (saver caps the panel request at 60 Hz anyway).
- Memory extension on, clear heavy background apps before booting;
  iOS wants roughly 6–8 GB.
- Keep the phone cool; sustained GPU translation heat throttles first.
- Confirm Settings does **not** show CPU rendering chosen — CPU drawing
  is expected to stutter.

## If it still stutters

Share the log (long-press the app icon) and look for the GPU host and
CPU-placement lines: a refused P-core pin under HyperOS cpuset, or a
fallback driver, changes the diagnosis. Try 90 Hz vs 60 Hz vs Auto for
one boot each and keep the steadiest; do not judge by the first minute
(shader/pipeline compilation warms up).

## 90 Hz frame-time work (2026-12-16 evening log)

The fork build at 90 Hz still measured a 13.6 ms median swap-to-picture
against the 11.1 ms period (frame-hint target 8.33 ms = 75% of the
period), with background demotion confirmed working. Two changes follow
from that log: at 80 Hz and above the ADPF target is now half the period
and a missed frame notifies a CPU+GPU workload increase (throttled to
once a second), asking HyperOS for more headroom; and `gpu-bg-` threads
rank with background workers in the hint session, so the session no
longer boosts the very clients demotion moved off the frame cores.
Expect more heat/power at 90 Hz; whether the median reaches 11.1 ms is
unverified until a new device log. Fixed signing still needs the
`ANDROID_KEYSTORE` repository secret; without it each Actions build is
signed with a one-off key and cannot install over the previous build.
