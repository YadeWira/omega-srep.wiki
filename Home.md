# Omega SREP wiki

**Omega SREP** is a fork and continuation of [SREP (SuperREP)](https://web.archive.org/web/20161223135216/http://freearc.org/research/SREP.aspx), the huge-dictionary LZ77 preprocessor originally authored by Bulat Ziganshin. Upstream SREP froze at 3.93a beta (October 11, 2014); Omega SREP picks up the lineage with a clean break — new file format (`.osr`, magic `OSRP`), new identity, modern target platforms.

Repo: https://github.com/YadeWira/omega-srep — see the main `README.md` there for the day-one quick start. This wiki covers the deeper reference material: format internals, build paths per platform, and the story behind the trickier bugs found along the way.

## Pages

- **[[Usage]]** — CLI walkthrough: compress/decompress, choosing a `-mN` method, `-dup` mode, reproducible archives, worked examples
- **[[Building From Source]]** — Linux (`make`), Windows (MinGW-w64, no Visual Studio needed), CMake alternative, verifying a build
- **[[32-bit Support]]** — the opt-in i686 build: what works, what doesn't (`-hash=sha1`), and every bug found getting it there
- **[[Archive Format]]** — the `.osr` on-disk layout, header/block/footer fields, and the `-dup` mode `ODUP`/`DUPR` trailer format
- **[[Dedup Mode Design]]** — how `-dup` (content-defined chunking + dedup pre-pass) works, its tunables, and the design tradeoffs behind it
- **[[Comparison with Upstream SREP]]** — empirical byte-identical / performance parity data vs SREP 3.92 on a real 1.79 GiB workload
- **[[Release History]]** — what shipped in each `1.0a-beta.N` tag
- **[[FAQ and Troubleshooting]]** — known issues, and the story of the cross-project VMAC bug hunt with ytool

## At a glance

- **Binary name**: `osrep` (replaces upstream's `srep`)
- **Extension**: `.osr` (replaces `.srep`) — **not** backward compatible with upstream `.srep` archives
- **Primary target**: Windows 10/11 x64 and Linux x64. 32-bit x86 (i686) is supported as an opt-in build — see [[32-bit Support]]
- **Current version**: `1.0a-beta.7` — see [[Release History]]
- **Credits**: Bulat Ziganshin (original SREP/SuperREP/FreeArc author); the repackaged last-upstream-commit lives at https://github.com/Intensity/srep, which Omega SREP is built on top of
