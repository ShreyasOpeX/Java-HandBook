# Module 09 — JVM Internals
**Topics 38–42 | Runtime memory, loading, GC and performance**

## 38. JVM architecture and runtime data areas
A simplified JVM includes class loading, runtime memory areas, execution engine and native interface/libraries.

Runtime areas:
- **Heap:** shared area where objects and arrays are allocated; managed by garbage collection.
- **Java stacks:** one per thread; contain frames for method calls, local variables and operand stacks.
- **PC register:** per-thread pointer to the current JVM instruction (conceptually).
- **Native method stack:** supports native method execution; implementation details vary.
- **Method area:** specification-level area for class-level structures, runtime constant pools and method data. HotSpot uses implementation structures such as Metaspace for class metadata.

Each method call creates a stack frame. Deep recursion can cause StackOverflowError. Heap exhaustion can cause OutOfMemoryError, but OOM may also occur in other memory areas.

## 39. Class loading and ClassLoader hierarchy
Class loading brings a class definition into the JVM. The main lifecycle phases are:
1. **Loading:** locate bytes and create the runtime class representation.
2. **Linking:** verification, preparation (static fields get default values) and resolution of symbolic references.
3. **Initialization:** execute static initializers and explicit static field initializers.

Parent delegation is the common class-loader model: a loader asks its parent first, reducing duplicate loading of core classes. Common loaders in modern Java include bootstrap, platform and application loaders. Custom loaders are useful for plugin systems, application servers and isolation.

Class identity is based on the binary name **and** defining class loader. Two classes with the same name loaded by different defining loaders are distinct types.

## 40. Stack vs heap and object memory allocation

| Stack | Heap |
|---|---|
| Per-thread frames | Shared runtime area |
| Method-local execution state | Objects and arrays |
| Frames removed as calls return | Objects reclaimed when unreachable |
| Deep recursion can overflow | Large allocation pressure can exhaust heap |

Do not oversimplify by saying every local variable is always on the stack or every object always lives on heap in physical memory. The Java specification describes runtime areas and observable behaviour; JIT escape analysis may eliminate allocations or scalar-replace objects.

**Escape analysis** determines whether an object is accessible outside a method/thread scope. It can enable optimizations such as scalar replacement and lock elimination.

## 41. Garbage collection and GC algorithms
Garbage collection reclaims memory occupied by objects that are no longer reachable from GC roots. Typical roots include live thread stacks, static references and JNI references.

Conceptual techniques:
- **Mark-sweep:** mark reachable objects, then reclaim unmarked space; can fragment memory.
- **Mark-compact:** move live objects together to reduce fragmentation.
- **Copying:** copy live objects from one region to another; useful when most objects die young.
- **Generational collection:** exploits the observation that many objects die young; young and old regions may be collected differently.

Common HotSpot collectors include Serial, Parallel, G1, ZGC and Shenandoah (availability and characteristics depend on JDK/vendor/version). G1 is a common general-purpose default on many modern server JDK configurations; verify the actual runtime configuration rather than assuming.

GC is not deterministic. `System.gc()` is only a request/hint and may be ignored. Finalization is deprecated and unreliable; use try-with-resources for deterministic release of external resources.

## 42. JIT compiler, memory leaks and performance
The JIT compiler profiles and optimizes frequently executed code. Common optimizations include method inlining, escape analysis, loop optimizations and speculative optimizations, subject to JVM implementation.

A Java **memory leak** occurs when objects are no longer useful but remain reachable. Common causes:
- Static collections retaining entries.
- Unbounded caches.
- Listeners not deregistered.
- ThreadLocal values retained by long-lived threads.
- Class-loader retention in redeployable environments.
- Unclosed resources holding native memory or handles.

Troubleshooting:
1. Confirm symptoms with metrics (heap, allocation rate, GC pause/time, thread count).
2. Capture heap dump and inspect dominator tree/retained size.
3. Use Java Flight Recorder (JFR), Mission Control and GC logs.
4. Profile CPU and allocation hotspots before optimizing.
5. Load test the fix and compare.

Useful tools: `jcmd`, `jstack`, `jmap` (availability varies), JFR, VisualVM and Java Mission Control.

## Interview checklist
- Heap vs stack vs method area.
- Class loading phases and parent delegation.
- How class-loader identity affects type identity.
- Mark-sweep vs mark-compact vs copying.
- Why GC cannot reclaim a logically unused but reachable object.
- How to investigate a memory leak or high GC pause.

## Rapid revision
- Heap is shared; stacks are per-thread.
- Class lifecycle: loading → linking → initialization.
- GC follows reachability from roots.
- JIT optimizes hot code at runtime.
- Memory leaks can occur in garbage-collected languages when references are retained.
