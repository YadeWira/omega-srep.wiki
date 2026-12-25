# OSREP and OREP wiki

This repository hosts two MIT-licensed products with separate release lines:
**OSREP** (tags `vX.Y.Z`, this page) and **[OREP](OREP)** (tags
`orep-vX.Y.Z`), a streaming long-range dedup for the PArc archiver.

## OSREP

**OSREP** is a new LZ77 **preprocessor** for `.osr` streams, built for huge
dictionaries, deterministic output and integrity-checked files. It turns the
input into a compact match/literal stream; it is **not** an entropy coder or
an archiver. The final compression is a separate backend (such as
`zpaq-std`), and OSREP is also the deduplication engine for that backend.

It is written in Free Pascal with native C hot paths, licensed MIT, and its
formats are **v7** (`OSR7`, the long-range `-m6`, the default) and **v6**
(`OSR6`, `-m0`..`-m5`): blocks with CRC-32C and a VHASH-128 digest, a footer
that chains the block CRCs, and a CLI for preprocessing, decompression,
verification and inspection.

**Status: 1.2.0, stable** (2026-12-25), with an experimental method, `-m7`.

- Latest release: https://github.com/YadeWira/omega-srep/releases/tag/osrep-v1.2.0
- Repository: https://github.com/YadeWira/omega-srep/tree/osrep
- Specification: [`spec/format-v7.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/format-v7.md) (frozen in 0.0.15),
  [`spec/format-v6.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/format-v6.md) (frozen on 2026-12-24)
- Scoreboard against SREP, REP and Omega: [`docs/scoreboard.md`](https://github.com/YadeWira/omega-srep/blob/osrep/docs/scoreboard.md)
- CLI contract: [`spec/cli.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/cli.md)
- Benchmarks: [`docs/benchmarks.md`](https://github.com/YadeWira/omega-srep/blob/osrep/docs/benchmarks.md)
- Roadmap: [`docs/ROADMAP.md`](https://github.com/YadeWira/omega-srep/blob/osrep/docs/ROADMAP.md)
- License: MIT (`LICENSE`)

## OREP

**[OREP](OREP)** is a one-pass streaming long-range dedup written for PArc
as a clean-room MIT replacement for FreeArc's REP, with its own stream
format (version 4, **frozen on 2026-11-21**) and release line: latest
**orep-v0.0.15** (pre-release, 2026-12-25),
https://github.com/YadeWira/omega-srep/releases/tag/orep-v0.0.15

0.0.15 is faster than REP with its new default of 4 threads (except on very
repetitive data at `-l32`), and no longer takes a read error for the end of
the input; the format is unchanged. 0.0.14 makes the two-thread default work on Linux. 0.0.13 deletes its output after a failure or Ctrl+C, refuses output = input and an OREP stream as input (`--recompress`), adds `-i`, `--verify`, `-v2` and defaults to 2 threads; streams are unchanged. 0.0.12 prints the requested help (`-h`, `--help`) to stdout with exit code 0
and adds `--version`; streams are unchanged. 0.0.11 fixes the CLI for FreeArc's `<stdin> <stdout>` external compressors
on Windows (issue #2); the format and the unit are 0.0.10's. 0.0.10 adds a flags field to the header (format 4) and was tested before
the freeze: over 4 GiB (64 and 32 bits), a big-endian CPU, streaming edge
cases and CRC-valid structural fuzzing against a decoder written from the
spec. It fixes a decoder reset bug and the C core on big-endian.

PArc uses it as its long-range stage. Format 4 was frozen after a cross
test against PArc's build (42 archives, byte-identical streams). Inside PArc with 0.0.9 (0.0.10 finds the same matches)
(11 inputs, `-m1`…`-m9`, 1 and 4 threads) the total of every level is
smaller than with REP, only 13 of 198 cases are larger (all by under
0.05 %), compression time ties or wins (TILIN.tar `-m1` with 4 threads:
5.71 s, like REP, with less CPU), and the decoder stage alone ties REP.
Details on the [OREP](OREP) page.

## What 1.0.0 promises

For every 1.x release:

- v6 and v7 archives are always read; both formats are frozen. v8 (`-m7`) is
  an experimental draft and outside the promise.
- The options and exit codes of the command line, the C library and the Pascal
  units for embedders do not change; new things may be added.
- Not promised: that a later version writes the same bytes. It may compress
  better.

The full text is in the
[README](https://github.com/YadeWira/omega-srep/blob/osrep/README.md#stability).
Archives are those of 0.2.1. Tags of stable releases start with `osrep-`:
`v1.0.0` to `v3.0.0` belong to Omega SREP, the previous project.

## What was new in 0.2.1

- **Windows XP:** the x86 program starts there again.
- **For programs that embed OSREP:** progress and cancel hooks
  (`OsrepSetHooks`), and `-dOSREP_NO_THREADS` for static Linux executables.
- The v6 format is frozen, as v7 is. Archives are those of 0.2.0.

## What was new in 0.2.0

- **`--for=xz`, `--for=zstd`, `--for=zpaq`:** `-m6` tuned for the program that
  compresses the archive afterwards. With `zpaq -m1` it was smaller on all
  eight files measured (0.6 to 38 %). With `xz -9`, 13 to 15 % smaller when the
  same data comes back farther than its dictionary, and about the same
  otherwise. It takes more CPU and memory.
- **Libraries:** `libosrep` writes `-m6` archives (API 3), and `osrep_m6.pas`
  has `OsrepM6ParamsFor`.
- Decoding `-m6` takes about 17 % less CPU; `osrep -i` tells v6 from v7.

## What was new in 0.1.3

- **Data-loss fix for 32-bit programs:** `-m1`, `-m2` and `-dup` archived only
  a part of an input over 4 GiB, with exit code 0. They now refuse it. `-m6`
  and the 64-bit programs were not affected.
- Small forged archives no longer take gigabytes of memory or minutes of CPU.
- Decoding very long repeats takes much less memory (1 GB of zeros: 16 MB
  instead of 1007).

## What was new in 0.1.2

- **Data-loss fix:** inputs of 2 GiB and more with `-m1`, `-m2` or `-dup` gave
  a wrong archive with exit code 0. Compress those originals again. The
  default `-m6` was not affected.
- An existing output is replaced only when the new one is complete; a failed
  `osrep -d` used to delete it.
- The temporary file of a large `-dup` restore is private to the run.

## What was new in 0.1.1

- The embeddable `-m6` API (`osrep_m6.pas`) searches on as many threads as
  `Threads` says (0 = one per CPU, up to 8); it always used one. The default
  is still 1 and the stream is the same for any value.
- The command line and its archives are unchanged.

## What was new in 0.1.0

- On macOS `osrep` now uses several threads (it ran on one).
- `-m6` encodes a little faster, and with the default `-l512` uses less
  memory (8 MiB input window). Archives are byte-identical to 0.0.23.

## What was new in 0.0.23

- **Fix:** `-b32` is 32 MB, as in srep; it was 32 bytes (an archive twice
  the input). Bytes are written `-b65536b`; under 4 KiB is refused.
- `-d -M<N>` refuses an archive that needs more memory to decode (exit 3,
  no output); srep's `-mem<N>` with `-d` is the same.
- `osrep < in > out` with no file names, as srep; `-delete` (after an
  encode, only once the archive decodes to the input).
- srep's `-V`, `--decompress`, `--info`, `-s-`/`-s`/`-s+`; `-s<N>`, `-rem`,
  `-ia-`, `-mmap`, `-slp`, `-pc` accepted and ignored.

## What was new in 0.0.22

- `-v` prints a summary line at the end (bytes in and out, share, time,
  MiB/s); `-v2` also a progress line every half second. Both on stderr; the
  archive is the same with or without them.
- The `osrep-unit` package takes one `-Fo<pkg>/obj` for every target (Linux
  x86_64/x86/arm64, Windows x64/x86): the units pick their objects.
- Measured srep's `-d<N>` dictionary against `-m6`: `-m6` is smaller on all
  three test files, so OSREP has no `-d`.

## What was new in 0.0.21

- **Fix:** an input file that changes while it is being compressed is an
  error (exit 3, no output) instead of a silently wrong archive.
- **Fix:** Ctrl+C, SIGTERM and SIGHUP (Windows: Ctrl+C, Ctrl+Break, closing
  the console) delete the partial output; a closed stdin/stdout/stderr is
  reopened on the null device first.
- An `.osr` is not compressed again without `--recompress`; srep's
  `-m3f`/`-m3o`/`-mx` spellings are accepted. Formats and archives are
  unchanged.

## What was new in 0.0.20

- **Fix:** an output that is the input file (`osrep -dup z.bin z.bin`, also
  through `./`, a link or another case on Windows) is refused with exit
  code 2 before anything is written. Before, `-dup`, `-m1` and `-m2`
  replaced the input with its archive.
- `-align=`, `-seed=` and `-temp=` are accepted with one dash, as in srep;
  `-tempx` is an unknown option (not a bad `-t`); `-m3 -m6` says "only one
  method". Formats and archives are unchanged.

## What was new in 0.0.19

- **`osrep_run`, the command line as a library function:** `libosrep`
  (`osrep.h`) runs an `osrep` command line in the caller's process, in the
  form of libsrep's `srep_run(argc, argv, in, out, err)`: the CLI's bytes
  and exit codes, "-" on the given handles (POSIX descriptors, Windows
  HANDLEs), messages on `err`, never ends the process, frees what it
  allocated, and calls may run at the same time. Binaries of the library
  for Linux x64/x86 and Windows x64/x86 are on the release page. A Free
  Pascal program can link the same code in (`src/pascal/osrep_cli.pas`,
  in `osrep-unit-0.0.x.tar.gz`).
- **Fix:** `-dup`, `-m1` and `-m2` wrote a broken archive to a pipe (to a
  file they were fine). A failed `-d` or encode now deletes its output file.

## What is in 0.0.18

- **Faster `-m6` encoding:** 2-4.5 times faster, with the same output byte
  for byte. The long-range finder hashes the input by pieces on `-t`
  threads (default: as many as the CPUs, up to 8), then picks the matches
  in order on one thread; the archive does not depend on `-t`. ytool's
  1 GB case: 19.9 s → 12.0 s with one thread, ~4.5 s with 8.
- A bit more memory: the filter doubled and two pieces per thread are in
  flight (90 → 106 MB with `-t1`, 154 MB with `-t8` on 1 GB).

## What is in 0.0.17

- **Stdin in a temporary file:** stdin over 32 MiB is copied to a temporary
  file instead of memory (encode and decode need a seekable input), in
  `--temp=DIR` or the system's temporary directory; it is deleted on exit
  and by the system if the process dies. A multi-GB `.osr` piped to
  `osrep -d - -` now takes ~60 MB of RAM, also on 32-bit Windows.
- Builds with `-Co` (overflow checks) work: the hashing code wraps on
  purpose and says so.

## What is in 0.0.16

- **Embeddable `-m6`:** `src/pascal/osrep_m6.pas` encodes and decodes v7
  memory to memory, for programs that link OSREP in (PArc replaces its GPL
  `srep` stage with it). The encoder writes into the caller's buffer; the
  decoder writes in place into the output and keeps ~1 MiB. Memory
  estimates, return codes, no threads of its own, 64-bit sizes (tested at
  6.5 GiB). Packaged as `osrep-unit-0.0.16.tar.gz` (units, C sources and
  objects for 5 targets). Same streams as the CLI, which is unchanged.
  Details: [`docs/osrep-m6-api.md`](https://github.com/YadeWira/omega-srep/blob/osrep/docs/osrep-m6-api.md).

- **`-m6`, long range (default):** one global index finds repeats at any
  distance in the whole input and writes format **v7**, frozen in 0.0.15
  (match table first, literal-only blocks). With a backend behind it
  (xz, zstd, zpaq `-m1`/`-m5`) it wins 11 and ties 17 of 28 cells against
  SREP 3.93a, REP and Omega SREP 3.0.0, with no losses; without a backend,
  `-m6 -l32 --align=1` beats SREP `-m5f -l32` by 3.4–13.8 % on all 7
  corpora. Decoder: 12–62 MB RSS (`-l512`).
- v6 reader/writer: CRC-32C, VHASH-128 block digest, `--verify`, `-i`.
- Block methods (v6):
  - `-m0` stored (no LZ, no dedup);
  - `-m1` fixed-window CDC dedup, 8 KiB average;
  - `-m2` order-1 CDC dedup;
  - `-m3` greedy LZ;
  - `-m4` lazy LZ;
  - `-m5` lazy LZ with a deeper chain (32-byte hash for `-l >= 32`).
- `-dup`: a CDC pre-pass with the `DUPR` meta; `-i` shows both the body size
  and the restored size.
- `-tN`: parallel block encoding, automatic up to 8 threads; the `.osr` is
  byte-identical for every thread count.
- `-memN`: encoder memory budget; the block size is lowered to fit and the
  archive still does not depend on `-t`. `-mem128` gives ~82 MB RSS.
- Block-wise decoder: `-d` of OSREP archives uses ~42 MB instead of 210 MB
  on the 64 MiB benchmark. Cross-block archives use a windowed Future-LZ
  streaming decoder (5 MB on a synthetic chain), and large `-dup` bodies are
  restored from a temporary file (42 MB instead of 3.2 GB).
- stdin/stdout with `-`; a missing output with stdin goes to stdout.
- Native C: CDC, match finder and CRC-32C, with `-dOSREP_NO_NATIVE` as the
  Pascal reference and differential tests.

## Platforms

| platform | status |
|---|---|
| Linux x86_64 | built and tested |
| Linux x86 | cross-built, native 32-bit test |
| Linux ARM64 | cross-built, qemu round-trip |
| Windows x86/x64 | cross-built; wine, Windows 10 and Windows 7 SP1 |
| macOS ARM64 | theoretical support: built in GitHub Actions, releases not tested on a Mac |

Windows 8 is not available in the test VMs; Windows 10 and 7 SP1 are the
validated ones.

## Quick start

```sh
osrep file.tar file.osr           # -m6: long range, for a backend behind
osrep -l32 --align=1 a.tar a.osr  # -m6 tuned for no backend
osrep -d file.osr file.tar        # restore
osrep --verify file.osr           # check CRCs/digest without restoring
osrep -i file.osr                 # blocks, sizes, hash ids

cat file.tar | osrep - - > file.osr
cat file.osr | osrep -d - - > file.tar
```

See [[OSREP Usage]] for the method matrix and options.

## Dedup in one line

`-m1` (8 KiB fixed-window CDC) plus a zpaq `-m1` backend gave 8.87 MB against
15.29 MB of zpaq alone on a real four-snapshot corpus, and 1.73 MB against
2.82 MB on PJA. See [[OSREP Dedup]].

## Documentation

- [[OSREP Usage]] — CLI, methods, stdin/stdout, exit codes.
- [[OSREP Format]] — v7 and v6 container summary.
- [[OSREP Building]] — native, Windows, ARM64 and macOS builds.
- [[OSREP Dedup]] — `-m1`/`-m2`/`-dup`, benchmarks and guidance.
- [[OSREP Release History]] — 0.0.1 to 1.2.0.

## Where it comes from

OSREP is new code, not a continuation of a codebase. The method and the
format have a history:

- **SREP** — Bulat Ziganshin's huge-dictionary LZ77 **preprocessor**
  (2009–2014, frozen at 3.93a). It produced a match stream for a backend
  compressor; it was never a complete compressor by itself.
- **Omega SREP** — the previous project (1.0–3.0.0), the Free Pascal port of
  SREP that designed the v6 container. OSREP keeps the v6 format and the
  lessons; the implementation is a clean-room rewrite. Omega SREP stays in
  `main` and the tags up to `v3.0.0` as legacy, and is not covered by OSREP's
  MIT license.

OSREP reads the v6 archives written by Omega SREP 3.0.0, but does not depend
on it to build or run. There is no compatibility goal with upstream SREP: the
v1-v5 formats are not implemented.

## Legacy pages

The pages below describe **Omega SREP 3.0.0**. They are kept for history and
are **not** covered by OSREP's MIT license.

- [[Usage]] — legacy CLI walkthrough
- [[Building From Source]] — legacy FPC build and the archived oracles
- [[32-bit Support]] — legacy i686 notes
- [[Archive Format]] — legacy v1-v5 layout
- [[Dedup Mode Design]] — legacy `-dup`
- [[Comparison with Upstream SREP]] — legacy byte-parity benchmark
- [[Release History]] — releases up to Omega SREP 3.0.0
- [[FAQ and Troubleshooting]] — legacy issues
