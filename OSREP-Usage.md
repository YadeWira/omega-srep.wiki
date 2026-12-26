# OSREP usage

`osrep` is the CLI of the OSREP preprocessor. It writes a `.osr` stream; it does
not add an entropy coder. The final compression is a backend such as
`zpaq-std`.

## Basic operations

```sh
osrep input.file input.osr         # preprocess (-m6, format v7)
osrep -d input.osr input.file      # restore
osrep --verify input.osr           # CRCs + per-block digest, no restore
osrep -i input.osr                 # blocks, sizes, hash ids
osrep --version
```

A named input must be a file: for a pipe use stdin (`command | osrep - out.osr`).
`-` is stdin as input and stdout as output. If the input is `-` and no output
is given, the output is stdout too.

```sh
cat input.file | osrep - - > input.osr
cat input.osr | osrep -d - - > input.file
cat input.osr | osrep --verify -
cat input.osr | osrep -i -
```

## Methods

| flag | what it does | body |
|---|---|---|
| `-m6` | **default**: long range, one global index over the whole input (format v7) | match table + literals |
| `-m7` | as `-m6`, and repeats with changes inside (format v8) | match table + patches + literals |
| `-m0` | stored v6 stream | literals only, no LZ, no dedup |
| `-m1` | fixed-window CDC dedup (48-byte rolling hash, 8 KiB average) | unique chunks, stored |
| `-m2` | order-1 CDC dedup (4 KiB min, ~64 KiB average, 520 KiB max) | unique chunks, stored |
| `-m3` | greedy hash-chain LZ | LZ match/literal stream |
| `-m4` | `-m3` plus one-byte lazy matching | LZ match/literal stream |
| `-m5` | `-m4` with twice the `-a` chain depth (cap 256) | LZ match/literal stream |

`-m1`/`-m2` write the `DUPR` meta (exact duplicate chunks removed) and store
the unique body. `-m3`..`-m5` write the LZ stream. The v6 match stream is
free, so the LZ methods share the format and change only the parse.

`-m0` with `-dup` becomes dedup + store. `-dup` without `-m` uses `-m3`;
`-m6` and `-m7` do not combine with `-dup`.

## `-m7`

`-m7` is `-m6` plus repeats with changes inside, such as several versions of a
program. Put xz or zstd behind it and compare the final size: the `.osr` alone
may be larger than that of `-m6`. Defaults: `-l128`, blocks of 32 MiB. `-l64`
finds a little more and costs more time and memory.

Blocks (`-b`) have 256 MiB at most.

`--max-distance=N` (also with `-m6`, since 1.3.1) takes no repeat from more than
N MB back: less memory to decode to a pipe, and a larger archive.

Its format, v8, is frozen since 1.3.0. The `-m7` archives of 1.1.x were a draft:
only 1.1.x and 1.2.0 read them.

## `-m6` (long range)

`-m6` indexes the input every `-l/2` bytes and finds repeats at any
distance, not only inside 8 MiB blocks. It writes format v7. Its defaults
are for a backend behind it:

```sh
osrep big.tar big.osr                      # -l512 --align=16: xz, zstd, zpaq -m5
osrep --for=zpaq big.tar big.osr           # zpaq -m1 (plain LZ77 backend)
osrep --for=xz big.tar big.osr             # xz -9, several versions of large programs
osrep --for=xz --window=256mb big.tar big.osr   # an xz with a 256 MiB dictionary
osrep -l32 --align=1 big.tar big.osr       # no backend
```

- `-lN`: minimum match length (default 512 with `-m6`).
- `--align=N`: match lengths are multiples of N (default 16), so the bytes
  after a removed match keep their position modulo 16, which xz/LZMA and
  zpaq `-m5` model.
- `-cN`: index stride (default `-l/2`).

The encoder reads the input by position, so it must be re-readable; stdin
larger than 32 MiB goes to a temporary file first. Peak memory at `-l512` is
18–145 MB on the scoreboard corpora (0.1.0, 8 threads); with `-l32` the
index takes up to ~1 GB per GB of input. The decoder keeps only the pages
that later matches still copy from: 12–62 MB at `-l512`, 25–70 MB at
`-l32 --align=1` on the scoreboard corpora.

## Decode memory

`-d` decodes block by block when every match stays inside its block, which is
what OSREP writes. On the 64 MiB benchmark that is ~42 MB of RSS and 1.1 s,
instead of 210 MB. Archives with cross-block matches use a windowed Future-LZ
streaming decoder (5 MB on a synthetic 64 MiB chain).

`-dup` archives restore from the decoded body: unique chunks are referenced by
offset, and a body above 32 MiB goes to a temporary file. That is ~42 MB on
the same benchmark instead of 3.2 GB; the temporary file is deleted when the
restore finishes.

## Memory budget

`-memN` caps the encoder memory. A bare number is megabytes (`-mem128`);
`kb`/`mb`/`gb` suffixes work too (`-mem192mb`). The encoder lowers the block
size to the largest power of two that fits and, if needed, the worker count.

```sh
osrep -m5 -mem128 big.tar big.osr   # ~82 MB RSS, +1.4% ratio
osrep -m5 -mem192 big.tar big.osr   # ~160 MB, +0.7% ratio
```

The block is sized for the automatic maximum of 8 workers, so `-t` still does
not change the archive. `-mem` models the LZ tables of `-m3`..`-m5`;
`-m0`..`-m2` store the body, and `-dup`/stdin buffer the whole input, which
`-mem` does not bound. A budget too small for one 64 KiB block is a command
line error.

## `-dup`

`-dup` is a pre-pass: it deduplicates chunks before the selected method.

```sh
osrep -dup -m5 backup.tar backup.osr
osrep -d backup.osr backup.tar       # no -dup flag needed
```

It uses order-1 CDC and writes `DUPR` inside the archive. `-d` restores it
automatically, and `-i` prints both `original_size` (the deduplicated body)
and `restored_size` (the input).

For a zpaq backend, use **`-m1`**, not `-dup -m5`: the fixed-window chunks
give zpaq a better stream (see [[OSREP Dedup]]).

## Options

```
-bN        block size, N MB (or kb/mb/gb, bytes with b; default 8 MiB, at least 4 KiB)
-lN        minimum match length (default 512 with -m6, 4 with -m0..-m5)
--align=N  -m6: match lengths are multiples of N (default 16)
-cN        hash insertion stride (default 1)
-aN[/M]    hash chain depth (default 16; M is accepted and ignored)
-tN        encoder threads: 0 = auto (up to 8), 1..64
-memN      memory budget: N MB, or use kb/mb/gb
-hash-     no per-block digest
--seed=N   deterministic VHASH seed (0 = CLI default)
--temp=DIR stdin over 32 MiB goes to a temporary file in DIR
--recompress  compress an input that already is an OSREP archive
-v, -v1    a summary line at the end (stderr); -v2 also the progress
-delete    delete the input after success (an encode is checked first)
-MN        with -d: refuse an archive needing more than N MB to decode
-dup       dedup pre-pass
-d         decompress
--verify   verify without restoring
-i         info
```

`--align=`, `--seed=` and `--temp=` may also be written with one dash
(`-align=4`), as in srep, and srep's `-m3f`/`-m3o` (= `-m3`) and `-mx`
(= `-m5`) are accepted. An input that changes while it is compressed is an
error (3); Ctrl+C deletes the partial output. The output may not be the input file itself (or,
for `-d`, the archive): that is refused with exit code 2.

`-tN` does not change the archive: blocks are encoded independently and
written in order, so the `.osr` is byte-identical for every thread count.

`-cN` is the hash-chain insertion stride. It is **not** the same parameter as
SREP/Omega's `-c`, which is `L`, the dictionary chunk length; equal numeric
values are not a like-for-like comparison.

The historical options that are not implemented are rejected, not silently
ignored.

## Exit codes

- `0` success.
- `2` command line error.
- `3` input/output error.
- `4` bad data (damaged archive, failed `--verify`).
- `6` the output would exceed the allowed maximum.

## Integrity

v6 and v7 have a CRC-32C per header/footer/block (v7 also over its match
table) and a VHASH-128 digest per block
(unless `-hash-`). `--verify` checks the container and the meta without
restoring; `-d` also verifies the block digest over the reconstructed output.
