# OREP

**OREP** is a one-pass **streaming** long-range dedup that goes in front of a
backend compressor (lzma, zstd...). It was written for **PArc** as an MIT
replacement for FreeArc's REP (GPL): clean-room, with its own format. It
lives in the OSREP repository with its own release line (`orep-vX.Y.Z`).

- Latest release: https://github.com/YadeWira/omega-srep/releases/tag/orep-v0.0.1 (pre-release)
- Format: [`spec/orep-format.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/orep-format.md) (version 1, draft)
- Design, API and measurements: [`docs/orep.md`](https://github.com/YadeWira/omega-srep/blob/osrep/docs/orep.md) (Spanish)
- Source: `src/orep/orep.pas` (unit, decoder, Pascal reference), `src/c/orep_core.c` (native match finder and CRC)

## Usage

```
orep [options] <in> <out>       encode
orep -d [options] <in> <out>    decode      ("-" = stdin/stdout)

  -w<size>   window (max distance), default 512m; k/m/g suffixes
  -l<n>      shortest match, >= 16, default 64 (32 for text)
  -b<size>   block size, 64k..64m, default 4m
  -a<n>      keep literals aligned to n, default 4 (1 for text)
  -s<n>      anchor density 1..64, default 4
  -D<size>   leave matches nearer than this to the backend, default 0
  -M<size>   decode: refuse streams that need more memory
  -q         quiet
```

Suggested settings by backend: `-l64 -a4` in front of a normal-mode lzma
(text: `-l32 -a1`); `-l512 -a4 -s16` in front of `lzma:max` with a dictionary
smaller than the window; `-l256` for fast presets.

## Pascal API

Zlib style, no callbacks, no global mutable state (one state per thread):
`OrepParamsDefault`, `OrepEncInit` / `OrepEncRun(..., OREP_RUN | OREP_FLUSH |
OREP_FINISH)` / `OrepEncEnd`, `OrepDecInit(MemLimit)` / `OrepDecRun` /
`OrepDecEnd`, `OrepEncodeBuf` / `OrepDecodeBuf`, and `OrepEncMemory` /
`OrepDecMemory` for a memory limiter. The release's `orep-unit-<ver>.tar.gz`
has the unit, the C source and the core object for each Linux/Windows target.

## Results (0.0.1)

Behind PArc's `-m4` lzma (`lzma:96m:normal:16:mc8:lc4`), OREP `-w96m` with
its defaults against REP `-mrep:96m`: zpaqstd-history −1.31%, versions
−0.85%, silesia −0.80%, enwik8 −0.25%, pja −0.13%, game assets −0.05%,
tilin −0.03%. Behind `lzma:64m:max` against REP 512m, `-l512 -a4 -s16` wins
or ties. One thread for now; REP is faster in wall time on several cores.

## Release history

- **orep-v0.0.1 — 2026-11-17.** First release: streaming encoder and bounded
  decoder, format v1 (draft), literal alignment for the backend, binaries for
  Linux x86_64/x86/arm64, Windows x64/x86 and macOS arm64, and the Pascal unit
  package. Validated on Windows 10 (x64/x86).
