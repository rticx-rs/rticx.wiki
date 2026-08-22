# Architecture

This page describes the modular architecture of RTICX and how the core framework, compilation passes, and distributions interact in addition to how multicore is supported.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/modular_arch_dark.draw.io.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/modular_arch_light.draw.io.svg">
  <img alt="Architecture Diagram" src="./assets/modular_arch_light.draw.io.svg">
</picture>

## `rticx-core`

`rticx-core` is the bottom layer. It:

- Exposes the `RticMacroBuilder`, `RticAttr` and `InfoBus` APIs
- Provides the Core compilation pass which  
    - Parses the final `#[app]` attribute and the annotated module after all compilation passes finish their intermediate expansions
    - Runs resource-ceiling analysis under the Stack Resource Policy (SRP).
    - Generates the final Rust code for tasks, resources, `init`, `idle`, and interrupt handlers.

To keep `rticx-core` target-agnostic, the actual hardware-specific code generation is delegated to a backend trait `CorePassBackend`. `CorePassBackend` is the interface a distribution implements to provide target-specific logic for the basic SRP locking and hardware initialization. See `rticx-core/src/backend.rs` for the full bindings documentation

## Compilation passes

A compilation pass is a usually an independent rust crate that defines and exports a type that implements `RticPass`
(defined in `rticx-core/src/lib.rs`):

- Passes are pure syntax-to-syntax transformations. They receive the macro arguments and the annotated module, transform them, and return the updated pair.
- Passes are registered with `RticMacroBuilder`: they run before the core pass parses the module in the order of their insertion.
- Passes transform high-level syntax into the RTICX syntax which the `core pass` or other intermediate passes understand. For example, the software-tasks pass converts `#[sw_task]` and `spawn` calls into hardware tasks and dispatcher queues.
- Passes consume any new syntax features that are not part of the core pass before they re-emit the AST. For example, software pass consumes the `dispatchers = [..]` argument from the `#[app(..)]` attribute.

## `RticMacroBuilder` pipeline

Every distribution builds its macro by constructing an `RticMacroBuilder`:

```rust
let mut builder = RticMacroBuilder::new(my_core_backend);
builder.bind_pre_core_pass(SoftwarePass::new(my_sw_backend));
builder.bind_pre_core_pass(AutoAssignPass);
let tokens = builder.build_rtic_macro(args, input);
```

The pipeline order inside `build_rtic_macro` is:

1. Subscribe the core backend to the `InfoBus`.
1. Subscribe and run each pre-core pass in insertion order. Each pass may strip the `#[app]` arguments it consumes from the `args` it returns (e.g. `dispatchers`), and may publish entries to the `InfoBus`.
1. Run the core pass to parse the expanded AST by the previous passes. At this point the syntax represented by the AST must be compatible with the one that the core pass expects.
1. Call `CorePassBackend::pre_codegen_validation`.
1. Collect `main_injection` tokens from every pass for each `MainInjectionPoint`, per core.
1. Run the final code generation


## Information sharing throughout the pipeline using `InfoBus`

The `InfoBus` is the shared, typed information bus that lets passes and backends exchange data during the macro expansion pipeline. An `InfoBus` is created by `RticMacroBuilder` and clones are handed out to the core backend and each compilation pass via their `subscribe` methods before any `run_pass` is invoked.

More details about usage and conventions are covered in the [Compilation Passes Guide](Distributor-Guide-Writing-Compilation-Passes#Using-the-InfoBus)

## Multicore model

RTICX supports multicore targets while preserving SRP guarantees through the following constraints:

- Each core owns and manages its own set of shared resources (`#[shared(core = N)]`). This preserves SRP by ensuring resource ceilings are computed per-core.

- Software and async tasks are the primary method of inter-core communication. One core can spawn a software/async task on another core and pass arguments to it. These tasks are known as `cross-core` tasks.

- Cross-core tasks are constrained further to preserve SRP. A software task dispatcher can manage either core-local or cross-core tasks but not both: a priority level is reserved exclusively for one or the other. The user must specify which core a cross-core task runs on (`core = N`) and which core is allowed to spawn it (`spawn_by = M`). The reason for these two restrictions: each dispatcher queue has exactly one producer and one consumer. For core-local tasks the same core is both; for cross-core tasks one core is the producer and the other is the consumer.

- Pending an interrupt on a remote core is implementation-specific and handled by the distribution that enables multicore support.

- In some distributions, asynchronous channels (`async` feature) can also be used as another means of cross-core communication if the distribution implements additional bindings (described at a later stage).

- At the time of writing, RTICX core syntax is only for single-binary multicore targets: all cores share the same address space and execute from a single firmware image. Multi-binary multicore setups require a separate RTICX project per binary. Inter-core communication and SRP preservation guarantees in such architectures is defined by the distribution and falls outside the core RTICX syntax reference.

The core compilation pass generates per-core entry points, interrupt handlers, and shared resource proxies. The backend decides:

- How each core is started (e.g., RP2040 starts core 1 from `post_init`).
- How cross-core tasks are dispatched: for example, RP2040 uses the SIO inter-core FIFO for cross-core interrupt delivery.
- Optionally, how the async runtime's waker pends the executor interrupt (for cross-core wake scenarios, see `generate_wake_pend_fn`).

More details are discussed in **[Multicore Architecture and Design Decisions](Multicore-Architecture-and-Design-Decisions)**.

## Next steps

- [Writing Compilation Passes](Distributor-Guide-Writing-Compilation-Passes)
- [Writing Distributions](Distributor-Guide-Writing-Distributions)
- [Debugging and Inspection](User-Guide-Debugging-and-Inspection)