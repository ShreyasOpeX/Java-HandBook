# Module 04 — Collections Framework
**Topics 15–19 | Choosing and understanding data structures**

## 15. Collection hierarchy: List, Set, Queue and Map
Simplified hierarchy:

```text
Iterable
  └── Collection
       ├── List
       ├── Set → SortedSet / NavigableSet
       └── Queue → Deque

Map (separate hierarchy)
  ├── SortedMap / NavigableMap
  └── ConcurrentMap
```

- **List:** ordered sequence; duplicates allowed; index access.
- **Set:** unique elements according to equality or ordering.
- **Queue:** elements arranged for processing; often FIFO, not always.
- **Deque:** insertion/removal at both ends; can act as queue or stack.
- **Map:** key-value mapping with unique keys; Map does not extend Collection.

Common implementations: ArrayList, LinkedList, HashSet, LinkedHashSet, TreeSet, ArrayDeque, PriorityQueue, HashMap, LinkedHashMap, TreeMap and ConcurrentHashMap.

## 16. ArrayList vs LinkedList
**ArrayList** is a resizable array:
- Indexed get/set: O(1).
- Append: amortized O(1).
- Insert/remove in middle: O(n) due to shifting.
- Good cache locality and lower per-element overhead.

**LinkedList** is doubly linked:
- Index lookup: O(n).
- Add/remove at ends: O(1).
- Add/remove at a known node through an iterator: O(1); locating that position remains O(n).
- More memory per element and pointer chasing.

ArrayList is the default List choice in most cases. For queue/stack operations, ArrayDeque is often preferable to LinkedList.

## 17. HashMap internals: hashing, buckets and collisions
HashMap uses a bucket array. A hash is spread and mapped to a bucket index. Different keys can map to the same bucket; this is a collision.

Simplified put/get flow:
1. Compute key hash and spread bits.
2. Derive bucket index from hash and table capacity.
3. Insert into an empty bucket or inspect existing entries.
4. Compare hash and key equality to find a matching key.
5. Resize when size exceeds threshold (capacity × load factor).

Default load factor is typically 0.75. Resizing creates a larger table and redistributes entries. Modern OpenJDK implementations can treeify heavily-collided buckets under specific conditions; exact thresholds and mechanics are implementation details, not API guarantees.

Expected get/put complexity is O(1) with well-distributed hashes. Collisions can degrade performance; tree bins can improve heavily-collided bucket operations toward O(log n) when keys are suitably comparable.

Important:
- Equal keys must have equal hash codes.
- Override equals and hashCode consistently.
- Prefer stable/immutable key fields.
- HashMap permits one null key and null values.
- HashMap is not thread-safe.
- Iteration order is unspecified.

```java
Map<String, Integer> counts = new HashMap<>();
counts.merge("java", 1, Integer::sum);
counts.putIfAbsent("spring", 1);
int count = counts.getOrDefault("java", 0);
```

## 18. HashSet, TreeSet and LinkedHashSet

| Type | Order | Typical add/contains/remove | Null |
|---|---|---|---|
| HashSet | No guaranteed order | Expected O(1) | Allows one null |
| LinkedHashSet | Insertion order | Expected O(1) | Allows one null |
| TreeSet | Sorted | O(log n) | Usually disallows null with natural ordering |

HashSet is backed by a HashMap. LinkedHashSet maintains iteration order. TreeSet uses a balanced search tree and natural ordering or a Comparator.

TreeSet uniqueness follows comparison: if compare returns zero, the set treats elements as the same. Make ordering consistent with equals when possible.

## 19. Comparable vs Comparator
**Comparable<T>** defines natural ordering within the type:

```java
final class Employee implements Comparable<Employee> {
    private final int id;
    Employee(int id) { this.id = id; }

    @Override public int compareTo(Employee other) {
        return Integer.compare(id, other.id);
    }
}
```

**Comparator<T>** defines an external or alternative ordering:

```java
Comparator<EmployeeView> bySalary =
    Comparator.comparingLong(EmployeeView::salary)
              .thenComparing(EmployeeView::name);
```

Negative means less, zero equal in ordering, positive greater. Do not subtract values in comparators (`a - b`) because overflow can break ordering. Use compare methods and helpers such as comparingInt, thenComparing, reversed, nullsFirst and nullsLast.

## Complexity snapshot

| Structure | Lookup | Insert | Delete |
|---|---:|---:|---:|
| ArrayList | O(1) index / O(n) search | amortized O(1) append | O(n) middle |
| LinkedList | O(n) search/index | O(1) ends/known node | O(1) ends/known node |
| HashMap | expected O(1) | expected O(1) | expected O(1) |
| TreeMap | O(log n) | O(log n) | O(log n) |
| HashSet | expected O(1) | expected O(1) | expected O(1) |
| TreeSet | O(log n) | O(log n) | O(log n) |

## Interview checklist
**SDE-1:** List vs Set vs Map; ArrayList vs LinkedList; HashMap basics; HashSet; Comparable vs Comparator.
**SDE-2:** collision handling; resizing; tree bins; mutable keys; fail-fast iteration; ConcurrentHashMap; collection selection trade-offs.

## Rapid revision
- Map is separate from Collection.
- ArrayList is usually the default List.
- HashMap is expected O(1), not guaranteed O(1).
- TreeMap/TreeSet maintain sorted order in O(log n).
- Comparable defines natural ordering; Comparator defines alternative ordering.
