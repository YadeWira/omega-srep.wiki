# Building OSREP

The implementation is Free Pascal plus three C leaf functions:

- `src/c/osrep_cdc.c`: CDC chunk boundaries + FNV for `-m1`/`-m2`/`-dup`;
- `src/c/osrep_match.c`: `-m3`/`-m4`/`-m5` match finder;
- `src/c/osrep_crc.c`: CRC-32C (SSE4.2 on x86, bitwise fallback).

The Pascal build with `-dOSREP_NO_NATIVE` is the reference for the
differential tests.

## Linux x86_64

Requirements: FPC 3.2.2+, a C compiler, Python 3 for the corpus.

```sh
mkdir -p build/obj build/units build/bin
for f in osrep_cdc osrep_match osrep_crc; do
  cc -O3 -fPIC -fno-builtin -fno-stack-protector \
    -c "src/c/$f.c" -o "build/obj/$f.o"
done
fpc -Mobjfpc -O2 -Sh -Fu./src/pascal \
  -Fo./build/obj -FU./build/units -FE./build/bin \
  -o./build/bin/osrep ./src/pascal/osrep.lpr
```

Tests:

```sh
bash tests/v6_read.sh
bash tests/v6_encode.sh
bash tests/native_cdc.sh
bash tests/native_match.sh
bash tests/lib.sh          # libosrep + C ABI
bash tests/lib_run.sh      # osrep_run in a loop, and under AddressSanitizer
bash tests/lib_7z.sh       # 7-Zip/7-Zip-zstd, optional
```

## Windows x86/x64

```sh
bash scripts/build_windows.sh build/windows
# build/windows/osrep-windows-x86_64.exe
# build/windows/osrep-windows-x86.exe
```

The script uses the FPC cross compilers and mingw. `tests/windows_cross.sh`
builds both and runs `--version`, `-m5`, `--verify`, decode and stdin under
wine. The 0.0.8 binaries were also verified on real Windows 10 and Windows 7
SP1 (x64/x86, `-dup`, stdin).

## Linux x86 (i386)

```sh
bash scripts/build_linux_x86.sh build/linux-x86
bash tests/linux_x86_cross.sh
```

The cross uses `ppcross386`, `gcc -m32`, the 32-bit libc in `/usr/lib32` and
the `__libc_csu_init/fini` stub. The test runs the i386 binary natively on the
x86_64 host: version, `-m5`, verify, decode, stdin and `-dup`.

## Linux ARM64

```sh
bash scripts/build_arm64.sh build/arm64
bash tests/arm64_cross.sh
```

The cross uses `ppcrossa64`, the aarch64 gcc and a small
`__libc_csu_init/fini` stub (`src/c/osrep_csu_stub.c`) for FPC's old
`cprt0.o` with modern glibc. The test runs the binary under
`qemu-aarch64 -L /usr/aarch64-linux-gnu`, including stdin.

## macOS ARM64

The GitHub workflow `.github/workflows/macos-arm64.yml` runs on
`macos-latest`, installs FPC with `brew install fpc`, runs the native CDC and
match-finder differential tests plus `v6_read`/`v6_encode`, and uploads the
Mach-O arm64 binary. The 0.0.9 run passed all of them.

## Reference build

Add `-dOSREP_NO_NATIVE` to the FPC command; the C objects are not needed and
the Pascal table/parser are used. `native_cdc.sh` and `native_match.sh` build
both variants and compare the `.osr` byte for byte.

## Platform status

| platform | how | tested |
|---|---|---|
| Linux x86_64 | native | yes |
| Linux x86 | cross + native 32-bit | yes |
| Linux ARM64 | cross + qemu | yes |
| Windows x86/x64 | FPC + mingw | wine, Win10, Win7 SP1 |
| macOS ARM64 | GitHub Actions | theoretical support, not tested per release |


