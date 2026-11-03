# Module 11 — Spring Core & Spring Boot
**Topics 47–51 | Dependency management and application setup**

## 47. Inversion of Control and Dependency Injection
**Inversion of Control (IoC)** means an object does not control the creation and wiring of all its dependencies; a container or framework manages that responsibility.

**Dependency Injection (DI)** is a way to implement IoC by supplying dependencies from outside an object.

```java
@Service
class OrderService {
    private final PaymentGateway gateway;

    OrderService(PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
```

Constructor injection is generally preferred:
- Makes required dependencies explicit.
- Supports final fields and immutability.
- Simplifies unit testing.
- Avoids partially initialized objects.

Avoid field injection for core dependencies. Use interfaces where they represent a meaningful abstraction, not simply to add unnecessary layers.

## 48. Spring Beans, scopes and lifecycle
A **bean** is an object managed by the Spring IoC container. Beans can be declared through component scanning (`@Component`, `@Service`, `@Repository`, `@Controller`) or configuration methods (`@Bean`).

Common scopes:
- singleton: one bean instance per bean definition per container (default).
- prototype: a new instance each time the container is asked for it.
- request/session/application: web-context scopes.
- websocket: WebSocket session scope.

Singleton does not mean one instance per JVM globally. It means one instance per bean definition in a given container.

Simplified lifecycle:
1. Instantiate bean.
2. Populate dependencies and properties.
3. Invoke aware callbacks where applicable.
4. Run BeanPostProcessor before-initialization callbacks.
5. Invoke initialization callbacks (e.g. @PostConstruct, InitializingBean, custom init method).
6. Run after-initialization post-processors (may wrap bean in proxy).
7. Bean is ready for use.
8. On container shutdown, destruction callbacks run for managed singleton beans.

Prototype destruction is not fully managed by the container after handing the object to the caller.

## 49. ApplicationContext and Spring container
The BeanFactory is the basic container abstraction. ApplicationContext builds on it and adds enterprise features such as events, internationalization, resource loading and integration with AOP infrastructure.

The container:
- Reads configuration and component metadata.
- Creates and wires beans.
- Resolves dependencies.
- Applies post-processors and proxies.
- Manages lifecycle and scopes.

Circular dependencies are usually a design smell. Constructor-injected circular dependencies cannot be resolved by ordinary instantiation; refactor responsibilities rather than relying on workaround behaviour.

## 50. Spring Boot auto-configuration and startup flow
Spring Boot reduces manual setup through opinionated defaults and conditional configuration.

Typical startup:
1. `SpringApplication.run(...)` starts the application.
2. Environment and configuration are prepared.
3. ApplicationContext is created.
4. Component scanning and auto-configuration register bean definitions.
5. Beans are instantiated and wired.
6. Embedded server starts for web applications.
7. Application becomes ready.

`@SpringBootApplication` combines:
- `@SpringBootConfiguration` (configuration class).
- `@EnableAutoConfiguration`.
- `@ComponentScan`.

Auto-configuration uses classpath, properties and existing bean conditions. It backs off when the application provides a matching custom bean, depending on the condition.

Use `@ConditionalOnClass`, `@ConditionalOnMissingBean` and related conditions when creating auto-configuration. Use Actuator's conditions report to understand why a configuration matched or did not.

## 51. REST controllers, configuration and profiles
- `@RestController`: controller whose handler return values are written to the response body.
- `@RequestMapping`, `@GetMapping`, `@PostMapping`, etc.: map HTTP requests.
- `@RequestBody`: deserialize request body.
- `@PathVariable`: read URI path segment.
- `@RequestParam`: read query/form parameter.
- `@Valid`: trigger Bean Validation where configured.

Prefer constructor injection and DTOs rather than exposing persistence entities directly.

Configuration:
- `application.properties` or `application.yml`.
- `@ConfigurationProperties` for grouped, type-safe configuration.
- `@Value` for simple individual values.
- External environment variables and command-line properties can override defaults according to property-source precedence.

Profiles:
- `spring.profiles.active` activates profiles.
- `@Profile("dev")` limits bean/configuration registration to a profile.
- Keep secrets out of source control; use a secret manager or secure environment injection.

## Interview checklist
- IoC vs DI; constructor vs field injection.
- Bean vs ordinary Java object.
- Singleton scope meaning; prototype destruction.
- Bean lifecycle and BeanPostProcessor.
- ApplicationContext vs BeanFactory.
- How auto-configuration backs off.
- How configuration properties and profiles work.

## Rapid revision
- Spring container creates and wires beans.
- Constructor injection makes dependencies explicit.
- Default bean scope is singleton per container/bean definition.
- Boot auto-configuration is conditional, not magic.
- Never commit secrets in application configuration.
