# OSREP wiki

**OSREP** is a new LZ77 **preprocessor** for `.osr` streams, built for huge
dictionaries, deterministic output and integrity-checked files. It turns the
input into a compact match/literal stream; it is **not** an entropy coder or
an archiver, and the final compression is a separate backend (such as
`zpaq-std`). It is also meant to be the deduplication engine for that backend.
It is written in Free Pascal with C/asm hot paths, licensed MIT, and its own
format is **v6** (`OSR6`): blocks with CRC-32C and a VHASH-128 digest, a
footer that chains the block CRCs, and a CLI for preprocessing,
decompression, verification and inspection.

**Status: phase 1b (0.0.2).** The v6 reader and the MVP `-m3` match finder are in
`src/pascal/`; the tests cover the v6 compatibility fixtures, the encoder
round-trip/determinism, `-hash-`, `-dup` read/restore and the new golden
archives. Every 0.0.x release is a pre-release; 1.0.0 is the first stable.

- Repository: https://github.com/YadeWira/omega-srep/tree/osrep
- Specification: [`spec/format-v6.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/format-v6.md)
- CLI contract: [`spec/cli.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/cli.md)
- Plan: [`docs/clean-room-plan.md`](https://github.com/YadeWira/omega-srep/blob/osrep/docs/clean-room-plan.md)
- Clean-room rules: [`CLEAN-ROOM.md`](https://github.com/YadeWira/omega-srep/blob/osrep/CLEAN-ROOM.md)
- License: MIT (`LICENSE`)

## Where it comes from

OSREP is new code, not a continuation of a codebase. The method and the format
have a history:

- **SREP** — Bulat Ziganshin's huge-dictionary LZ77 preprocessor (2009–2014,
  frozen at 3.93a), the origin of the method.
- **Omega SREP** — the previous project (1.0–3.0.0), the Free Pascal port of
  SREP that designed the v6 container. OSREP keeps the v6 format and the
  lessons; the implementation is a clean-room rewrite. Omega SREP stays in
  `main` and the tags up to `v3.0.0` as legacy, and is not covered by OSREP's
  MIT license.

OSREP reads the v6 archives written by Omega SREP 3.0.0, but does not depend
on it to build or run. There is no compatibility goal with upstream SREP: the
v1-v5 formats are not implemented.

## Legacy pages

The pages below describe **Omega SREP 3.0.0**. They are kept for history and
are **not** covered by OSREP's MIT license.

- [[Usage]] — legacy CLI walkthrough
- [[Building From Source]] — legacy FPC build and the archived oracles
- [[32-bit Support]] — legacy i686 notes
- [[Archive Format]] — legacy v1-v5 layout
- [[Dedup Mode Design]] — legacy `-dup`
- [[Comparison with Upstream SREP]] — legacy byte-parity benchmark
- [[Release History]] — releases up to Omega SREP 3.0.0
- [[FAQ and Troubleshooting]] — legacy issues
