# Bix - Bitcoin Development Environment

## Overview

This flake is designed primarily as `devShell`s rather than for building a specific derivation. It provides:

- `default`: nixpkgs' default compiler and dependencies (GCC on Linux, nixpkgs
  Clang on Darwin), with Qt
- `clang`: LLVM Clang on Linux and the nixpkgs default Clang toolchain on Darwin
- `depends`: build tools only; dependencies are built by Bitcoin Core's depends system
- Cross-platform support (Linux and MacOS)

## Features

### Build System

The default shell uses a slightly opinionated build system:

- CMake + Ninja - Fast, parallel builds
- GCC and mold on Linux; the nixpkgs Darwin toolchain on macOS
- ccache

### Dependencies

The nixpkgs-backed shells provide Bitcoin Core dependencies such as:
- Boost
- SQLite
- ZeroMQ
- Cap'n Proto
- QR code generation

### Development Tools

- Debugging: GDB (Linux) / LLDB (macOS)
- Tracing: SystemTap, BCC, bpftrace (Linux)
- Linting: flake8, mypy, vulture, codespell
- The Linux Clang shell includes `clang-format`, `clang-tidy`, and IWYU.

### Build Capabilities

- All Bitcoin Core modules from nixpkgs dependencies (Linux)
  - On MacOS the USDT component is not possible to build
- All modules **excluding QT** using depends

## Usage

### Getting started in a Bitcoin Core checkout

Install [Nix](https://nixos.org/download/) with [flakes enabled](https://wiki.nixos.org/wiki/Flakes)
and [direnv](https://direnv.net/docs/installation.html), then [hook direnv into your shell](https://direnv.net/docs/hook.html).
Clone Bitcoin Core and load Bix's default shell directly from GitHub:

```bash
git clone https://github.com/bitcoin/bitcoin.git
cd bitcoin
echo 'use flake github:bitcoin-dev-tools/bix' >> .envrc
direnv allow
```

When direnv finishes loading the build tools, continue with [Build Bitcoin Core](#build-bitcoin-core)
below. On future visits, direnv loads the environment when you enter the checkout and unloads it when you leave.

### Enter Development Shell

From a checkout of Bix itself, use `nix develop`:

```bash
nix develop
# or explicitly:
nix develop .#default
nix develop .#clang
nix develop .#depends
```

### Build Bitcoin Core

Once in the development shell, you can build Bitcoin Core using either approach:

#### Using nixpkgs dependencies

```bash
cmake -B build
# On Linux build all modules with:
# cmake -B build --preset dev-mode
cmake --build build -j$(nproc)
```

#### Using depends system (excludes GUI)

```bash
TRIPLET=$(./depends/config.guess)
make -C depends -j$(nproc) NO_QT=1
cmake -B build --toolchain depends/"$TRIPLET"/toolchain.cmake
cmake --build build -j$(nproc)
```

## Quick Test with Docker

To quickly test the development environment using Docker:

```bash
docker run --pull=always -it nixos/nix
git clone --depth=1 https://github.com/bitcoin/bitcoin && cd bitcoin
nix develop github:bitcoin-dev-tools/bix --extra-experimental-features flakes --extra-experimental-features nix-command --no-write-lock-file
cmake -B build
cmake --build build -j$(nproc)
```

## Platform Support

| Platform | Architecture | Build | Tracing |
|----------|--------------|-------|---------|
| Linux    | x86_64       | ✅    | ✅      |
| Linux    | aarch64      | ✅    | ✅      |
| MacOS    | aarch64      | ✅    | ❌      |

## Environment Variables

The shell automatically sets:
- `CMAKE_GENERATOR=Ninja` - Use Ninja build system
- `LD_LIBRARY_PATH` - Includes Cap'n Proto libraries
- `LOCALE_ARCHIVE` - Proper locale support (Linux)
- `QT_PLUGIN_PATH` - Qt plugin location in the default shell

## Requirements

- Nix with flakes enabled

## Contributing

This flake uses nixpkgs unstable. Format code with:
```bash
nix fmt .
```
