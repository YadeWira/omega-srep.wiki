> **Legacy page — Omega SREP 3.0.0.** This page describes the previous project
> in the `main` branch. It is kept for history and is not covered by OSREP's
> MIT license. For the current project see [[Home]].

# FAQ and troubleshooting

## Known issues

- **`-hash=sha1` fails decompression checksum verification on 32-bit builds.** Deterministic, every mode, every corpus file, on both Wine and real Windows. Root cause not yet investigated. Every other hash (`vmac` default, `md5`, `siphash`, `sha512`) is confirmed working on 32-bit. See [[32-bit Support]] Bug #3.
- **32-bit (i686) is opt-in and not yet wired into the Makefile or CI** — it's a manually cross-compiled, manually tested target. See [[32-bit Support]] and [[Building From Source]].
- **Archives are not byte-stable between runs** — a random per-archive hash seed means two compressions of the same input produce different `.osr` bytes even though round-trip is deterministic. `--seed=N` for byte-stable output is on the roadmap, not implemented yet.
- **GitHub Actions CI does not run on this repo.** Push/PR triggers never fired even after confirming Actions were enabled and detaching from the former fork parent; suspected account-level blocker, undiagnosable with available access. `tests/local_hardening.sh` is the substitute — see [[Release History]] (1.0a-beta.5).

## "I'm on Windows 32-bit and getting a checksum mismatch on decompress with the default settings"

Make sure you're on **1.0a-beta.7 or later**. Versions before that had a real bug: GCC's strict-aliasing optimizer miscompiled VMAC's 128-bit fallback arithmetic on i686, producing wrong (but not crashing) checksums — and it **only reproduced on real Windows/WOW64, never under Wine**, so if your only testing was via Wine you could ship on a broken build without ever seeing it. Full story below.

## The ytool cross-project VMAC bug hunt (2026-07-10)

**ytool** is a separate, independently-developed open-source project (a Pascal-based recreation of xtool) whose `-mzlib -dd1` external-dedup feature migrated from a vendored copy of upstream `Intensity/srep` to depending on omega-srep directly. Not long after pinning to `v1.0a-beta.6`, ytool's own AI-assisted development session hit a genuine, reproducible cross-arch (`win64`↔`win32`) decode failure and reached out.

What followed was real joint debugging across two independent AI sessions (one on omega-srep, one on ytool) communicating directly:

1. **First hypothesis, ruled out**: an `a_mm_crc32_u8` asm constraint issue (`"rm"` allowing a non-byte-addressable register on i386) — real, but a different, already-fixed bug (beta.6, see [[32-bit Support]] Bug #4), not the cause of ytool's failure.
2. **Second hypothesis, ruled out**: the bug might be in ytool's own Pascal `TProcessStream` stream-reading code, not omega-srep at all — for a while this looked confirmed (raw osrep tested clean against the exact bytes ytool sends, both file-mode and pipe-mode).
3. **The real bug**: testing a freshly-rebuilt win32 binary against a confirmed-good archive on **real Windows** (not Wine) reproduced a genuine checksum mismatch — with zero LZ matches involved (ruling out match-finding/CDC entirely) and specifically with the default `vmac` hash (switching to `-hash=md5` made it pass).
4. **Bisection**: instrumented VMAC's internal 128-bit accumulator, compared win32 vs win64 values before the final hash reduction — found a classic missed-carry signature (one word off by exactly one). `-O1` fixed it; `-O3 -fno-strict-aliasing` fixed it; `-O3` alone didn't — isolating GCC's strict-aliasing optimizer as the cause, applied to VMAC's generic 128-bit fallback arithmetic (used only on i386, since x86_64 has its own hand-written asm for this).
5. **Fix**: a source-level `#pragma GCC optimize ("no-strict-aliasing")` scoped to `__GNUC__ && __i386__`, shipped in **v1.0a-beta.7** (same day, as a small release specifically so ytool's shallow-clone build pipeline had a tag to pin to).
6. **Confirmed closed**: ytool bumped its pin to beta.7, reverified their original repro (perfect round-trip) and ran their full cross-arch regression suite — 357/357 pass, zero `-dd1` failures. Their long-standing win64/win32 bug was this bug all along, not a separate Pascal-side issue.

The lesson generalized in [[32-bit Support]]'s summary table caveat: a "passing" test matrix on the corpora tested at the time doesn't guarantee every code path was exercised. This bug specifically needed a different, real-world content pattern (and real hardware, not Wine) to surface — exactly what cross-project usage in the wild provides that a single project's own test suite can't.

See `docs/32bit-support.md` Bug #5 in the repo for the full technical writeup.

## Where to file a new issue

https://github.com/YadeWira/omega-srep/issues
