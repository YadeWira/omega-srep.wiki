# The `.osr` archive format

Full source of truth: `docs/format-spec.md` in the repo. This page is the wiki-adapted summary.

All multi-byte integer fields are **little-endian**. Omega SREP is x86_64/i686-only (see [[32-bit Support]]); portability work for big-endian targets is out of scope.

## 1. Standard `.osr` archive (no `-dup`)

```
+-----------------+
| archive header  |  16 bytes
+-----------------+
| hash seed       |  variable; size declared in header
+-----------------+
| block 1..N      |
+-----------------+
| footer          |  20 bytes
+-----------------+
```

### Archive header (16 bytes = 4 × uint32 LE)

| offset | size | field | value(s) |
|--:|--:|---|---|
| 0 | 4 | filesize_low | low 32 bits of original filesize |
| 4 | 4 | magic | `0x5052534F` (`"OSRP"` LE) |
| 8 | 4 | format_version_packed | low 16: format version 1–4; high 16: hash_seed_size in bytes |
| 12 | 4 | filesize_high | high 32 bits of original filesize |

`format_version`: `1` = round-matches/in-memory REP (`-m0`), `2` = content-defined chunking (`-m1`/`-m2`), `3` = Future-LZ (`-mNf`), `4` = Index-LZ (default for `-m3`/`-m4`/`-m5`).

### Hash seed (variable)

Per-archive random material (e.g. VMAC = 16 bytes, SHA-1 = 0 bytes) seeding the hash so digests match between encoder and decoder.

### Block (variable)

```
+--------------------+----------------------+----------------------+
| origsize  (uint32) | compsize  (uint32)   | statsize  (uint32)   |
+--------------------+----------------------+----------------------+
| hash digest (hash_size bytes, per -hash=)                        |
+--------------------------------------------------------------------+
| compressed body (compsize bytes)                                  |
+--------------------------------------------------------------------+
| stat block (statsize bytes; encoded LZ matches)                   |
+--------------------------------------------------------------------+
```

A block with `origsize = 0` is the end-of-archive marker.

### Footer (20 bytes = 5 × uint32 LE)

| offset | size | field | value(s) |
|--:|--:|---|---|
| 0 | 4 | compsize_low | low 32 bits of total compressed size |
| 4 | 4 | compsize_high | high 32 bits of total compressed size |
| 8 | 4 | stat_size_total | total stat-block bytes across blocks |
| 12 | 4 | footer_version | `1` |
| 16 | 4 | footer_magic | `~0x5052534F` = `0xAFADACB0` |

Decompressor seeks to EOF−20, validates `footer_magic`, then walks back to find the block stream start.

## 2. `-dup` archive (with ODUP trailer)

When compressed with `osrep -dup ...`, the standard archive above is followed by:

```
+-----------------------------------+
| standard .osr archive (Section 1) |  compresses the unique-chunk
|                                    |  body, NOT the original input
+-----------------------------------+
| meta blob (.dupref)               |  meta_size bytes
+-----------------------------------+
| meta_size (uint64 LE)             |  8 bytes
+-----------------------------------+
| ODUP magic                        |  4 bytes ("ODUP" ASCII)
+-----------------------------------+
```

Decoder algorithm: if the last 4 bytes ≠ `"ODUP"`, treat as standard `.osr`. Otherwise read `meta_size` at filesize−12, validate `meta[0..3] == "DUPR"` (accidental misidentification probability ≈1/2^64), read the meta blob, decompress the remaining standard `.osr` body, then run the dedup post-pass.

## 3. `.dupref` meta blob

### Header (24 bytes)

| offset | size | field | value(s) |
|--:|--:|---|---|
| 0 | 4 | magic | `0x52505544` (`"DUPR"` LE) |
| 4 | 4 | version | `1` |
| 8 | 8 | chunk_count | uint64 LE — total chunks in input |
| 16 | 8 | unique_count | uint64 LE — distinct unique chunks |

### Chunk table (variable)

`chunk_count` records, in input order — 1-byte tag (0=unique, 1=ref), then:
- tag 0 (unique): uint32 LE byte length of the chunk
- tag 1 (ref): LEB128 unsigned varint index into the unique list (must be < unique_count)

Refs exceeding 64 bits or pointing past `unique_count` MUST be rejected as corrupt.

### Reconstruction

The unique-chunk body lives in the standard `.osr` archive preceding the meta blob — the simple concatenation of unique chunks in first-appearance order:

```
out_pos = 0
unique_offsets = []
for record in chunk_table:
    if record.tag == 0:                 # unique
        copy body[...] to out; record (out_pos, length); out_pos += length
    else:                                # ref
        offset, length = unique_offsets[record.ref_index]
        copy out[offset..offset+length] to out; out_pos += length
```

`dedup::decode_streaming` (`Compression/SREP/dedup.cpp`) streams unique chunks to the output sequentially and `fseek`s back into the output on each ref to copy previously-written bytes forward — peak RAM is independent of input size. See [[Dedup Mode Design]] for the full pipeline.

## 4. CDC parameters (informational, encoder-side only)

| parameter | default | meaning |
|---|--:|---|
| chunk-avg | 4 KiB | rolling-hash threshold; ≈ average chunk size |
| chunk-min | 1 KiB | minimum chunk size before boundary checks fire |
| chunk-max | 16 KiB | maximum chunk size before forced cut |
| chunk-buf | 8 MiB | buffer-bounded CDC: rolling hash resets each buffer |

Default rolling hash is FNV-style: `h = h * 0x100000001B3 + byte` (uint64 wrap), boundary when `(h & (avg-1)) == 0`. An opt-in `--chunk-hash=gear` (FastCDC-style, implicit content window) catches duplicates the default FNV hash can miss when they aren't aligned to the chunk-buf grid — no cost to the default path or on-disk format.

## 5. Compatibility

- `.osr` is **not compatible** with upstream `.srep` — magic bytes intentionally changed to enforce the no-retro-compat decision.
- ODUP trailer is detected by sniffing the last 4 bytes; old-style consumers reading an ODUP archive fail with a clean format-violation error, never silent misinterpretation.
- `format_version` 5 is **reserved** (per the original dup-mode design doc for an inline-header variant) but unused — the shipped implementation uses the trailer instead. Decoders should reject it.

## 6. Reproducibility

`hash_seed_size` bytes are per-archive random material, so two compressions of the same input produce different `.osr` bytes — round-trip is deterministic, the archive is not. `--seed=N` for byte-stable output is on the roadmap, not yet implemented.
