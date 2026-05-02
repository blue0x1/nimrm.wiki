# Build System

nimrm uses a Makefile with targets for Linux, Windows cross-compilation, and Debian packaging.

## Build Targets

| Target | Command | Output |
|--------|---------|--------|
| Linux (default) | `make linux` | `nimrm` |
| Linux with SSL | `make ssl` | `nimrm-ssl` |
| Windows cross-compile | `make windows` | `nimrm.exe` |
| Windows with SSL | `make windows-ssl` | `nimrm-ssl.exe` |
| Debian package | `make deb` | `nimrm_1.0.0_amd64.deb` |
| Clean | `make clean` | removes all build artifacts |

## Linux Build

```bash
make linux
```

Compiles with `-d:release -d:ssl --opt:speed`. Output is a statically optimized binary.

## Windows Cross-Compilation

Requires `x86_64-w64-mingw32-gcc` (MinGW-w64):

```bash
make windows
```

This produces a Windows PE binary from a Linux build host.

## Debian Package

```bash
make deb
```

Builds the Linux binary first, then packages it as a `.deb` with:
- Binary installed to `/usr/bin/nimrm`
- Documentation in `/usr/share/doc/nimrm/`
- Dependencies: `libc6`, `libkrb5-3`, `libssl3`

Install with:

```bash
sudo dpkg -i nimrm_1.0.0_amd64.deb
```

## Manual Build

```bash
nim c -d:release -d:ssl --opt:speed -o:nimrm nimrm.nim
```

## Build Requirements

| Requirement | Purpose |
|-------------|---------|
| Nim >= 1.6.0 | Compiler |
| OpenSSL headers | TLS support (`-d:ssl`) |
| MinGW-w64 | Windows cross-compilation |
| dpkg-deb | Debian package creation |
