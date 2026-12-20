# How to compile, run and debug

Get `tslang` from [Releases](https://github.com/ASDAlexander77/TypeScriptCompiler/releases/). The full guide is
[Running and compiling programs](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/running.md).

### Run with the JIT

```cmd
tslang example.ts
```

### Build an executable

```cmd
tslang --opt --emit=exe example.ts
```

On Linux add `--relocation-model=pic`. With debug information, unoptimized:

```cmd
tslang --di --opt_level=0 --emit=exe example.ts
```

### Check a file without building it

```cmd
tslang --emit=check example.ts
```

It reports the errors and warnings a build would. The
[VS Code extension](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/editors/vscode/README.md) shows
them while you type.

### A Visual Studio Code project

```cmd
tslang --new Test1
cd Test1
code .
```

The project's `tsconfig.json` also holds tslang's options (`"tslang": { "mm": "rc", "emit": "exe" }`), so `tslang`
with no arguments in that folder builds it. See
[Project file](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/running.md#project-file-tsconfigjson).

### A CMake project (C++ and TypeScript together)

```cmd
tslang --cmake Test1
cd Test1
cmake --preset default && cmake --build --preset default
```

### Choose a memory model

```cmd
tslang -mm=rc example.ts
```

`gc` (the default), `rc`, `none` or `own`: see
[Memory models](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/memory-models.md).

### More

- [WebAssembly](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/wasm.md) and
  [Android](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/android.md)
- [GPU kernels](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/gpu.md) and
  [NPU graphs](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/npu.md)
- [C and C++ bindings with tsbindgen](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/tsbindgen.md)
- [Building the compiler from source](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/building.md)
