# Module 06 — Exceptions
**Topics 24–27 | Failure handling and reliable control flow**

## 24. Exception hierarchy: Throwable, Error and Exception
All Java throwables extend `Throwable`.

```text
Throwable
 ├── Error
 └── Exception
      └── RuntimeException
```

- **Error:** serious JVM/system-level conditions, e.g. OutOfMemoryError. Applications generally should not try to recover from arbitrary Errors.
- **Checked exception:** Exception subclasses other than RuntimeException; compiler requires catch or declaration.
- **Unchecked exception:** RuntimeException and its subclasses; compiler does not require handling. Often indicates programming errors or invalid runtime conditions.

Examples: IOException (checked), SQLException (checked), NullPointerException (unchecked), IllegalArgumentException (unchecked).

## 25. Checked vs unchecked exceptions
Use checked exceptions when callers can reasonably recover and the API benefits from making that obligation explicit. Use unchecked exceptions for programming errors, invalid arguments or failures that cannot sensibly be handled at every call site.

Do not catch Exception broadly just to silence the compiler. Catch the narrowest useful type and either handle it meaningfully or propagate it with context.

## 26. try-catch-finally, throw and throws
- `try`: code that may fail.
- `catch`: handles a matching throwable.
- `finally`: cleanup logic that normally runs whether the try completes or throws.
- `throw`: throws an exception instance.
- `throws`: declares possible checked exceptions in a method signature.

```java
try {
    return service.load(id);
} catch (IOException e) {
    throw new UncheckedIOException("Unable to load record " + id, e);
}
```

Prefer **try-with-resources** for AutoCloseable resources:

```java
try (BufferedReader reader = Files.newBufferedReader(path)) {
    return reader.readLine();
}
```

Resources close automatically, including when an exception occurs. If both the body and close fail, close failures are recorded as suppressed exceptions.

Important: `finally` may not run if the JVM exits abruptly (e.g. Runtime.halt, process kill, machine failure). Avoid returning from finally; it can hide a return value or exception from try/catch.

## 27. Custom exceptions and best practices
Create a domain-specific exception when it communicates a meaningful failure category:

```java
public class InsufficientFundsException extends RuntimeException {
    public InsufficientFundsException(String message) {
        super(message);
    }
}
```

Best practices:
- Use precise exception types.
- Preserve the cause when translating exceptions.
- Include useful context, but never leak secrets or sensitive data in messages/logs.
- Do not use exceptions for ordinary expected branching.
- Do not swallow exceptions silently.
- Keep exception handling at a layer that can take a meaningful action.
- Document exceptions that callers need to understand.
- Avoid catching Throwable; it includes serious Errors.

## Interview checklist
- Error vs Exception; checked vs unchecked.
- Difference between throw and throws.
- finally vs try-with-resources.
- What are suppressed exceptions?
- Why is returning from finally dangerous?
- How should exceptions be translated across layers?

## Rapid revision
- Throwable is the root; Error and Exception are branches.
- RuntimeException is unchecked.
- try-with-resources closes AutoCloseable resources.
- Preserve causes and handle exceptions where useful action is possible.
