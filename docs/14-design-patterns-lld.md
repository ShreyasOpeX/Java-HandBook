# Module 14 — Design Patterns & Java LLD
**Topics 60–65 | Maintainable object-oriented design**

## 60. SOLID principles and object-oriented design
- **S — Single Responsibility:** a module should have one focused reason to change.
- **O — Open/Closed:** open for extension, closed for modification; use abstractions and composition where useful.
- **L — Liskov Substitution:** a subtype should be usable wherever its base type is expected without breaking correctness or contracts.
- **I — Interface Segregation:** prefer small client-focused interfaces over large interfaces that force unused methods.
- **D — Dependency Inversion:** high-level policy should depend on abstractions, not concrete low-level details.

SOLID is guidance, not a rule to create an interface for every class. Avoid overengineering. Look for high cohesion, low coupling, explicit invariants and clear ownership.

## 61. Creational patterns: Singleton, Factory and Builder
**Singleton:** ensure one instance per defined scope and provide access to it. A Java enum singleton is concise and serialization-safe:

```java
enum AppRegistry {
    INSTANCE;
}
```

Singletons introduce global state and hidden dependencies; Spring singleton scope is per bean definition per container, not a JVM-wide language singleton.

**Factory:** centralizes object creation and hides implementation selection.

```java
interface NotificationSender { void send(String message); }
final class SenderFactory {
    static NotificationSender create(Channel channel) {
        return switch (channel) {
            case EMAIL -> new EmailSender();
            case SMS -> new SmsSender();
        };
    }
}
```

**Builder:** constructs objects with multiple optional parameters while keeping construction readable and validating invariants.

```java
Order order = Order.builder()
    .customerId(customerId)
    .priority(true)
    .build();
```

Use Builder when constructors become hard to read or many options exist; avoid it for trivial objects.

## 62. Structural patterns: Adapter, Decorator and Proxy
**Adapter:** converts one interface into another expected by the client. Useful when integrating a legacy or third-party API.

**Decorator:** wraps an object with the same interface to add behaviour without modifying the original class. Example: adding compression or metrics around a data source.

**Proxy:** controls access to another object, often adding lazy loading, security, caching or remote access. Spring AOP commonly uses proxies for declarative transactions and method advice.

Key difference: Adapter changes the interface expected by the client; Decorator keeps the same interface and adds responsibilities; Proxy keeps the same interface and controls access/behaviour.

## 63. Behavioural patterns: Strategy, Observer and Template Method
**Strategy:** encapsulates interchangeable algorithms behind a common interface. Select a strategy at runtime, e.g. payment calculation or pricing policy.

**Observer:** one-to-many notification; subscribers are notified when a subject changes. Useful for event-driven designs, but manage subscriptions and avoid memory leaks.

**Template Method:** superclass defines algorithm skeleton and lets subclasses customize selected steps. Prefer composition/Strategy when inheritance creates rigidity.

```java
interface DiscountPolicy {
    Money apply(Order order);
}
final class Checkout {
    private final DiscountPolicy policy;
    Checkout(DiscountPolicy policy) { this.policy = policy; }
}
```

This is Strategy: behaviour is injected rather than selected through a large conditional in the checkout service.

## 64. UML, class relationships and composition
UML class diagrams show classes/interfaces, attributes, operations and relationships.

Relationships:
- **Association:** general relationship between objects.
- **Dependency:** one element temporarily uses another.
- **Aggregation:** weak whole-part relationship; parts can exist independently. Often drawn with a hollow diamond.
- **Composition:** strong ownership/lifecycle relationship; parts are conceptually owned by the whole. Often drawn with a filled diamond.
- **Inheritance/generalization:** “is-a” relationship.
- **Realization:** class implements an interface.

Multiplicity examples: 1, 0..1, 0..*, 1..*. Draw ownership and navigability intentionally. Composition is a modelling statement about lifecycle/ownership, not merely a field reference.

Prefer composition over inheritance when behaviour should be assembled flexibly or when a subtype is not a valid substitutable form of its parent.

## 65. LLD case studies: Parking Lot, Splitwise and Notification System

### A. Parking Lot
**Requirements:** multiple floors, spots of different sizes, vehicles, ticket creation, spot allocation, payment and exit.

Core entities:
- ParkingLot, ParkingFloor, ParkingSpot
- Vehicle (Car, Bike, Truck)
- Ticket, Payment, RateCalculator
- SpotAllocationStrategy

Important decisions:
- Separate allocation policy from ParkingLot orchestration.
- Model spot compatibility explicitly.
- Make ticket state transitions clear (ACTIVE → PAID/CLOSED).
- Prevent double allocation using synchronization or database constraints/transactions in a multi-instance system.
- Calculate fee using entry/exit time and a configurable pricing policy.
- Handle payment retries idempotently.

### B. Splitwise / expense sharing
**Requirements:** users, groups, expenses, split methods, balances and settlement.

Core entities:
- User, Group, Expense
- Split (Equal, Exact, Percentage)
- BalanceLedger, Settlement
- ExpenseService, BalanceService

Important decisions:
- Use a Strategy for split calculation.
- Validate that split amounts sum to the expense total (handle rounding explicitly).
- Store monetary values as integer minor units or carefully configured BigDecimal; never use float/double for money.
- Maintain a ledger/audit trail.
- Define whether balances are derived from transactions or maintained as a projection.
- Make expense creation transactional and idempotent where retries are possible.

### C. Notification system
**Requirements:** send email/SMS/push notifications based on events and user preferences.

Core entities:
- Notification, NotificationRequest
- Channel (Email, SMS, Push)
- NotificationSender interface and implementations
- TemplateRenderer, PreferenceService
- RetryPolicy, DeliveryStatus

Important decisions:
- Use Strategy for channel-specific sending.
- Use Factory/registry to select sender.
- Use Observer or event-driven messaging to decouple business events from delivery.
- Use an outbox or durable queue to avoid losing events between database commit and message publish.
- Retry transient failures with backoff; route exhausted messages to a dead-letter queue.
- Use idempotency keys to avoid duplicate delivery attempts where the provider supports it.
- Keep provider credentials out of code and logs.

### A repeatable LLD interview approach
1. Clarify functional and non-functional requirements.
2. Identify actors and key use cases.
3. Define entities and responsibilities.
4. Establish relationships and cardinalities.
5. Define interfaces and service boundaries.
6. Choose patterns only where they solve a real problem.
7. Walk through the main sequence and state transitions.
8. Discuss concurrency, persistence, failure handling and extensibility.
9. State trade-offs and what you would defer.

## Interview checklist
- Explain each SOLID principle with a concrete example.
- Factory vs Builder vs Singleton.
- Adapter vs Decorator vs Proxy.
- Strategy vs Template Method vs Observer.
- Association vs aggregation vs composition.
- Design Parking Lot, Splitwise and Notification System; discuss concurrency and persistence.

## Rapid revision
- Patterns are reusable design approaches, not mandatory structures.
- Prefer composition when it improves flexibility.
- Model invariants and state transitions explicitly.
- LLD answers should cover requirements, classes, interactions, edge cases and trade-offs.
