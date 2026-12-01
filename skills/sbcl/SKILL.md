---
name: sbcl
description: Develop, debug, profile, optimize, and ship Common Lisp with SBCL. Use for SB-PROFILE, SB-SPROF, TRACE, COMPILE, COMPILE-FILE, DISASSEMBLE, executable images, SBCL-specific APIs, OPTIMIZE policy, and CLOS or SB-MOP design and debugging.
---

# SBCL

1. Record the SBCL version, architecture, OS, build flags, and ASDF system or entry point. Reproduce batch runs with `sbcl --noinform --non-interactive`.
2. Use `trace` on a small input for control flow, the sampling profiler on a representative workload for hot spots, and the deterministic profiler for selected call counts. Run timing separately from instrumentation.
3. Compile the same code that ships. Keep a correctness baseline, inspect compiler notes and `disassemble` output, then remeasure wall time, allocation, and workload results.
4. Prefer ANSI Common Lisp interfaces. Isolate implementation-specific code in a small adapter and confirm the documented interface against the supported SBCL version.
5. Use CLOS when class and generic-function protocols express the domain. Use MOP introspection to inspect dispatch and layout, and specialize MOP hooks when the class, slot, or generic-function protocol itself needs to change.

| Task | Reference |
| --- | --- |
| Call tracing, CPU and allocation sampling, call counts | [Diagnostics](references/diagnostics.md) |
| Native compilation, disassembly, compiler policy | [Compiler](references/compiler.md) |
| Executable images, runtime APIs, threads, FFI, subprocesses | [Runtime](references/runtime.md) |
| Classes, initialization, dispatch, method combination, migration | [CLOS](references/clos.md) |
| Metaobject inventory, introspection, custom classes, slots, generic functions | [MOP](references/mop.md) |
