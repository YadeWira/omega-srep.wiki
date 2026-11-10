# OSREP wiki

**OSREP** is a clean-room, MIT-licensed implementation of the `.osr`
huge-dictionary LZ77 compressor. It succeeds **Omega SREP** and keeps a single
format: **v6** (`OSR6`).

**Status: phase 0.** The specification, the v6 read-compatibility fixtures and
the clean-room plan are in place; the implementation starts in `src/`.

- Repository: https://github.com/YadeWira/omega-srep/tree/osrep
- Specification: [`spec/format-v6.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/format-v6.md)
- CLI contract: [`spec/cli.md`](https://github.com/YadeWira/omega-srep/blob/osrep/spec/cli.md)
- Plan: [`docs/clean-room-plan.md`](https://github.com/YadeWira/omega-srep/blob/osrep/docs/clean-room-plan.md)
- Clean-room rules: [`CLEAN-ROOM.md`](https://github.com/YadeWira/omega-srep/blob/osrep/CLEAN-ROOM.md)
- License: MIT (`LICENSE`)

OSREP reads the v6 archives written by Omega SREP 3.0.0. It does **not** read
or write the SREP v1-v5 formats, and there is no compatibility goal with
upstream SREP.

## Legacy pages

The pages below describe **Omega SREP 3.0.0**, which lives in the `main` branch
and in the tags up to `v3.0.0`. They are kept for history and are **not**
covered by OSREP's MIT license.

- [[Usage]] — legacy CLI walkthrough
- [[Building From Source]] — legacy FPC build and the archived oracles
- [[32-bit Support]] — legacy i686 notes
- [[Archive Format]] — legacy v1-v5 layout
- [[Dedup Mode Design]] — legacy `-dup`
- [[Comparison with Upstream SREP]] — legacy byte-parity benchmark
- [[Release History]] — releases up to Omega SREP 3.0.0
- [[FAQ and Troubleshooting]] — legacy issues
