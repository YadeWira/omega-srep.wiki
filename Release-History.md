> **Legacy page — Omega SREP 3.0.0.** This page describes the previous project
> in the `main` branch. It is kept for history and is not covered by OSREP's
> MIT license. For the current project see [[Home]].

# Release history

Full source of truth: `CHANGELOG.md` in the repo (Keep a Changelog style). Tags follow `1.0a-beta.N`; releases: https://github.com/YadeWira/omega-srep/releases

## 2.4.0 — 2026-10-20

**No binary behavior change: the archives are byte-identical to 2.3.1's**
(3,300 checked: 220 real files × 15 option sets); the only difference between
the two sets of binaries is the version line. This release records the audits
of the last two unexplained differences against C++ 1.0.7 — both are defects
in the C++ that the ports deliberately do not copy: `-dup` with an `-l` that
is not a power of two drops the `ODUP` trailer and silently loses data, and
`-m4`/`-m5` with `-l < -c` wraps the slice filter unsigned and rejects almost
every match. It also settles the read-ahead digest slot (no observable
effect) and the `-a9`/`-a10`/`-a12` crash in the C++, and adds the test
infrastructure for the day the oracles leave: deterministic harness inputs,
`tests/golden/` (39 recorded cases replayable with the Pascal alone) and a
real-data gate for the accelerated scan. Real Win7: 144/144 byte-identical
archives and decompression on both `.exe`.

## 2.3.1 — 2026-10-17

**Data-loss fixes around the files of a run; archives byte-identical to
2.3.0's.** One rule now: no file a run writes is a file it reads, or another
file it writes, whatever links, aliases, `/proc/self/fd/N` paths or shell
redirections (`osrep x - >> x`) lead to it; refused with exit 3, nothing
touched. A failed run removes the outputs it created; an input that changes
while it is read is refused instead of deleted by `-delete`; closed or full
stdin/stdout/stderr never put text into an archive or drop data; `-d x` on a
non-archive no longer destroys `x.osr`; v4 archives of inputs ending in
"ODUP" decode again; `-i` works on v4 `-dup`, Future-LZ, I/O LZ and
`-index=` archives. Changed: `-a` and `--seed=` read a leading `0` as octal,
as the C++ does. Real Win7: 2086/2086 checks.

## 2.3.0 — 2026-10-15

**Byte-exact with the C++ 1.0.7 again, also with the default options — and
the same input can now give a different archive than with 2.2.1.** Every 2.x
missed a few C++ behaviours that are now followed: the tie order of
libstdc++'s `std::sort` in the second pass (22 of 220 real files differed),
the bit-array-filtered match scan the C++ runs by default (it matters mostly
with `-l16`..`-l128` or a small `-c`), `-m3`'s digest check before replacing
a match-table entry, and `-aN[/M]` and `-ia-`, which were parsed and
ignored. Every archive decodes with either release; the format is unchanged.
The default `-m3`/`-m4`/`-m5` is 1.2-2.1x faster. In-tree, the C++ and Rust
oracles moved to `oracles/`, and the C++ oracle's `-m1`/`-m2` is no longer
random from run to run. Real Win7: 1164/1166 checks (the two are the intended
32-bit `-b2g` refusal).

## 2.2.1 — 2026-10-12

**Data-loss fixes. If you used one of these options, run `osrep -d` on the
archives before deleting their input.** A sweep of the option space found
archives written with exit 0 that do not decode: `-m3` with a `-b` that is not
a multiple of the chunk (`-m3 -b65537b`, `-l8192 -b100kb`; with `-hash-` it
decoded to wrong bytes); CDC `-m1`/`-m2` with `-c` and `-l` above 512, `-dl`
below 16 or `-l` below 16; and `-dup` treating a chunk and the same chunk plus
1-7 zero bytes as one (wrong bytes at exit 0, with 2049 zero bytes enough;
`--dup-paranoid` was safe). Also: `-dh1b`..`-dh4b` crashed; invalid
`--chunk-*` with `-dup` is now exit 2; `-b2g` on 32-bit Windows is a clean
OutOfMemory. All were in 2.1.x and the C++ 1.0.7 too. **Every archive that
decoded before is written byte-identically**, the format is unchanged. Real
Win7: 464/466 checks (the two are the intended 32-bit `-b2g` refusal).

## 2.2.0 — 2026-10-10

**The released binaries are now the Free Pascal implementation; archives are
byte-identical to 2.1.x's.** Why: Windows 7 and 32-bit Windows are project
requirements, and Rust upstream is leaving both. The Rust stays in-tree as the
oracle; the Pascal passes its whole CLI gate, with the same stderr and exit
codes. `-m3`/`-m4`/`-m5` compress 1.6-1.9x faster than 2.1.2, `-d` as fast or
faster, `-m0`/`-m1`/`-m2` 25-40% slower; memory the same or lower. The Linux
binary is static; the Windows ones import only kernel32, user32 and oleaut32,
with DEP and ASLR. Fixed in both implementations: valid `-dup` archives that
failed to decompress with a small `-vmblock`; `-dup` losing input after a
short read; `-m3` with a match length that does not divide the chunk writing
undecodable archives; unusual `-l`/`-c` values panicking; `-i /dev/zero`
growing without bound. Known issues, fixed in 2.2.1: some non-default `-l`/`-c`/`-b`
combinations still wrote undecodable archives (as 2.1.2 and the C++ do). Real
Win7: 378/380 checks, including Unicode file names and anonymous pipes.

## 2.1.2 — 2026-10-09

**A v5 archive compressed through a pipe could not be decompressed — take
this one if you compress from stdin.** With stdin as the input and no `-s`,
the v5 header took its block count and size from the 25 GiB size assumed for
stdin while the footer recorded the real ones, so `osrep - - < file > out.osr`
exited 0 and wrote an archive that `-d` refused: silent data loss in every
release since 2.0.0. Regular files, `--format=v4` and an exact `-s` were never
affected; archives already written that way cannot be recovered and must be
re-created. Also: `-s` smaller than the stdin input panicked (exit 101); it is
now exit 2. Both found by the Pascal port's CLI tests. Archives of regular
files are byte-identical to 2.1.1's.

## 2.1.1 — 2026-10-09

**The decoders no longer crash on crafted archives.** `-d` used to abort with
a Rust panic (exit 101) on archives built to hit an unchecked case; they now
fail with a clean error, exit 4. The worst one took down the **Windows x86
build with a 109-byte archive** declaring a 3 GiB block: on 32 bits,
allocating any declared length of 2 GiB or more was fatal, and so was
`-vmblock=2048m` and up as soon as anything spilled. The others: a v4 footer
size near 2⁶⁴, a declared digest shorter than its hash, a v1 header with
`base_len` 0, and a forged spill record under `-vmblock=0`. Found by the
adversarial review of the Pascal port. Nothing that decoded before changes;
archives are byte-identical to 2.1.0's.

## 2.1.0 — 2026-09-22

**`--verify`: check a v5 archive without reconstructing it.** The feature the
v5 container existed for. Validates the three CRC-32Cs, the framing, the block
counts and every match record in one read of the archive; 148 of 200
single-byte flips caught, 5 of 5 truncations, trailing junk and empty files
rejected. It does **not** cover the stored block bytes and says so. 5× faster
than a decompress on a barely-compressible archive, 180× on a deduplicated
backup. v1–v4 are refused: they carry no checksum anywhere.

Also: `tests/stderr_conformance.sh`, which compares what the two binaries
*say* and not only what they write; and a correction to
`docs/format-spec-v5.md`, which claimed v4 caps the match offset at 2³² (it
does not — the offset is 64-bit; v4's real caps are `lit_len` and match
length).

## 2.0.1 — 2026-09-22

**`-index=` works again** — a regression 2.0.0 introduced, not a feature: the
C++ 1.0.7 had the option and the Rust port refused it, so upgrading took it
away. Two long-standing C++ bugs were fixed alongside, in both
implementations: `-index=` with the default container compressed with exit 0
and produced an archive that could not be decompressed, and `-c1`..`-c7` were
a division by zero (SIGFPE in the C++, a panic in the port).

## 2.0.0 — 2026-09-18

**Two breaking changes.** `--format=v5` becomes the default container — 1.0.x
cannot read it, which is what makes this a major. It breaks loudly: a 1.0.x
binary handed a v5 archive exits 4 with *"Not an Omega SREP compressed file
(.osr)"* and writes nothing. `--format=v4` is the permanent escape hatch.

**The released binaries become the Rust implementation.** The C++ is not
deleted — it is the oracle every ported module is diffed against — but it is
no longer published and stays at 1.0.7.

## 1.0.7 — 2026-09-14

The Rust port reaches the Future/Index-LZ decoder, the memory manager and its
VM spill, plus four digests. Last release in which the C++ was the shipped
binary.

## 1.0.6 — 2026-09-13

**`-vmfile=` and `-vmblock=` were unreachable** — matched after another option
and never applied. Found by the porting effort. (This is also the release in
which the `"Decompression memory ..."` stderr line silently changed shape: the
fix made `maximum_save` reachable, and `print_info` appends `" with -m<N>"`
only when it is set. Nobody edited that text.)

## 1.0.5 — 2026-07-14

**CDC rolling-hash cross-architecture corruption.** `PolynomialRollingHash<size_t>`
has a modulo that depends on `size_t`'s width, so `-m1`/`-m2` produced
different chunk boundaries on 32- and 64-bit builds — silently corrupting any
archive compressed on one word size and decompressed on the other.

## 1.0.4 — 2026-07-12

`-dup`'s internal dedup lookup hash sped up 15–25%, with no change to output.

## 1.0.3 — 2026-07-12

Maintenance release.

## 1.0.2 — 2026-07-12

Windows binaries ship with a real, Windows-native PGO profile.

## 1.0.1 — 2026-07-11

LTO, and thread-count tuning for the `prepare_buffer` stripe pool.

## 1.0.0 — 2026-07-11

First stable release. **`-bar`**: machine-parseable `PROGRESS <done> <total>`
on stderr, for subprocess integration.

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
- **Added**: `tests/fuzz_decode.cc` (now `oracles/cxx/tools/fuzz_decode.cc`) libFuzzer harness and `tests/fuzz_regression.sh` replay-harness for captured crash artifacts.

## 1.0a-beta.2 — 2026-04-27

- **Added**: `-dup` mode (FA-style dedup pre-pass) shipped as a native flag — see [[Dedup Mode Design]] and [[Archive Format]]. On a 128 MiB corpus of repeated 32 MiB blocks: -65.6% decompress peak RSS.

---

See [[FAQ and Troubleshooting]] for the story behind the trickiest bugs across these releases (the VMAC register-clobber and strict-aliasing bugs in particular).
