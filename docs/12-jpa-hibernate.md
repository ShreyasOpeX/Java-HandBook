# Module 12 — Spring Data, JPA & Hibernate
**Topics 52–55 | Object-relational mapping and transactions**

## 52. JPA vs Hibernate vs Spring Data JPA
- **JPA (Jakarta Persistence):** specification/API for object-relational mapping and persistence.
- **Hibernate ORM:** popular implementation of the JPA specification, with additional features.
- **Spring Data JPA:** Spring abstraction that reduces repository boilerplate and integrates JPA with Spring.

```java
@Entity
class Customer {
    @Id @GeneratedValue
    private Long id;
    private String name;
}

interface CustomerRepository extends JpaRepository<Customer, Long> {
    Optional<Customer> findByName(String name);
}
```

A repository interface is implemented at runtime by Spring Data infrastructure. Know the difference between specification, provider and repository abstraction.

## 53. Entity lifecycle, relationships and cascading
JPA entity states:
- **Transient:** new object not associated with persistence context.
- **Managed:** tracked by persistence context; changes can be synchronized.
- **Detached:** was managed, but no longer tracked.
- **Removed:** marked for deletion.

`persist` makes a new entity managed. `find` loads an entity. `merge` copies state from a detached/new object into a managed instance and returns that managed instance; the passed object does not itself become managed. `remove` marks a managed entity for deletion.

Relationships:
- `@OneToOne`
- `@OneToMany`
- `@ManyToOne`
- `@ManyToMany`

The owning side controls the foreign-key relationship update. In bidirectional relationships, keep both sides in sync in application code. Prefer explicit join entities over many-to-many when the relationship has attributes or lifecycle of its own.

Cascade types propagate selected operations (PERSIST, MERGE, REMOVE, REFRESH, DETACH, ALL). Cascade is not the same as fetch type. Use REMOVE/orphanRemoval only when child lifecycle truly belongs to the parent.

## 54. Lazy vs eager loading and N+1 problem
**LAZY:** related data is fetched when accessed (provider may use proxies/bytecode enhancement).
**EAGER:** related data is fetched as part of loading; exact SQL strategy may vary.

A lazy association accessed after its persistence context closes can cause LazyInitializationException (provider/context dependent).

**N+1 problem:** one query loads N parent rows, then an additional query is executed for each parent's relation. It can create excessive database round trips.

Solutions, chosen per use case:
- Fetch join in JPQL.
- Entity graphs.
- DTO projections.
- Batch fetching.
- Explicit queries designed for the required view.

Do not mark every association EAGER to “fix” N+1; this can load too much data and create other query problems. Inspect generated SQL and query plans.

## 55. Transactions, ACID and propagation
ACID:
- Atomicity: all-or-nothing.
- Consistency: constraints/invariants remain valid.
- Isolation: concurrent transactions are controlled according to isolation level.
- Durability: committed changes survive failures according to database guarantees.

Spring `@Transactional` typically uses AOP proxies and a transaction manager. Important defaults in common Spring configurations:
- RuntimeException and Error trigger rollback by default.
- Checked exceptions do not trigger rollback by default unless configured.
- Proxy-based transactions apply when calls pass through the proxy; self-invocation may bypass transactional advice.
- Keep transactions short; avoid long network calls while holding database resources.

Propagation:
- REQUIRED: join existing transaction or create one.
- REQUIRES_NEW: suspend current transaction and create independent one.
- SUPPORTS: join if present, otherwise non-transactional.
- MANDATORY: require existing transaction.
- NOT_SUPPORTED: suspend existing transaction.
- NEVER: fail if a transaction exists.
- NESTED: nested/savepoint behaviour where supported by transaction manager.

Isolation levels (READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE) trade concurrency for consistency; exact anomaly behaviour depends on the database implementation.

Optimistic locking uses a version field (`@Version`) to detect conflicting updates. Pessimistic locking asks the database to lock rows. Choose based on contention and transaction patterns.

## Interview checklist
- JPA vs Hibernate vs Spring Data JPA.
- Entity states and persist vs merge.
- Owning side and cascade vs orphanRemoval.
- Lazy vs eager; N+1 diagnosis and solutions.
- ACID; isolation levels; optimistic vs pessimistic locking.
- Transaction propagation and proxy/self-invocation caveat.

## Rapid revision
- JPA is a specification; Hibernate is a provider; Spring Data JPA adds repository abstractions.
- Persistence context tracks managed entities.
- N+1 is a query-count problem; solve with deliberate fetch plans.
- @Transactional behaviour depends on proxy boundaries and rollback rules.
