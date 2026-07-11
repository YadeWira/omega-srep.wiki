# Release history

Full source of truth: `CHANGELOG.md` in the repo (Keep a Changelog style). Tags follow `1.0a-beta.N`; releases: https://github.com/YadeWira/omega-srep/releases

## 1.0a-beta.7 — 2026-07-10

Small same-day hardening follow-up to beta.6, requested by downstream consumer **ytool** so their shallow-clone build pipeline had a tag to pin to.

- **Fixed**: VMAC's generic 128-bit `ADD128`/`PMUL64` fallback was miscompiled by GCC's strict-aliasing optimizer on i686 — wrong checksums (not a crash) on 32-bit. Found via real cross-project collaboration with ytool; did not reproduce under Wine at all, only real Windows/WOW64. See [[32-bit Support]] Bug #5 and [[FAQ and Troubleshooting]] for the full hunt.

## 1.0a-beta.6 — 2026-07-10

Same-day hardening follow-up to beta.5.

- **Fixed**: SSE4.2 hardware CRC32 asm (`a_mm_crc32_u8`) had the same undeclared-register-modification risk as the beta.5 VMAC fix — an `"rm"` constraint could let GCC pick a non-byte-addressable register on i386. Flagged by cross-project code review, fixed with `"qm"` + a defensive `"cc"` clobber. See [[32-bit Support]] Bug #4.

## 1.0a-beta.5 — 2026-07-10

Algorithmic + hardening + release-process snapshot since beta.4. `osrep -m4`/`-dup -m4` remain byte-identical to beta.4 on the same input — every change verified byte-for-byte unchanged on the default path before shipping.

- **Added**: 32-bit (i686) build support, opt-in (F6.12) — see [[32-bit Support]] for the full writeup (Bugs #1–#3).
- **Added**: `--chunk-hash=gear` opt-in CDC hash for `-dup` (F5.6) — catches duplicate content the default FNV chunker misses when it isn't aligned to the chunk-buf grid (confirmed: `fnv` found nothing vs `gear` recovering 96.1% on a misaligned 8 MiB duplicate). Opt-in only, no format change.
- **Added**: stripe-parallel `prepare_buffer` for `-m3`/`-m5` (F3.3e) — ~13–18% faster on a 512 MiB compressible-text buffer at moderate thread counts.
- **Added**: `tests/local_hardening.sh` (F6.11) — build+test, ASAN+UBSAN rebuild, 3-harness libFuzzer soak, CMake+mingw-w64 cross-build with Wine smoke test, all in one script.
- **Changed**: dropped the F6.2 calendar soak window and F6.4 external review post as v1.0-stable gates — readiness is now gated purely on `tests/local_hardening.sh` passing clean.
- **Removed**: GitHub Actions CI workflow — push/PR triggers never fired on this repo (root cause suspected account-level, undiagnosable with available access); relying on the local test suite instead.

## 1.0a-beta.4 — 2026-04-27

Tooling + portability snapshot — no behavior change; `osrep -m4`/`-dup -m4` byte-equal to beta.3.

- **Added**: F6.10 multi-corpus comparative bench (Omega vs upstream SREP 3.92 vs FA 0.11, 15/15 cells round-trip OK) — see [[Comparison with Upstream SREP]].
- **Added**: F6.8 alternative CMake build path, portability-audited (found and fixed one MSVC-affecting `Synchronization.h` include gate).
- **Added**: F6.7 fuzz coverage expansion (2 new libFuzzer harnesses, 5-min soaks clean).

## 1.0a-beta.3 — 2026-04-27

Correctness fixes surfaced during the beta.2 soak window.

- **Fixed**: `>2 GiB` seek silently truncated decompression on Windows MinGW (`off_t` stayed 32-bit despite `_FILE_OFFSET_BITS=64`) — a 3.7 GiB doubled-tar input came out 46 MB short. Fixed with a portable `osrep_fseek64` helper.
- **Fixed**: `std::bad_alloc` abort on a corrupted `.dupref` `chunk_count` (found by libFuzzer in 4 executions) — added bounds validation before allocation; 81.9M-run re-fuzz clean.
- **Added**: `tests/fuzz_decode.cc` libFuzzer harness and `tests/fuzz_regression.sh` replay-harness for captured crash artifacts.

## 1.0a-beta.2 — 2026-04-27

- **Added**: `-dup` mode (FA-style dedup pre-pass) shipped as a native flag — see [[Dedup Mode Design]] and [[Archive Format]]. On a 128 MiB corpus of repeated 32 MiB blocks: -65.6% decompress peak RSS.

---

See [[FAQ and Troubleshooting]] for the story behind the trickiest bugs across these releases (the VMAC register-clobber and strict-aliasing bugs in particular).
