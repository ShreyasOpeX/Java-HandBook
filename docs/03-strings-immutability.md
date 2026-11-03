# Module 03 — Strings & Immutability
**Topics 11–14 | Text representation, safe sharing and equality**

## 11. String pool and interning
String is immutable: its character sequence cannot be changed after construction. String literals are interned so equal literals can share a canonical pooled instance.

```java
String a = "java";
String b = "java";
String c = new String("java");

System.out.println(a == b);      // true: same interned literal
System.out.println(a == c);      // false: distinct object
System.out.println(a.equals(c)); // true: same contents
```

`==` checks reference identity for objects; `.equals()` checks logical equality as implemented by the class.

`intern()` returns the canonical pooled representation. Interning can reduce duplicate strings when deliberately used, but it is not automatically a performance improvement. Since Java 9, String uses a compact byte-array representation with a coder flag where possible; do not assume all Strings use char arrays.

## 12. String vs StringBuilder vs StringBuffer

| Type | Mutable | Thread safety | Use |
|---|---|---|---|
| String | No | Safe to share due to immutability | Fixed text |
| StringBuilder | Yes | Not synchronized | Local construction |
| StringBuffer | Yes | Synchronized methods | Legacy shared mutable text |

Repeated concatenation in a loop can create many temporary strings:

```java
StringBuilder result = new StringBuilder();
for (String part : parts) {
    result.append(part);
}
String output = result.toString();
```

The compiler may optimize simple concatenation expressions. StringBuilder is the usual choice for iterative construction. StringBuffer synchronizes individual methods; a multi-call workflow is not automatically atomic.

## 13. Immutability: design and implementation
An immutable object has no observable state changes after construction.

Design checklist:
1. Prevent unsafe subclassing (often make the class final).
2. Make fields private and final.
3. Initialize all fields in the constructor.
4. Do not provide mutators.
5. Do not expose mutable internal objects.
6. Copy mutable inputs and outputs when needed.
7. Ensure methods do not mutate internal state.

```java
public final class Team {
    private final String name;
    private final List<String> members;

    public Team(String name, List<String> members) {
        this.name = name;
        this.members = List.copyOf(members);
    }

    public String name() { return name; }
    public List<String> members() { return members; }
}
```

`List.copyOf` creates an unmodifiable snapshot and rejects null elements. `Collections.unmodifiableList(original)` creates a view; changes through the original list remain visible. Immutability is shallow unless referenced objects are also immutable or defensively copied.

Benefits: simpler reasoning, safe sharing, stable hash keys and easier caching.

## 14. equals() and hashCode() contracts
`equals()` defines logical equality. `hashCode()` supports hash-based structures.

The equals contract:
- Reflexive: `x.equals(x)`.
- Symmetric: `x.equals(y)` implies `y.equals(x)`.
- Transitive.
- Consistent while equality-relevant state is unchanged.
- False for null.

Hash contract: equal objects must have equal hash codes. Unequal objects may share a hash code.

```java
import java.util.Objects;

final class UserKey {
    private final String tenant;
    private final long id;

    UserKey(String tenant, long id) {
        this.tenant = tenant;
        this.id = id;
    }

    @Override public boolean equals(Object other) {
        if (this == other) return true;
        if (!(other instanceof UserKey that)) return false;
        return id == that.id && Objects.equals(tenant, that.tenant);
    }

    @Override public int hashCode() {
        return Objects.hash(tenant, id);
    }
}
```

If you override equals, override hashCode. Avoid mutating fields used by equality/hash calculations while an object is stored as a HashMap key or HashSet element: its new hash may point to a different bucket.

Records generate value-oriented equals/hashCode/toString from record components, but referenced mutable objects are not made deeply immutable automatically.

## Interview checklist
- Why is String immutable?
- String pool vs `new String` vs `intern()`?
- Why StringBuilder in loops?
- How do you implement deep immutability?
- Why must equal objects have equal hash codes?
- What happens if a map key's hash changes after insertion?

## Rapid revision
- String is immutable; StringBuilder is mutable and unsynchronized.
- Use equals for content equality.
- Defensive copies protect mutable state.
- Stable equals/hashCode behaviour is essential for hash collections.
