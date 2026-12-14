---
name: threading
description: "Apply Delphi threading conventions."
---

# Threads and Multi-Threading

Threads are essential for keeping the UI responsive and processing data in parallel. Delphi offers `TThread`, PPL (`TTask`, `TParallel.For`, `TFuture<T>`) and synchronization primitives.

### Golden Rule

> **NEVER access visual components (VCL/FMX) directly from a secondary thread.**
> Use `TThread.Synchronize` (blocking) or `TThread.Queue` (non-blocking) to update the UI.

### Threading Approaches

| Approach | When to Use |
|-----------|-------------|
| `TThread.CreateAnonymousThread` | Simple, one-shot tasks |
| `TTask.Run` (PPL) | Modern way, managed pool |
| `TParallel.For` | Parallel loop in independent collections |
| `TFuture<T>` | Asynchronous result with return value |
| `TThread` (inheritance) | Permanent workers, queues, servers |

### Thread-Safety

- **`TCriticalSection`** — Classic critical section (`Enter`/`Leave` ALWAYS in `finally`)
- **`TMonitor`** — Native object lock (`Enter`/`Exit`)
- **`TInterlocked`** — Atomic operations (`Increment`, `Decrement`, `Exchange`)
- **`TThreadList<T>`** — Thread-safe list with `LockList`/`UnlockList`
- **`TMultiReadExclusiveWriteSynchronizer`** — Cache: multiple reads, few writes
- **`TThreadedQueue<T>`** — Thread-safe queue for Producer-Consumer

### Threading Anti-Patterns

- ❌ Access VCL/FMX directly from secondary thread
- ❌ `Sleep()` in the main thread (freezes the UI!)
- ❌ `FreeOnTerminate := True` + `WaitFor` (crash!)
- ❌ Access shared variables without locking
- ❌ Ignore exceptions in threads (they are silent!)
- ❌ `TCriticalSection.Leave` outside `finally`
