# OSREP formats (v7 and v6)

OSREP writes **v7** (`OSR7`, `-m6`, the default) and **v6** (`OSR6`,
`-m0`..`-m5`). It does not write or read the SREP v1–v5 containers. The
normative documents are
[`spec/format-v7.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/format-v7.md)
and
[`spec/format-v6.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/format-v6.md).

`-m7` (1.1.0, experimental) writes **v8** (`OSR8`), a draft: v7 plus patches
over the matches, a place for extensions and, since 1.2.0, the limits of the
archive (largest block and patch area, longest distance). See
[`spec/format-v8.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/format-v8.md).

## v7 (frozen in 0.0.15)

```
header (28 bytes)             as v6, magic "OSR7", version 7, flags = 0
seed (seed_size bytes)        as v6
match table (stat_size bytes)
  match_count     u64
  gap[count]      LEB128 varints
  length[count]   LEB128 varints
  distance[count] LEB128 varints
  table_crc       u32  CRC-32C of the table before it
block 1 .. block N
  literal_bytes u32, origsize u32, statsize u32 = 0, block_crc u32
  digest (hash_size bytes)
  literals (literal_bytes bytes)
footer (36 bytes)             as v6; stat_size = table size, no meta
```

Matches are in destination order and do not overlap in the destination:
`dst = previous end + gap`, `src = dst - distance`. A match may cross block
boundaries and its source may be in any earlier block; `distance < length`
is an overlapping copy. A block's literals are the bytes of its range that
no match covers, in order. Every later reader must decode the pinned
archives in `tests/fixtures/v7/` the same way.

## v6

All multi-byte integers are little-endian.

### Layout

```
file header (28 bytes)
  magic "OSR6" | version=6 | flags | hash_id | hash_size
  max_match u32 | block_count u32 | original_size u64 | header_crc u32
hash seed (0 or 32 bytes for VHASH-128)
block 1..N
  literal_bytes u32, origsize u32, statsize u32, block_crc u32
  digest (hash_size bytes, absent if no digest)
  records (statsize bytes): varint triples
  literals (literal_bytes bytes)
optional DUPR meta (only with flags bit0)
footer (36 bytes)
  magic "OSRF" | block_count u32 | stat_size u64
  meta_offset u64 | meta_size u32 | blocks_crc u32 | footer_crc u32
```

`block_crc` covers `digest || records || literals`. The header and footer
have their own CRC-32C; the footer's `blocks_crc` chains the block CRCs.

### Records

v6 uses the Future-LZ semantics:

```
record = (skip, length, distance)
running_skip starts at 0 for each block
source = block_start + running_skip
destination = source + distance
```

Records are stored in **source** order. A match may point into an earlier
block and may extend into a later one. A block that stores all its bytes has
`literal_bytes == origsize` and `statsize == 0`.

### Digest

`hash_id=4` is VHASH-128 with a 32-byte seed in the header; `hash_id=1` means
no digest (`hash_size=0`). The digest is over the block's original bytes.

### `-dup` meta

With `flags.bit0`, the archive carries a `DUPR` meta between the last block
and the footer:

```
magic "DUPR" | version=1 | chunk_count u64 | unique_count u64
chunk records in input order:
  tag 0 + u32 length      a new chunk
  tag 1 + varint index    a reference to a previous unique chunk
meta_crc u32              CRC-32C of the meta except this field
```

The body is the concatenation of the unique chunks in first-appearance
order; the decoder restores the input by expanding the record list. `-m1`
uses a fixed-window CDC, `-m2` the order-1 CDC, and `-m3`..`-m5` can combine
`-dup` with LZ.

## Compatibility

- OSREP reads the v6 archives written by Omega SREP 3.0.0
  (`tests/fixtures/v6/`).
- It does **not** read or write v1–v5.
- The ten v6 fixtures are read-only compatibility data.
- v7 is frozen since 0.0.15 (`tests/fixtures/v7/`, sha256 pinned). An
  incompatible change would be a new version with a new magic.
