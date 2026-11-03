# Java Interview Handbook
## SDE-1 & SDE-2 | Core Java → JVM → Concurrency → Spring → LLD

A topic-wise revision handbook built around the 14-module, 65-topic roadmap. The goal is clear interview-ready explanations, correct internal details, practical Java examples and useful trade-offs without unnecessary jargon.

## Module index

| # | Module | Topics | Revision notes |
|---:|---|---:|---|
| 01 | Java Fundamentals | 5 | [Open notes](docs/01-java-fundamentals.md) |
| 02 | OOP Deep Dive | 5 | [Open notes](docs/02-oop-deep-dive.md) |
| 03 | Strings & Immutability | 4 | [Open notes](docs/03-strings-immutability.md) |
| 04 | Collections Framework | 5 | [Open notes](docs/04-collections-framework.md) |
| 05 | Generics & Sorting | 4 | [Open notes](docs/05-generics-sorting.md) |
| 06 | Exceptions | 4 | [Open notes](docs/06-exceptions.md) |
| 07 | Java 8+ Functional Java | 5 | [Open notes](docs/07-functional-java.md) |
| 08 | Multithreading & Concurrency | 5 | [Open notes](docs/08-concurrency.md) |
| 09 | JVM Internals | 5 | [Open notes](docs/09-jvm-internals.md) |
| 10 | Modern Java (11–21) | 4 | [Open notes](docs/10-modern-java.md) |
| 11 | Spring Core & Spring Boot | 5 | [Open notes](docs/11-spring-core-boot.md) |
| 12 | Spring Data, JPA & Hibernate | 4 | [Open notes](docs/12-jpa-hibernate.md) |
| 13 | REST, Security & Testing | 4 | [Open notes](docs/13-rest-security-testing.md) |
| 14 | Design Patterns & Java LLD | 6 | [Open notes](docs/14-design-patterns-lld.md) |
| **Total** | **14 modules** | **65 topics** | |

## Topic roadmap

<details>
<summary>View all 65 topics</summary>

### 01 — Java Fundamentals
1. Java Architecture: JDK, JRE and JVM
2. Compilation and Execution: .java to Bytecode
3. Primitive Data Types, Variables and Type Casting
4. Operators, Control Flow and Loops
5. Wrapper Classes, Autoboxing and Unboxing

### 02 — OOP Deep Dive
6. Classes, Objects and Constructors
7. Encapsulation and Abstraction
8. Inheritance and Polymorphism
9. Method Overloading vs Method Overriding
10. this, super, static, final and Access Modifiers

### 03 — Strings & Immutability
11. String Pool and String Interning
12. String vs StringBuilder vs StringBuffer
13. Immutability: Design and Implementation
14. equals() and hashCode() Contracts

### 04 — Collections Framework
15. Collection Hierarchy: List, Set, Queue and Map
16. ArrayList vs LinkedList
17. HashMap Internals: Hashing, Buckets and Collisions
18. HashSet, TreeSet and LinkedHashSet
19. Comparable vs Comparator

### 05 — Generics & Sorting
20. Generics, Type Safety and Type Erasure
21. Bounded Types, Wildcards and PECS
22. Java Sorting: Comparable and Comparator in Practice
23. Sorting Algorithms and Their Complexity

### 06 — Exceptions
24. Exception Hierarchy: Throwable, Error and Exception
25. Checked vs Unchecked Exceptions
26. try-catch-finally, throw and throws
27. Custom Exceptions and Exception Handling Best Practices

### 07 — Java 8+ Functional Java
28. Functional Interfaces and Lambda Expressions
29. Method References and Built-in Functional Interfaces
30. Stream API: Intermediate and Terminal Operations
31. Optional and Null Handling
32. Collectors, Grouping and Parallel Streams

### 08 — Multithreading & Concurrency
33. Process vs Thread and Java Thread Lifecycle
34. Thread Creation, Runnable and Callable
35. Synchronization, Locks and Race Conditions
36. volatile, Atomic Variables and Thread Safety
37. ExecutorService, Thread Pools, Future and CompletableFuture

### 09 — JVM Internals
38. JVM Architecture and Runtime Data Areas
39. Class Loading and ClassLoader Hierarchy
40. Stack vs Heap and Object Memory Allocation
41. Garbage Collection and GC Algorithms
42. JIT Compiler, Memory Leaks and Performance

### 10 — Modern Java (11–21)
43. var, Records and Sealed Classes
44. Switch Expressions and Pattern Matching
45. Text Blocks and Modern String Features
46. Virtual Threads and Structured Concurrency Concepts

### 11 — Spring Core & Spring Boot
47. Inversion of Control and Dependency Injection
48. Spring Beans, Bean Scopes and Bean Lifecycle
49. ApplicationContext and Spring Container
50. Spring Boot Auto-Configuration and Startup Flow
51. REST Controllers, Configuration and Profiles

### 12 — Spring Data, JPA & Hibernate
52. JPA vs Hibernate vs Spring Data JPA
53. Entity Lifecycle, Relationships and Cascading
54. Lazy vs Eager Loading and N+1 Problem
55. Transactions, ACID and Transaction Propagation

### 13 — REST, Security & Testing
56. REST Principles, HTTP Methods and Status Codes
57. Spring Security, Authentication and Authorization
58. JWT, OAuth 2.0 and Stateless Authentication
59. Unit Testing, Mockito and Integration Testing

### 14 — Design Patterns & Java LLD
60. SOLID Principles and Object-Oriented Design
61. Creational Patterns: Singleton, Factory and Builder
62. Structural Patterns: Adapter, Decorator and Proxy
63. Behavioral Patterns: Strategy, Observer and Template Method
64. UML, Class Relationships and Composition
65. LLD Case Studies: Parking Lot, Splitwise and Notification System

</details>

## How to revise
1. Read the concept and its purpose.
2. Trace code examples and predict the output.
3. Review internal behaviour, contracts and edge cases.
4. Compare similar concepts and identify when each is appropriate.
5. Answer the interview checkpoints without looking at the notes.

## Documentation standard
Each module is organized topic-wise and includes definitions, internal behaviour, Java examples, comparisons, common pitfalls and SDE-1/SDE-2 interview checkpoints where relevant.

## Scope and accuracy
- Java language/API guarantees are separated from common JVM implementation details.
- Version-specific language features are labelled.
- Complexity figures describe typical/expected behaviour, not unconditional guarantees.
- Spring behaviour can depend on framework version, proxy mode and configuration.
- Security guidance is educational; production systems must validate choices against their threat model.
