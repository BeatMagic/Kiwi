# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is ACE Studio's patch fork of [Kiwi](https://github.com/bab2min/Kiwi) (Korean Intelligent Word Identifier), a high-performance Korean morphological analyzer written in C++17. The upstream repository is maintained by bab2min.

### Patches Over Upstream

Based on upstream v0.26.0.

- **C++ API exports**: `KIWI_API` (`include/kiwi/DllApiExport.h`) exports `Kiwi`, `KiwiBuilder` and the typo classes from the shared library. Upstream exports only the C API.
- **MSVC runtime**: comes from `CMAKE_MSVC_RUNTIME_LIBRARY` (default `/MD`, `/MDd`). Upstream hard-codes `/MT`, which gives the DLL a CRT of its own.
- **mimalloc off by default**: under memory pressure on Windows it wrote past committed pages while loading a model and crashed Studio at launch. With the `cong` model, load and analysis time are the same without it.
- **SSE2 without POPCNT**: `src/search.cpp` counts bits in software on the SSE2 paths, because MSVC's `__popcnt` always emits POPCNT.
- **Read past `wordPositions`**: an empty token at the end of the input has `position == str.size()`. Upstream v0.26.0 still reads one element past the end.
- **Container bounds in `KTrie.cpp` and `CoNgramModel.cpp`**: upstream forms out-of-range iterators and element addresses that a release build never reads. MSVC's debug containers abort on them, so its Debug DLL stopped on the first analysis. A macOS build with `-D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_DEBUG -D_LIBCPP_ABI_BOUNDED_ITERATORS_IN_VECTOR` finds the same places.
- **Debug builds are optimized** (`-O2`): unoptimized Kiwi is unusably slow.

Upstream fixed UTF-8 model paths on Windows itself in v0.23.2; v0.22.2 had regressed them, so check them on every upgrade.

### Model

Studio loads `ModelType::cong` with the whole of `models/cong/base` from the same tag as the library. Take the directory as a set: the language model indexes into `sj.morph`, so a file from another version loads fine and analyzes badly, and `analyze()` throws without `nounchr.mdl`.

### Releasing to ACE Studio

`.github/workflows/ace-build.yml` builds one archive per platform on every push to an `ace/**` branch, with the library, the headers and the model together. To release:

1. Raise `REVISION` in the workflow when the Kiwi version stays the same.
2. Push the tag `ace-<version>-<revision>`. That run also uploads the archives to R2 and prints their SHA-256s.
3. Set the version and both hashes in ACE Studio's `src/3rdparty/KiwiSDK/CMakeLists.txt`.

## Build Commands

### Prerequisites
```bash
git lfs pull                           # Pull model files stored in LFS
git submodule sync
git submodule update --init --recursive
```

### Build (Linux/macOS)
```bash
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo ../
make -j$(nproc)
```

### Key CMake Options
- `KIWI_USE_MIMALLOC` - Use mimalloc allocator (default: OFF in this fork)
- `KIWI_USE_CPUINFO` - Dynamic CPU dispatching (default: ON)
- `KIWI_BUILD_TEST` - Build test suite (default: ON)
- `KIWI_BUILD_CLI` - Build CLI tool (default: ON)
- `KIWI_JAVA_BINDING` - Build Java binding (default: OFF)
- `KIWI_CPU_ARCH` - Override CPU architecture for SIMD selection (required for cross-compilation, e.g., `x86_64` or `arm64`)

### Windows
```bash
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config RelWithDebInfo --target kiwi   # Studio's Release SDK
cmake --build build --config Debug --target kiwi            # Studio's Debug SDK
```

### macOS Universal Binary (for ACE Studio)

Build for both architectures with deployment target 13.0, then combine with lipo.

> **Important**: When cross-compiling for x86_64 on Apple Silicon, you must explicitly set `-DKIWI_CPU_ARCH=x86_64`. This is because `CMAKE_SYSTEM_PROCESSOR` always returns the host architecture (`arm64`), but Kiwi's CMakeLists.txt uses this to select architecture-specific SIMD implementations. Without this flag, the x86_64 build will incorrectly use ARM NEON code paths.

```bash
# Build for ARM64
mkdir build-arm && cd build-arm
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo \
      -DCMAKE_OSX_ARCHITECTURES=arm64 \
      -DCMAKE_OSX_DEPLOYMENT_TARGET=13.0 \
      ../
make -j$(sysctl -n hw.ncpu)
cd ..

# Build for x86_64 (note: KIWI_CPU_ARCH is required for cross-compilation)
mkdir build-x86 && cd build-x86
cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo \
      -DCMAKE_OSX_ARCHITECTURES=x86_64 \
      -DCMAKE_OSX_DEPLOYMENT_TARGET=13.0 \
      -DKIWI_CPU_ARCH=x86_64 \
      ../
make -j$(sysctl -n hw.ncpu)
cd ..

# Combine into universal binary
lipo -create \
     build-arm/libkiwi.0.26.0.dylib \
     build-x86/libkiwi.0.26.0.dylib \
     -output libkiwi.0.26.0.dylib
```

## Testing

### Run All Tests
```bash
cd build
ctest
# or run directly:
./test/kiwi-test
```

### Test Architecture-Specific Implementations
```bash
KIWI_ARCH_TYPE=none ./kiwi-cli-* -m ./models/cong/base -e test.txt
KIWI_ARCH_TYPE=sse2 ./kiwi-cli-* -m ./models/cong/base -e test.txt
KIWI_ARCH_TYPE=avx2 ./kiwi-cli-* -m ./models/cong/base -e test.txt
```

### Run Evaluator (Performance Benchmark)
```bash
./kiwi-evaluator --model ./models/cong/base ./eval_data/* --largest
./kiwi-evaluator --model ./models/cong/base ./eval_data/* --largest --typo 6
```

## Architecture

### Core Components

**Morphological Analysis Flow:**
1. **SwTokenizer** (`src/SwTokenizer.cpp`) - Sentence/word tokenization
2. **KTrie** (`src/KTrie.cpp`) - Trie-based dictionary for morpheme lookup
3. **WordDetector** (`src/WordDetector.cpp`) - Unknown/OOV word detection
4. **Language Models** - Disambiguation:
   - `Knlm.cpp` - N-gram language model
   - `SkipBigramModel.cpp` - Long-distance context
   - `CoNgramModel.cpp` - Context-sensitive n-gram
5. **Combiner** (`src/Combiner.cpp`) - Grammatical rule application
6. **TypoTransformer** (`src/TypoTransformer.cpp`) - Optional typo correction

**Main Classes:**
- `Kiwi` / `KiwiBuilder` (`include/kiwi/Kiwi.h`) - Main API entry points
- `Morpheme`, `Form` - Core data structures

### SIMD Implementations (`src/archImpl/`)

Architecture-specific optimizations with dynamic CPU dispatching:
- `sse2.cpp`, `sse4_1.cpp` - 128-bit SIMD
- `avx2.cpp` - 256-bit SIMD with quantized GEMM
- `avx512bw.cpp` - 512-bit SIMD
- `avx_vnni.cpp` - Vector Neural Network Instructions
- `neon.cpp` - ARM SIMD
- `none.cpp` - Portable fallback

### Public APIs

**C++ API** (`include/kiwi/Kiwi.h`):
```cpp
kiwi::KiwiBuilder builder(modelPath, numThreads, options);
auto kiwi = builder.build();
auto result = kiwi->analyze(text);
```

**C API** (`include/kiwi/capi.h`):
```c
kiwi_builder_h builder = kiwi_builder_init(modelPath, numThreads, options);
kiwi_h kiwi = kiwi_builder_build(builder, NULL, 0);
kiwi_res_h result = kiwi_analyze(kiwi, text);
```

## Key Directories

- `include/kiwi/` - Public headers
- `src/` - Core implementation
- `src/archImpl/` - CPU-specific SIMD implementations
- `src/capi/` - C API bindings
- `test/` - Google Test suite
- `bindings/` - Java and WASM bindings
- `tools/` - CLI tools (runner, evaluator, model builder)
- `models/` - Model files (Git LFS)
- `eval_data/` - Evaluation corpus

## Development Notes

- C++17 standard required
- Model files are stored in Git LFS - run `git lfs pull` after cloning
- Use `KIWI_ARCH_TYPE` environment variable to override CPU architecture detection
- POS tags follow Sejong corpus conventions with extensions (W_URL, W_EMAIL, W_HASHTAG, etc.)
- Irregular forms marked with `-R` (regular) and `-I` (irregular) suffixes
- **Always run tests after patching**: When modifying any logic-related code (especially in `src/`, `src/archImpl/`, or language model files), always build and run the full test suite (`kiwi-test`) before committing to catch regressions early
