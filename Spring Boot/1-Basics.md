# Spring Boot Startup Mechanism

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

flow:

```
main()
   ↓
SpringApplication.run()
   ↓
Create ApplicationContext
   ↓
Read configuration
   ↓
Component Scanning
   ↓
Auto-Configuration
   ↓
Create Beans + Dependency Injection
   ↓
Start Embedded Server
   ↓
Application Ready
```

1. **SpringApplication.run()**: Spring Boot uses `SpringApplication` to bootstrap the entire application.
2. **ApplicationContext is Created**: A container that manages all Spring Beans
3. **Configuration is processed**
4. **Component Scanning**: spring searches for classes such as `@Component`, `@Service`, `@Repository`, and `@Controller` and registers them as Bean definations**.
5. **Auto-Configuration**: Spring Boot checks your dependencies and configuration. For ex, if `spring-boot-starter-web` is on the classpath, it will automatically configure a `DispatcherServlet` and an `embedded Tomcat server` and `Spring MVC Infrastructure`.
6. **Beans are created**: Creates a Beans and performs dependency injection.
7. **Embedded server starts**
8. **Application Ready**: The application is fully started and ready to serve requests.

# @SpringBootApplication

1. **@Configuration**: Tells spring, "This class can contain Spring configuration/Bean definitions".
2. **@EnableAutoConfiguration**: Tells Spring Boot to "automatically configure your application based on the dependencies and configuration available."
3. **@ComponentScan**: Tells Spring "Search this package and its sub-packages for Spring components."

# Auto-Configuration Internals
- Spring Boot checks dependency,

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

This brings classes like:
- `DataSource.class`
- `JdbcTemplate.class`
...

**1. Class Path**

Now Spring can asks:

```java
@ConditionalOnClass(DataSource.class)
```

Meaning: "Only apply this configuration if `DataSource.class` is present on the classpath."

**2. Existing Beans**

Now suppose `DataSource.class` exists, Spring Boot asks another question:

```java
@ConditionalOnMissingBean(DataSource.class)
```

Meaning: "Has the developer already created a DataSource bean?"

If Developer does,

```java
@Bean
DataSource dataSource() {
    return new DataSource();
}
```

Then, Spring Boot doesn't create another one.

**3. Application Properties**

Now suppose Spring Boot decides, Okay I need to create a DataSource, but which database, which URL, which Username ?

you provide,

```
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.password=secret
```

Spring Boot reads these properties and uses them to create the `DataSource` bean.

**4. Conditions**

Spring Boot can also apply additional conditions based on the environment, properties, or custom conditions. For example:

```java
@ConditionalOnProperty(name = "spring.datasource.url", havingValue = "true")
```

Meaning: "Only create the DataSource bean if the property `spring.datasource.url` is defined as `true`."

```java
@ConditionalOnWebApplication
```

Meaning: "Only create the DataSource bean if the application is a web application."

```java
@ConditionalOnMissingClass("com.example.SomeClass")
```

Meaning: "Only create the DataSource bean if the class `com.example.SomeClass` is not present on the classpath."

```java
@ConditionalOnBean(DataSource.class)
```

Meaning: "Only create the DataSource bean if a `DataSource` bean is already present in the context."

# Component Scanning Internals
- Spring Boot internally search for classes annotated with `@Component`, `@Service`, `@Repository`, and `@Controller` within the base package and its sub-packages.
- Spring uses `ClassPathBeanDefinitionScanner` internally, it **doesn't create the actual object yet**, It creates a `BeanDefinition` containing metadata such as,
    - Class → EmployeeService
    - Scope → singleton
    - Lazy Initialization → false
    - Dependencies → ...
- Later, the **BeanFactory** uses that `BeanDefinition` to create the actual bean.

# Bean Lifecycle

Bean Lifecycle = how Spring **creates, initializes, uses, and destroys** a bean.

```java
@Component
class PaymentService {

    @PostConstruct
    public void init() {
        System.out.println("Bean Initialized");   // dependencies are already injected here
    }

    public void pay() {
        System.out.println("Payment Processing");
    }

    @PreDestroy
    public void destroy() {
        System.out.println("Bean Destroyed");
    }
}
```

```text
BeanDefinition → Create object → Inject dependencies → Aware callbacks
   → BeanPostProcessor (before) → Init callbacks → BeanPostProcessor (after)
   → Ready to use → Application shutdown → Destroy callbacks
```

| Step | What Happens | Hook / Example |
|------|--------------|----------------|
| 1. BeanDefinition | Component scanning registers the bean's metadata | `@Component` |
| 2. Instantiation | `BeanFactory` creates the object | Constructor |
| 3. Dependency Injection | Dependencies are injected | `@Autowired`, `@Value` |
| 4. Aware callbacks | Bean receives container info (only if implemented) | `BeanNameAware`, `ApplicationContextAware` |
| 5. BeanPostProcessor → before | `postProcessBeforeInitialization()` | Validation / custom logic |
| 6. Initialization | Init callbacks, in this order | `@PostConstruct` → `afterPropertiesSet()` → `@Bean(initMethod)` |
| 7. BeanPostProcessor → after | `postProcessAfterInitialization()` — may return a **proxy** instead of the original bean | `@Transactional`, `@Async`, AOP |
| 8. Ready | Application uses the bean | `pay()` |
| 9. Destruction | On context shutdown, in this order | `@PreDestroy` → `destroy()` → `@Bean(destroyMethod)` |

**Key points:**
- `@PostConstruct` runs **after** dependency injection, so all dependencies are available inside it.
- For **Prototype** beans, Spring does not manage destruction — `@PreDestroy` is **not** called, so clean up yourself.

## Custom BeanPostProcessor

A `BeanPostProcessor` is itself a bean; its methods are called for **every bean** Spring creates in that `ApplicationContext`.

```java
@Component
class PaymentService {

    @Value("${payment.api-key}")
    private String apiKey;

    @PostConstruct
    public void init() {
        System.out.println("PaymentService initialized with API key: " + apiKey);
    }
}
```

```java
@Component
class MyProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(Object bean, String name) {
        System.out.println("Before: " + name);

        // Runs before @PostConstruct — can validate @Autowired / @Value fields
        if (bean instanceof PaymentService service && service.getApiKey() == null) {
            throw new RuntimeException("API key is missing");
        }
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String name) {
        System.out.println("After: " + name);

        // Can wrap the bean in a proxy with extra behaviour
        // Spring uses this to implement @Async, @Transactional, AOP proxies
        return bean;
    }
}
```

---

# Bean Scopes

Scope = **how many instances** Spring creates for a bean and **how long** they live.

| Scope | Instances | Annotation | Example Use |
|-------|-----------|------------|-------------|
| **Singleton** (default) | 1 per IoC container | `@Scope("singleton")` or nothing | Stateless services, repositories |
| **Prototype** | New one every time it is requested from the container | `@Scope("prototype")` | Separate object per operation |
| **Request** | 1 per HTTP request | `@RequestScope` | Request-specific user info |
| **Session** | 1 per HTTP session | `@SessionScope` | Shopping cart |
| **Application** | 1 per `ServletContext` | `@ApplicationScope` | Data shared across the web app |
| **WebSocket** | 1 per WebSocket session | `@Scope("websocket")` | Chat session data |

```java
@Component
@Scope("prototype")
public class PaymentService { }
```

## Singleton vs Prototype

| Feature | Singleton | Prototype |
|---------|-----------|-----------|
| Instances | One, shared by every injection | New per container lookup |
| Default? | Yes | Must be configured |
| `@PreDestroy` called? | Yes | No |
| Shared between users | Yes | No (separate instances) |

## Important Traps ⚠️

1. **Singleton beans are NOT thread-safe** — modifying shared instance variables causes race conditions.
   ```java
   private int count = 0;  // ⚠️ Shared across all requests/threads
   ```

2. **Prototype injected into Singleton = created only once** (when the singleton is created), not on every method call.
   ```java
   @Autowired
   private PrototypeService proto;  // Same instance every call
   ```
   Fix: inject `ObjectProvider<PrototypeService>` and call `getObject()` when a new instance is needed.

3. **`@PreDestroy` is not called for Prototype beans.**

4. **Request/Session scopes need a web-aware context** — they don't work in a non-web application.

## Quick Revision

✅ **Lifecycle:** Create → Inject → Initialize (`@PostConstruct`) → Ready → Destroy (`@PreDestroy`)

✅ **Scope:** Lifetime + instance-sharing behaviour of a bean

✅ **Default scope:** Singleton (one per container) — Prototype = new instance per lookup

---

# Dependency Injection Internals

`BeanFactory` performs dependency injection.

`AbstractAutowireCapableBeanFactory` is responsible for creating and initializing beans.

`AutowiredAnnotationBeanPostProcessor` is specific `BeanPostProcessor` whose role is to process the `@Autowired` annotation.

```java
interface PaymentService { }

@Service
class StripePaymentService implements PaymentService { }

@Service
class PaypalPaymentService implements PaymentService { }
```

```java
@Autowired
PaymentService paymentService;
```

Result: `NoUniqueBeanDefinitionException`.

Solution: `@Qualifier` above the injection point or `@Primary` above the bean definition.

# Circular Dependencies

Circular dependency happens when **two or more beans depend on each other**.

`OrderService → PaymentService → OrderService`

```java
@Service
class OrderService {
    @Autowired
    private PaymentService paymentService;
}

@Service
class PaymentService {
    @Autowired
    private OrderService orderService;
}
```

## How Spring Handles It

| Scenario | Result | Reason |
|----------|--------|--------|
| **Singleton + Setter/Field Injection** | ✅ Resolved | Spring creates the object first, then injects dependencies afterward |
| **Constructor Injection** | ❌ Error | An object can't be constructed until its constructor arguments exist |
| **Prototype Beans** | ❌ Error | Not cached by Spring, so it can't hand out an early reference |

**Note:** Since **Spring Boot 2.6**, circular references are **blocked by default** (even field injection fails at startup) unless `spring.main.allow-circular-references=true`.

**Best approach:** Avoid circular dependencies by refactoring the design (e.g., move the shared logic into a third bean).

---

# BeanFactory vs ApplicationContext

```text
BeanFactory
    ↓
Basic IoC / DI container


ApplicationContext
    ↓
BeanFactory +
    ├── Application Events
    ├── Internationalization (MessageSource)
    ├── Resource Loading
    ├── Automatic BeanPostProcessor registration
    ├── Automatic BeanFactoryPostProcessor registration
    ├── Application lifecycle integration
    └── Parent/Child context support
```

# FactoryBean

```java
@Component
class MyFactoryBean implements FactoryBean<Employee> {

    @Override
    public Employee getObject() {
        return new Employee();
    }

    @Override
    public Class<?> getObjectType() {
        return Employee.class;
    }
}
```

```java
Employee employee = context.getBean("myFactory", Employee.class);
```

result: an instance of `Employee` created by `MyFactoryBean`.

```java
MyFactoryBean myFactoryBean = context.getBean("&myFactory", MyFactoryBean.class);
```

result: an instance of `MyFactoryBean` itself, not the `Employee` it creates.

# @Configuration & Proxying

```java
@Configuration
class AppConfig {
    @Bean
    EmployeeRepository repository() {
        return new EmployeeRepository();
    }

    @Bean
    EmployeeService service() {
        return new EmployeeService(repository());
    }
}
```

When `service()` calls `repository()`, Spring intercepts the call and give the same `EmployeeRepository` instance.

```text
service()
    ↓
repository()
    ↓
Spring proxy intercepts
    ↓
existing Repository Bean
```

Without this mechanism, Spring could create another object.

```java
@Configuration(proxyBeanMethods = false)
```

This disables the method interception, use it when `@Bean` method don't directly call each other and not need the singleton-preserving behavior.
