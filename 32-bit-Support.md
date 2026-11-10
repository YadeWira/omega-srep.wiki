> **Legacy page — Omega SREP 3.0.0.** This page describes the previous project
> in the `main` branch. It is kept for history and is not covered by OSREP's
> MIT license. For the current project see [[Home]].

# 32-bit (i686) build support (task F6.12)

Omega SREP's primary, tested target remains x86_64 (Linux x64 and Windows x64; the released builds (Rust 2.0.0-2.1.2, Free Pascal since 2.2.0) target **Windows 7 and later** and are verified on a real Win7 SP1 machine each release). This page covers the **opt-in** 32-bit x86 (i686) target: what changed to enable it, six real bugs found and fixed getting it there (some via real cross-project collaboration), and the evidence — including runs on real Windows 7/10 x64 VMs and, later, real Windows hardware via downstream projects, not just Wine emulation. A separate, distinct decompression failure on `-m3f`-`-m5f` remains open and unreproduced — see the closing note below.

Full source of truth: `docs/32bit-support.md` in the repo. This page is the wiki-adapted summary.

## Why 32-bit at all

The `_32_or_64`/`_32_only` macro hooks and the `NUMBER` (loop-index) typedef already existed in `oracles/cxx/Compression/SREP/srep.cpp`, hardcoded to always take the 64-bit branch, alongside an explicit `#error` guard rejecting anything but x86_64 — vestiges of upstream SREP, which historically supported 32-bit targets. Re-enabling 32-bit surfaced real, previously-latent bugs that had never been exercised because this code had never actually been compiled and run for i686 before.

## What changed

- `#error` guards in `oracles/cxx/Compression/Common.h` and `oracles/cxx/Compression/SREP/srep.cpp` now accept `_M_IX86`/`__i386__`/`__i686__` alongside the x86_64 macros.
- `oracles/cxx/Compression/Common.h`: non-Windows `BigAlloc`/`BigAllocZero` gained the same `size > size_t(-1)` overflow guard the Windows `BigAlloc` already had, so an oversized allocation request on 32-bit Linux fails cleanly instead of silently narrowing to a too-small buffer.
- `oracles/cxx/Compression/SREP/srep.cpp`: `_32_or_64`/`_32_only` are real `#if`/`#else` conditionals now, so `vm_mem = 1536*mb` actually caps on 32-bit builds. A new `dictsize` clamp mirrors it.
- `oracles/cxx/CMakeLists.txt`: the `CMAKE_SIZEOF_VOID_P EQUAL 8`-only gate now also accepts 4-byte pointers.

None of this touches the x86_64 path — confirmed via `make clean && make bin/osrep bin/dedup_test` (today: `make -C oracles/cxx ...`) + `tests/roundtrip.sh` (30/30 clean) at every step.

## Bug #1 (fixed): `-d`/`-mem=` values ≥ 4 GiB silently wrapped

`parse_mem_option()` (backing both `-d` and `-mem=`) called `parseMem()` (`MemSize == size_t`, 32-bit on i686) instead of `parseMem64()`/`LongMemSize` — the narrowing happened before either clamp ever saw the value. On real 32-bit Windows hardware: `-d8gb` silently became the 512 MiB default; `-d5gb` silently became `-d1gb`. **Fix**: both internal calls now use `parseMem64`. Post-fix, oversized values correctly clamp to `size_t(-1)` with a visible value instead of silently wrapping.

## Bug #2 (fixed): VMAC crashed on every 32-bit build with the default hash

`-hash=vmac` (the default) crashed reliably on 32-bit — and since `-m0`–`-m3` internally hardcode VMAC for CDC/digest verification regardless of `-hash=`, all four modes were unusable on 32-bit.

**Root cause**: `vmac.c`'s 32-bit MMX-optimized `nh_16_func` (`VMAC_USE_SSE2` branch) is hand-written GCC extended inline assembly that genuinely modifies ESI/EDI/ECX as live loop-control registers, but declared them plain **read-only** inputs (`"S"`/`"D"`/`"c"`). GCC's extended-asm contract requires modified registers to be output/read-write (`"+"`); violating it let `-O2`/`-O3`'s `-fipa-ra` assume ECX survives a call unchanged. Since ECX is caller-saved under cdecl, the caller sometimes skipped reloading it before the second of two back-to-back `nh_16_func` calls, the callee entered with ECX==0, `sub ecx,2` underflowed to ~0xFFFFFFFE, and the MMX copy loop ran off the end of the buffer — a page fault.

Confirmed empirically: reproduces at both `VMAC_NHBYTES=128` (library default) and this project's `4096` override; only when `VMAC_TAG_LEN==128` (the double-call path); `-O1` doesn't crash, `-O2`/`-O3` do; `-fno-ipa-ra` makes it disappear with zero source changes.

**Fix**: route `mp`/`kp`/`nw` through local scratch variables declared `"+S"`/`"+D"`/`"+c"` (read-write) instead of plain inputs. Scoped to `nh_16_func`'s `__GNUC__` branch. Verified against Ted Krovetz's own published VMAC-64/VMAC-128 known-answer vectors, byte-identical to native x86_64 output.

**Bonus hardening**: the same undeclared-register-modification pattern was found (adversarial review) in `poly_step_func`, ~100 lines below — dormant (ESI/EDI are callee-saved under cdecl, and the function is never inlined at any optimization level this project uses, so no observed failure), but fixed the same way since the pattern was already understood.

**Validation**: full matrix (i686, Wine) `-m0`–`-m5` × `{vmac, md5, siphash, sha512}` × 5 corpus files, all PASS. `sha1` fails on every combination (Bug #3, below). Re-confirmed on a real Windows 7 Ultimate SP1 x64 VM (real WOW64, not Wine): the exact broken mode/hash combinations are now 12/12 PASS with byte-identical round trips.

## Bug #3 (fixed): `-hash=sha1` failed decompression checksum verification on 32-bit

Compressed fine, failed at decompress: `checksum of decompressed data is not the same as checksum of original data`. Deterministic, every mode, every corpus file, both Wine and real Win7 VM. Confirmed unrelated to the VMAC fix (zero lines touched in sha1-related code at the time).

**Root cause**: `tomcrypt_macros.h`'s `STORE32H`/`LOAD32H` — LibTomCrypt's big-endian load/store macros, used only by `sha1.c` (`md5.c` uses separate little-endian macros; `sha512.c`'s equivalent asm is `__x86_64__`-gated only, so it never hits this on 32-bit) — had hand-written GCC extended asm reading/writing through a pointer-held register operand with **no memory clobber declared**. Same undeclared-side-effect bug class as Bugs #2/#4 above — GCC's optimizer at `-O2`+ was free to reorder or cache memory accesses around the asm since, as written, it looked like a pure-register operation.

**Fix**: added an explicit `"memory"` clobber to `STORE32H`/`LOAD32H`, plus the same defensive fix to the `__x86_64__`-only `STORE64H`/`LOAD64H` (used by `sha512.c`) even though no failure was observed there. Verified: the stored digest for `"abc"` matches the official SHA1 known-answer vector byte-for-byte (`a9993e364706816aba3e25717850c26c9cd0d89`); x86_64 confirmed byte-identical before/after for both `-hash=sha1` and `-hash=sha512`; 29/30 clean on a real Wine matrix (the one gap being the already-known `-m0` allocation flake, unrelated).

## Bug #4 (fixed): SSE4.2 hardware CRC32 asm had the same undeclared-register-modification risk as VMAC

Flagged by a cross-project code review (a different SREP fork shares this function) and independently confirmed. `hashes.cpp`'s `a_mm_crc32_u8` (used by `CrcRollingHash` for `-m1`/`-m2`'s content-defined chunking, on any SSE4.2 CPU, 32- or 64-bit — a live path) declared its byte-sized `value` with an `"rm"` constraint, which allows any general register — but on i386 only eax/ebx/ecx/edx have an 8-bit sub-register. Only avoided failing because GCC happened to pick a memory operand at `-O3` in this project's own build, not a guarantee.

**Fix**: `"rm"` → `"qm"` (restricts to the byte-addressable register class, valid on both i386 and x86_64), plus an explicit `"cc"` clobber for defense-in-depth. Verified byte-identical output on x86_64, 10/10 `-m1`/`-m2` round-trip pass on 32-bit under Wine.

## Bug #5 (fixed): VMAC's generic 128-bit ADD128/PMUL64 fallback was miscompiled by GCC's strict-aliasing optimizer on i686

Found via real cross-project collaboration with **ytool** (a separate SREP-derived project that migrated to omega-srep) — see [[FAQ and Troubleshooting]] for the full story of the joint debugging session. Reproduced with `-m0` through `-m5`, with and without any LZ matches at all, on real WOW64 only — **this bug did not reproduce under Wine at all**.

**Root cause**: `vmac.c`'s `__GNUC__ && __i386__` branch only defines `GET_REVERSED_64` — not its own `ADD128`/`MUL64`/`PMUL64` (unlike `__x86_64__`, which has hand-written asm for these). i386+GCC silently falls through to the file's generic portable-C fallback, and GCC's strict-aliasing optimizations at `-O2`+ miscompile it — corrupting plain-`uint64_t` carry arithmetic near pointer-cast buffers (`m`/`mptr`/`kptr` are repeatedly cast between `unsigned char*` and `uint64_t*` throughout the file), even though `ADD128`/`PMUL64` themselves don't do any pointer casting. Bisected: instrumented internal accumulator dump before `l3hash()` showed win32/win64 divergence (a classic missed-carry signature); `-O1` fixed it; `-O3 -fno-strict-aliasing` fixed it; `-O3` alone didn't.

**Fix**: `#pragma GCC optimize ("no-strict-aliasing")` gated on `defined(__GNUC__) && defined(__i386__)`, applied at the top of `vmac.c` so it covers every function in the translation unit for i386+GCC, with zero effect on x86_64 (which never reaches the generic fallback). Source-level — not a build-flag someone could forget to pass. Verified byte-for-byte identical x86_64 output, the real failing archive decodes correctly on i686 with a byte-identical hash, and a full 120-cell matrix passes clean under Wine.

## Bug #6 (fixed): CDC rolling hash used a word-width-dependent type, corrupting any archive decoded on a different architecture than it was encoded on

Found via an external forum bug report describing two symptoms on 32-bit: `-m1`/`-m2` (and `f`/`o` suffixes) "crashing", and a downstream consumer (ytool)'s own external-dedup modes hanging on decompress (0% CPU, 0-byte output, no error). Fixed in `v1.0.5`.

**Root cause**: `compress_cdc.cpp`'s content-defined chunking path used `PolynomialRollingHash<size_t>`. `size_t` is 32-bit on i686 and 64-bit on x86_64, and the polynomial hash's arithmetic is implicitly modulo its template type's width — so identical input bytes produce **different chunk-boundary decisions** depending on which architecture compiled the binary. Since chunk boundaries are re-derived from the hash at decode time (never stored), a mismatch doesn't fail loudly — it makes the decoder look for matches at the wrong offsets, silently producing garbage (or, if the bogus offsets drive an unexpected loop state, a hang) instead of an error. Same undeclared-behavior bug *family* as Bugs #2/#4/#5, but a logic/type-width issue rather than an asm-constraint one.

**Fix**: pinned the rolling hash's template parameter to `uint64` instead of `size_t`, so chunk-boundary decisions are identical on every architecture regardless of native pointer width. `-m0`'s separately-instantiated hash was never affected.

**Verification**: real cross-architecture round-trips (64-bit compress → 32-bit decompress and the reverse) across all of `-m1`/`-m1f`/`-m1o`/`-m2`/`-m2f`/`-m2o` — 12/12 clean. Separately, ytool (the downstream consumer whose report prompted this) rebuilt fresh and re-tested the reported hang on a **real Windows 7 x64 VM** across multiple codecs — clean, bit-exact, no hang.

A second, distinct symptom from the same bug report — `-m3f`-`-m5f` decompression failing (0-byte output, or a partial extract followed by a checksum error) — was investigated in parallel but **not reproduced** by either side despite real effort (small/large files, real cross-arch, forced-low `-mem` to exercise Future-LZ's disk-spill path). **Open**, blocked on an actual repro file or exact parameters — not believed to share Bug #6's root cause (that bug's symptom was silent corruption or a hang, not a clean failure with a proper CRC error on part of the data).

## Building a 32-bit binary

`make -C oracles/cxx bin/osrep32.exe` builds it. The equivalent direct cross-compile, from `oracles/cxx/`:

```bash
cd oracles/cxx
i686-w64-mingw32-g++ -DFREEARC_WIN -DUNICODE -D_UNICODE \
  -DFREEARC_INTEL_BYTE_ORDER -D_FILE_OFFSET_BITS=64 \
  -ICompression -ICompression/_Encryption \
  -ICompression/_Encryption/headers -ICompression/_Encryption/hashes \
  -O3 -mtune=generic -funroll-all-loops -msse2 \
  -Wno-write-strings -Wno-unused-result \
  Compression/Common.cpp Compression/SREP/srep.cpp \
  -lstdc++ -lole32 -luuid -lshell32 -ladvapi32 -static \
  -o osrep32.exe
```

On a case-sensitive filesystem you'll also need the lowercase `ShObjIdl.h` shim `tests/local_hardening.sh`'s mingw stage documents, for `oracles/cxx/Compression/Common.cpp:1052`'s mixed-case include.

`-funroll-all-loops` is required alongside `-O3`/`-msse2` — without it, `compress_cdc.cpp` fails to compile on i686 at all (`error: unsupported size for integer register`). The Makefile always bundles these two flags together, so this only matters if compiling by hand with a different flag subset.

## Summary: what works today

| mode | vmac (default) / md5 / siphash / sha512 / sha1 |
|---|---|
| -m0 | ✅ |
| -m1 | ✅ |
| -m2 | ✅ |
| -m3 | ✅ |
| -m4 | ✅ |
| -m5 | ✅ |

32-bit support is real and usable for every mode with every hash — `-hash=sha1` (Bug #3) was the last documented hash-related gap and is now fixed. Not yet covered by automated CI/local hardening — this is a manually cross-compiled, manually tested target, unlike the primary x86_64 path.

`-m3f`-`-m5f`'s decompression-failure report (see Bug #6's closing note) is a separate, still-open, unreproduced issue — not reflected in the table above, which covers the default/Index-LZ suffix. Avoid relying on `-m3f`-`-m5f` on 32-bit until that's resolved.

(This table originally said ✅ for `vmac` before Bug #5 was found and fixed, and originally showed sha1 as ❌ across the board before Bug #3 was fixed — a "passing" matrix at any point in time doesn't guarantee every code path was exercised; several of these bugs specifically needed real cross-project testing with different content, or a different architecture pairing, to surface.)
