> **Legacy page — Omega SREP 3.0.0.** This page describes the previous project
> in the `main` branch. It is kept for history and is not covered by OSREP's
> MIT license. For the current project see [[Home]].

# Building from source

> **Read this first.** Since 2.2.0 the released binary is the **Free Pascal**
> implementation in `pascal/`. `cargo build` in `oracles/rust/` still produces a usable `osrep`
> (the Rust that shipped 2.0.0-2.1.2, same archives, kept as the oracle), and
> `make -C oracles/cxx` builds the **C++**, which reports `1.0.7` and writes the v4
> container. Neither is the product; they are what the Pascal is tested
> against.

## The released binary (Free Pascal)

Needs **Free Pascal 3.2.2** for Linux x64, plus its two Windows cross
compilers for the `.exe` files:

```bash
bash pascal/build.sh      # all three targets, into pascal/bin/
# install -m755 pascal/bin/osrep-linux-x86_64 /usr/local/bin/osrep
```

`build.sh` builds `osrep-linux-x86_64`, `osrep-windows-x86_64.exe` and
`osrep-windows-x86.exe` (plus the small tools the conformance suites use).
Point `OSREP_FPC_CROSS` at the directory holding `ppcrossx64`, `ppcross386`
and `units/{x86_64-win64,i386-win32}/`; no `fpc.cfg` is needed. The cross
compilers can be built from the `fpcbuild-3.2.2` sources with
`make crossinstall OS_TARGET=win64 CPU_TARGET=x86_64` and
`make crossinstall OS_TARGET=win32 CPU_TARGET=i386`. FPC links Windows
executables with its own linker, so no MinGW is needed. The flags are fixed
in the script (`-Mobjfpc -O2`): in FPC's default mode `Integer` is 16 bits,
and `pascal/src/widths.pas` turns that into a compile error rather than a
different file format. Both Windows binaries are run on a real Windows 7 SP1
machine before each release.

The plan, the phases and every trap found on the way are in
`docs/pascal-port.md`.

## The Rust oracle

```bash
cd oracles/rust
cargo build --release --target x86_64-unknown-linux-gnu -p osrep-cli
```

Run cargo from `oracles/rust/`, not with `--manifest-path` from elsewhere: the
toolchain pin and the linker config are looked up from the current directory.

The toolchain is pinned in `oracles/rust/rust-toolchain.toml` to **1.77.2**, deliberately:
it is the last Rust release that supports Windows 7 for `*-pc-windows-gnu`
(1.78 raised the floor to Windows 10). Do not bump it casually — Win7 support
is a project requirement.

### Windows, cross-compiled from Linux

Same MinGW-w64 toolchain the C++ build uses; `oracles/rust/.cargo/config.toml` wires up the
linkers, so no Visual Studio is required:

```bash
cd oracles/rust
cargo build --release --target x86_64-pc-windows-gnu
cargo build --release --target i686-pc-windows-gnu
```

Both Windows binaries are run on a real Windows 7 SP1 machine before each
release, not only cross-compiled.

### A size difference that surprises people

`cargo build --release` lands a ~760 KB binary in `oracles/rust/target/release/`, while a
build with an explicit `--target` is ~2.4 MB, and the test scripts use the
latter. The code is identical — cargo defaults `split-debuginfo` differently
in the two cases.

## The C++ oracle

Needed only to run the differential tests, not to use `osrep`:

```bash
make -C oracles/cxx            # produces oracles/cxx/bin/osrep
# make -C oracles/cxx install
```

A `PREFIX` may be passed to `make`. Tested on Debian Linux with `g++`/`clang++`. On non-x86 targets the build fails by design at the preprocessor (see [[32-bit Support]] for the one exception — opt-in i686).

Point the CLI-level test scripts at either oracle with `OSREP_BIN`; that is
how the Rust port is run through the suite the C++ was developed against.
`tests/rust_cli_conformance.sh` runs the Pascal binary through the whole Rust
gate with `OSREP_PORT_BIN=pascal/bin/osrep-linux-x86_64`.

## Windows (FOSS toolchains, no Visual Studio needed)

The supported and tested Windows toolchain is **MinGW-w64** (gcc). This is the path the shipped `osrep-windows-x86_64.exe` releases use, and what the maintainer builds locally before each tag.

### Recommended: MinGW-w64 via scoop

[scoop](https://scoop.sh) gives a clean, user-local install of the full toolchain on Windows 10/11 (x86_64), no admin rights, no system PATH pollution.

```powershell
# One-time toolchain install
scoop install gcc make git

# Build
git clone https://github.com/YadeWira/omega-srep
cd omega-srep
make -C oracles/cxx bin/osrep
```

The resulting `oracles\cxx\bin\osrep.exe` is statically linked (no DLL dependencies, no runtime to ship alongside) — same artifact shape as the Linux build.

`gcc` from scoop currently resolves to MinGW-w64 gcc 15.2 with the UCRT runtime, which is what the F6.4/F6.6/F6.10 release binaries on GitHub were built with.

### Alternatives (also FOSS, untested but expected to work)

The codebase has no GCC-isms outside of headers gated behind `__GNUC__` (verified during the F6.8 portability audit). Any C++17 compiler reaching the same Win32 APIs should build it:

- **MSYS2 / mingw64** — full Unix-like environment, same MinGW-w64 toolchain underneath. Same `make -C oracles/cxx bin/osrep` from inside the `mingw64` shell.
- **llvm-mingw** — LLVM (clang + lld) with the MinGW C runtime. Drop `clang++` in front of the `g++` flags in `oracles/cxx/Makefile`.
- **clang on MSVC headers (clang-cl)** — works in principle via `oracles/cxx/CMakeLists.txt` (it has `MSVC`-conditional branches clang-cl honors). Untested by the maintainer.
- **Native MSVC `cl.exe`** — compiles MSVC-clean as of v1.0a-beta.4 (the `Handle.h` gate was widened to exclude `_MSC_VER` in `Synchronization.h`). Drivable via `oracles/cxx/CMakeLists.txt`. Untested; no policy reason to add to CI.

### CMake build (alternative to Make)

`oracles/cxx/CMakeLists.txt` is for users who prefer cmake over the Makefile (Ninja generator, IDE integration, etc.). Works with GCC+Make on Linux, GCC+MinGW on Windows, and any other C++17 compiler CMake can drive.

```powershell
cmake -S oracles/cxx -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

The Makefile remains the primary path — CI uses it, release binaries are built from it. CMake is purely an alternative.

### Verifying the build

```powershell
.\oracles\cxx\bin\osrep.exe
```

Should print `Omega SREP <version> (<date>): ...`.

Round-trip smoke test:

```powershell
$tmp = "$env:TEMP\osrep-smoke"
New-Item -ItemType Directory -Force $tmp | Out-Null
$bytes = [byte[]]::new(1MB)
[System.Random]::new(42).NextBytes($bytes)
[System.IO.File]::WriteAllBytes("$tmp\in.bin", $bytes)
& .\oracles\cxx\bin\osrep.exe -m4 "$tmp\in.bin" "$tmp\in.osr"
& .\oracles\cxx\bin\osrep.exe -d "$tmp\in.osr" "$tmp\out.bin"
$h1 = (Get-FileHash "$tmp\in.bin" -Algorithm SHA256).Hash
$h2 = (Get-FileHash "$tmp\out.bin" -Algorithm SHA256).Hash
if ($h1 -eq $h2) { "OK: round-trip matches" } else { "FAIL: hash mismatch" }
Remove-Item -Recurse -Force $tmp
```

### Notes on shell environment

`make` from scoop runs in plain PowerShell or cmd, but the Makefile uses GNU coreutils-shaped recipes (`mkdir -p -v`, `rm -f -v`). If you build in plain PowerShell after deleting `oracles/cxx/bin/`, you may need to recreate the directory yourself before invoking make again, or run `make` from a shell that has coreutils `mkdir`/`rm` on PATH (MSYS2's `mingw64` shell, Git for Windows' `bash`, busybox-w32, or scoop's `coreutils` package).

The maintainer builds from a Git for Windows bash session, which ships GNU coreutils.

## 32-bit (i686) cross-compile

The C++ oracle has a named target: `make -C oracles/cxx bin/osrep32.exe` (MinGW-w64 i686). See [[32-bit Support]] for details and what is confirmed working.
