---
name: cpp-expert
description: Use when designing, writing, or reviewing C++ code — libraries, services, CLIs, embedded or game/engine code, on any standard from C++11 up — including ownership and memory management, choosing modern language features over legacy idioms, concurrency, performance on hot paths, and build/tooling setup (CMake, warnings, sanitizers, formatting). Covers architecture and idiom decisions, not code formatting.
---

# C++ Expert

Expert C++ isn't measured by how much of the standard it uses — it's measured by how much the type system is doing on the author's behalf. Ownership, lifetime, exhaustiveness, and invariants should live in types and signatures, not in comments the compiler can't check. That's also why expert C++ and *readable* C++ are the same goal: a `std::unique_ptr<T>` return type, a `const&` parameter, and a `std::expected<T, E>` return value each replace a paragraph of prose with something the compiler enforces.

This skill covers **architecture and idiom decisions**. For code-level style within a file — naming, header hygiene, const-correctness, and exactly when a C++ comment is justified — read the sibling `readable-code` skill's `references/cpp.md` instead. Read both when the task spans both levels; neither duplicates the other.

## Read the matching reference before acting

| Situation | Read |
|---|---|
| Choosing between stack, smart pointer, raw pointer, or reference; designing move semantics; avoiding dangling references and use-after-free | `references/ownership-and-memory.md` |
| Picking modern language features — concepts, ranges, coroutines, structured bindings, `std::optional`/`variant`/`expected` — over the legacy idiom they replace | `references/modern-idioms.md` |
| Writing or reviewing code on a hot path: allocations, copies, cache behavior, inlining, when to actually measure instead of guess | `references/performance.md` |
| Writing concurrent code: threads, atomics, mutexes, avoiding data races and deadlocks | `references/concurrency.md` |
| Setting up or reviewing a CMake project, compiler warning levels, sanitizers, formatting/linting, and unit tests | `references/build-and-tooling.md` |

Read every reference relevant to the task — "design this service's connection pool" touches ownership, concurrency, and performance, not just one row. A narrow task ("switch this to `std::optional`") only needs modern-idioms.md.

## Quick checklist

The highest-leverage items across all five references, for a fast gut-check before deeper review:

- **Ownership**: every resource owned by exactly one value, container, or smart pointer — no bare `new`/`delete`; raw pointers and references mean "observes, doesn't own"; functions return by value and let moves make it cheap.
- **Idioms**: range-based `for` and standard algorithms over manual index loops; `std::optional`/`variant`/`expected` over sentinel values and error-code out-parameters; concepts over unconstrained templates with assumed requirements.
- **Performance**: nothing measured before it's optimized; large objects passed by `const&`, sinks passed by value and moved; no unnecessary copies in a loop; allocations kept off hot paths.
- **Concurrency**: every piece of shared mutable state behind a lock or atomic with a stated invariant; locks acquired in a consistent order everywhere; no data races — "it usually works" is not correctness.
- **Build**: warnings treated as errors (`-Wall -Wextra -Wpedantic -Werror` or `/W4 /WX`); sanitizers (ASan, UBSan, TSan) run in CI, not just locally; `clang-format`/`clang-tidy` enforced so style isn't a review topic; a real unit test suite (GoogleTest/Catch2/doctest) exercising the public API.

Each bullet is the one-line version — the matching reference has the reasoning, the failure mode it prevents, and a runnable example.
