# Concurrency

A data race in C++ is undefined behavior, not a rare bug — it can corrupt memory, crash, or silently produce wrong answers depending on optimization level and timing. Treat every piece of shared mutable state as a design decision, not an afterthought.

## Contents
1. State the invariant a lock protects
2. Prefer message passing and immutable data
3. Atomics are not a shortcut
4. Avoiding deadlock
5. Tooling catches what review can't
6. Before / after

## 1. State the invariant a lock protects

- A `std::mutex` protects an invariant across one or more variables, not "this variable." Name the lock and the data it guards so the relationship is visible: a `mutable std::mutex mutex_;` next to the `std::vector<Order> pending_orders_;` it protects, ideally wrapped together so the association can't be missed.
- Use `std::lock_guard`/`std::scoped_lock` (never manual `lock()`/`unlock()`) so the lock releases on every exit path, including exceptions — this is RAII applied to synchronization, same principle as `ownership-and-memory.md`.
- Hold a lock for the shortest scope that preserves correctness. Don't do I/O, logging, or a call into unrelated code while holding a lock meant to protect a small piece of state — it turns an unrelated slow operation into contention for everyone else waiting on that lock.

## 2. Prefer message passing and immutable data

- The simplest way to avoid a data race is to not share mutable state: pass immutable data between threads, or hand ownership of a value to exactly one thread at a time (a `unique_ptr` moved into a work queue).
- A thread-safe queue (or a library like a work-stealing executor) that threads push to and pop from, rather than threads reading and writing shared fields directly, confines the locking to one well-tested component instead of scattering it through business logic.
- Prefer `std::jthread` (C++20) over `std::thread` — it joins automatically in its destructor, so a forgotten `.join()`/`.detach()` can't leave a joinable thread destroyed out from under a running function (which terminates the program).

## 3. Atomics are not a shortcut

- `std::atomic<T>` makes individual reads/writes to a single variable race-free, but does **not** make a sequence of operations on it atomic. `counter.fetch_add(1)` is fine; `if (counter.load() == 0) counter.store(1);` is a race between the load and the store even though each half is atomic.
- Default to `std::memory_order_seq_cst` (the default if you don't specify one). Relaxed, acquire, or release orderings are a deliberate, measured optimization for a proven hot path — pick them only with a stated reason for why the weaker ordering is still correct, since that reasoning is exactly the kind of thing that belongs in a comment (see readable-code's `cpp.md`).
- An atomic flag is not a substitute for a mutex when more than one piece of state must change together consistently.

## 4. Avoiding deadlock

- Acquire multiple locks in a single, consistent global order everywhere in the codebase. Two threads locking mutex A then B, and B then A, respectively, is the classic deadlock — fix it by always locking in the same order (e.g., by address, or by a defined hierarchy), or use `std::scoped_lock(a, b)`, which locks multiple mutexes atomically without ordering risk.
- Never call back into code you don't control while holding a lock — a callback that tries to re-acquire the same lock deadlocks against yourself.
- Prefer a single mutex protecting a coherent chunk of related state over many fine-grained mutexes, until profiling shows contention actually requires splitting it. Fine-grained locking multiplies the ordering surface for deadlock without a proven benefit.

## 5. Tooling catches what review can't

- Run ThreadSanitizer (`-fsanitize=thread`) on the test suite in CI. Data races are often timing-dependent and won't reproduce reliably under manual review or even repeated manual testing — this is covered further in `build-and-tooling.md`.
- A passing test suite without TSan proves nothing about race-freedom; a clean TSan run on real concurrent exercise of the code is the actual evidence.

## 6. Before / after

Before:

```cpp
class Counter {
public:
    void increment() { count++; }              // data race if called from multiple threads
    int get() const { return count; }
private:
    int count = 0;
};
```

After:

```cpp
class Counter {
public:
    void increment() { count_.fetch_add(1, std::memory_order_relaxed); }
    int get() const { return count_.load(std::memory_order_relaxed); }
private:
    std::atomic<int> count_ = 0;
};
```

`count++` on a plain `int` is a read-modify-write with no synchronization — concurrent calls race and can lose increments or trigger undefined behavior. `std::atomic<int>` with `fetch_add` makes each increment indivisible; relaxed ordering is safe here specifically because nothing else needs to be ordered relative to the counter.
