# Modern Idioms

Pick the modern standard-library feature over the legacy idiom it replaces. Each one moves information that used to live in a comment or a convention into something the compiler checks.

## Contents
1. Optional, variant, and expected over sentinels
2. Concepts over unconstrained templates
3. Ranges and algorithms over manual loops
4. Structured bindings
5. Coroutines for async code
6. Enum class over plain enum or int
7. Before / after

## 1. Optional, variant, and expected over sentinels

- `std::optional<T>` for "may not have a value." Replaces `-1`, `nullptr`, `""`, or a bool out-parameter plus the real value — and replaces the comment that would otherwise explain what the sentinel means.
- `std::variant<A, B, C>` for "is exactly one of these kinds," checked with `std::visit` or `std::get_if`. Replaces a type-tag `enum` plus a `union` or `void*`, where the reader has to trust an unenforced invariant between the tag and the payload.
- `std::expected<T, E>` (C++23; use `tl::expected` or a project `Result<T, E>` on earlier standards) for "succeeds with a value or fails with a reason," where failure is routine — parsing, I/O, validation. Replaces an error-code return plus an out-parameter, which a caller can silently ignore.
- Reserve exceptions for failures that are genuinely exceptional and rare, not for routine control flow — throwing across a tight loop or a parser's normal "invalid input" path is both slower and harder to follow than returning `expected`.

## 2. Concepts over unconstrained templates

- A template parameter's real requirements belong in a `concept`, checked by the compiler at the call site, not in a comment above the template or a cryptic error three layers deep in `enable_if` SFINAE.

```cpp
template <typename T>
concept Comparable = requires(T a, T b) { { a < b } -> std::convertible_to<bool>; };

template <Comparable T>
T max_of(T a, T b) { return a < b ? b : a; }
```

- Standard concepts (`std::integral`, `std::ranges::range`, `std::invocable`) cover most needs — write a custom one only when the standard library doesn't have it.
- `if constexpr` over tag dispatch or tangled SFINAE for compile-time branching, when a concept-constrained overload isn't a better fit.

## 3. Ranges and algorithms over manual loops

- `std::ranges` algorithms compose and read left-to-right: `auto overdue = orders | std::views::filter(is_overdue) | std::views::transform(to_summary);` states the pipeline directly, versus a loop with an accumulator the reader has to simulate.
- Reach for `std::ranges::find_if`, `std::ranges::sort`, `std::ranges::any_of`/`all_of`/`none_of` before writing the equivalent loop by hand — the algorithm name is the comment a hand-written loop would otherwise need.
- A hand-written loop is still the right call when the logic genuinely doesn't map to one algorithm, or when a beginner-readable linear scan is clearer than a composed pipeline for the team maintaining the code — clarity over cleverness applies here too.

## 4. Structured bindings

- Unpack pairs, tuples, and aggregate structs at the point of use: `for (const auto& [id, order] : orders_by_id)`, `auto [it, inserted] = my_map.try_emplace(key, value);`. This removes `.first`/`.second` and positional `std::get<0>` noise that forces the reader to cross-reference a type definition.
- Name the bindings for what they mean (`id`, `order`), not generically (`k`, `v`) once the loop body does anything beyond a one-line printout.

## 5. Coroutines for async code

- `co_await`/`co_return` (C++20) with a library like `cppcoro` or a project's task type turns a callback pyramid or a hand-rolled state machine into code that reads top-to-bottom like synchronous code, while still being asynchronous.
- Don't introduce coroutines for code that's already a straightforward synchronous call — they add a layer of indirection (allocators, frame lifetime rules) that should buy you something in exchange, usually non-blocking I/O.
- Be deliberate about the awaited task's lifetime; a dangling reference captured by a coroutine lambda is the coroutine version of the dangling-reference problem in `ownership-and-memory.md`.

## 6. Enum class over plain enum or int

- `enum class Status { Pending, Shipped, Delivered };` over a plain `enum` or raw `int` constants. It's scoped (`Status::Shipped`, not a bare name polluting the enclosing scope) and doesn't implicitly convert to `int`, so a `switch` that's missing a case is a compiler warning (with `-Wswitch`) instead of a silent fallthrough.
- An exhaustive `switch` over an `enum class` with no `default` case, plus `-Wswitch` as an error, makes "did I handle every status?" a compile-time guarantee instead of something a comment has to promise.

## 7. Before / after

Before:

```cpp
int find_user_age(const std::string& name, int* age_out) {
    for (int i = 0; i < users.size(); i++) {
        if (users[i].name == name) {
            *age_out = users[i].age;
            return 0; // found
        }
    }
    return -1; // not found
}
```

After:

```cpp
std::optional<int> find_user_age(const std::string& name) {
    auto it = std::ranges::find(users, name, &User::name);
    if (it == users.end()) return std::nullopt;
    return it->age;
}
```

The sentinel return code and out-parameter are gone; the return type says "might not find one" directly, and a caller can't forget to check it the way an ignored `int` return value allows.
