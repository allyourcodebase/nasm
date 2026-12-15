# nasm

This is [nasm](https://www.nasm.us/), packaged for [Zig](https://ziglang.org/).

Provides `nasm` and `ndisasm` executables.

## Usage

1. Update `build.zig.zon`:

```
zig fetch --save git+https://github.com/allyourcodebase/nasm#4.0.x
```

2. Update `build.zig`:

```zig
const run_nasm = nasm: {
    if (b.systemIntegrationOption("nasm", .{})) {
        break :nasm b.addSystemCommand(&.{"nasm"});
    }
    const nasm_dep = b.dependency("nasm", .{
        .optimize = .fast,
    });
    const nasm_exe = nasm_dep.artifact("nasm");
    break :nasm b.addRunArtifact(nasm_exe);
};

_ = run_nasm; // add more args and do something with it
```
