# Performance

C++ is chosen when performance matters, but most performance work is invisible in the final code: the type is right, the allocation is avoided, the copy never happens. Measure before optimizing anything beyond these defaults.

## Contents
1. Measure first
2. Copies and allocations
3. Parameter passing
4. Cache and data layout
5. Compiler help
6. Before / after

## 1. Measure first

- Profile before changing anything for performance reasons. A profiler (`perf`, VTune, Instruments) or a micro-benchmark (Google Benchmark) tells you where time actually goes; intuition about hot paths is frequently wrong.
- Optimize the algorithm before the constant factor. An O(n log n) sort beats a hand-tuned O(n²) one regardless of how well the inner loop is written.
- Don't hand-optimize code that isn't on a measured hot path. It costs readability for a gain nobody will see; the "clarity over cleverness" rule in readable-code applies in full here.

## 2. Copies and allocations

- An unnecessary copy of a large object (`std::string`, `std::vector`, a struct with several members) in a loop or a frequently-called function is the single most common C++ performance bug. Pass by `const&` to read, move to transfer ownership, and let Return Value Optimization handle returns (see `ownership-and-memory.md`).
- `reserve()` a `vector`/`string`'s capacity when the final size is known or estimable, to avoid repeated reallocation and copying as it grows.
- Avoid allocating inside a hot loop. Build a buffer once outside the loop and reuse it, or use a small-buffer-optimized type (`std::string`'s SSO, `boost::small_vector`) when sizes are usually small.
- `emplace_back`/`emplace` construct in place; `push_back`/`insert` with a temporary construct-then-move. Prefer `emplace_*` when constructing a new element directly in the container.

## 3. Parameter passing

- Small, trivially-copyable types (built-ins, a small struct of a few words) pass by value — copying is cheaper than the indirection of a reference.
- Larger types that the function only reads pass by `const&`.
- A "sink" parameter — the function stores it or moves from it — passes by value, and the caller's argument is moved in: `void set_name(std::string name) { name_ = std::move(name); }`. This gives the caller the choice: pass an lvalue (copies once) or an rvalue/`std::move` (moves, no copy).
- Avoid output parameters when a return value (possibly `std::optional`/`std::expected`, or a struct of several values) works — modern compilers elide the copy, and the signature stays honest about what the function produces.

## 4. Cache and data layout

- Prefer contiguous containers (`std::vector`, `std::array`) over node-based ones (`std::list`, `std::map`) by default. Cache-friendly sequential access usually beats the asymptotic complexity advantage of a node-based structure for realistic sizes; reach for `std::deque`/`std::map`/`std::unordered_map` when their specific guarantees (stable addresses, ordered iteration, O(1) point lookup at large scale) are the actual requirement.
- Structure-of-arrays over array-of-structures when a hot loop only touches one or two fields of many — it avoids pulling unused fields into cache alongside the ones that matter.
- Be deliberate about `unordered_map` vs `map`: hashing has overhead per lookup but is O(1) amortized; a sorted `map`/`vector` is O(log n) but cache-friendlier for small sizes, and gives you ordered iteration for free.

## 5. Compiler help

- Build the performance-measured configuration with optimizations on (`-O2`/`-O3`, Release) before trusting any benchmark — debug builds are not representative.
- Mark functions `constexpr` where the computation is genuinely compile-time-capable, so the compiler can fold it away entirely.
- `[[likely]]`/`[[unlikely]]` (C++20) on a branch only after profiling shows the compiler's own branch prediction is wrong for your workload — don't guess.
- Link-time optimization (LTO) and profile-guided optimization (PGO) are project-level build settings, not code-level changes; reach for them once the algorithmic and data-layout work above is done.

## 6. Before / after

Before:

```cpp
std::vector<std::string> format_all(const std::vector<Order>& orders) {
    std::vector<std::string> result;
    for (int i = 0; i < orders.size(); i++) {
        std::string s = format_order(orders[i]); // copies Order into format_order by value
        result.push_back(s);                     // copies s into the vector
    }
    return result;
}

std::string format_order(Order o) {  // takes Order by value -- copies the whole struct
    return o.id + ": " + std::to_string(o.total);
}
```

After:

```cpp
std::vector<std::string> format_all(const std::vector<Order>& orders) {
    std::vector<std::string> result;
    result.reserve(orders.size());
    for (const auto& order : orders) {
        result.push_back(format_order(order));
    }
    return result;
}

std::string format_order(const Order& order) {
    return order.id + ": " + std::to_string(order.total);
}
```

`format_order` takes a `const&` instead of copying the whole `Order`; `reserve` avoids repeated reallocation as `result` grows; `push_back(format_order(order))` moves the returned string into the vector instead of copying it. None of this changed what the code says — it changed what it does at runtime.
