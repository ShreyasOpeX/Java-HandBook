# Module 07 — Java 8+ Functional Java
**Topics 28–32 | Lambdas, streams and declarative data processing**

## 28. Functional interfaces and lambda expressions
A functional interface has exactly one abstract method (default/static methods do not count). It can be used as the target type of a lambda.

```java
@FunctionalInterface
interface Validator<T> {
    boolean isValid(T value);
}
Validator<String> nonEmpty = s -> s != null && !s.isBlank();
```

Built-in interfaces:
- Predicate<T>: T → boolean
- Function<T,R>: T → R
- Consumer<T>: T → void
- Supplier<T>: no input → T
- UnaryOperator<T>: T → T
- BinaryOperator<T>: (T,T) → T
- BiFunction<T,U,R>: (T,U) → R

Lambdas capture local variables only when they are final or effectively final. A lambda is not simply an anonymous inner class: `this` refers to the enclosing instance, not a new lambda object.

## 29. Method references and built-in functional interfaces
Method reference forms:
- Static: `Integer::parseInt`
- Bound instance: `System.out::println`
- Unbound instance: `String::toLowerCase`
- Constructor: `ArrayList::new`

Choose the form that makes intent clearest.

```java
List<String> names = List.of("Ada", "Linus");
names.stream().map(String::toUpperCase).forEach(System.out::println);
```

## 30. Stream API: intermediate and terminal operations
A Stream is a pipeline for processing data; it is not a data structure and does not store elements.

- **Source:** collection, array, generated values, I/O source.
- **Intermediate operations:** transform/filter and return another stream; usually lazy. Examples: filter, map, flatMap, sorted, distinct, limit, peek.
- **Terminal operations:** trigger traversal and produce a result/side effect. Examples: collect, reduce, count, forEach, anyMatch, findFirst.

```java
List<String> result = names.stream()
    .filter(name -> name.length() >= 4)
    .map(String::toUpperCase)
    .toList();
```

A stream should generally be consumed once. Avoid stateful side effects in stream lambdas. Use a loop when it is clearer or when control flow is complex.

**map vs flatMap:** map transforms one item to one result; flatMap transforms one item to a stream/sequence and flattens the results.

## 31. Optional and null handling
Optional represents a value that may be absent, mainly as a return type.

```java
String displayName = findUser(id)
    .map(User::name)
    .filter(name -> !name.isBlank())
    .orElse("Guest");
```

- `orElse(value)` evaluates its argument eagerly.
- `orElseGet(supplier)` evaluates lazily when empty.
- `orElseThrow()` throws when empty.
- `map` transforms present value; `flatMap` avoids nested Optional.
- Avoid calling `get()` without checking presence.
- Optional is usually not intended for entity fields, method parameters or serialization models unless a framework/API specifically expects it.

Use clear null contracts and validate inputs at boundaries.

## 32. Collectors, grouping and parallel streams
Common collectors:
- `toList()`, `toSet()`, `joining()`
- `groupingBy()`, `partitioningBy()`
- `mapping()`, `counting()`, `summarizingInt()`
- `toMap()` with an explicit merge function when keys may repeat.

```java
Map<String, Long> countByDepartment = employees.stream()
    .collect(Collectors.groupingBy(Employee::department,
                                    Collectors.counting()));
```

Parallel streams split work across a ForkJoinPool (commonly the common pool). They can help for sufficiently large, CPU-bound, independent workloads, but add splitting/combining overhead. They are not automatically faster and are often poor for blocking I/O or shared mutable state.

Parallel stream rules:
- Operations should be stateless and non-interfering.
- Avoid shared mutable accumulators.
- Preserve encounter order only when required; ordering may reduce performance.
- Benchmark realistic workloads before choosing parallel execution.

## Interview checklist
- What makes an interface functional?
- Predicate vs Function vs Consumer vs Supplier?
- map vs flatMap; intermediate vs terminal?
- Why are streams lazy and single-use?
- orElse vs orElseGet?
- groupingBy and duplicate-key handling in toMap?
- When can parallel streams hurt?

## Rapid revision
- Functional interface has one abstract method.
- Intermediate stream operations are lazy; terminal operations trigger execution.
- Optional models possible absence; avoid unsafe get().
- Parallelism is a trade-off, not a default performance switch.
