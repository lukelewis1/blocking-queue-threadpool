# Blocking Queue & Thread Pool (C++)

A C++20 implementation of core concurrency primitives: a thread-safe bounded blocking queue and a thread pool built on top of it.

## Features

- **BlockingQueue<T>**
    - Thread-safe with `std::mutex` + `std::condition_variable`
    - Bounded capacity (back-pressure)
    - Blocking `push` / `pop`
    - Graceful shutdown via `close()`

- **ThreadPool**
    - Fixed-size worker threads
    - Task submission via `submit()`
    - Uses BlockingQueue for scheduling
    - Clean shutdown with no deadlocks

## Example
```c++
ThreadPool pool(4);

pool.submit([] {
std::cout << "Hello from worker\n";
});

pool.shutdown();
```
## Summary
Implements reliable producer–consumer coordination and thread management in C++, with a focus on correctness, synchronization, and clean shutdown semantics.