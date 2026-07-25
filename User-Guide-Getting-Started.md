# Getting Started

This guide walks you through building your first RTICX application using an existing distribution.

## Prerequisites

- A working Rust toolchain (the latest stable release is recommended).
- The target toolchain for your chosen distribution. For example, for the RP2040 examples you need:
  ```bash
  rustup target add thumbv6m-none-eabi
  ```
  For `rticx-cortex-m`, add the target matching your device:
  ```bash
  # armv7-m and above (STM32F1, STM32F4, …)
  rustup target add thumbv7m-none-eabi
  # armv6-m (STM32F0, …)
  rustup target add thumbv6m-none-eabi
  ```

## Choose a distribution

This repository ships several reference distributions. Pick one that matches your hardware or simulator:

| Distribution | Target | Good for |
|--------------|--------|----------|
| `rticx-cortex-m` | Single-core Cortex-M (armv6-m / armv7-m) | Generic Cortex-M targets; runs under QEMU, supports BASEPRI and interrupt source-masking locking |
| `rticx-rp2040` | Raspberry Pi Pico / RP2040 | Getting started, single-core and multicore examples |
| `rticx-stm32-renode` | Renode-simulated STM32F1C3-like | Multicore simulation |
| `rticx-hippo` | RISC-V Hippomenes | Single-core RISC-V experiments |
| `rticx-atalanta` | RISC-V Atalanta | Single-core RISC-V experiments |


## Try `rticx-cortex-m` under QEMU (no hardware required)

The `rticx-cortex-m` distribution ships a QEMU-runnable playground.

Install QEMU and the two Cortex-M targets:

```bash
# Linux (Debian/Ubuntu); macOS: `brew install qemu`
sudo apt-get install -y qemu-system-arm
rustup target add thumbv7m-none-eabi thumbv6m-none-eabi
```

Then, from the repository root:

```bash
make qemu          # runs both locking codepaths; fails if either misbehaves
make qemu-armv7m   # BASEPRI locking only
make qemu-armv6m   # interrupt source masking only
```

The examples are located in `distributions/rticx-cortex-m/example-apps`. You modify them, rebuild and run on qemu:

```bash
cd distributions/rticx-cortex-m/example-apps/armv7m-app && cargo run --example hello_rtic
cd distributions/rticx-cortex-m/example-apps/armv6m-app && cargo run --example hello_rtic
```


Expected output (each example):

```
tick 1: counter = 1
tick 2: counter = 2
tick 3: counter = 3
tick 4: counter = 4
SUCCESS: 4 spawns completed
```

## Create your own application

1. Create a new Rust binary crate that depends on one of the distributions, e.g.:
   ```toml
   [dependencies]
   rticx-distro = { path = "path/or/version/to/rticx-distro" }
   ```
2. Write an RTICX application using the attributes described in the [Syntax Reference](User-Guide-Syntax).
3. Build and flash/run as appropriate for your target.

## Next steps

- Read the [Syntax Reference](User-Guide-Syntax) to learn the supported attributes.
- Check the [Supported Distributions](User-Guide-Supported-Distributions) page for feature flags and target details.
