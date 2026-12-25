# OREP

**OREP** is a one-pass **streaming** long-range dedup that goes in front of a
backend compressor (lzma, zstd...). It was written for **PArc** as an MIT
replacement for FreeArc's REP (GPL): clean-room, with its own format. It
lives in the OSREP repository with its own release line (`orep-vX.Y.Z`).

- Latest release: https://github.com/YadeWira/omega-srep/releases/tag/orep-v0.0.15 (pre-release)
- Format: [`spec/orep-format.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/orep-format.md) (version 4, **frozen on 2026-11-21**; pinned by `tests/fixtures/orep4/`)
- Design, API and measurements: [`docs/orep.md`](https://github.com/YadeWira/omega-srep/blob/osrep/docs/orep.md) (Spanish)
- Source: `src/orep/orep.pas` (unit, decoder, Pascal reference), `src/c/orep_core.c` (native match finder and CRC)

## Usage

```
orep [options] <in> <out>       encode
orep -d [options] <in> <out>    decode      ("-" = stdin/stdout)
orep --verify [-M<size>] <in>   decode and check, writing nothing
orep -i <in>                    the stream's settings

  -w<size>   window (max distance), default 512m; k/m/g suffixes
  -l<n>      shortest match, >= 16, default 64 (32 for text)
  -b<size>   block size, a power of two 64k..64m, default 4m
  -a<n>      keep literals aligned to n (at most -l); default 0 = per block (1 text, 4 binary)
  -s<n>      anchor density 1..64, default 4, and 8 from -l512
  -D<size>   leave matches nearer than this to the backend, default 0
  -c<n>      candidates per anchor 1..4, default 4 (1: fastest)
  -r<n>      leave matches over a run of one byte shorter than n to the backend, default 0
  -t<n>      encoder threads, default 4 (fewer with fewer CPUs); the output is the same with any n
  -y<us>     with -t: how long an idle thread spins before it sleeps, default 2000
  -M<size>   decode: refuse streams that need more memory
  --recompress  encode an input that already is an OREP stream
  -v, -v1    the summary line (default); -v2 also the progress
  -q, -v0    quiet
```

Suggested settings by backend: `-l64 -a4` in front of a normal-mode lzma
(text: `-l32 -a1`); `-l512 -a4 -s16` in front of `lzma:max` with a dictionary
smaller than the window; `-l256 -c2 -r512` (or `-l256 -r512`) in front of
a fast LZ such as tor, as in PArc's `-m1`/`-m2`.

## Pascal API

Zlib style, no callbacks, no global mutable state (one state per thread):
`OrepParamsDefault`, `OrepEncInit` / `OrepEncRun(..., OREP_RUN | OREP_FLUSH |
OREP_FINISH)` / `OrepEncEnd`, `OrepDecInit(MemLimit)` / `OrepDecRun` /
`OrepDecEnd`, `OrepEncodeBuf` / `OrepDecodeBuf`, and `OrepEncMemory` /
`OrepDecMemory` for a memory limiter. `P.Threads` (0/1 = the caller's thread
only) adds a coordinator and workers; the encoder state must not move while
they run, and on Unix the program needs `cthreads`. `P.OnWorkerBusy` /
`P.OnWorkerIdle` (with `P.HookCtx`) let a program with a global thread
budget take and give back a token per OREP thread;
`P.OnCallerWaitBegin` / `End` let the caller's thread give its token back
while it waits for the search, `P.OnWorkerTryBusy` (non-blocking) makes OREP
never wait for a token (with a full budget it works like one thread), and
`P.SpinUs` sets how long idle threads spin (0.0.6). The decoder can hand
out its checked output without a copy (`OrepDecPeek` / `OrepDecSkip`) and
keep its memory between streams (`OrepDecReset`) (0.0.7). The encoder can
read straight into its window (`OrepEncRoom` / `OrepEncFilled`) and, with
`P.DirectOut`, hand out long literal runs without a copy (`OrepEncPeek` /
`OrepEncSkip`) (0.0.15). If the caller holds a
token and the budget can run out, set the caller hooks or `OnWorkerTryBusy`.
The release's `orep-unit-<ver>.tar.gz`
has the unit, the C source and the core object for each Linux/Windows target.

## Results (0.0.1)

Behind PArc's `-m4` lzma (`lzma:96m:normal:16:mc8:lc4`), OREP `-w96m` with
its defaults against REP `-mrep:96m`: zpaqstd-history −1.31%, versions
−0.85%, silesia −0.80%, enwik8 −0.25%, pja −0.13%, game assets −0.05%,
tilin −0.03%. Behind `lzma:64m:max` against REP 512m, `-l512 -a4 -s16` wins
or ties.

With 4 threads (0.0.2) OREP is faster than REP in wall time on PArc's
corpus: tilin_512m `-l512` 0.57 s vs 0.77–0.81 s, `-l256` 0.70 s vs 0.73 s
(`rep:96m:256:c256`); whole TILIN.tar `-l512` 2.33 s vs 2.54 s. After the
`-m4` lzma, TILIN.tar is −0.26% (`-l512`) to −0.50% (`-l64`) against REP.

## Release history

- **orep-v0.0.15 — 2026-12-25.** Faster: 7.2 s over three test sets and four
  `-l` values, against 9.6 s for 0.0.14 and 9.4 s for REP (REP is still
  faster on very repetitive data at `-l32`). 4 threads by default. Twice the
  anchors from `-l512`, and 265 MB instead of 314 at `-l32 -w96m`. Fixes: a
  read error on the input was taken for its end (a valid stream without the
  rest, exit 0); 32-bit programs with a table of 4 GiB or more. Same format;
  the streams change at `-l512` and above and at `-l32` and below.
- **orep-v0.0.14 — 2026-12-21.** Fix: on Linux the program ran one encoder
  thread by default (0.0.13 announced two). Streams unchanged.
- **orep-v0.0.13 — 2026-12-11.** CLI only, streams unchanged: the output
  is deleted after any failure and on Ctrl+C/SIGTERM/SIGHUP (Windows console
  events); output = input refused (exit 2); an OREP stream as encode input
  refused without `--recompress`; `-i`, `--verify`, `-v2`; `-t` defaults to
  2; a bad command line says what is wrong before the help.
- **orep-v0.0.12 — 2026-12-02.** CLI only: `-h`, `-?` and `--help` print
  the help to stdout and exit with 0 (they printed it to stderr with exit
  code 2, like a bad command line); `--version` is new. Bad command lines
  still print the help to stderr with 2. Format, unit and core unchanged.
- **orep-v0.0.11 — 2026-11-25.** CLI only (issue #2): FreeArc 0.67 starts
  `<stdin> <stdout>` external compressors on Windows with an invalid stderr,
  and the CLI's summary line on stderr raised a runtime error after a good
  encode or decode, so FreeArc reported "general (de)compression error".
  A failed write to stderr is now ignored. Format, unit and core unchanged;
  with 0.0.10, `-q` avoids it. Checked with FreeArc 0.67.1 on Windows 10
  (x64 and x86).
- **Format 4 frozen — 2026-11-21.** No code change (still 0.0.10). Before
  the freeze, PArc's build (0.0.10 vendored unchanged) was cross-tested:
  42 orep-only archives (3 inputs, 7 parameter sets, 1 and 4 threads); every
  stream decodes with the native and reference builds and the spec oracle,
  and is byte-identical to the CLI's. `tests/orep.sh` now decodes 11 pinned
  format 4 streams, one with every varint overlong.
- **orep-v0.0.10 — 2026-11-20.** Stream format 4: a flags varint in the
  header (0 for now; an unknown flag is rejected as an unsupported
  version). Version 3 streams are no longer read. Same matches and literals
  as 0.0.9. The spec now fixes the varint limits, the order of the header
  checks and what follows the end. Tested before the freeze:
  - over 4 GiB, past 2^33, on x86_64 and i386;
  - powerpc64 big-endian under qemu;
  - about 11 million streaming/API edge checks;
  - over 80,000 CRC-valid structural fuzz cases against a decoder written
    only from the spec.

  Fixes:
  - a heap overflow in `OrepDecReset` after a rejected header;
  - the C core on big-endian;
  - 32-bit buffer doubling past 2 GiB;
  - the block alignment and varint limits;
  - windows under 16 bytes.
- **orep-v0.0.9 — 2026-11-20.** A faster single thread with the same bytes:
  a bitmask anchor pass (x86_64), a fast path in the probe, and select
  walks only the anchors listed by the probe. CPU on tilin_512m `-w96m`:
  `-l256 -c1` 1.17 → 0.94 s, `-l512` 1.02 → 0.81 s. More matches: forced
  anchors try the period of their gram (runs and short periods); new
  `P.RunKeep` / `-r` leaves short single-byte runs to a fast backend.
  The anchor table is sized exactly (not to a power of two). In PArc's
  matrix (198 cases) only 13 are larger than REP's, all under 0.05%, and
  every level's total is smaller; TILIN.tar `-m1` with 4 threads now ties
  REP in time (5.71 s) with less CPU. Same format version (3); the bytes
  change.
- **orep-v0.0.8 — 2026-11-19.** The select stage verifies only the anchors
  it looks at; anchors inside a match already chosen (most of them in
  redundant data) are never verified. With one thread (also what runs
  inline when the thread budget is full), on TILIN.tar: `-l256 -c1`
  5.15 → 4.21 s, `-l256` 5.80 → 4.44 s, `-l64` 16.8 → 8.9 s; with 4
  threads, 9–19% less CPU. Same format and bytes as 0.0.7.
- **orep-v0.0.7 — 2026-11-18.** The encoder's search is a pipeline of
  segments without barriers (the probe on the thread driving the search):
  with 4 threads, 25–32% less wall time and 24–30% less CPU
  (`-l256 -c1`: 0.86 → 0.64 s). CRC-32C runs 3 streams at once.
  `OrepDecPeek`/`OrepDecSkip` and `OrepDecReset` (decoding in memory:
  −40% with both). Same format and bytes as 0.0.6.
- **orep-v0.0.6 — 2026-11-18.** For a full thread budget (PArc):
  `SpinUs` (CLI `-y`), caller wait hooks, non-blocking `OnWorkerTryBusy`;
  with 4 encoders sharing 4 tokens, 4 threads now take the same time as
  inline (2.3× slower with 0.0.5's spin), and use free tokens if any.
  Fix: `OrepEncEnd` waits for a search in flight before freeing. Same
  format and bytes as 0.0.5.
- **orep-v0.0.5 — 2026-11-18.** Thread budget hooks (`OnWorkerBusy`,
  `OnWorkerIdle`), asked by PArc; the unit package includes the docs. Same
  format (version 3) and bytes as 0.0.4.
- **orep-v0.0.4 — 2026-11-18.** After an audit against REP
  (`docs/orep-audit-2026-11-18.md`): the ring in slots (half the memory with
  big windows; the decoder now matches REP in memory and beats it in time),
  a compact stream header (format version 3). Same matches as 0.0.3.
- **orep-v0.0.3 — 2026-11-18.** Up to four candidates per anchor (`-c`),
  alignment chosen per block (`-a0`, format version 2), `OrepEncReset`, an
  API test. Behind PArc's `-m4` lzma, the defaults beat REP by −0.08% to
  −2.12% on seven corpora, `-l32` by up to −3.16%.
- **orep-v0.0.2 — 2026-11-17.** Encoder threads (`P.Threads`, `-t`), the
  same stream with any number; faster single thread; validated on Windows 10
  (x64/x86) with 1 and 4 threads.
- **orep-v0.0.1 — 2026-11-17.** First release: streaming encoder and bounded
  decoder, format v1 (draft), literal alignment for the backend, binaries for
  Linux x86_64/x86/arm64, Windows x64/x86 and macOS arm64, and the Pascal unit
  package. Validated on Windows 10 (x64/x86).
