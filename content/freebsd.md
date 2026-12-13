+++
title = 'FreeBSD Contributions'
date = 2026-12-13T00:00:00
+++

My contributions to the [FreeBSD source tree](https://github.com/freebsd/freebsd-src)
focus on the sound subsystem and OSS-compatible audio APIs, with additional work on
networking, userland utilities, documentation, and hardware firmware configuration.

## Related projects

- **[pfctl-rs](https://github.com/pfctl-rs)** — Rust bindings for FreeBSD's PF packet filter,
  sponsored by the [FreeBSD Foundation](https://freebsdfoundation.org/).

## Sound subsystem and audio examples

- **[Trigger DSP devices through the syncgroup](https://github.com/freebsd/freebsd-src/commit/d3aa926bffd20e4ef0e12e3ee9af1707ad234cda)**
  (October 2026) — Changed the mmap audio example so synchronized capture and playback
  start only after both devices are configured, keeping their progress counters aligned.

- **[Track kqueue low watermarks per knote for mmap channels](https://github.com/freebsd/freebsd-src/commit/24576c39789ca13846b9450155923ee0e377aeb4)**
  (July 2026) — Made each kqueue listener track audio progress independently, so multiple
  listeners on the same memory-mapped channel receive events at the correct low-watermark
  intervals while ordinary channels retain their existing behavior.

- **[Advance playback and capture pointers in `snd_dummy`](https://github.com/freebsd/freebsd-src/commit/968e748c439a50ad0a1a4463f4753f58a2bdaf9f)**
  (June 2026) — Fixed the dummy audio driver to advance its recording DMA pointer and fill
  each new block with silence, allowing mmap and kqueue clients to observe capture progress.

- **[Use kqueue in the mmap audio example](https://github.com/freebsd/freebsd-src/commit/a48bbef5eb32508a8d7b3b986c9b1d28176d1694)**
  (June 2026) — Reworked the example to use kernel event notification for memory-mapped audio.

- **[Return more audio information through kevent](https://github.com/freebsd/freebsd-src/commit/fe13f70b95a762e19c38d1152eac6312d8578f84)**
  (June 2026) — Extended sound subsystem event reporting with additional channel progress data.

- **[Start each sound channel individually](https://github.com/freebsd/freebsd-src/commit/47ae0a869c7db693ffb1ac058d63dcb79c4e68a8)**
  (June 2026) — Eliminated a lock-order reversal by releasing channel locks before starting
  virtual channels and their parents.

- **[Add an mmap audio example](https://github.com/freebsd/freebsd-src/commit/3524d4ebbe1f562dd76dc553c085386aadfd2682)**
  (April 2026) — Added a full-duplex OSS example using separate capture and playback channels,
  a syncgroup, memory-mapped ring buffers, and a monotonic frame clock to copy recorded audio
  to the output.

- **[Check whether setting audio properties succeeded](https://github.com/freebsd/freebsd-src/commit/ebe7b241662be3941e462be9f228fcad1b67073a)**
  (December 2025) — Added error handling for device property configuration in the examples.

- **[Fix audio buffer mapping and allocation](https://github.com/freebsd/freebsd-src/commit/ebf1d98d60725feccd726ef8e4fa518661f9eae0)**
  (November 2025) — Corrected the examples to either allocate or mmap buffers according to
  the selected configuration instead of always allocating them.

- **[Extend and clean up the sound examples](https://github.com/freebsd/freebsd-src/commit/6a569666868b36f5f436eea9d66789b6df191b8a)**
  (November 2025) — Simplified the example layout, improved and documented the code, and
  added polling examples.

- **[Add USB MIDI examples to `snd_uaudio(4)`](https://github.com/freebsd/freebsd-src/commit/f092c21bf630543dc899a444fa7885d0bbbaedfd)**
  (September 2022) — Added examples demonstrating access to USB MIDI devices.

- **[Add a basic sound application example](https://github.com/freebsd/freebsd-src/commit/21d854658801f6ddb91de3a3c3384e90f5d920f2)**
  (August 2021) — Demonstrated the sound subsystem's OSS-compatible API with an application
  that reads audio frames from a DSP device and writes them back.

- **[Improve the `sndstat(4)` manual page](https://github.com/freebsd/freebsd-src/commit/c232fd4b4191a722f8c3193ef1e7c6efd8385182)**
  (May 2021) — Clarified the manual page wording.

## Networking

- **[Add a `dnctl` rc.d service](https://github.com/freebsd/freebsd-src/commit/1ffc369aa3e2372ee1492183f8c79f9c2c08a782)**
  (November 2022) — Added service configuration for dummynet pipes, queues, and schedulers,
  including use with PF.

- **[Fix `ipfw` and `dnctl` detection](https://github.com/freebsd/freebsd-src/commit/3599da158e392ed1dd86bd3363d8bd014cf4da08)**
  (November 2022) — Made invocation through `argv[0]` consistent by comparing the executable's
  basename, so `dnctl` and `/sbin/dnctl` behave the same way.

## Userland and hardware support

- **[Use versioned packages for RDNA3 firmware in `fwget`](https://github.com/freebsd/freebsd-src/commit/6caa19a08b846f437f22920f61795e598cdf9f5e)**
  (January 2024) — Updated AMD RDNA3 firmware installation to select versioned packages.

- **[Add Radeon RX 7900 XT support to `fwget`](https://github.com/freebsd/freebsd-src/commit/f59662030254e1bc4f7f135e7617e94b46385893)**
  (January 2024) — Added the RDNA3 PCI ID so the utility can install the appropriate firmware.

- **[Add a SIGINFO handler to `find(1)`](https://github.com/freebsd/freebsd-src/commit/d06a00963b7f724b6fdd7d7cdcbed57c534196a9)**
  (January 2024) — Made `find` report the number of files processed and its current path when
  it receives SIGINFO.
