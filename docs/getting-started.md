# Getting started

## Prerequisites

Docker by default, or a host C++17 toolchain, CMake and protoc/gRPC with `BUILD_IN_DOCKER=0`.

```bash
make setup
```

## Build

```bash
make build
make build BUILD_IN_DOCKER=0   # host toolchain
```

## Run

The daemons run on a device under systemd (`system/`), starting from `instr-istate.service`. Installation is through the recipe in `yocto/`.

## Test

```bash
make test
make check-format
make tidy
```

## Troubleshooting

- The recipe's `COMPATIBLE_MACHINE` list does not include Orion's `stm32mp15-disco` board.
- The overview says there is no container build, but the Makefile builds in Docker unless `BUILD_IN_DOCKER=0`.
