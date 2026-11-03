# Module 08 — Multithreading & Concurrency
**Topics 33–37 | Correctness under simultaneous execution**

## 33. Process vs thread and Java thread lifecycle
A process has its own address space and resources. Threads are execution paths within a process and share process memory, while each thread has its own stack and execution state.

Java Thread.State values:
- NEW: created, not started.
- RUNNABLE: executing or eligible to run (Java does not expose a separate RUNNING state).
- BLOCKED: waiting to acquire a monitor lock.
- WAITING: waiting indefinitely for another action.
- TIMED_WAITING: waiting for a bounded time.
- TERMINATED: execution completed.

Thread states are JVM-level states, not a perfect map to OS scheduler states.

## 34. Thread creation, Runnable and Callable
Prefer separating work from thread management:

```java
Runnable task = () -> System.out.println("work");
Thread thread = new Thread(task);
thread.start(); // schedules a new thread
```

Calling `run()` directly is an ordinary method call on the current thread.

- Runnable: no result; cannot declare checked exceptions in its method signature.
- Callable<V>: returns a result and can throw checked exceptions.
- Future<V>: represents an asynchronous result; `get()` may block.

For managed applications, prefer ExecutorService over manually creating many threads.

## 35. Synchronization, locks and race conditions
A **race condition** occurs when correctness depends on unpredictable timing/interleaving of operations. A **critical section** accesses shared state that must be coordinated.

```java
class Counter {
    private int value;
    synchronized void increment() { value++; }
    synchronized int get() { return value; }
}
```

A synchronized instance method locks the object's monitor; a static synchronized method locks the Class object. A synchronized block can lock a chosen monitor.

Monitor synchronization provides:
- Mutual exclusion for code guarded by the same lock.
- A happens-before relationship: unlock happens-before a later lock on the same monitor.

`ReentrantLock` provides explicit lock/unlock, tryLock, interruptible acquisition and optional fairness. Always unlock in finally.

Deadlock requires a cycle of threads waiting for locks. Reduce risk by using a consistent lock order, short critical sections and avoiding unnecessary nested locks.

## 36. volatile, atomic variables and thread safety
**Visibility:** one thread's write becomes visible to another under a valid synchronization relationship.
**Atomicity:** an operation happens as one indivisible unit.
**Ordering:** compiler/CPU/JVM reorderings must respect the Java Memory Model.

`volatile` provides visibility and ordering guarantees for reads/writes to that variable, but does not make compound operations atomic:

```volatile int count = 0;
count++; // read + add + write; not atomic
```

Use AtomicInteger for atomic updates:

```AtomicInteger count = new AtomicInteger();
count.incrementAndGet();
```

Atomic classes commonly use compare-and-set (CAS). CAS loops can retry under contention; atomic does not mean lock-free in every possible implementation or operation.

Thread safety strategies:
- Immutability.
- Thread confinement.
- Synchronization/locks.
- Atomic variables.
- Concurrent collections.
- Message passing.

## 37. ExecutorService, thread pools, Future and CompletableFuture
An Executor separates task submission from thread management.

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
try {
    Future<Integer> future = pool.submit(() -> 40 + 2);
    System.out.println(future.get());
} finally {
    pool.shutdown();
}
```

A thread pool reuses workers and controls concurrency. Production pool sizing should consider CPU vs blocking workload, queue capacity, rejection policy, latency and downstream limits. Some Executors factory methods use unbounded queues or thread creation policies; configure ThreadPoolExecutor deliberately for services.

**Future** represents a result but has limited composition. **CompletableFuture** supports chaining and combining asynchronous stages:

```java
CompletableFuture.supplyAsync(() -> loadUser(id), executor)
    .thenApply(User::name)
    .exceptionally(error -> "unknown");
```

Use explicit executors when execution placement matters. Async stages without an executor commonly use the ForkJoin common pool. Handle exceptions and cancellation deliberately; cancellation does not always stop underlying work.

## Interview checklist
- Process vs thread; Java thread states.
- start() vs run(); Runnable vs Callable.
- synchronized monitor and happens-before.
- volatile vs atomic vs synchronized.
- Race condition, deadlock, starvation and livelock.
- ExecutorService vs raw threads; Future vs CompletableFuture.
- How to size and bound a production thread pool?

## Rapid revision
- Shared mutable state is the main source of concurrency bugs.
- volatile gives visibility/order, not compound-operation atomicity.
- synchronized provides mutual exclusion and happens-before.
- Use executors to manage tasks; bound queues and define rejection behaviour.
