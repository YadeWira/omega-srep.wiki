# OSREP dedup

OSREP is also the deduplication engine for a backend such as `zpaq-std`. Two
different things are called "dedup" here:

- **OSREP `-dup`**: a pre-pass over a byte stream. It splits the stream with
  content-defined chunking, removes exact duplicate chunks, and writes the
  unique chunks plus a `DUPR` meta. Decoding restores the stream.
- **zpaq**: fragment-level dedup, per file and across versions, with SHA-1
  and the `HT`/`HTIndex` table.

The models are not the same. OSREP `-dup` reconstructs one stream; zpaq keeps
random access by fragment and version. That is why OSREP is useful *in front
of* zpaq (as a chunk/dedup stage) rather than as a replacement for zpaq's
index.

## Modes

| mode | chunker | body |
|---|---|---|
| `-m1` | fixed-window CDC, 48-byte rolling hash, 8 KiB average | unique chunks, stored |
| `-m2` | order-1 CDC, 4 KiB min / ~64 KiB avg / 520 KiB max | unique chunks, stored |
| `-dup -m3..-m5` | order-1 CDC pre-pass | unique chunks, then LZ |

`-m1`/`-m2` write the `DUPR` meta. `-i` shows `original_size` (the body) and
`restored_size` (the input). `-d` restores automatically.

## Benchmarks

Same input, same final backend `zpaq-std -m1`:

**zpaq-std source, 4 snapshots, 125 MB tar**

| pipeline | final archive | time |
|---|---:|---:|
| zpaq `-m1` alone | 15.29 MB | 0.74 s |
| OSREP `-m1` (8 KiB) + zpaq `-m1` | **8.87 MB** | ~1.51 s |
| OSREP `-m2` + zpaq `-m1` | 15.30 MB | 2.06 s |
| OSREP `-dup -m5` + zpaq `-m1` | 21.94 MB | 3.43 s |

**PJA, 5 snapshots, 33.6 MB tar**

| pipeline | final archive | time |
|---|---:|---:|
| zpaq `-m1` alone | 2.82 MB | 0.50 s |
| OSREP `-m1` + zpaq `-m1` | **1.73 MB** | 0.66 s |

## Guidance

- Before zpaq, use **`-m1`**: it leaves zpaq a stream it compresses 38–42 %
  smaller on the tested corpora, at roughly 1.3–2× the total time.
- `-m2` is the same family as zpaq's own CDC, so it ties instead of winning.
- `-dup -m5` before zpaq is counterproductive: the LZ pass destroys the
  structure zpaq's dedup/compression exploits.
- The chunk average matters: `-m1` at 64 KiB gave 12.23 MB where 8 KiB gave
  8.87 MB; 4 KiB gives 8.53 MB but more meta.

## Current limit

The zpaq *integration* (a fragmenter/hash API behind zpaq's existing table)
is not implemented yet. The measurements above use the zpaq CLI as the final
backend; the fragment-level integration is a later step, to coordinate with
the zpaq-std maintainer. See `docs/zpaq-dedup-study.md` in the repository.
