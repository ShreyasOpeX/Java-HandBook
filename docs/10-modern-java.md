# Module 10 — Modern Java (11–21)
**Topics 43–46 | Language and runtime improvements**

## 43. var, records and sealed classes
**Local variable type inference (`var`) — Java 10:** the compiler infers a local variable's static type from its initializer. It is not dynamic typing.

```java
var names = new ArrayList<String>(); // inferred ArrayList<String>
```

Cannot use var for fields, method parameters or return types. It requires an initializer and should improve readability, not hide important types.

**Records — Java 16 final:** concise data-carrier classes.

```java
public record Point(int x, int y) { }
```

The compiler supplies accessors, canonical constructor, equals, hashCode and toString. Records are shallowly immutable: component fields are final, but referenced mutable objects can still change. Compact constructors can validate/normalize inputs.

**Sealed classes — Java 17 final:** restrict which classes/interfaces may extend or implement a type using `permits`. Direct subclasses must be declared final, sealed or non-sealed.

Use records for transparent data carriers and sealed hierarchies when the permitted set of variants should be controlled.

## 44. Switch expressions and pattern matching
Switch expressions became final in Java 14. They can return values and use arrow labels:

```java
int days = switch (month) {
    case 1, 3, 5, 7, 8, 10, 12 -> 31;
    case 4, 6, 9, 11 -> 30;
    case 2 -> 28;
    default -> throw new IllegalArgumentException();
};
```

Arrow cases do not fall through. A block case can use `yield` to return a value.

Pattern matching for instanceof became final in Java 16:

```java
if (value instanceof String text) {
    System.out.println(text.length());
}
```

Pattern matching for switch was finalized in Java 21. It allows type patterns and guarded cases, with exhaustiveness checks for suitable sealed hierarchies. Be aware of null handling and dominance rules.

## 45. Text blocks and modern String features
Text blocks became final in Java 15. They use triple quotes and simplify multiline strings:

```java
String json = """
    {
      "status": "ok",
      "count": 3
    }
    """;
```

Indentation is processed by the compiler; understand incidental whitespace when exact formatting matters.

Other useful String APIs introduced in recent Java releases include `isBlank()`, `strip()`, `lines()`, `repeat()` (Java 11), and `formatted()` (Java 15). `strip()` uses Unicode whitespace rules, unlike legacy `trim()` behaviour.

## 46. Virtual threads and structured concurrency concepts
**Virtual threads — final in Java 21:** lightweight threads managed by the JVM. They make thread-per-request style code more scalable for high-concurrency workloads that spend much time waiting (e.g. blocking I/O).

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> result = executor.submit(() -> callRemoteService());
    System.out.println(result.get());
}
```

Virtual threads:
- Are cheap compared with one platform thread per task.
- Should generally be created per task, not pooled like scarce platform threads.
- Do not make CPU-bound work faster; CPU parallelism is still limited by cores.
- Do not remove the need for connection pools, rate limits or downstream capacity controls.
- Need careful attention to pinning and blocking behaviour for the JDK version in use.

**Structured concurrency:** groups related concurrent tasks into a lexical scope so lifetime, cancellation and failure handling are easier to reason about. It was a preview API in Java 21, not a final Java 21 feature. Check the JDK release before relying on its API.

## Version snapshot
| Feature | Final release |
|---|---:|
| var for local variables | Java 10 |
| Records | Java 16 |
| Pattern matching for instanceof | Java 16 |
| Text blocks | Java 15 |
| Switch expressions | Java 14 |
| Sealed classes | Java 17 |
| Virtual threads | Java 21 |
| Pattern matching for switch | Java 21 |
| Structured concurrency | Preview in Java 21 |

## Interview checklist
- Is var dynamically typed?
- Are records deeply immutable?
- Why use sealed classes?
- Switch statement vs switch expression?
- Platform threads vs virtual threads?
- Why are virtual threads useful for I/O-bound work but not a CPU speedup?
- Was structured concurrency final in Java 21?

## Rapid revision
- var is compile-time inference.
- Records are concise data carriers, not automatically deeply immutable.
- Sealed types restrict permitted subclasses.
- Virtual threads scale blocking concurrency; they do not add CPU cores.
- Structured concurrency was preview in Java 21.
