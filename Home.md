# Omega SREP wiki

**Omega SREP** is a fork and continuation of [SREP (SuperREP)](https://web.archive.org/web/20161223135216/http://freearc.org/research/SREP.aspx), the huge-dictionary LZ77 preprocessor originally authored by Bulat Ziganshin. Upstream SREP froze at 3.93a beta (October 11, 2014); Omega SREP picks up the lineage with a clean break — new file format (`.osr`), new identity, modern target platforms.

**Since 2.0.0 the released binaries are a complete Rust reimplementation** (`crates/`), and **v5 is the default container** (magic `OSR5`). The original C++ has not been deleted: it is the oracle every ported module is diffed against byte-for-byte, so it stays in the tree and stays buildable, but it is no longer released and stays at its last shipped version, 1.0.7.

Repo: https://github.com/YadeWira/omega-srep — see the main `README.md` there for the day-one quick start. This wiki covers the deeper reference material: format internals, build paths per platform, and the story behind the trickier bugs found along the way.

## Pages

- **[[Usage]]** — CLI walkthrough: compress/decompress, choosing a `-mN` method, `-dup` mode, reproducible archives, worked examples
- **[[Building From Source]]** — the Rust build (`cargo`), Windows cross-compiles, and the C++ oracle build (`make`)
- **[[32-bit Support]]** — the opt-in i686 build: what works, what doesn't (`-hash=sha1`), and every bug found getting it there
- **[[Archive Format]]** — the `.osr` on-disk layout for v1–v4 and for v5, and the `-dup` metadata in both
- **[[Dedup Mode Design]]** — how `-dup` (content-defined chunking + dedup pre-pass) works, its tunables, and the design tradeoffs behind it
- **[[Comparison with Upstream SREP]]** — empirical byte-identical / performance parity data vs SREP 3.92 on a real 1.79 GiB workload
- **[[Release History]]** — what shipped in each tag, from `1.0a-beta.2` to `2.1.1`
- **[[FAQ and Troubleshooting]]** — known issues, and the story of the cross-project VMAC bug hunt with ytool

## At a glance

- **Binary name**: `osrep` (replaces upstream's `srep`)
- **Extension**: `.osr` (replaces `.srep`) — **not** backward compatible with upstream `.srep` archives
- **Container**: **v5** (`OSR5`) by default since 2.0.0. `--format=v4` writes the container the 1.0.x releases read and is supported permanently; both are always readable. A 1.0.x binary handed a v5 archive exits 4 with *"Not an Omega SREP compressed file (.osr)"* — it breaks loudly, never silently
- **Implementation**: Rust, since 2.0.0. The C++ stays in-tree as the differential-testing oracle, frozen at 1.0.7
- **Primary target**: Linux x64 and Windows x64/x86. The Rust builds target **Windows 7 and later** and are verified on a real Win7 SP1 machine each release. 32-bit x86 (i686) — see [[32-bit Support]]
- **Current version**: `2.1.1` — see [[Release History]]
- **Credits**: Bulat Ziganshin (original SREP/SuperREP/FreeArc author); the repackaged last-upstream-commit lives at https://github.com/Intensity/srep, which Omega SREP is built on top of
