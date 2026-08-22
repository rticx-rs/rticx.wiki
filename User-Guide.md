# User Guide

This guide is for application developers who want to write real-time Rust applications using an existing RTICX distribution.

## What is RTICX?

RTICX is a Rust framework for building event-driven, multicore[^1] real-time embedded applications. It uses a set of procedural macro attributes (`#[rticx-distro::app]`, `#[task]`, `#[shared]`, etc.) to generate code that implements the [Stack Resource Policy (SRP)](https://en.wikipedia.org/wiki/Stack_resource_policy) for safe resource sharing between tasks and interrupts.

## Core Concepts

- **Tasks**: Units of work triggered either by hardware interrupts (Hardware Tasks) or spawned by other tasks (Software Tasks).
- **Shared resources**: Data shared across multiple tasks, protected by the SRP priority-ceiling protocol without needing traditional OS mutexes.
- **Priorities**: Each task has an explicit priority. At compile time, RTICX analyzes task priorities and shared resource access to compute priority ceilings, guaranteeing deadlock-free preemption and bounded priority inversion.
- **Init**: A special task that runs once at application startup to initialize hardware, task states, and shared resources.
- **Idle**: A special task that executes in an infinite loop whenever no other tasks are running.

### Should you block in an interrupt?

The classic embedded rule *"never block in an interrupt"* does not hold as an absolute in RTICX. The framework's entire scheduling policy is built on hardware interrupts: priorities, preemption, and locking are all defined in terms of them. 

This does not mean the rule should be ignored entirely; systems still require careful design. What changes is that blocking becomes a per-task decision: whether a task can block safely is determined by the priorities of the surrounding tasks and resources.

RTICX adds **context and state to an interrupt handler**. A **hardware task** maintains its own state across the entire application lifecycle and gets safe access to shared resources through SRP priority ceilings. Furthermore, modern interrupt controllers like ARM's NVIC natively support priority-based preemption, allowing scheduling logic to be offloaded directly to hardware after initialization.

When working with interrupts in RTICX, two kinds are distinguished:

- **Interrupts for real hardware events**: Handled by **hardware tasks**. Hardware events must be processed in a timely manner. While these tasks should generally avoid blocking directly and instead offload heavy work to background tasks. A hardware task that blocks only stalls work at or below its own priority (and held resource ceilings).
- **Unused interrupt lines (e.g., software-triggerable lines)**: Repurposed as dispatchers for multiplexing **software tasks**. Software tasks represent deferrable work with softer deadlines and support Rust's `async`/`await` syntax, all while retaining the same compile-time concurrency guarantees as hardware tasks. This is possible because the underlying dispatcher is itself an interrupt handler.

### The Big Picture

Combining hardware and software tasks with hardware-driven interrupt scheduling reveals the true power of RTICX: rich, real-time applications free of race conditions and deadlocks, with high performance and minimal overhead that easily outperform traditional RTOS schedulers.

Because RTICX is written in Rust, procedural macros generate the necessary interrupt boilerplate and configuration automatically, combining bare-metal efficiency with modern memory safety and developer ergonomics.

### Is RTICX an RTOS?

Whether RTICX is considered an RTOS depends on the distribution:

- **`rticx-core`**: The hardware-agnostic kernel crate providing core syntax and SRP ceiling analysis.
- **Distributions**: Provide hardware bindings (such as interrupt controller configurations) and select optional feature passes, such as software tasks (`rticx-sw-pass`) or async/await support (`rticx-async-pass`). A distribution can also bundle a Hardware Abstraction Layer (HAL) and board utilities, functioning much like a complete RTOS.

## Next Steps

- [Getting Started](User-Guide-Getting-Started): Build your first RTICX application.
- [Syntax Reference](User-Guide-Syntax): Learn the RTICX attributes supported by the core framework.
- [Migrating from RTIC v2](User-Guide-Syntax#migrating-from-rtic-v2): Port existing RTIC v2 applications with a step-by-step migration guide.
- [Supported Distributions](User-Guide-Supported-Distributions): Pick the right distribution for your target hardware.
- [Debugging and Inspection](User-Guide-Debugging-and-Inspection): Expand macros into plain Rust for GDB stepping and security auditing.

## Notes
[^1]: The RTICX core framework syntax currently supports single-binary (single firmware) multicore applications. Multi-binary multicore setups require a separate RTICX project per binary. Inter-core communication in such architectures is defined by the distribution and falls outside the core RTICX syntax reference.