# Build and Tooling

Most C++ bugs that tooling could catch for free still ship, because the warning wasn't an error, the sanitizer wasn't in CI, or the formatter wasn't enforced. Set these up once per project; they pay for themselves immediately.

## Contents
1. CMake project structure
2. Warnings as errors
3. Sanitizers
4. Formatting and linting
5. Testing
6. Before / after

## 1. CMake project structure

- Organize by target, one `CMakeLists.txt` per library/binary, with a top-level one that adds subdirectories — mirrors "organize by component" from the general readable-code principles, applied to a build graph.
- Use `target_link_libraries`, `target_include_directories`, and `target_compile_features` with `PUBLIC`/`PRIVATE`/`INTERFACE` scoping, never global `include_directories`/`link_libraries` — scoping makes a target's actual dependencies visible instead of implicit through global state.
- Set the C++ standard per target with `target_compile_features(mylib PUBLIC cxx_std_20)` (or `CXX_STANDARD` property), not a global flag — explicit about what each target requires.
- Fetch dependencies with `FetchContent` or a package manager (vcpkg, Conan) rather than vendoring source or requiring manual pre-installation — reproducible builds for every contributor and CI.

## 2. Warnings as errors

- Minimum baseline: `-Wall -Wextra -Wpedantic -Werror` (GCC/Clang) or `/W4 /WX` (MSVC), on every target, from the start of a project — retrofitting this onto a large warning-ridden codebase later is far more painful than starting clean.
- Add `-Wshadow` (catches a local hiding an outer variable) and `-Wconversion`/`-Wsign-conversion` (catches silent narrowing and signed/unsigned mismatches) — both catch real bugs that compile silently otherwise.
- Treat a new warning introduced by a change as a build failure, not a follow-up task. A warning ignored today is a bug shipped later.

## 3. Sanitizers

- AddressSanitizer (`-fsanitize=address`) catches use-after-free, heap buffer overflow, and most of the memory bugs section `ownership-and-memory.md` exists to prevent by design — run it on the test suite in CI as a second line of defense.
- UndefinedBehaviorSanitizer (`-fsanitize=undefined`) catches signed integer overflow, null-pointer dereference, misaligned access, and other UB that compiles cleanly and often runs "fine" until a different compiler or optimization level breaks it.
- ThreadSanitizer (`-fsanitize=thread`) catches data races; see `concurrency.md`. Run it as a separate CI job — it can't be combined with ASan in the same binary.
- Run sanitized builds in CI, not just locally. A developer running a debug build without sanitizers locally will not see what CI with ASan/UBSan/TSan enabled will catch.

## 4. Formatting and linting

- `.clang-format` committed to the repo root, enforced in CI (`clang-format --dry-run --Werror`), so formatting is never a review comment — nobody debates brace placement once the tool decides it.
- `.clang-tidy` with a curated check set (`bugprone-*`, `performance-*`, `modernize-*`, `cppcoreguidelines-*` as a starting point) catches the kind of issue these reference files describe — a raw `new`, a missing `override`, a function that should be `const` — before a human reviewer has to.
- Run both in a pre-commit hook or CI gate, not as an optional step a contributor might skip.

## 5. Testing

- A real unit test framework (GoogleTest, Catch2, or doctest) over hand-rolled `assert`-and-print scripts — gets you test discovery, fixtures, parameterized tests, and CI-readable output for free.
- Test the public API/behavior, not internals — a test suite that breaks every time an implementation detail changes (not a behavior) will be ignored or deleted under pressure instead of fixed.
- Pair functional tests with the sanitizers above: a test that exercises a code path with ASan/UBSan/TSan enabled catches classes of bug that assertions on return values alone never will.
- For libraries intended for reuse, a small example/smoke-test binary that links and calls the public API is cheap insurance against an ABI or linkage break that unit tests running in the same binary wouldn't catch.

## 6. Before / after

Before (a `CMakeLists.txt` with no safety net):

```cmake
cmake_minimum_required(VERSION 3.16)
project(MyLib)
add_executable(mylib main.cpp order.cpp connection.cpp)
```

After:

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyLib LANGUAGES CXX)

add_library(mylib_core order.cpp connection.cpp)
target_compile_features(mylib_core PUBLIC cxx_std_20)
target_compile_options(mylib_core PRIVATE -Wall -Wextra -Wpedantic -Werror -Wshadow -Wconversion)

if(ENABLE_SANITIZERS)
    target_compile_options(mylib_core PUBLIC -fsanitize=address,undefined)
    target_link_options(mylib_core PUBLIC -fsanitize=address,undefined)
endif()

add_executable(mylib main.cpp)
target_link_libraries(mylib PRIVATE mylib_core)

enable_testing()
add_subdirectory(tests)
```

The core logic is a library target separate from the executable, so tests can link against it directly; warnings are errors; sanitizers are a build option CI turns on; the standard is declared explicitly instead of assumed from the default toolchain.
