# Ownership and Memory

The core discipline of C++: every resource (heap memory, a file handle, a socket, a mutex) has exactly one owner responsible for releasing it, and that responsibility should be visible in the type, not documented in a comment.

## Contents
1. The ownership hierarchy
2. Smart pointers, chosen deliberately
3. Move semantics
4. Avoiding dangling references
5. Rule of Zero
6. Before / after

## 1. The ownership hierarchy

Pick the cheapest option that works, in this order:

1. **A plain value or container on the stack.** `std::string`, `std::vector<T>`, a struct. No allocation decision to make — RAII handles it.
2. **A `unique_ptr<T>`** when you need heap allocation (polymorphism, a large object, an optional member) and ownership is exclusive. This is the default for owned heap state.
3. **A `shared_ptr<T>`** only when lifetime is genuinely shared across multiple owners with no single place that's "done first" — a cache entry referenced by several subsystems, for example. Reaching for `shared_ptr` because you're unsure who owns something is a sign to figure out who owns it, not to share it.
4. **A raw pointer or reference** for a non-owning view: a parameter that just needs to read or call into an object it doesn't control the lifetime of. `T*` for "optional, observes"; `T&` for "required, observes."

A codebase with raw `new`/`delete` pairs outside of a handful of low-level allocator/container implementations has an ownership bug waiting — someone will eventually miss a path that frees, or free twice.

## 2. Smart pointers, chosen deliberately

```cpp
std::unique_ptr<Connection> open_connection(const std::string& host);

void process(const Connection& conn);          // observes, doesn't own, must outlive the call
void process(Connection* maybe_conn);          // same, but optional

std::shared_ptr<CacheEntry> get_or_create(const std::string& key);  // genuinely shared ownership
```

- `make_unique`/`make_shared` over `new` directly — exception-safe, and states intent in one call.
- `shared_ptr` reference-counting isn't free. Don't default to it for convenience; it hides who's actually responsible for the object's lifetime and can create accidental cycles that leak (break them with `weak_ptr` where a back-reference is needed).
- A function that takes a `unique_ptr<T>` by value and doesn't reassign it is taking ownership — that's the signature's job, no comment needed. A function that takes `const unique_ptr<T>&` almost always should have taken `const T&` or `T*` instead; it doesn't need to know *how* the caller owns it.

## 3. Move semantics

- Moving is the mechanism that makes "return by value" and "pass sinks by value" cheap. Implement move constructor/assignment (or take the compiler-generated ones via Rule of Zero, section 5) for any type that owns a resource.
- `std::move` doesn't move anything — it's a cast that makes a lvalue eligible for the move overload. Use it at the call site when you're done with a value and handing it off: `container.push_back(std::move(order));`.
- After a value has been moved from, it's valid but unspecified — don't read it again except to reassign or destroy it. Don't write code that depends on what's left behind.
- Return locals by value, always. Named Return Value Optimization and mandatory copy elision (C++17) mean there's no reason to pass an out-parameter instead.

## 4. Avoiding dangling references

The most common serious C++ bug: a reference, pointer, `string_view`, or `span` outlives the object it refers to.

- Never return a reference or pointer to a local variable, or to a parameter passed by value.
- Be careful with `string_view`/`span` across a call boundary that might reallocate: `std::string_view sv = s; s += "more";` can invalidate `sv`. A view is only as good as the lifetime of the thing it views — hold the owning object as long as the view is used.
- Storing a reference or raw pointer as a class member couples that object's lifetime to something external the class doesn't control. Prefer storing a value or a `shared_ptr` if the referenced object must outlive the holder in a way that isn't obviously scoped, or document the required lifetime where no type can express it (this is one of the few places a comment is the right tool — see the readable-code `cpp.md` reference).
- Iterators and references into a container can be invalidated by mutation (`vector` reallocation, `erase`, rehashing in unordered containers). Don't hold one across a call that might mutate the container.

## 5. Rule of Zero

- Prefer types that own nothing directly needing custom cleanup — compose them from members that already manage their own resources (`std::string`, `std::vector`, `std::unique_ptr`). Then you write *none* of the five special member functions (destructor, copy/move constructor, copy/move assignment); the compiler-generated ones are correct by construction.
- If a type does need a custom destructor, follow the **Rule of Five**: define (or explicitly `= default`/`= delete`) the destructor, copy constructor, copy assignment, move constructor, and move assignment together. Defining only the destructor silently disables moves and leaves copies doing the wrong thing.
- `= delete` the copy constructor/assignment on a type that should never be copied (a mutex wrapper, a unique handle) instead of leaving a comment saying "don't copy this" — the compiler then rejects it at the call site.

## 6. Before / after

Before:

```cpp
class Buffer {
public:
    Buffer(size_t size) {
        data = new char[size];  // caller never frees this directly
        len = size;
    }
    ~Buffer() { delete[] data; }
    // copy constructor not defined -- compiler default does a shallow copy, which double-frees!
    char* data;
    size_t len;
};
```

After:

```cpp
class Buffer {
public:
    explicit Buffer(size_t size) : data_(std::make_unique<char[]>(size)), len_(size) {}

private:
    std::unique_ptr<char[]> data_;
    size_t len_;
};
```

The compiler-generated copy constructor on the first version does a shallow pointer copy, so destroying either copy frees memory the other still points to — a double-free that only shows up at runtime, on some inputs. The second version has no custom destructor, no custom copy/move, and no double-free: `unique_ptr` makes the type non-copyable by default and moves it correctly for free (Rule of Zero).
