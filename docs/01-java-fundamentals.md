# Module 01 — Java Fundamentals
**Topics 01–05 | Core language and execution model**

## 01. Java architecture: JDK, JRE and JVM
Java is a statically typed, class-based language. Java source is normally compiled to JVM bytecode, which allows the same class files to run on compatible JVM implementations across operating systems.

- **JVM:** loads class definitions, verifies bytecode, executes instructions, manages runtime memory and coordinates garbage collection. A JVM implementation is platform-specific.
- **JRE:** conceptual runtime package containing the JVM and runtime libraries. Modern distributions do not always ship a separate JRE.
- **JDK:** development kit containing runtime components plus tools such as `javac`, `java`, `javadoc`, `jshell` and diagnostic utilities.

| Component | Responsibility |
|---|---|
| JVM | Execute bytecode |
| JRE | Supply runtime environment |
| JDK | Develop, compile, debug and run |

**WORA:** Write Once, Run Anywhere refers to portable bytecode plus a compatible JVM. Native libraries, OS-specific paths, encodings or environment assumptions can still reduce portability.

**Interview checks:** Is JVM platform-independent? No; implementations are platform-specific. Is Java fully platform-independent in every application? Not necessarily, because application dependencies may use native or OS-specific behaviour.

## 02. Compilation and execution: source to bytecode
Compile and launch:

```bash
javac Main.java
java Main
```

Simplified runtime sequence:
1. Class loading locates and loads class definitions.
2. Linking performs verification, preparation and resolution.
3. Initialization executes class initialization logic when required.
4. The execution engine interprets bytecode and may JIT-compile hot code.
5. Runtime services manage memory, threads, exceptions and garbage collection.

**Bytecode** is the JVM instruction format stored in `.class` files; it is not native CPU code.

- **Interpreter:** executes bytecode instructions, allowing code to start without compiling every method first.
- **JIT compiler:** compiles frequently executed code into native machine code and can optimize using runtime profiling.
- **Deoptimization:** the JVM may return to interpreted execution if an optimization assumption becomes invalid.

Do not claim every method is always JIT-compiled or that `javac` directly produces machine code.

## 03. Primitive data types, variables and casting
Java has eight primitives:

| Type | Width / note | Example |
|---|---|---|
| byte | 8-bit signed | `byte b = 1;` |
| short | 16-bit signed | `short s = 2;` |
| int | 32-bit signed | `int n = 3;` |
| long | 64-bit signed | `long id = 4L;` |
| float | 32-bit IEEE 754 | `float f = 1.5f;` |
| double | 64-bit IEEE 754 | `double d = 1.5;` |
| char | 16-bit UTF-16 code unit | `char c = 'A';` |
| boolean | true/false; storage is JVM-specific | `boolean ok = true;` |

Fields receive default values; local variables must be definitely assigned before use. Reference variables can contain `null`; primitive variables cannot.

Java is **pass-by-value**. When an object reference is passed to a method, the reference value is copied; the method can mutate the referenced object but cannot reassign the caller's variable.

**Widening** is a permitted conversion to a wider type, usually automatic. **Narrowing** may lose information and generally requires a cast:

```java
int count = 42;
long total = count;          // widening
double price = 19.95;
int whole = (int) price;     // 19; fraction discarded
```

Arithmetic on `byte`, `short` and `char` generally promotes to `int`.

**Integer overflow:** fixed-width integer arithmetic wraps; it does not automatically throw an exception.

```java
int x = Integer.MAX_VALUE;
System.out.println(x + 1); // Integer.MIN_VALUE
```

**Floating-point precision:** binary floating-point cannot exactly represent many decimal fractions. Use a tolerance for approximate calculations and `BigDecimal` with an explicit scale/rounding policy for decimal business values.

## 04. Operators, control flow and loops
Operator groups: arithmetic (`+ - * / %`), relational (`== != < > <= >=`), logical (`&& || !`), bitwise (`& | ^ ~`), shifts (`<< >> >>>`), assignment, increment/decrement and ternary (`?:`).

**Short-circuiting:** `&&` skips its right side when left is false; `||` skips right side when left is true. Boolean `&` and `|` evaluate both sides.

```java
if (denominator != 0 && numerator / denominator > 2) {
    // division is safe from zero here
}
```

- `if/else`: conditional branching.
- `switch`: multi-way selection; modern switch expressions can return a value.
- `for`: initialization, condition and update in one construct.
- `while`: checks before each iteration.
- `do-while`: executes at least once.
- Enhanced `for`: traverses arrays and Iterable values.
- `break`: exits nearest loop/switch; `continue`: skips to next iteration; `return`: exits a method.

Watch for integer division (`5 / 2 == 2`), operator precedence and overflow.

## 05. Wrapper classes, autoboxing and unboxing
Wrapper types map primitives to objects: Byte, Short, Integer, Long, Float, Double, Character and Boolean. They are useful in generics and collections, which cannot use primitive type arguments.

```java
int primitive = 10;
Integer boxed = primitive;  // autoboxing
int value = boxed;          // unboxing
int parsed = Integer.parseInt("123");
```

Unboxing a null wrapper throws `NullPointerException`.

Java guarantees Integer caching for values -128 through 127; implementations may cache a wider range. Therefore, do not use `==` for wrapper value comparison:

```java
Integer a = 100, b = 100;
System.out.println(a == b);      // reference identity; may be true due to cache
System.out.println(a.equals(b)); // value equality
```

Use primitives when nullability is not required and boxing overhead is undesirable. Wrapper classes are immutable.

## Interview checklist
**SDE-1:** JDK/JRE/JVM; bytecode; primitive types; casting; pass-by-value; loops; boxing.
**SDE-2:** class loading phases; interpreter vs JIT; deoptimization; overflow; floating-point representation; null unboxing.

## Rapid revision
- Source → bytecode → JVM execution; JIT may compile hot code.
- JVM implementation is platform-specific; bytecode is portable.
- Java is always pass-by-value.
- Integer overflow wraps; floating-point decimal values can be inexact.
- Use `.equals()` for wrapper value equality.
