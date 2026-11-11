# OSREP usage

`osrep` is the CLI of the v6 preprocessor. It writes a `.osr` stream; it does
not add an entropy coder. The final compression is a backend such as
`zpaq-std`.

## Basic operations

```sh
osrep -m5 input.file input.osr     # preprocess
osrep -d input.osr input.file      # restore
osrep --verify input.osr           # CRCs + per-block digest, no restore
osrep -i input.osr                 # blocks, sizes, hash ids
osrep --version
```

`-` is stdin as input and stdout as output. If the input is `-` and no output
is given, the output is stdout too.

```sh
cat input.file | osrep -m3 - - > input.osr
cat input.osr | osrep -d - - > input.file
cat input.osr | osrep --verify -
cat input.osr | osrep -i -
```

## Methods

| flag | what it does | body |
|---|---|---|
| `-m0` | stored v6 stream | literals only, no LZ, no dedup |
| `-m1` | fixed-window CDC dedup (48-byte rolling hash, 8 KiB average) | unique chunks, stored |
| `-m2` | order-1 CDC dedup (4 KiB min, ~64 KiB average, 520 KiB max) | unique chunks, stored |
| `-m3` | greedy hash-chain LZ | LZ match/literal stream |
| `-m4` | `-m3` plus one-byte lazy matching | LZ match/literal stream |
| `-m5` | `-m4` with twice the `-a` chain depth (cap 256) | LZ match/literal stream |

`-m1`/`-m2` write the `DUPR` meta (exact duplicate chunks removed) and store
the unique body. `-m3`..`-m5` write the LZ stream. The v6 match stream is
free, so the LZ methods share the format and change only the parse.

`-m0` with `-dup` becomes dedup + store.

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
-bN        block size (default 8 MiB)
-lN        minimum match length (default 4)
-cN        hash insertion stride (default 1)
-aN[/M]    hash chain depth (default 16; M is accepted and ignored)
-tN        encoder threads: 0 = auto (up to 8), 1..64
-memN      memory budget: N MB, or use kb/mb/gb
-hash-     no per-block digest
--seed=N   deterministic VHASH seed (0 = CLI default)
-dup       dedup pre-pass
-d         decompress
--verify   verify without restoring
-i         info
```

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

## Integrity

v6 has a CRC-32C per header/footer/block and a VHASH-128 digest per block
(unless `-hash-`). `--verify` checks the container and the meta without
restoring; `-d` also verifies the block digest over the reconstructed output.
