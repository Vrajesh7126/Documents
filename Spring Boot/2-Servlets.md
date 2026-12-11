# DispatcherServlet

It is a front controller of spring MVC.

```text
HTTP Request
     ↓
Tomcat
     ↓
DispatcherServlet
     ↓
HandlerMapping
     ↓
Controller
     ↓
Service
     ↓
Response
```

```java
@GetMapping("/employees")
public List<Employee> getEmployees() {
    return service.getEmployees();
}
```

**HandlerMapping :** which controller and method handles by `/employee`.

`HandlerMapping` finds `employeeController.getEmployees()`.

`HandlerAdapter` calls `employeeController.getEmployees()`.

`HandlerExceptionResolver` handles any exceptions thrown during the processing of the request.


# Filter vs Interceptor vs AOP

**Filter :**
- Servlet's feature.
- Runs before the request reaches the DispatcherServlet.

**Interceptor :**
- Spring MVC's feature.
- Runs before and after the controller methods.

**AOP :**
- Works around Spring-managed Bean methods.

# Spring AOP
- Used to add an extra behaviour around methods.

**AOP :** The feature want to run.
**Proxy :** The mechanism Spring can use to achieve it.

## Self-Invocation

Self-invocation = calling a method of the **same class** directly from another method of that class.

It **bypasses the Spring proxy**, so it breaks Spring AOP — annotations like `@Transactional`, `@Async`, `@Cacheable` on the called method are **ignored**.

```java
@Service
class OrderService {

    public void placeOrder() {
        saveOrder();   // same as this.saveOrder() → proxy bypassed, NO transaction
    }

    @Transactional
    public void saveOrder() { }
}
```

```text
Caller → Proxy → placeOrder() → this.saveOrder()   ❌ no proxy, no AOP
Caller → Proxy → saveOrder()                        ✅ AOP applied
```

**Fix:** Move `saveOrder()` into another bean and call it through that injected bean (the call then goes through its proxy).

# REST Controller Best Practices

## Sample Controller

```java
@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
@Validated
public class OrderController {

    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {

        OrderResponse response = orderService.createOrder(request);
        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(response);
    }

    @GetMapping("/{id}")
    public ResponseEntity<OrderResponse> getOrder(@PathVariable Long id) {
        return ResponseEntity.ok(orderService.getOrder(id));
    }

    @GetMapping
    public ResponseEntity<List<OrderResponse>> getAllOrders() {
        return ResponseEntity.ok(orderService.getAllOrders());
    }

    @PutMapping("/{id}")
    public ResponseEntity<OrderResponse> updateOrder(
            @PathVariable Long id,
            @Valid @RequestBody UpdateOrderRequest request) {
        return ResponseEntity.ok(orderService.updateOrder(id, request));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteOrder(@PathVariable Long id) {
        orderService.deleteOrder(id);
        return ResponseEntity.noContent().build();
    }
}
```

## DTOs with Validation

Don't expose entities directly in API requests/responses — use DTOs (see [DTO vs Entity](../Microservices/Microservice.md#35-dto-vs-entity)).

```java
public record CreateOrderRequest(
    @NotBlank(message = "Customer name is required")
    String customerName,

    @NotNull(message = "Amount is required")
    @Positive(message = "Amount must be positive")
    BigDecimal amount
) {}

public record OrderResponse(
    Long id,
    String customerName,
    BigDecimal amount,
    String status
) {}
```

## Recommended Project Structure

```text
com.example.order
├── controller   → OrderController.java                    (REST endpoints)
├── service      → OrderService.java, impl/OrderServiceImpl.java (business logic)
├── repository   → OrderRepository.java                    (DB access)
├── entity       → Order.java                              (JPA entity)
├── dto          → CreateOrderRequest.java, UpdateOrderRequest.java, OrderResponse.java
├── exception    → GlobalExceptionHandler.java, ResourceNotFoundException.java
└── mapper       → OrderMapper.java                        (Entity ↔ DTO)
```

## Best Practices Checklist

| Practice | Reason |
|----------|--------|
| `@RestController` | Exposes REST APIs |
| Constructor injection (`@RequiredArgsConstructor` + `final`) | Makes dependencies explicit and testable |
| `@Valid` | Validates incoming request body |
| `@Validated` (on class) | Enables validation of `@PathVariable` / `@RequestParam` constraints |
| DTOs | Don't expose internal entities |
| `ResponseEntity` | Controls HTTP status and response body |
| Service layer | Keeps business logic out of controllers |
| API versioning (`/api/v1`) | Supports backward compatibility |
| Proper HTTP methods & status codes | REST conventions (`201 Created`, `204 No Content`, …) |
| Global exception handler | Centralized error handling — see [Global Exception Handling](../Microservices/Microservice.md#37-global-exception-handling) |
| Pagination | Avoid returning huge datasets — see [Pagination](../Database/SQLQuery.md#pagination-offset-vs-cursor) |

**Key rule — keep controllers THIN.** A controller should only:
1. Receive the HTTP request
2. Validate input
3. Call the service layer
4. Return the HTTP response

