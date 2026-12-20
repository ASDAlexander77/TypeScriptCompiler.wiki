# TypeScript Native Compiler

`tslang` compiles TypeScript ahead of time to native executables, shared libraries and WebAssembly, or runs it with a
built-in JIT, on LLVM/MLIR: no Node.js or JavaScript runtime. It targets Windows, Linux, Android and WebAssembly, and
the same TypeScript runs on NVIDIA, AMD and Intel GPUs and on the Intel NPU.

The documentation lives in the repository, where it is updated with every change:
**[README and documentation index](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/README.md)**.

## On this wiki

- [How to compile, run and debug](https://github.com/ASDAlexander77/TypeScriptCompiler/wiki/How-To): the commands to start with
- [A tour of the language](https://github.com/ASDAlexander77/TypeScriptCompiler/wiki/What's-new): TypeScript features and tslang's extensions, with programs to run

## In the repository

| Topic | Page |
| --- | --- |
| Running with the JIT, executables, the project file, debugging | [running.md](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/running.md) |
| Memory models: `gc`, `rc`, `none` and `own` (single ownership, like Rust's) | [memory-models.md](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/memory-models.md) |
| GPU kernels, `gpuMatMul` and `GpuArray` | [gpu.md](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/gpu.md) |
| NPU graphs and kernels: `npuRun`, `npuLaunch`, `NpuArray` | [npu.md](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/npu.md) |
| A language model from Hugging Face on the NPU and the GPU | [npu-chat](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/how/examples/npu-chat/README.md) |
| WebAssembly | [wasm.md](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/wasm.md) |
| Android | [android.md](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/android.md) |
| C and C++: `tsbindgen` bindings, calling C++ classes | [tsbindgen.md](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/tsbindgen.md), [cpp-classes.md](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/cpp-classes.md) |
| Benchmarks against Rust and C++ | [performance.md](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/performance.md) |
| What's new in each release | [whats-new.md](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/whats-new.md) |
| Building the compiler from source | [building.md](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/building.md) |

Questions: [GitHub Discussions](https://github.com/ASDAlexander77/TypeScriptCompiler/discussions).
