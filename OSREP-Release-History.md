# OSREP release history

1.0.0 is the first stable release; every 0.x release was a **pre-release**. The full notes for each version are in the repository
(`docs/release-<version>.md`) and on the
[releases page](https://github.com/YadeWira/omega-srep/releases).

## 1.3.1 — 2026-12-26

- **`--max-distance=N`** (`-m6`, `-m7`): no repeat from further back than N MB, so
  decoding to a pipe takes less memory. Repeats further away are lost. Also in
  the C library (`max_distance_mb`, API 5) and the Pascal unit.
- **Pascal:** `OsrepM6Info` and `OsrepV6DecodeStreamMem` give the memory that a
  stream needs to be decoded.
- **Fixed:** a damaged list of chunks in a `-dup` archive is always reported as
  damage, not as another size.
- **Fixed:** sizes such as `-b0xa` (hexadecimal, ending in a letter) are megabytes,
  as any bare number.

Without the option, the archives are byte for byte those of 1.3.0.

## 1.3.0 — 2026-12-25

- **Format v8 (`-m7`) is frozen:** every later 1.x reads it, and `-m7` is no
  longer experimental. The archives of 1.2.0 are v8 already.
- **The `-m7` archives of 1.1.x are no longer read** (error 4): they were a
  draft without limits. Restore them with 1.2.0.
- The limits of an archive are mandatory and its extension area has 64 KiB at
  most.

The archives are byte for byte those of 1.2.0, with every method.

## 1.2.0 — 2026-12-25

- **32 bits:** `-m1`, `-m2` and `-dup` take inputs of any size and read them by
  parts (380 MB with `-m1`: 134 MB of memory, 1,367 before). The Windows x86
  programs can use up to 4 GB on 64-bit Windows.
- **Fixed:** a named pipe as the input made an empty archive with exit 0; it is
  now error 3 (use stdin). Low memory with several threads could abort; it is
  now error 3. `-M` counts all the memory of a v6 archive.
- **`-m7` (still experimental):** v8 archives declare their limits (largest
  block, 256 MiB at most; largest patch area; longest distance). The archives
  of 1.1.x are still read; 1.1.x does not read the new ones.
- **Pascal:** `osrep_v6`, a public unit for `-m0` to `-m5`, and decoding from
  file to file with little memory for v6, v7 and v8.

v6 and v7 archives are byte for byte those of 1.1.2.

## 1.1.2 — 2026-12-25

A read error on stdin was taken for the end of the input: `osrep - out < file`
on failing storage made a valid archive of only the part it had read and
exited with 0. It is now error 3. Inputs given by name were never affected.
The archives are those of 1.1.1.

## 1.1.1 — 2026-12-25

32-bit programs with large inputs: `-m6` and `-m7` reserved only a part of an
index of 4 GiB or more and stopped with an access violation (inputs over 4 GiB
with `-l32`, 8 GiB with `-l64`). They now refuse at the start and say how much
memory it takes; use a longer `-l` or the 64-bit program. The archives are
those of 1.1.0.

## 1.1.0 — 2026-12-25

Adds `-m7`, **experimental**: repeats with changes inside, for several versions
of a program or a file. Against `-m6` with `xz -9`: Raspberry Pi firmware
-41.8 %, WebKit -36.7 %, Chrome -23.6 %, Node -20.2 %, silesia -0.07 %; at worst
0.12 % larger in 30 sets. It takes about twice the time and up to three times
the memory to compress. It writes format v8, a **draft** that a later version
may not read: keep the originals. Also in `libosrep` (API 4) and `osrep_m6.pas`.
The other methods write the archives of 1.0.1.

## 1.0.1 — 2026-12-25

`--for=xz` and `--for=zstd` could take a near repeat for a far one, because the
finder compared two different repeats. Archives always restored correctly, and
those of 1.0.0 are right; sizes change very little. Programs that build the
Pascal units with `-Co` could stop with an arithmetic overflow. Without those
options, archives are byte for byte those of 1.0.0.

## 1.0.0 — 2026-12-24

First stable release, tag `osrep-v1.0.0`. Archives are those of 0.2.1. The
README has a stability promise for the 1.x series. The 7-Zip plugin reports its
version with the major number (10000).

## 0.2.1 — 2026-12-24

Archives unchanged. The x86 program and the units start on Windows XP again
(they imported a Vista function). Progress and cancel hooks for embedders
(`OsrepSetHooks` in `osrep_format.pas`, `OSREP_M6_E_CANCELLED`), and
`-dOSREP_NO_THREADS` for static Linux executables; `-m3` to `-m5` no longer end
a Unix program without `cthreads`. Format v6 is frozen; overlapping matches,
which OSREP never writes, now decode in one way only.

## 0.2.0 — 2026-12-24

Trial release on the way to 1.0.0; formats unchanged, and archives without the
new option are those of 0.1.3. `--for=xz|zstd|zpaq` (and `--window`) tunes
`-m6` for the program that comes next, also in `libosrep` (`backend`,
`window_mb`) and in `osrep_m6.pas` (`OsrepM6ParamsFor`). `libosrep` API 3 takes
method 6 and `align`, adds `osrep_api_version()`, and its file calls leave
nothing behind after an error. `-m6` decodes with about 17 % less CPU. `-i`
prints the real format. `-l`, `-c` and `-a` over 2147483647 and a directory as
the input are errors.

## 0.1.3 — 2026-12-24

Formats and archives unchanged. 32-bit programs with `-m1`, `-m2` or `-dup`
archived only a part of an input over 4 GiB, with exit code 0 (found by
ytool): compress those originals again; they now refuse 2 GiB and more.
Declared sizes are checked before memory is allocated, and v6 match work is
bounded. The v7 decoder frees pages sooner. Errors name a newer format and a
digest type that is not implemented; `--verify` refuses the latter. Automatic
tests on Linux and Windows, a v6 fuzzer, and rewritten specifications.

## 0.1.2 — 2026-12-24

Data-loss fixes; formats and valid archives unchanged. Inputs of 2 GiB and
more with `-m1`, `-m2` or `-dup` (and the library's in-memory
`osrep_compress`) gave a wrong archive with exit code 0: compress those
originals again. An existing output is replaced only when the new one is
complete (a failed `-d` deleted it). The `-dup` restore's temporary file is
private and honours `--temp`. Blocks of 2 GiB and more decode whole.
`osrep_compress_file` refuses output = input in every method. Embedders of
`osrep_m6.pas` need the unit `osrep_tempfile.pas` too.

## 0.1.1 — 2026-12-24

The embeddable `-m6` API uses the threads it is given:
`TOsrepM6Params.Threads` was ignored. 1 (the default) is unchanged, 0 is one
per CPU up to 8; same stream for any value. `OsrepM6EncMem` counts them.
Without `cthreads`, or if a thread cannot start, it goes on with fewer.
Formats, command line and archives unchanged. macOS support is theoretical
from now on: not tested on a Mac.

## 0.1.0 — 2026-12-22

Speed and memory; formats, command line and archives unchanged. macOS uses
several threads (Free Pascal reports one CPU there). `-m6`'s scan loop was
rewritten (a few percent faster) and its input window is 8 MiB instead of 32
from `-l512` up: 68 to 44 MB of peak memory on silesia. Follows 0.0.23.

## 0.0.23 — 2026-12-11

srep compatibility; formats and archives unchanged. Fix: a bare `-b<N>` is
megabytes as in srep (it was bytes: `-b32` gave 32-byte blocks, found by
Testillo); `b` writes bytes, under 4 KiB is refused. `-d -M<N>` refuses an
archive that needs more decode memory (v7 measured before writing);
srep's `-mem` with `-d` is the same. No file names with stdin and stdout
both a pipe or file: stdin to stdout. `-delete` (checked first). `-V`,
`--decompress`, `--info`, `-s-`/`-s`/`-s+`; `-s<N>`, `-rem`, `-ia-`,
`-mmap`, `-slp`, `-pc` ignored.

## 0.0.22 — 2026-12-09

`-v`/`-v1`: a summary line on stderr at the end (`OSREP: <in> -> <out>
bytes (<pct> %), <s> s, <rate> MiB/s`); `-v2`: also a progress line every
half second. Formats and archives unchanged. The `osrep-unit` package's
units pick their objects by target, so one `-Fo<pkg>/obj` serves all five
targets (`obj/<target>/` kept). srep's `-d<N>` was measured and not added:
`-m6` + xz is smaller than srep `-d64mb`/`-d256mb` + xz on silesia,
versions and zpaqstd-history.

## 0.0.21 — 2026-12-09

From SREP 4.01's documented behaviour, checked against OSREP by running both;
formats and archives unchanged. An input file whose size or modification
time changes during the run is an I/O error (3) and the output is deleted
(`-m6` reads twice; a file written to meanwhile gave an archive of neither
version, with exit 0). The program deletes its partial output on Ctrl+C,
SIGTERM, SIGHUP and Windows console events, and reopens a closed
stdin/stdout/stderr on the null device. An input that already is an OSREP
archive is refused unless `--recompress`. `-m0f`..`-m5f`, `-m0o`..`-m5o`
are `-m0`..`-m5` and `-mx` is `-m5`.

## 0.0.20 — 2026-12-04

Command-line fixes reported by ytool; formats and archives unchanged.
An output that is the input file (any name for it: `./`, hard and symbolic
links, another case on Windows), or for `-d` the archive, is a command-line
error (2) before anything is read or written; before, `-dup`, `-m1` and
`-m2` replaced the input with its archive and exited with 0. `-align=`,
`-seed=` and `-temp=` are accepted with one dash (srep 4.00's spelling).
`-t`/`-b`/`-l`/`-c`/`-a` take a number only when a digit follows
(`-tempx` is an unknown option). `-m3 -m6`: "only one method (-m0..-m6)".

## 0.0.19 — 2026-11-27

`osrep_run()` in `libosrep`: the command line as a function, in the form of
libsrep's `srep_run()` (ytool runs OSREP in its own process). The CLI moved
to `src/pascal/osrep_cli.pas` (no `Halt`, no globals) and is that function.
libosrep builds for Windows (`osrep.dll`, x64/x86). Fixes: `-dup`/`-m1`/`-m2`
to a pipe wrote a broken archive; a failed `-d` or encode deletes the output
file it created. Tested with a 20-round in-process loop (and under
AddressSanitizer), on Linux x86 and on Windows 10 x64/x86. Formats unchanged.

## 0.0.18 — 2026-11-26

`-m6` encodes 2-4.5 times faster with the same output: the finder is three
steps (every indexed window into a complete blocked Bloom filter; the
positions that pass it, by 256 KiB pieces on `-t` threads; the table,
lookups and extension in order on one thread). Word-at-a-time compares, a
block pass without per-block copies. ytool's 1.04 GB case: 19.9 s → 12.0 s
(`-t1`), 4.2-4.8 s (`-t8`). Output bytes unchanged.

## 0.0.17 — 2026-11-26

Stdin over 32 MiB goes to a temporary file (`--temp=DIR`, default the
system's) instead of memory, deleted on exit, after errors and by the OS if
the process dies (unlinked at once on Unix, `FILE_FLAG_DELETE_ON_CLOSE` on
Windows). 96 MiB through pipes: ~59 MB RSS for encode, decode and
`--verify`. No overflow traps under `-Co` in SplitMix64, VHASH and AES.
Output bytes unchanged.

## 0.0.16 — 2026-11-26

Embeddable `-m6` API, `src/pascal/osrep_m6.pas`: v7 memory to memory, the
encoder into the caller's buffer (`OsrepM6Bound`), the decoder in place
(match sources copied from the output itself, ~1 MiB besides it), memory
estimates, return codes, no global state, no threads of its own, 64-bit
sizes. `osrep-unit-0.0.16.tar.gz` packages it for vendoring (PArc). Same
bytes as `osrep -m6`; the CLI's output is unchanged from 0.0.15. Tests:
150,108 built-in checks (native and reference), API == CLI both ways, the
in-place decoder against `-d` in the v7 fuzzer, and 6.5 GiB through mapped
files.

## 0.0.15 — 2026-11-16

Long-range method `-m6`, now the CLI default, and format v7, frozen: the
match table goes first (destination order, varint columns) and blocks carry
only literals. Against SREP 3.93a, REP and Omega SREP 3.0.0 with a backend:
11 wins, 17 ties (< 0.1 %), 0 losses (0.0.14: 6 / 8 / 14); without a
backend, `-m6 -l32 --align=1` wins all 7 corpora (−3.4 to −13.8 %). The
encoder reads its input by position (39–106 MB RSS at `-l512`); the decoder
keeps only the 4 KiB pages later matches copy from and reads the table with
column cursors (12–62 MB). Six pinned v7 fixtures, a structure-aware v7
fuzzer, and the library reads v7.

## 0.0.14 — 2026-11-10

Streaming Future-LZ decoder for archives with cross-block matches: output in
position order, pending matches by destination and a sliding window
(5 MB/0.09 s on a synthetic 64 MiB chain vs 74 MB/0.41 s). `-dup` bodies
above 32 MiB restore from a temporary file; 42 MB/1.16 s instead of 106 MB.
The old global decoder was removed; `--verify` keeps its validation pass.

## 0.0.13 — 2026-11-10

Block-wise decoder: a first pass checks that every match stays inside its
block, then each block is decoded in its own buffer. Legacy archives with
cross-block matches keep the global path. `real64.bin` `-d`: 210 MB/1.45 s
to 42 MB/1.09 s. `-dup` restore rewritten to reference unique chunks by
offset and stream the output: 3.2 GB/11.9 s to 106 MB/1.3 s. New
`tests/decode_blockwise.sh`.

## 0.0.12 — 2026-11-10

Memory budget: `-memN` (bare MB or kb/mb/gb) lowers the block size and, if
needed, the worker count. The block is sized for 8 workers, so `-t` still
does not change the archive. `-mem128` on `real64.bin`: 82 MB RSS,
38,619,776 bytes (+1.4%) in 1.40 s; `-mem192`: 160 MB, +0.7%. `-i` now
prints `max_match`. New `tests/memory_budget.sh`, also run on macOS.

## 0.0.11 — 2026-11-10

Ratio checkpoint: 32-byte hash for `-m4`/`-m5` with `-l >= 32`. At
`-l64 -c8 -a32`, 49,811,892 bytes vs Omega `-m4` 49,814,847 (ratio win,
~1.1 s vs 0.64 s); at `-c64`, Omega still wins ratio/time. AVX2 was tested
and discarded; the zpaq fragmenter coordination is external.

## 0.0.10 — 2026-11-10

Linux x86 (i386) added: `scripts/build_linux_x86.sh` with `ppcross386` +
`gcc -m32`, 32-bit libc and the csu stub. `tests/linux_x86_cross.sh` covers
version, `-m5`, verify, stdin and `-dup` natively. The C CRC object was
renamed `osrep_crc_native.c` to stop colliding with the Pascal `osrep_crc.o`
in 32-bit links. Six assets.

## 0.0.9 — 2026-11-10

Multiplatform checkpoint: Linux x86_64 and ARM64, Windows x86/x64, macOS
ARM64. ARM64 cross-built and qemu round-trip; macOS built and tested in
GitHub Actions; Windows validated on Windows 10 and Windows 7 SP1. Five
binary assets plus `SHA256SUMS`.

## 0.0.8 — 2026-11-10

Windows stdin/stdout fix: `THandleStream.Create(0/1)` is not stdin/stdout on
Win32; use `StdInputHandle`/`StdOutputHandle`. Verified on real Windows 10
and Windows 7 SP1 (x64/x86, `-m5`, verify, stdin, `-dup`).

## 0.0.7 — 2026-11-10

Windows checkpoint: Linux x86_64 + Windows x86/x64. Cross-built with FPC +
mingw and tested under wine.

## 0.0.6 — 2026-11-10

CLI checkpoint: stdin input (`-`), default stdout with stdin, and `-m0`
stored. Tests for stdin/stdout, `-m0` and `-m0 -dup`.

## 0.0.5 — 2026-11-10

Dedup checkpoint: `-m1` default chunk average 8 KiB. Same-backend zpaq
comparison: 8.87 MB vs 15.29 MB (zpaq-std corpus) and 1.73 MB vs 2.82 MB
(PJA).

## 0.0.4 — 2026-11-10

Native checkpoint: C CDC, match finder and CRC-32C; `-dOSREP_NO_NATIVE`
reference; hash8/hash16 for `-m4`/`-m5` with large `-l`. `--verify` from
0.116 s to 0.029 s.

## 0.0.3 — 2026-11-10

Methods checkpoint: `-m1` fixed-window dedup, `-m2` order-1 CDC, `-m3`/`-m4`/
`-m5` LZ, `-dup` writer, `-tN` parallel block encoding and the first
benchmarks against SREP/Omega SREP.

## 0.0.2 — 2026-11-10 (MVP, not a separate tag)

v6 MVP: container, reader, `-m3` hash-chain encoder, `-d`, `--verify`, `-i`
and the first v6-new goldens.

## 0.0.1 — phase 0

First commit of the OSREP line: v6 specification, CLI contract, v6
read-compatibility fixtures, clean-room plan and MIT license. No binary.
