# 32-bit (i686) build support (task F6.12)

Omega SREP's primary, tested target remains x86_64 (Windows 10/11 x64, Linux x64). This page covers the **opt-in** 32-bit x86 (i686) target: what changed to enable it, the bugs found and fixed getting it there (some via real cross-project collaboration), one bug found and left open, and the evidence — including runs on a real Windows 7 x64 VM and, later, real Windows hardware via another downstream project, not just Wine emulation.

Full source of truth: `docs/32bit-support.md` in the repo. This page is the wiki-adapted summary.

## Why 32-bit at all

The `_32_or_64`/`_32_only` macro hooks and the `NUMBER` (loop-index) typedef already existed in `Compression/SREP/srep.cpp`, hardcoded to always take the 64-bit branch, alongside an explicit `#error` guard rejecting anything but x86_64 — vestiges of upstream SREP, which historically supported 32-bit targets. Re-enabling 32-bit surfaced real, previously-latent bugs that had never been exercised because this code had never actually been compiled and run for i686 before.

## What changed

- `#error` guards in `Compression/Common.h` and `Compression/SREP/srep.cpp` now accept `_M_IX86`/`__i386__`/`__i686__` alongside the x86_64 macros.
- `Compression/Common.h`: non-Windows `BigAlloc`/`BigAllocZero` gained the same `size > size_t(-1)` overflow guard the Windows `BigAlloc` already had, so an oversized allocation request on 32-bit Linux fails cleanly instead of silently narrowing to a too-small buffer.
- `Compression/SREP/srep.cpp`: `_32_or_64`/`_32_only` are real `#if`/`#else` conditionals now, so `vm_mem = 1536*mb` actually caps on 32-bit builds. A new `dictsize` clamp mirrors it.
- `CMakeLists.txt`: the `CMAKE_SIZEOF_VOID_P EQUAL 8`-only gate now also accepts 4-byte pointers.

None of this touches the x86_64 path — confirmed via `make clean && make bin/osrep bin/dedup_test` + `tests/roundtrip.sh` (30/30 clean) at every step.

## Bug #1 (fixed): `-d`/`-mem=` values ≥ 4 GiB silently wrapped

`parse_mem_option()` (backing both `-d` and `-mem=`) called `parseMem()` (`MemSize == size_t`, 32-bit on i686) instead of `parseMem64()`/`LongMemSize` — the narrowing happened before either clamp ever saw the value. On real 32-bit Windows hardware: `-d8gb` silently became the 512 MiB default; `-d5gb` silently became `-d1gb`. **Fix**: both internal calls now use `parseMem64`. Post-fix, oversized values correctly clamp to `size_t(-1)` with a visible value instead of silently wrapping.

## Bug #2 (fixed): VMAC crashed on every 32-bit build with the default hash

`-hash=vmac` (the default) crashed reliably on 32-bit — and since `-m0`–`-m3` internally hardcode VMAC for CDC/digest verification regardless of `-hash=`, all four modes were unusable on 32-bit.

**Root cause**: `vmac.c`'s 32-bit MMX-optimized `nh_16_func` (`VMAC_USE_SSE2` branch) is hand-written GCC extended inline assembly that genuinely modifies ESI/EDI/ECX as live loop-control registers, but declared them plain **read-only** inputs (`"S"`/`"D"`/`"c"`). GCC's extended-asm contract requires modified registers to be output/read-write (`"+"`); violating it let `-O2`/`-O3`'s `-fipa-ra` assume ECX survives a call unchanged. Since ECX is caller-saved under cdecl, the caller sometimes skipped reloading it before the second of two back-to-back `nh_16_func` calls, the callee entered with ECX==0, `sub ecx,2` underflowed to ~0xFFFFFFFE, and the MMX copy loop ran off the end of the buffer — a page fault.

Confirmed empirically: reproduces at both `VMAC_NHBYTES=128` (library default) and this project's `4096` override; only when `VMAC_TAG_LEN==128` (the double-call path); `-O1` doesn't crash, `-O2`/`-O3` do; `-fno-ipa-ra` makes it disappear with zero source changes.

**Fix**: route `mp`/`kp`/`nw` through local scratch variables declared `"+S"`/`"+D"`/`"+c"` (read-write) instead of plain inputs. Scoped to `nh_16_func`'s `__GNUC__` branch. Verified against Ted Krovetz's own published VMAC-64/VMAC-128 known-answer vectors, byte-identical to native x86_64 output.

**Bonus hardening**: the same undeclared-register-modification pattern was found (adversarial review) in `poly_step_func`, ~100 lines below — dormant (ESI/EDI are callee-saved under cdecl, and the function is never inlined at any optimization level this project uses, so no observed failure), but fixed the same way since the pattern was already understood.

**Validation**: full matrix (i686, Wine) `-m0`–`-m5` × `{vmac, md5, siphash, sha512}` × 5 corpus files, all PASS. `sha1` fails on every combination (Bug #3, below). Re-confirmed on a real Windows 7 Ultimate SP1 x64 VM (real WOW64, not Wine): the exact broken mode/hash combinations are now 12/12 PASS with byte-identical round trips.

## Bug #3 (open, not fixed): `-hash=sha1` fails decompression checksum verification on 32-bit

Compresses fine, fails at decompress: `checksum of decompressed data is not the same as checksum of original data`. Deterministic, every mode, every corpus file, both Wine and real Win7 VM. Confirmed unrelated to the VMAC fix (zero lines touched in sha1-related code). Root cause not investigated. **Avoid `-hash=sha1` on 32-bit builds** — every other hash (`vmac` default, `md5`, `siphash`, `sha512`) is confirmed working.

## Bug #4 (fixed): SSE4.2 hardware CRC32 asm had the same undeclared-register-modification risk as VMAC

Flagged by a cross-project code review (a different SREP fork shares this function) and independently confirmed. `hashes.cpp`'s `a_mm_crc32_u8` (used by `CrcRollingHash` for `-m1`/`-m2`'s content-defined chunking, on any SSE4.2 CPU, 32- or 64-bit — a live path) declared its byte-sized `value` with an `"rm"` constraint, which allows any general register — but on i386 only eax/ebx/ecx/edx have an 8-bit sub-register. Only avoided failing because GCC happened to pick a memory operand at `-O3` in this project's own build, not a guarantee.

**Fix**: `"rm"` → `"qm"` (restricts to the byte-addressable register class, valid on both i386 and x86_64), plus an explicit `"cc"` clobber for defense-in-depth. Verified byte-identical output on x86_64, 10/10 `-m1`/`-m2` round-trip pass on 32-bit under Wine.

## Bug #5 (fixed): VMAC's generic 128-bit ADD128/PMUL64 fallback was miscompiled by GCC's strict-aliasing optimizer on i686

Found via real cross-project collaboration with **ytool** (a separate SREP-derived project that migrated to omega-srep) — see [[FAQ and Troubleshooting]] for the full story of the joint debugging session. Reproduced with `-m0` through `-m5`, with and without any LZ matches at all, on real WOW64 only — **this bug did not reproduce under Wine at all**.

**Root cause**: `vmac.c`'s `__GNUC__ && __i386__` branch only defines `GET_REVERSED_64` — not its own `ADD128`/`MUL64`/`PMUL64` (unlike `__x86_64__`, which has hand-written asm for these). i386+GCC silently falls through to the file's generic portable-C fallback, and GCC's strict-aliasing optimizations at `-O2`+ miscompile it — corrupting plain-`uint64_t` carry arithmetic near pointer-cast buffers (`m`/`mptr`/`kptr` are repeatedly cast between `unsigned char*` and `uint64_t*` throughout the file), even though `ADD128`/`PMUL64` themselves don't do any pointer casting. Bisected: instrumented internal accumulator dump before `l3hash()` showed win32/win64 divergence (a classic missed-carry signature); `-O1` fixed it; `-O3 -fno-strict-aliasing` fixed it; `-O3` alone didn't.

**Fix**: `#pragma GCC optimize ("no-strict-aliasing")` gated on `defined(__GNUC__) && defined(__i386__)`, applied at the top of `vmac.c` so it covers every function in the translation unit for i386+GCC, with zero effect on x86_64 (which never reaches the generic fallback). Source-level — not a build-flag someone could forget to pass. Verified byte-for-byte identical x86_64 output, the real failing archive decodes correctly on i686 with a byte-identical hash, and a full 120-cell matrix passes clean under Wine.

## Building a 32-bit binary

Not yet wired into the Makefile as a named target. Cross-compile directly:

```bash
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

On a case-sensitive filesystem you'll also need the lowercase `ShObjIdl.h` shim `tests/local_hardening.sh`'s mingw stage documents, for `Compression/Common.cpp:1052`'s mixed-case include.

`-funroll-all-loops` is required alongside `-O3`/`-msse2` — without it, `compress_cdc.cpp` fails to compile on i686 at all (`error: unsupported size for integer register`). The Makefile always bundles these two flags together, so this only matters if compiling by hand with a different flag subset.

## Summary: what works today

| mode | default hash (vmac) | md5 / siphash / sha512 | sha1 |
|---|---|---|---|
| -m0 | ✅ | ✅ | ❌ (Bug #3, open) |
| -m1 | ✅ | ✅ | ❌ |
| -m2 | ✅ | ✅ | ❌ |
| -m3 | ✅ | ✅ | ❌ |
| -m4 | ✅ | ✅ | ❌ |
| -m5 | ✅ | ✅ | ❌ |

32-bit support is real and usable for every mode with any hash except `-hash=sha1`. Not yet covered by automated CI/local hardening — this is a manually cross-compiled, manually tested target, unlike the primary x86_64 path.

(This table originally said ✅ for `vmac` before Bug #5 was found and fixed — the earlier testing didn't happen to exercise the exact carry pattern Bug #5 needed to manifest. A "passing" matrix on the corpora tested at the time doesn't guarantee every code path was exercised; this bug specifically needed real cross-project testing with different content to surface.)
