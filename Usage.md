> **Legacy page — Omega SREP 3.0.0.** This page describes the previous project
> in the `main` branch. It is kept for history and is not covered by OSREP's
> MIT license. For the current project see [[Home]].

# Usage

`osrep`'s CLI is inherited almost unchanged from upstream SREP, plus the Omega-only `-dup`/`--seed`/`--chunk-*` additions. This page is a task-oriented walkthrough; run `osrep --help` (or just `osrep` with no arguments) for the exact synopsis baked into your build.

## Basic compress / decompress

```bash
osrep somefile              # compresses -> somefile.osr
osrep somefile.osr          # decompresses (auto-detected by .osr extension) -> somefile
osrep -d somefile.osr out   # explicit decompress with a chosen output name
```

If you give both an in and out filename, extension-based auto-detection is skipped and you control compress vs. decompress explicitly:

```bash
osrep -m4 backup.tar backup.osr    # explicit compress
osrep -d backup.osr backup.tar     # explicit decompress
```

`-` means stdin/stdout for either filename. With no filenames at all, and both stdin and stdout redirected, `osrep` compresses stdin→stdout (`osrep -d` decompresses stdin→stdout).

```bash
tar -cf - mydir | osrep -m4 > backup.osr
osrep -d < backup.osr | tar -xf -
```

## Choosing a method (`-mN`)

| flag | behavior | typical use |
|---|---|---|
| `-m0` | in-memory only (REP algorithm); fastest, needs a big dictionary (`-d`) sized to your redundancy window | small-to-medium inputs, simple dedup |
| `-m1` | fixed-window content-defined chunking, matches checked by VMAC | long-range dedup with light memory use |
| `-m2` | order-1 content-defined chunking, matches checked by VMAC | like `-m1`, different chunk-boundary model |
| `-m3` | matches checked by VMAC digest (~7-8% of filesize compression memory) | good default for large files |
| `-m4` | matches checked by rereading old data (~3-4% of filesize compression memory) | lower memory than `-m3`, the workhorse mode — used throughout this project's own benchmarks |
| `-m5` / `-mx` | rereading with byte-accurate matches (~7-9% of filesize compression memory) | best ratio, most expensive |

Each of `-m1`..`-m5` has three output-format variants, appended as a suffix:

- `-mN` (no suffix) — **Index-LZ**: match list saved at the end of the compressed file (the default)
- `-mNf` — **Future-LZ**: decompression dictionary holds only future matches
- `-mNo` — **I/O-LZ**: the output file itself is used as the decompression dictionary (lowest-memory decompression — `-m0o`..`-m5o` need only ~24 MB besides OS I/O buffers)

`-tN`: use N compression threads — only applies to `-m1`/`-m2`.

## Common flags

```
-l NUM               minimum LZ match length (power of 2 recommended)
-c NUM               hash chunk size (default: smallest that still finds all matches).
                     Must be 0 (default) or at least 8 -- the slice hash divides
                     by NUM/8, so 1..7 used to be a division by zero (SIGFPE in
                     the C++, a panic in the port). Refused with exit 2 since 2.0.1
-aN[/M]              match-finder accelerator (-m3/-m4/-m5; N and M as in C strtol,
                     so -a010 = -a8 since 2.3.1): N bytes of bit array
                     per chunk and scan variant M (default N, at most 16); -a0
                     turns it off. Changes the archive (honoured since 2.3.0)
-ia-, -ia+           -ia- turns off the slice filter of -m5 (and of -m4 with -c
                     well below -l); -ia+ is the default. Changes the archive
                     (honoured since 2.3.0)
-d BYTES             in-memory dictionary size (REP algorithm), e.g. -d3gb, -d4gb
-mem BYTES           RAM budget for future-LZ/index-LZ decompression (extra spills to a VM file)
                     -mem75% (default) = up to 75% of RAM; -mem600mb = literal; -mem75%-600mb = 75% minus 600mb
-d                   decompress
-i                   print info about a compressed file: osrep -i datafile.osr
--verify             check a v5 archive without decompressing it (see below)
--format=v4|v5       container to write. Default v5 since 2.0.0; v4 is what the
                     1.0.x releases read and is supported permanently. Both are
                     always readable -- this only selects what osrep *writes*
-index=FILE          write/read the per-block match lists in a separate file.
                     Needs -mNf or -mNo; refused for the default container,
                     whose decoder reads its lists from the archive itself
-delete              delete the source file after a successful (de)compress
-s BYTES             explicit filesize when compressing from stdin
-b BYTES             compression block size
-hash=NAME           checksum algorithm stored per block: vmac (default), md5, sha1, siphash, sha512
-hash-               don't store/check block checksums
-v[0..2]             verbosity level
-bar                 emit machine-parseable "PROGRESS <done> <total>" to stderr (see below)
--version / -V       print version line and exit
--help / -h / -?     print the full synopsis
```

See `-hash=sha1` caveat in [[FAQ and Troubleshooting]] if you're on a 32-bit build.

## `-dup` mode (dedup pre-pass)

Adds a content-defined-chunking dedup pass in front of the normal SREP encoder — see [[Dedup Mode Design]] for how it works internally.

```bash
osrep -dup -m4 backup.tar backup.osr
osrep -d backup.osr backup.tar        # decompression auto-detects the ODUP trailer, no -dup flag needed
```

- Incompatible with `-m0` (rejected with an error suggesting `-m1` or higher).
- Best paired with `-m3`/`-m4`/`-m5`.
- Tunables: `--chunk-avg=N`, `--chunk-min=N`, `--chunk-max=N`, `--chunk-buf=N` (defaults: 4 KiB / 1 KiB / 16 KiB / 8 MiB, matching FA).
- `--chunk-hash=fnv` (default) or `--chunk-hash=gear` — `gear` catches duplicate content that isn't aligned to the `--chunk-buf` grid, at no cost to the default path or on-disk format. See [[Archive Format]] §4.
- `--dup-paranoid` — byte-compares every dedup hit against the previously-written chunk instead of trusting the 64-bit chunk hash (one extra disk seek per hit; use for archival workloads where any silent corruption is unacceptable).

## Checking an archive (`--verify`)

Since 2.1.0, a v5 archive can be checked **without reconstructing it**:

```bash
$ osrep --verify backup.osr
backup.osr: v5 archive intact. 738 blocks, 63257 records, 6184243200 bytes of original data.
  Checked without decompressing: header, footer and meta CRC-32C, framing,
  block count, every record, and that the file ends where the footer says.
  Not checked: the stored block bytes carry no checksum, so damage inside a
  literal run needs a decompress (where the per-block digests catch it).
```

Exit 0 if sound, 4 if damaged. It validates the three CRC-32Cs, the magic
numbers and flag bits, the two block counts agreeing, every match record
against the same range rules the decoder applies, and that the file ends
exactly where the footer says. Measured: 148 of 200 single-byte flips caught,
5 of 5 truncations, trailing junk and empty files rejected.

**Read the second line of the output.** Nothing in v5 checksums the stored
block bytes, so a bit flipped inside a literal run survives `--verify` — that
is the other 52 of those 200 flips — and is only found by a full `-d`. If you
need certainty rather than a fast sanity check, decompress.

`--verify` costs one read of the *archive* while `-d` costs a full
reconstruction of the *original*, so the benefit grows with the compression
ratio:

| archive | original | `--verify` | `-d` | |
|---|---|---|---|---|
| 733 MiB, barely compressible | 982 MiB | 0.45 s | 2.40 s | 5× |
| 733 MiB, deduplicated backup | 5.75 GiB | 0.43 s | 77.31 s | **180×** |

**v1–v4 archives are refused** with exit 2, not given a false "intact": those
containers carry no checksum anywhere, so the only way to check one is to
decompress it. That is the concrete thing the v5 container buys.

## Reproducible archives

```bash
osrep --seed=12345 -m4 file.tar file.osr
```

By default each archive gets a random per-run hash seed, so compressing the same input twice produces different bytes even though both decompress correctly. `--seed=N` (uint64; since 2.3.1 read like C's `strtoull`, as in the C++: `0x` is hex and a leading `0` is octal, so `--seed=010` is 8) makes the seed deterministic — same seed + same input → byte-identical archive across runs. Useful for content-addressed storage or reproducible builds.

## Machine-parseable progress (`-bar`)

For wrapping `osrep` as a subprocess (e.g. a build/backup pipeline that needs live progress, not just a final exit code):

```bash
osrep -bar -m4 backup.tar backup.osr
```

In addition to the normal human-readable `\r...` progress display, `-bar` emits lines of the form:

```
PROGRESS <done> <total>
```

to stderr — two plain integers separated by a single space, no thousands separators, no other text on the line. Emitted roughly every 0.5s while the operation runs, plus one guaranteed final line with `done==total` so a consumer knows it finished without guessing. `done`/`total` are always the same unit as each other (input bytes while compressing, compressed-stream bytes while decompressing) — stdout stays clean the whole time (see [[FAQ and Troubleshooting]]), so a subprocess wrapper can read stderr line-by-line for progress while treating stdout as pure archive data.

This is the same flag name and line format as **ytool**'s own `-bar` (already consumed in production by zpaq-std, which embeds ytool as a subprocess) — adopted intentionally at ytool's suggestion, a follow-up to the VMAC cross-project collaboration in [[FAQ and Troubleshooting]], so a consumer that already parses ytool's `-bar` output recognizes `osrep` for free with no changes.

## Examples

```bash
# Large backup, best ratio, willing to pay memory for it
osrep -m5 -dup big-backup.tar big-backup.osr

# Big file, minimize decompression memory
osrep -m4o -mem256mb bigfile bigfile.osr
osrep -d bigfile.osr bigfile

# Pipe through a secondary compressor (see Comparison with Upstream SREP)
osrep -m4 data.tar - | zpaqfranz a data.osr.zpaq - -m3

# Reproducible archive for content-addressed storage
osrep --seed=1 -m4 file.tar file.osr
```
