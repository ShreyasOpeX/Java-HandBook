# Module 02 — OOP Deep Dive
**Topics 06–10 | Modelling state, behaviour and relationships**

## 06. Classes, objects and constructors
A **class** defines fields, methods, constructors and nested types. An **object** is an instance created at runtime.

```java
final class BankAccount {
    private final String id;
    private long balance;

    BankAccount(String id, long openingBalance) {
        this.id = id;
        this.balance = openingBalance;
    }

    void deposit(long amount) {
        if (amount <= 0) throw new IllegalArgumentException("amount must be positive");
        balance += amount;
    }

    long balance() { return balance; }
}
```

A constructor has the class name and no return type. If no constructor is declared, the compiler supplies a no-argument default constructor. Declaring any constructor suppresses that automatic default constructor.

Constructors can be overloaded. `this(...)` delegates to another constructor in the same class; `super(...)` invokes a superclass constructor. Constructor chaining prevents duplicate initialization logic.

Object creation includes memory allocation, default field initialization, superclass/instance initialization and constructor execution. Garbage collection later reclaims unreachable objects; it is not a deterministic destructor mechanism.

## 07. Encapsulation and abstraction
**Encapsulation** protects an object's state by keeping data and the operations that maintain its rules together. Use private fields and controlled methods to preserve invariants.

**Abstraction** exposes the capability a caller needs while hiding implementation details. Interfaces and abstract classes are common tools.

```java
interface PaymentGateway {
    PaymentResult charge(Money amount);
}

final class CheckoutService {
    private final PaymentGateway gateway;

    CheckoutService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    PaymentResult checkout(Money amount) {
        return gateway.charge(amount);
    }
}
```

The service knows the payment capability, not the provider's internal implementation. Encapsulation is about protecting state; abstraction is about simplifying what callers need to know.

## 08. Inheritance and polymorphism
Inheritance allows a subclass to extend a superclass. Java supports single class inheritance and multiple interface implementation.

```java
class Animal {
    void speak() { System.out.println("sound"); }
}
class Dog extends Animal {
    @Override void speak() { System.out.println("bark"); }
}
Animal pet = new Dog();
pet.speak(); // bark
```

**Runtime polymorphism:** overridden instance-method dispatch uses the actual object's class.
**Compile-time polymorphism:** overload selection is based on declared argument types and compile-time resolution.

Fields and static methods are hidden rather than dynamically overridden. Private methods are not overridden. Prefer composition when a relationship is not genuinely “is-a” or inheritance creates rigid coupling.

## 09. Method overloading vs overriding

| Point | Overloading | Overriding |
|---|---|---|
| Meaning | Same name, different parameter list | Subclass redefines inherited instance method |
| Resolution | Compile time | Runtime dispatch |
| Parameters | Must differ | Must match overriding rules |
| Return type | Cannot distinguish overloads alone | Same or covariant |
| Static methods | Can be overloaded | Hidden, not overridden |

Overriding rules:
- Visibility cannot be reduced.
- A broader checked exception cannot be declared.
- Covariant return types are allowed.
- `final` methods cannot be overridden.
- Use `@Override` so the compiler checks intent.

Overload resolution considers declared types, primitive widening, boxing, varargs and most-specific applicable methods. Ambiguous null overloads are a common interview trap.

## 10. this, super, static, final and access modifiers
- `this`: current object reference; resolves field/parameter conflicts and delegates constructors.
- `super`: accesses superclass members and invokes superclass constructor.
- `static`: belongs to the class; static methods have no `this`.
- `final` variable: assigned once; a final reference may still point to a mutable object.
- `final` method: cannot be overridden.
- `final` class: cannot be subclassed.
- `abstract`: incomplete class or method intended for concrete subclasses.

Access levels:

| Modifier | Same class | Same package | Subclass outside package | Other package |
|---|---:|---:|---:|---:|
| private | Yes | No | No | No |
| package-private | Yes | Yes | No* | No |
| protected | Yes | Yes | Yes* | No |
| public | Yes | Yes | Yes | Yes |

*Cross-package protected access is subject to subclass access rules; it is not unrestricted.

Top-level classes can be public or package-private. Prefer the least permissive visibility that meets the design requirement.

## Interview checklist
**SDE-1:** Four OOP pillars; constructor vs method; overload vs override; interface vs abstract class; this vs super.
**SDE-2:** Dynamic dispatch; composition vs inheritance; Liskov Substitution Principle; final reference vs immutable object; overload resolution.

## Rapid revision
- Encapsulation protects state; abstraction hides implementation complexity.
- Inheritance represents an “is-a” relationship.
- Overloading is compile-time; overriding is runtime dispatch.
- Static methods are hidden, not overridden.
- A final reference does not make its target immutable.
