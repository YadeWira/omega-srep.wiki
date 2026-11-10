> **Legacy page — Omega SREP 3.0.0.** This page describes the previous project
> in the `main` branch. It is kept for history and is not covered by OSREP's
> MIT license. For the current project see [[Home]].

# Omega SREP vs upstream SREP — empirical comparison

Full source of truth: `docs/upstream-comparison.md` in the repo. Records a side-by-side comparison of upstream SREP 3.92 beta and Omega SREP 1.0a-beta.2 on a real workload, performed by an independent user on Windows, to confirm the fork's identity rebase didn't introduce algorithmic regressions.

## Test setup

- Input: `data.tar`, 1,876,746,240 bytes (1.79 GiB) — a real tarball
- Method: `-m5f -a0` (Future-LZ, exhaustive match search, acceleration disabled)
- Hash: VMAC (default for both binaries)

## Compression

| metric | SREP 3.92 | Omega 1.0a-beta.2 | delta |
|---|--:|--:|--:|
| compsize (bytes) | 1,052,227,610 | 1,052,227,610 | **byte-identical** |
| compress ratio | 56.07% | 56.07% | identical |
| compress wall-clock (s) | 12.587 | 11.736 | -6.8% |
| compress CPU throughput | 142 MB/s | 151 MB/s | +6.3% |
| compress peak RSS | 168 MB | 136 MB | -19.0% |
| parallelism (cpu/real) | 100% | 101% | identical |

The compsize match is the headline: **the two binaries produce a body of exactly the same number of bytes**, confirming match-search and Future-LZ output are unchanged from upstream. What differs in the raw archive bytes is all header/hash-state/random-seed material (magic `SREP`→`OSRP`, per-archive random hash seed, per-block VMAC digests) — for this input, ~3.6 KiB total, not in the compressed match stream.

## Decompression

| metric | SREP 3.92 | Omega 1.0a-beta.2 | delta |
|---|--:|--:|--:|
| decompress wall-clock (s) | 1.082 | 1.124 | +3.9% |
| decompress CPU throughput | 4582 MB/s | 4406 MB/s | -3.8% |
| decompress real throughput | 1655 MB/s | 1592 MB/s | -3.8% |

~4% slower decompress on this run — within toolchain/OS-noise range, not statistically meaningful from a single sample.

## Downstream pipeline parity (zpaqfranz)

Both `.osr` and `.srep` archives passed through zpaqfranz as a secondary entropy coder:

| zpaq method | osr.zpaq | srep.zpaq | delta | delta % |
|---|--:|--:|--:|--:|
| `-m1` (fast) | 836,805,556 | 836,807,366 | 1,810 B | 0.00022% |
| `-m3` (high) | 773,584,622 | 773,584,661 | 39 B | 0.000005% |

At `-m3` the difference shrinks to 39 bytes — well below the ~3.6 KiB of incompressible random material; zpaq's stronger model gets closer to the entropy floor, and the residual is tie-breaking noise in the arithmetic coder. zpaq processes both archives at the same speed. **Any pipeline combining SREP with a secondary compressor (lzma, zpaq, brotli, etc.) works identically with Omega** — switching `srep`→`osrep` is a drop-in swap, modulo the per-run random hash seed.

## What the comparison doesn't cover

- Compression on artificially-redundant inputs (see `docs/dup-bench.md` for that angle instead).
- `-dup` mode comparison — no direct upstream-SREP equivalent; FA 0.11's `-dup` is the closest peer.
- Long-horizon stability over time — this is a single-run snapshot. The calendar soak window (F6.2) was dropped as a v1.0 stable gate in favor of `tests/local_hardening.sh` (F6.11: ASAN+UBSAN, libFuzzer, Windows cross-build check on demand).

## Conclusion

On this real 1.79 GiB workload: compress output byte-identical in size, compress speed essentially equivalent (Omega slightly faster, newer toolchain), compress RAM 19% lower on Omega, decompress within 4% (noise), downstream zpaq output within 0.000005% at `-m3`.

**Omega SREP preserves upstream's compression behavior end-to-end.** The algorithmic core is intact; the additions ([[`-dup` mode|Dedup Mode Design]], ThreadsWin32 port, Windows build, sanitizer-clean code paths) are layered on top without disturbing what already worked.
