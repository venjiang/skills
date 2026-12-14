# Zig diagnostics

## Hidden compile-time references

If the compiler omits callers, repeat the failing build step with `-freference-trace=8`.
Keep the original target and build options. For example, use `"$ZIG" build test -freference-trace=8` for the test step.
Follow the references to the project declaration that selected the failing type or API.
For a standard library error, compare the call with the declaration in the selected compiler's `std_dir`.

## Missing module in a single-file test

If `"$ZIG" test <file>` reports `no module named`, check the test root in `build.zig`.
Run the [build step](build-system.md) that supplies the imports and generated options.
If that step also fails, compare the import name and module dependencies on the failing root.

## Runtime traces

A reference trace explains compile-time dependencies. For a returned error, follow the error return trace to the failing operation.
For a leak report, trace the allocation to the caller that takes ownership.
Check which scope frees the allocation on success and which `errdefer` runs on failure.
For allocator API changes, see the [Zig 0.17 notes](zig-0.17-porting.md#standard-library).
