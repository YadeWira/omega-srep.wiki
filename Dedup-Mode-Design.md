> **Legacy page — Omega SREP 3.0.0.** This page describes the previous project
> in the `main` branch. It is kept for history and is not covered by OSREP's
> MIT license. For the current project see [[Home]].

# `-dup` mode design (F5.1)

`-dup` is Omega SREP's content-defined-chunking deduplication pre-pass, inspired by FA 0.11 (FreeArc'Next). Full source of truth: `docs/dup-mode-design.md` in the repo.

## Why

1. **Memory savings.** FA 0.11 `-m4 -dup` vs `-m4` on a 4.7 GB corpus dropped decompression RAM from 735 MB to 179 MB (~75%) for ~4% archive bloat. SREP's Future-LZ keeps all upcoming matches in RAM until consumed; pulling long-range duplicates into a static dedup map up front means Future-LZ no longer tracks them.
2. Captures the spirit of an unpublished SREP "data reordering" variant Bulat Ziganshin referenced but never released (see `docs/research-notes.md`) — this is Omega's own take on it.

## Pipeline (encoder)

```
input bytes
  -> [1. Buffer split]             fixed-size buffers (default = bufsize, same as -b)
  -> [2. Content-defined chunking] same algorithm as -m1 (rolling hash) or -m2 (order-1)
  -> [3. VMAC hash per chunk]      runtime-only, NOT stored in archive
  -> [4. Hash table lookup]        first occurrence wins; later duplicates become refs
  -> [5. Recombine into buffers]   concatenate unique chunks; emit ref-list as side data
  -> [6. SREP compress (-mN)]      existing pipeline (REP / Future-LZ / Index-LZ)
  -> output: [SREP header][SREP body][dup map footer][SREP footer]
```

## Pipeline (decoder)

```
[SREP body] -> existing SREP decompression -> unique-chunk stream
[dup map footer] -> reconstruct original by inlining each ref's bytes -> output
```

The decoder reads the dup map first (footer pointed at by a header field), then streams unique-chunk bytes while expanding refs as they appear. See [[Archive Format]] for exact field layouts.

## Key design decisions

1. **Chunk parameters**: match FA's defaults — average 4 KiB, min 1 KiB. Override with `--chunk-avg=BYTES`, `--chunk-min=BYTES`.
2. **Hash for dedup**: VMAC (matches FA, fastest available). Not stored in the archive — the chunk table references by index, not by hash.
3. **Interaction with `-m0..-m5`**: mirrors FA's behavior. `-dup` + `-m0` is rejected (suggest `-dup -m1` or higher); `-m1`/`-m2` work but print a warning (two CDC passes stacked); `-m3`/`-m4`/`-m5` are the recommended pairing.
4. **Threading**: the dedup pass is embarrassingly parallel per buffer — reuses the existing `-tN` flag. Hash-table insertion serializes; lookup-before-insert parallelizes.
5. **Memory budget**: the dedup hash table sizes with unique-chunk count, not input size (~24 bytes/unique chunk). Bounded by `--dup-memory=BYTES` (default 512 MB) — refuses rather than thrashing if exceeded.
6. **Self-referential safety**: a chunk's ref must point only to an earlier chunk in the same archive (format guarantees this via varint index < current index); the decoder validates and errors on malformed refs.

## Real-world results (from `docs/dup-bench.md`)

On a 128 MiB corpus of repeated 32 MiB blocks, end-to-end peak decompress RSS drops ≈66% (54 MiB → 18 MiB) for 0.3% archive bloat.

## `--dup-paranoid`

The streaming encoder normally trusts the 64-bit chunk hash to identify duplicates (collision rate ~1e-7 per million chunks — accepted by design). For archival workloads where silent corruption is unacceptable, `--dup-paranoid` opens the body file r+w and byte-compares each candidate dedup hit against the previously-written unique chunk via `fseek`+`fread`. Cost: one disk seek per dedup hit; RAM overhead negligible (~12 bytes/unique chunk).

## Decoder robustness

Auto-detects the ODUP trailer and validates the meta blob's `DUPR` magic — combined misidentification probability ~1/2^64 for a non-dup archive. `tests/dup_corruption_fuzz.sh` exercises 27 deliberate-corruption variants (magic flips, truncations, out-of-range size fields, mid-meta byte-flips) — every variant must error cleanly (no crash, no silent wrong output) before each release.

## Risks (accepted)

- **Format break**: v5-with-`-dup`-flags is incompatible with a v4 decoder — acceptable pre-1.0, and we're already incompatible with upstream `.srep`.
- **CDC tail**: near-random input barely deduplicates but still pays hash-table overhead — mitigated by printing the dedup ratio and warning if it's <1%.
- **Hash collisions**: VMAC is 64-bit; for 1M chunks, birthday probability of a collision is ~3e-8 — acceptable for content-defined dedup (not a cryptographic integrity guarantee; users wanting that can layer CRC via the existing SREP layer).
