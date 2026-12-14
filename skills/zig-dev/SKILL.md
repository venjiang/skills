---
name: zig-dev
description: Use for Zig 0.16 or 0.17 migrations, compiler and standard library mismatches, complex build graphs, C ABI and header translation, cross-target failures, or compiler reference traces. Skip routine Zig edits, formatting, and ordinary test runs.
---

# Zig Dev

## Check the toolchain

1. Check the requested version, project pin, wrapper, and CI. Treat `.minimum_zig_version` as a lower bound.
2. Resolve conflicting pins before you change version-sensitive code. If no pin applies, identify the installed compiler.
3. Set `ZIG` to the selected executable. Run `"$ZIG" version` and `"$ZIG" env` in the project environment.
4. Check API signatures in that compiler's `std_dir`. For external packages, inspect the project's pinned source.

Keep the project's supported versions. Add compatibility branches only when the project requires them.
For dual support, run the affected build steps and tests with both compilers. Use separate caches and output directories.

## Read only the relevant reference

- [Zig 0.15 to 0.16](references/zig-0.16-porting.md) covers `std.Io`, `@Type`, collections, and package errors.
- [Zig 0.16 to 0.17](references/zig-0.17-porting.md) covers language changes, build steps, and library APIs.
- [Build graph](references/build-system.md) covers module imports, generated options, dependencies, and argument forwarding.
- [C interop](references/c-interop.md) covers `@cImport` migration, header translation, ABI types, and enum mapping.
- [Cross-compilation](references/cross-compilation.md) covers target selection, SDKs, and C toolchains.
- [Compiler diagnostics](references/debugging.md) covers hidden references, missing modules, and allocator traces.
