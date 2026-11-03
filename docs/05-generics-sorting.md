# Module 05 — Generics & Sorting
**Topics 20–23 | Type-safe reusable code and ordering**

## 20. Generics, type safety and type erasure
Generics allow classes, interfaces and methods to work with types while preserving compile-time checks.

```java
List<String> names = new ArrayList<>();
names.add("Ada");
// names.add(10); // compile-time error
String first = names.get(0);
```

Without generics, callers often need casts and can encounter ClassCastException at runtime. Generic types are invariant: `List<Integer>` is not a subtype of `List<Number>`, even though Integer extends Number.

**Type erasure:** Java implements most generics by erasing type parameters to their bounds (or Object) in bytecode and inserting casts/bridge methods as needed. Consequences:
- Cannot write `new T()` or `new T[10]` directly.
- Cannot use primitive type arguments; use wrappers.
- Cannot overload methods solely by generic type arguments that erase to the same signature.
- Runtime checks such as `instanceof List<String>` are not allowed; use reifiable forms such as `instanceof List<?> `.

## 21. Bounded types, wildcards and PECS
Bounds constrain accepted types:

```java
<T extends Number> double sum(List<T> values) {
    double total = 0;
    for (T value : values) total += value.doubleValue();
    return total;
}
```

- `<T extends X>`: upper bound; T is X or a subtype.
- `<? extends X>`: unknown subtype of X; useful as a producer.
- `<? super X>`: unknown supertype of X; useful as a consumer.
- `?`: unknown type.

**PECS: Producer Extends, Consumer Super.**

```java
static double total(List<? extends Number> values) {
    double result = 0;
    for (Number n : values) result += n.doubleValue();
    return result;
}

static void addDefaults(List<? super Integer> target) {
    target.add(1);
    target.add(2);
}
```

With `? extends Number`, reading as Number is safe, but adding a specific Number is not (except null). With `? super Integer`, adding Integer is safe; reads are only safely typed as Object.

## 22. Java sorting: Comparable and Comparator in practice
Comparable defines the type's natural order; Comparator supplies an external order. Sorting APIs include `Collections.sort(list)`, `list.sort(comparator)` and `Arrays.sort(array)`.

```java
employees.sort(
    Comparator.comparing(Employee::department)
              .thenComparingInt(Employee::experience)
              .thenComparing(Employee::name)
);
```

Use `Integer.compare(a, b)`, not `a - b`, to avoid overflow. A comparator should be transitive and consistent. If it returns zero for distinct objects, a sorted set/map treats them as the same key/element.

Object-array and list sorting in modern Java is stable: equal-order elements retain their relative order. Primitive array sorting has different implementation details and stability is not relevant to equal primitive values.

## 23. Sorting algorithms and complexity
Know the algorithm, complexity, stability and extra space.

| Algorithm | Best | Average | Worst | Stable? | Extra space |
|---|---:|---:|---:|---|---:|
| Bubble (optimized) | O(n) | O(n²) | O(n²) | Yes | O(1) |
| Selection | O(n²) | O(n²) | O(n²) | Usually no | O(1) |
| Insertion | O(n) | O(n²) | O(n²) | Yes | O(1) |
| Merge | O(n log n) | O(n log n) | O(n log n) | Yes (standard merge) | O(n) |
| Quick | O(n log n) | O(n log n) | O(n²) | No | O(log n) average stack |
| Heap | O(n log n) | O(n log n) | O(n log n) | No | O(1) typical |

- Bubble: repeatedly swaps adjacent out-of-order values; useful mainly for teaching.
- Selection: repeatedly selects the minimum; few swaps, but quadratic comparisons.
- Insertion: grows a sorted prefix; effective for small or nearly sorted input.
- Merge: divide, sort and merge; predictable O(n log n), uses auxiliary memory for arrays.
- Quick: partition around pivot; fast in practice with good pivot strategy, but worst-case O(n²).
- Heap: uses heap structure; O(n log n) worst-case and in-place array implementation.

Java library sorting uses tuned algorithms; do not claim Java always uses one textbook algorithm across all types and versions.

## Interview checklist
- Explain type erasure and why generics are invariant.
- Apply PECS to a method signature.
- Design a comparator without subtraction overflow.
- Compare merge, quick and heap sort by stability, space and worst-case time.

## Rapid revision
- Generics catch type errors at compile time; erasure explains runtime limits.
- Producer extends, consumer super.
- Comparator contract must be transitive.
- Choose sorting algorithms using stability, worst-case guarantees and memory constraints.
