# Microservices with Java & Spring Boot — Revision Notes

> **Core idea:** Microservices are independently deployable services organized around business capabilities, communicating through APIs/events, with independent scaling, resilience, observability, and deployment.

---

## Index

- **[Part 1 — Foundations](#part-1--foundations)**
  - [1.1 What Is a Microservice?](#11-what-is-a-microservice)
  - [1.2 Monolith vs Microservices](#12-monolith-vs-microservices)
  - [1.3 What Makes a Good Microservice?](#13-what-makes-a-good-microservice)
  - [1.4 Bounded Context](#14-bounded-context)
  - [1.5 High Cohesion](#15-high-cohesion)
  - [1.6 Loose Coupling](#16-loose-coupling)
  - [1.7 Microservice Granularity](#17-microservice-granularity)
  - [1.8 Service Ownership](#18-service-ownership)
- **[Part 2 — Data Ownership](#part-2--data-ownership)**
  - [2.1 Database per Service](#21-database-per-service)
  - [2.2 Shared Database Anti-Pattern](#22-shared-database-anti-pattern)
  - [2.3 Polyglot Persistence](#23-polyglot-persistence)
  - [2.4 Database Migration](#24-database-migration)
- **[Part 3 — Building a Single Spring Boot Service](#part-3--building-a-single-spring-boot-service)**
  - [3.1 Common Spring Boot Microservice Components](#31-common-spring-boot-microservice-components)
  - [3.2 Typical Layering: Controller, Service, Repository](#32-typical-layering-controller-service-repository)
  - [3.3 REST API Basics](#33-rest-api-basics)
  - [3.4 HTTP Status Codes](#34-http-status-codes)
  - [3.5 DTO vs Entity](#35-dto-vs-entity)
  - [3.6 Validation](#36-validation)
  - [3.7 Global Exception Handling](#37-global-exception-handling)
  - [3.8 API Error Response](#38-api-error-response)
- **[Part 4 — Service-to-Service Communication](#part-4--service-to-service-communication)**
  - [4.1 Synchronous vs Asynchronous Communication](#41-synchronous-vs-asynchronous-communication)
  - [4.2 REST vs gRPC](#42-rest-vs-grpc)
  - [4.3 HTTP Connection Pooling](#43-http-connection-pooling)
  - [4.4 API Versioning](#44-api-versioning)
  - [4.5 Backward Compatibility](#45-backward-compatibility)
- **[Part 5 — Event-Driven Communication](#part-5--event-driven-communication)**
  - [5.1 Event-Driven Architecture](#51-event-driven-architecture)
  - [5.2 Event vs Command](#52-event-vs-command)
  - [5.3 Kafka Retry and Dead Letter Topic](#53-kafka-retry-and-dead-letter-topic)
  - [5.4 Backpressure](#54-backpressure)
  - [5.5 Bulk Processing](#55-bulk-processing)
- **[Part 6 — API Gateway, Service Discovery & Load Balancing](#part-6--api-gateway-service-discovery--load-balancing)**
  - [6.1 API Gateway](#61-api-gateway)
  - [6.2 Service Discovery](#62-service-discovery)
  - [6.3 Load Balancing](#63-load-balancing)
  - [6.4 Client-Side vs Server-Side Discovery](#64-client-side-vs-server-side-discovery)
  - [6.5 API Aggregation and API Composition](#65-api-aggregation-and-api-composition)
  - [6.6 Backend for Frontend (BFF)](#66-backend-for-frontend-bff)
- **[Part 7 — Configuration](#part-7--configuration)**
  - [7.1 Configuration Management](#71-configuration-management)
  - [7.2 Spring Profiles](#72-spring-profiles)
- **[Part 8 — Resilience & Fault Tolerance](#part-8--resilience--fault-tolerance)**
  - [8.1 Resilience vs Fault Tolerance](#81-resilience-vs-fault-tolerance)
  - [8.2 Timeout](#82-timeout)
  - [8.3 Retry](#83-retry)
  - [8.4 Circuit Breaker](#84-circuit-breaker)
  - [8.5 Fallback](#85-fallback)
  - [8.6 Fail Fast](#86-fail-fast)
  - [8.7 Bulkhead Pattern](#87-bulkhead-pattern)
  - [8.8 Rate Limiting](#88-rate-limiting)
  - [8.9 Graceful Degradation](#89-graceful-degradation)
- **[Part 9 — Data Consistency & Distributed Transactions](#part-9--data-consistency--distributed-transactions)**
  - [9.1 Strong vs Eventual Consistency](#91-strong-vs-eventual-consistency)
  - [9.2 CAP Theorem](#92-cap-theorem)
  - [9.3 Transactions in Microservices](#93-transactions-in-microservices)
  - [9.4 Two-Phase Commit (2PC)](#94-two-phase-commit-2pc)
  - [9.5 Saga Pattern](#95-saga-pattern)
  - [9.6 Transactional Outbox Pattern](#96-transactional-outbox-pattern)
  - [9.7 Idempotency](#97-idempotency)
  - [9.8 Transactional Inbox / Idempotent Consumer](#98-transactional-inbox--idempotent-consumer)
  - [9.9 Distributed Lock](#99-distributed-lock)
- **[Part 10 — Caching](#part-10--caching)**
  - [10.1 What Is Caching?](#101-what-is-caching)
  - [10.2 Caching Strategies](#102-caching-strategies)
  - [10.3 Spring Caching Annotations](#103-spring-caching-annotations)
  - [10.4 Caching Challenges](#104-caching-challenges)
- **[Part 11 — Security](#part-11--security)**
  - [11.1 Authentication vs Authorization](#111-authentication-vs-authorization)
  - [11.2 Username + Password Authentication](#112-username--password-authentication)
  - [11.3 JWT](#113-jwt)
  - [11.4 OAuth 2.0](#114-oauth-20)
  - [11.5 Service-to-Service Security](#115-service-to-service-security)
  - [11.6 Security at Multiple Layers](#116-security-at-multiple-layers)
  - [11.7 Secrets Management](#117-secrets-management)
- **[Part 12 — Observability](#part-12--observability)**
  - [12.1 What Is Observability?](#121-what-is-observability)
  - [12.2 Distributed Logging](#122-distributed-logging)
  - [12.3 Distributed Tracing](#123-distributed-tracing)
  - [12.4 Metrics and Monitoring](#124-metrics-and-monitoring)
  - [12.5 Latency vs Throughput](#125-latency-vs-throughput)
- **[Part 13 — Deployment, Scaling & Operations](#part-13--deployment-scaling--operations)**
  - [13.1 Health Checks: Liveness and Readiness](#131-health-checks-liveness-and-readiness)
  - [13.2 Horizontal vs Vertical Scaling](#132-horizontal-vs-vertical-scaling)
  - [13.3 Stateless Services](#133-stateless-services)
  - [13.4 Twelve-Factor App Principles](#134-twelve-factor-app-principles)
  - [13.5 CI/CD in Microservices](#135-cicd-in-microservices)
  - [13.6 Deployment Strategies](#136-deployment-strategies)
  - [13.7 Service Mesh](#137-service-mesh)
- **[Part 14 — Testing Microservices](#part-14--testing-microservices)**
  - [14.1 Test Levels](#141-test-levels)
  - [14.2 Testcontainers](#142-testcontainers)
  - [14.3 Distributed System Testing](#143-distributed-system-testing)
- **[Part 15 — Common Pitfalls](#part-15--common-pitfalls)**
  - [15.1 Distributed Monolith](#151-distributed-monolith)
  - [15.2 Shared Libraries](#152-shared-libraries)
- **[Part 16 — Putting It All Together](#part-16--putting-it-all-together)**
  - [16.1 E-commerce Architecture (Mental Map)](#161-e-commerce-architecture-mental-map)
  - [16.2 Full Order Flow](#162-full-order-flow)
  - [16.3 Design Checklist](#163-design-checklist)
- **[Part 17 — Interview Preparation](#part-17--interview-preparation)**
  - [17.1 Answer Template for Scenarios](#171-answer-template-for-scenarios)
  - [17.2 Scenario Questions](#172-scenario-questions)
  - [17.3 Concept Questions](#173-concept-questions)
  - [17.4 30-Second Summary](#174-30-second-summary)
- **[Part 18 — Quick Revision](#part-18--quick-revision)**
  - [18.1 One-Line Definitions](#181-one-line-definitions)
  - [18.2 Revision Priority](#182-revision-priority)
- **[Appendix — OOP: IS-A and HAS-A](#appendix--oop-is-a-and-has-a)**
  - [A.1 IS-A](#a1-is-a)
  - [A.2 HAS-A](#a2-has-a)

---

## Learning Roadmap

```text
Foundations -> Data Ownership -> Single Service -> Communication -> Kafka/Events
-> Gateway/Discovery/LB -> Configuration -> Resilience -> Consistency -> Caching
-> Security -> Observability -> Deployment & Scaling -> Testing -> Pitfalls
-> Full Example -> Interview Prep -> Quick Revision
```

---

## Part 1 — Foundations

### 1.1 What Is a Microservice?

A small, independently deployable service that handles **one business responsibility**.

```text
E-commerce System

User Service          -> Users
Product Service       -> Products
Order Service         -> Orders
Payment Service       -> Payments
Notification Service  -> Email/SMS
Inventory Service     -> Stock
```

"Micro" does not mean "small classes". It means **focused on one business capability**.

A good microservice is:

- Focused on a business capability
- Independently deployable
- Independently scalable
- Loosely coupled
- Highly cohesive (related parts work together)
- Owned around a clear domain boundary
- Responsible for its own data

> **Interview answer:** Microservices is an architectural style where an application is divided into independently deployable services, each responsible for a specific business capability.

---

### 1.2 Monolith vs Microservices

**Monolith:** all business capabilities in **one deployable application**.

```text
                 Monolithic Application
        +-----------------------------------+
        | User + Order + Payment + Inventory|
        +-----------------------------------+
                       |
                    One DB
```

Problems as the system grows:

- Large codebase
- Difficult deployments
- One component can affect the whole application
- Scaling one feature means scaling the whole app
- Tight coupling between modules
- Large teams interfere with each other

**Microservices:** each service is developed, deployed, and scaled independently.

```text
User Service       -> User DB
Order Service      -> Order DB
Payment Service    -> Payment DB
Inventory Service  -> Inventory DB
```

**Important:** Microservices are not automatically better. They add complexity:

- Network communication
- Distributed transactions
- Distributed debugging
- Deployment complexity
- Service discovery
- Observability
- Eventual consistency (data is temporarily out of sync, then becomes consistent)
- Failure handling

A **modular monolith** can be a better choice for some systems.

---

### 1.3 What Makes a Good Microservice?

```text
One business responsibility + High cohesion + Loose coupling
+ Independent deployment + Independent scaling + Clear ownership
```

**Bad boundary:**

```text
PaymentService
    -> User
    -> Order
    -> Payment
    -> Email
    -> Inventory
```

**Better boundaries:**

```text
UserService         -> User functionality
OrderService        -> Order functionality
PaymentService      -> Payment functionality
NotificationService -> Notification functionality
InventoryService    -> Inventory functionality
```

Split around **business/domain boundaries**, not because a class became large.

---

### 1.4 Bounded Context

Each service's boundary defines **how it understands and manages its business concepts**. The same word can mean different things in different services.

The word **"Order"** in three services:

| Service | "Order" means |
|---|---|
| Order Service | Order ID, items, order status |
| Payment Service | Order ID and amount to charge |
| Inventory Service | Items and quantities to reserve |

Same order, but each service has **its own model and business rules**.

---

### 1.5 High Cohesion

Related functionality stays together.

```text
Good:                         Bad:
Payment Service               Payment Service
    -> Make payment               -> Payment
    -> Refund                     -> User
    -> Payment status             -> Inventory
    -> Payment validation         -> Email
```

---

### 1.6 Loose Coupling

A service should know as little as possible about another service's internals.

```text
Bad:                                    Better:
Order Service                           Order Service
      |                                       | API / Event
      +-- directly accesses --> Payment DB    v
                                        Payment Service -> Payment DB
```

Order Service should not depend on Payment Service's internal tables.

---

### 1.7 Microservice Granularity

```text
Too few services:  1 huge service      -> basically a monolith
Too many services: 100 tiny services   -> hard to manage
```

Both are problematic. The goal is a meaningful business boundary.

> **Interview answer:** Service size should be determined by business capability, cohesion, coupling, team ownership, and operational cost, not by an arbitrary number of classes or lines of code.

---

### 1.8 Service Ownership

One team should own the service's:

```text
Code, API, Database/schema, Deployment, Monitoring, Operational responsibility
```

This improves team autonomy.

---

## Part 2 — Data Ownership

### 2.1 Database per Service

```text
User Service       -> User DB
Order Service      -> Order DB
Payment Service    -> Payment DB
```

Instead of:

```text
                Shared DB
              /    |    \
          User   Order  Payment
```

**Why?** It gives each service autonomy. A service can:

- Change its schema independently
- Choose a suitable database technology
- Deploy independently
- Control its own data

---

### 2.2 Shared Database Anti-Pattern

```text
Order Service ----\
Payment Service ----> Shared DB
User Service ------/
```

One schema change can **break many services**, which reduces service autonomy.

---

### 2.3 Polyglot Persistence

Different services may use **different databases** when there is a good reason.

```text
Order Service      -> PostgreSQL
Product Search     -> Elasticsearch
Cache              -> Redis
Analytics          -> Data Warehouse
```

Don't use different databases just to try new technology.

---

### 2.4 Database Migration

⏭️ *Skipped*

- Each service owns **its own schema and migrations**.
- Tools: **Flyway**, **Liquibase**.

```text
Order Service -> Order DB -> Flyway migrations
```

Never change production schemas manually without a controlled migration strategy.

---

## Part 3 — Building a Single Spring Boot Service

### 3.1 Common Spring Boot Microservice Components

```text
Spring Boot, Spring Web, Spring Data JPA, Spring Security, Spring Validation, Spring Actuator
Spring Cloud Gateway, Spring Cloud OpenFeign, Spring Cloud LoadBalancer, Spring Cloud Config
Kafka / Spring for Apache Kafka, Resilience4j
Docker, Kubernetes
```

Not every project uses all of them.

---

### 3.2 Typical Layering: Controller, Service, Repository

```text
Controller -> Service -> Repository -> Database
```

```java
@RestController
class OrderController {

    @GetMapping("/orders/{id}")
    public OrderDto get(@PathVariable Long id) {
        return orderService.get(id);
    }
}
```

Keep business logic in the **service/domain layer**, not in controllers.

---

### 3.3 REST API Basics

```java
@RestController
@RequestMapping("/orders")
public class OrderController {

    @GetMapping("/{id}")
    public Order getOrder(@PathVariable Long id) {
        return orderService.getOrder(id);
    }
}
```

```text
GET /orders/101   ->   { "id": 101, "status": "CREATED" }
```

**HTTP Methods:**

```text
GET     -> Read
POST    -> Create
PUT     -> Replace/update a resource
PATCH   -> Partial update
DELETE  -> Delete
```

---

### 3.4 HTTP Status Codes

```text
200 OK                    400 Bad Request             500 Internal Server Error
201 Created               401 Unauthorized            502 Bad Gateway
204 No Content            403 Forbidden               503 Service Unavailable
                          404 Not Found               504 Gateway Timeout
                          409 Conflict
                          422 Unprocessable Content (where applicable)
```

**401 vs 403:**

- **401 Unauthorized** — authentication is missing or invalid.
- **403 Forbidden** — the user is authenticated but not allowed to do the operation.

---

### 3.5 DTO vs Entity

Don't expose JPA entities directly from APIs.

```text
Database Entity -> Service -> DTO -> API Response
```

Benefits:

- API contract is independent of the DB structure
- No accidental exposure of fields
- Better versioning
- Better control over serialization

---

### 3.6 Validation

Spring Boot uses **Bean Validation**:

```java
public record CreateOrderRequest(
    @NotNull Long customerId,
    @NotEmpty List<Long> productIds
) {}
```

```java
@PostMapping
public OrderDto create(@Valid @RequestBody CreateOrderRequest request) {
    return orderService.create(request);
}
```

Handle invalid input consistently.

---

### 3.7 Global Exception Handling

Use `@RestControllerAdvice` to standardize API errors:

```java
@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    ResponseEntity<?> handle(OrderNotFoundException ex) {
        // return consistent error response
    }
}
```

---

### 3.8 API Error Response

```json
{
  "timestamp": "2026-08-18T10:30:00Z",
  "status": 404,
  "code": "ORDER_NOT_FOUND",
  "message": "Order was not found",
  "traceId": "abc123"
}
```

Never expose internal stack traces to clients.

---

## Part 4 — Service-to-Service Communication

### 4.1 Synchronous vs Asynchronous Communication

#### Synchronous

Service A calls Service B and **waits** for the response.

```text
Order Service --HTTP--> Payment Service --response--> Order Service
```

Technologies: REST, gRPC, HTTP clients, OpenFeign.

**`RestClient`** — sync call, Get response on the same thread.

```java
User user = restClient.get()
              .uri("/users/1")
              .retrieve()
              .body(User.class);
```

**`WebClient`** — async (non-blocking) call, When request arrives, it could be redirected to the another thread.

```java
Mono<User> user = webClient.get()
                    .uri("/users/1")
                    .retrieve()
                    .bodyToMono(User.class);
```

**`OpenFeign`** — call an API through an interface. Sync call:

```java
@FeignClient(name = "user-service")
public interface UserClient {
  @GetMapping("/users/{id}")
  User getUser(@PathVariable Long id);
}
```

**Disadvantages:**

- Services become runtime-dependent on each other
- Latency accumulates (total response time grows across the call chain)
- Failure propagates (one service's failure affects its caller)
- Cascading failures are possible

#### Asynchronous

Service A **publishes a message/event** and doesn't wait for a response.

```text
Order Service --OrderCreated--> Kafka --> Payment
                                      --> Notification
```

Technologies: Apache Kafka, RabbitMQ, other messaging systems.

| Advantages | Disadvantages |
|---|---|
| Loose runtime coupling | Harder debugging |
| Good for event-driven architecture | Eventual consistency |
| Consumers process independently | Duplicate messages must be handled |
| | Ordering/retry/error handling must be designed |

---

### 4.2 REST vs gRPC

| REST | gRPC |
|---|---|
| HTTP-based | Commonly HTTP/2 |
| Commonly JSON | Protocol Buffers |
| Easy for browsers/public APIs | Strongly typed contracts |
| Widely understood | Efficient for service-to-service calls; supports streaming |

> **Interview answer:** REST is common for external/public APIs, while gRPC is useful for efficient, strongly typed internal service-to-service communication.

---

### 4.3 HTTP Connection Pooling

Creating a new network connection for every request is expensive. **Connection pools reuse connections**.

Improves **latency, resource usage, and throughput**. Important for high-throughput service-to-service calls.

---

### 4.4 API Versioning

When a new API version is released, the **old version must keep working** for old clients.

```text
URI Versioning    : /api/v1/users
Query Parameter   : /api/users?version=1
Header Versioning : X-API-Version: 1
```

---

### 4.5 Backward Compatibility

Make changes **without breaking existing clients**.

```text
Old: { "id": 101, "name": "Vrajesh" }
New: { "id": 101, "name": "Vrajesh", "email": "vrajesh@gmail.com" }
```

Existing clients still work because the old fields are unchanged.

**Breaks compatibility:**

- Removing an existing field
- Renaming a field
- Changing a field's data type
- Making an optional field mandatory

---

## Part 5 — Event-Driven Communication

### 5.1 Event-Driven Architecture

Services communicate through a **publisher–consumer model** instead of calling each other directly.

```text
Instead of:               Use:
Order -> Payment          Order --OrderCreated--> Event Broker --> Payment
Order -> Notification                                          --> Notification
```

This reduces direct coupling between producers and consumers.

---

### 5.2 Event vs Command

| Event | Command |
|---|---|
| Something **already happened** | Someone **asks** a service to do something |
| Past tense: `OrderCreated`, `PaymentCompleted` | `CreateOrder`, `ProcessPayment` |

---

### 5.3 Kafka Retry and Dead Letter Topic

If a consumer cannot process a message:

```text
Kafka -> Consumer (X fail) -> Retry (X fail) -> Dead Letter Topic
```

A **DLT/DLQ** stores messages that still fail after the configured attempts, so they can be investigated or recovered later.

---

### 5.4 Backpressure

**Slow down producers when consumers can't keep up.**

```text
Producer -> 1 million events/sec
Consumer -> 10,000 events/sec     => queues grow indefinitely
```

Mechanisms:

- Bounded queues
- Rate limiting
- Reactive backpressure
- Consumer scaling
- Kafka partition scaling

---

### 5.5 Bulk Processing

Consumers process messages **in batches**.

- ✅ Better throughput, fewer network/DB calls
- ❌ May increase latency

Choose based on business requirements.

---

## Part 6 — API Gateway, Service Discovery & Load Balancing

### 6.1 API Gateway

A **single entry point** that clients use to reach many microservices.

```text
Without Gateway:                       With Gateway:
Client --> User Service    (8081)      Client --> API Gateway (8080)
       --> Order Service   (8082)                    |--> User
       --> Payment Service (8083)                    |--> Order
                                                     |--> Payment
```

The client calls `http://localhost:8080/orders`, and the Gateway forwards the request to the correct service.

**Implementation (Spring Cloud Gateway):**

1. Create a separate Spring Boot app `api-gateway` with the **Spring Cloud Gateway** dependency.
2. Define routes in `application.yml`:

```yaml
server:
  port: 8080

spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: http://localhost:8081
          predicates:
            - Path=/users/**

        - id: order-service
          uri: http://localhost:8082
          predicates:
            - Path=/orders/**

        - id: payment-service
          uri: http://localhost:8083
          predicates:
            - Path=/payments/**
```

3. Start the Gateway (8080) and the services (8081–8083), then call `GET http://localhost:8080/orders/101`.

**Responsibilities:**

- **Routing** — forward each request to the right service (e.g., by URL)
- **Authentication** — validate JWT before forwarding
- **Authorization**
- **Rate limiting**
- **Request filtering**
- **Load balancing** — spread requests across instances
- **CORS handling** — decide which browser frontends can call the APIs
- **Header manipulation**
- **Logging/Observability**
- **TLS termination** — decrypt HTTPS and forward plain HTTP to the service
- **Aggregation** — combine results from several services into one response

---

### 6.2 Service Discovery

Lets services **find each other's IP and port automatically**.

**Why not hardcode `http://localhost:8083`?** Because services run as multiple instances, with different IPs/ports, and they start, stop, and restart, so their addresses change.

```text
             Service Registry
             /      |       \
         Order    Payment    User
```

#### How Eureka Works

**Eureka** keeps a **Service Registry** of all registered services.

1. **Registration** — On startup, Order Service registers its name (`ORDER-SERVICE`), IP, and port.
2. **Discovery** — To call Payment, Order Service asks Eureka for the instances of `PAYMENT-SERVICE`.
3. **Communication** — Eureka returns the addresses, and Order Service calls one of them.

#### Eureka Setup in Spring Boot

**Step 1 — Eureka Server** (separate app `eureka-server`):

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableEurekaServer   // makes this app a Eureka Server
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

```yaml
server:
  port: 8761

spring:
  application:
    name: eureka-server

eureka:
  client:
    register-with-eureka: false  # The server does not register itself
    fetch-registry: false        # The server does not fetch a registry
```

**Step 2 — Register a service (Eureka Client):**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

```yaml
server:
  port: 8082

spring:
  application:
    name: ORDER-SERVICE

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

Do the same for User and Payment Services.

**Step 3 — Verify:** Start Eureka (8761), User (8081), Order (8082), Payment (8083).

#### API Gateway with Eureka

Use the **service name** instead of a hardcoded IP/port:

```yaml
server:
  port: 8080

spring:
  application:
    name: API-GATEWAY
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://ORDER-SERVICE
          predicates:
            - Path=/orders/**

        - id: payment-service
          uri: lb://PAYMENT-SERVICE
          predicates:
            - Path=/payments/**

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

`lb://` tells the Gateway to use **Spring Cloud LoadBalancer** to discover instances and pick one.

**Other tools:** Eureka, Consul, Kubernetes service discovery.

> **Interview answer:** Service discovery dynamically resolves the network location of service instances, so clients don't need to hardcode hostnames and ports.

---

### 6.3 Load Balancing

Distribute requests across instances:

```text
Request 1 -> Payment-1
Request 2 -> Payment-2
Request 3 -> Payment-3
```

Improves **scalability, availability, and resource utilization**.

**Types:**

- **Client-side** — the client selects an instance.
- **Server-side** — a load balancer selects an instance.

#### Spring Cloud LoadBalancer (Client-Side)

Runs **on the caller's side**, not on the Eureka Server. It works with the **Eureka Client** to fetch the instance addresses and pick one (**client-side discovery**).

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>
```

**Option 1 — Load-balanced WebClient:**

```java
@Configuration
public class WebClientConfig {

    @Bean
    @LoadBalanced   // enables load balancing by service name
    public WebClient.Builder webClientBuilder() {
        return WebClient.builder();
    }
}
```

```java
@Service
public class OrderService {

    private final WebClient webClient;

    public OrderService(WebClient.Builder builder) {
        this.webClient = builder.build();
    }

    public Mono<Payment> makePayment() {
        return webClient.get()
                .uri("http://PAYMENT-SERVICE/pay")
                .retrieve()
                .bodyToMono(Payment.class);
    }
}
```

**Option 2 — OpenFeign:**

```java
@FeignClient(name = "PAYMENT-SERVICE")
public interface PaymentClient {

    @GetMapping("/pay")
    Payment pay();
}
```

**Default algorithm:** Round Robin.

**Custom algorithm:** implement `ReactorServiceInstanceLoadBalancer`:

```java
public class CustomLoadBalancer implements ReactorServiceInstanceLoadBalancer {

    @Override
    public Mono<Response<ServiceInstance>> choose(Request request) {
        // Get available service instances
        // Apply your selection logic
        // Return the selected instance
    }
}
```

---

### 6.4 Client-Side vs Server-Side Discovery

```text
Client-side : Client -> Registry -> choose instance -> Service   (Spring Cloud LoadBalancer)
Server-side : Client -> Load Balancer -> Service instance
```

**Server-side options:**

1. **Kubernetes Service** — built-in discovery and load balancing:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  type: ClusterIP
  selector:
    app: order-service
  ports:
    - port: 80
      targetPort: 8080
```

2. **AWS Load Balancer**
3. **Nginx**

In Kubernetes, discovery is usually handled by the platform itself.

---

### 6.5 API Aggregation and API Composition

**API Aggregation** — combine multiple API calls behind **one endpoint** (usually at the API Gateway).

> A dashboard needs User + Orders + Payments. The frontend calls one endpoint, `GET /api/dashboard/101`, and the aggregator calls all three services and combines the responses.

**API Composition** — fetch data from multiple services and combine it into **one meaningful response**.

> Order Details = Order Service + User Service + Product Service:

```json
{
  "orderId": 101,
  "customer": { "name": "Vrajesh" },
  "products": [ { "name": "Laptop", "price": 50000 } ]
}
```

---

### 6.6 Backend for Frontend (BFF)

A **client-specific backend layer**, because different clients need different API shapes.

```text
Mobile App -> Mobile BFF  \
                           --> Backend Services
Web App    -> Web BFF     /
```

---

## Part 7 — Configuration

### 7.1 Configuration Management

Don't hardcode environment-specific values:

```java
String url = "http://localhost:8082";   // ❌
```

Externalize them:

```properties
payment.service.url=http://payment-service
```

**Sources:** `application.properties`, `application.yml`, environment variables, Spring Cloud Config, Kubernetes ConfigMap, Kubernetes Secret, secret/config management platforms.

**Why?** Switching environments should need **no code change**.

```text
Dev  : payment.service.url=http://localhost:8082
Prod : payment.service.url=http://payment-service
```

---

### 7.2 Spring Profiles

Environment-specific configuration:

```text
application.yml
application-dev.yml
application-test.yml
application-prod.yml
```

Activate with: `spring.profiles.active=prod`

Use profiles for environment settings. Keep **secrets** in a proper secret-management mechanism.

---

## Part 8 — Resilience & Fault Tolerance

### 8.1 Resilience vs Fault Tolerance

- **Resilience** — the ability to **recover from failure**. *Example:* Payment Service is down, so Order Service retries or returns a fallback.
- **Fault Tolerance** — the ability to **keep working despite failure**. *Example:* another Payment instance takes over when one fails.

**Patterns:** Timeout, Retry, Circuit Breaker, Bulkhead, Fallback, Rate Limiting.

**Resilience4j** is a popular library for resilience patterns in Java/Spring Boot.

---

### 8.2 Timeout

**Problem:** Payment Service takes 30 s, and Order Service keeps waiting.
**Solution:** Set a maximum wait time (e.g., 3 s).

```java
WebClient.create()
    .get()
    .uri("http://payment-service/pay")
    .retrieve()
    .bodyToMono(Payment.class)
    .timeout(Duration.ofSeconds(3))
    .onErrorResume(TimeoutException.class, e -> {
        // handle timeout, maybe return fallback
        return Mono.empty();
    });
```

#### TimeLimiter (Resilience4j)

**Problem:** Order Service threads are blocked waiting indefinitely.
**Solution:** Set a time limit and **cancel** the call if it exceeds the limit.

```java
@TimeLimiter(name = "paymentService")
public CompletableFuture<Payment> pay() {
    return CompletableFuture.supplyAsync(() -> paymentClient.pay());
}
```

```yaml
resilience4j:
  timelimiter:
    instances:
      paymentService:
        timeoutDuration: 3s
        cancelRunningFuture: true
```

#### Timeout Budget Across the Call Chain

```text
Bad:                          Good:
Gateway timeout = 3 sec       Gateway 3 sec
Order timeout   = 2 sec         -> Order 2 sec
Payment timeout = 5 sec           -> Payment 1.5 sec
```

A downstream timeout must be **shorter than its caller's**. Actual values depend on business/infra requirements.

---

### 8.3 Retry

**Problem:** Payment Service fails temporarily (network issue/transient error).
**Solution:** Retry a **limited** number of times.

```java
@Retry(name = "paymentService")
public Payment pay(Order order) {
    // remote call
}
```

```yaml
resilience4j.retry:
  instances:
    paymentService:
      maxAttempts: 3
      waitDuration: 1s
```

Use bounded retries with **backoff + jitter**:

```yaml
resilience4j:
  retry:
    instances:
      paymentService:
        max-attempts: 3
        wait-duration: 1s
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2   # Wait doubles each time
        enable-randomized-wait: true        # Add randomness (jitter)
        randomized-wait-factor: 0.5         # Up to ±50% of the wait duration
```

| Base delay | Randomized range |
|---|---|
| 1 s | 0.5–1.5 s |
| 2 s | 1–3 s |
| 4 s | 2–6 s |
| 8 s | 4–12 s |

#### Retry Storm

**Many services repeatedly retry failed requests**, creating excessive traffic that makes a struggling service worse.

| Prevention | Purpose |
|---|---|
| Exponential Backoff | Increase wait between retries |
| Jitter | Add randomness to delays |
| Retry Limit | Cap the number of attempts |
| Circuit Breaker | Temporarily stop calling the failing service |
| Timeout | Prevent indefinite waiting |
| Rate Limiting | Restrict request volume |

---

### 8.4 Circuit Breaker

**Problem:** Payment Service keeps failing, and Order Service keeps calling it, wasting resources.
**Solution:** Temporarily **stop sending requests** to Payment Service.

```text
CLOSED (requests allowed)
  | failures exceed threshold
  v
OPEN (requests blocked)
  | wait duration expires
  v
HALF-OPEN (test requests allowed)
  +-- success --> CLOSED
  +-- failure --> OPEN
```

```java
@CircuitBreaker(name = "paymentService", fallbackMethod = "fallbackPay")
public PaymentResponse pay(PaymentRequest request) {
    // remote call
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10                     # Calls used to calculate failure rate
        failureRateThreshold: 50                  # % failures that open the circuit
        waitDurationInOpenState: 10s              # OPEN -> HALF-OPEN after this time
        permittedNumberOfCallsInHalfOpenState: 2  # Test calls in HALF-OPEN
```

---

### 8.5 Fallback

**Problem:** Payment Service is unavailable, so the request can't complete.
**Solution:** Return an **alternative response** instead of failing.

```java
public PaymentResponse fallbackPay(PaymentRequest request, Throwable ex) {
    return new PaymentResponse("Payment service is currently unavailable. Please try again later.");
}
```

---

### 8.6 Fail Fast

If a request **cannot succeed**, reject it **immediately** instead of wasting time and resources.

*Example:* Payment Service is down, so Order Service returns an error right away instead of waiting.

```java
public Payment pay(Order order) {
    if (!paymentServiceAvailable()) {
        throw new ServiceUnavailableException("Payment Service is unavailable");
    }
    return paymentClient.pay(order);
}
```

---

### 8.7 Bulkhead Pattern

**Problem:** Payment Service is slow, and hundreds of waiting Order requests use up all threads.
**Solution:** **Limit the number of concurrent calls** to Payment Service.

```java
@Bulkhead(name = "paymentService", type = Bulkhead.Type.SEMAPHORE)
public PaymentResponse pay(PaymentRequest request) {
    // remote call
}
```

```yaml
resilience4j:
  bulkhead:
    instances:
      paymentService:
        maxConcurrentCalls: 10   # Max 10 concurrent calls
        maxWaitDuration: 0s      # Reject immediately when the limit is reached
```

---

### 8.8 Rate Limiting

**Problem:** 1,000 requests/sec overwhelm Payment Service.
**Solution:** Limit the number of requests per time period.

```java
@RateLimiter(name = "paymentService")
public PaymentResponse pay(PaymentRequest request) {
    // remote call
}
```

```yaml
resilience4j:
  ratelimiter:
    instances:
      paymentService:
        limitForPeriod: 100      # 100 requests
        limitRefreshPeriod: 1m   # per minute
        timeoutDuration: 0s      # Reject immediately when the limit is reached
```

When the limit is exceeded: **`429 Too Many Requests`**

---

### 8.9 Graceful Degradation

When a dependency fails, **keep the core features working** and temporarily disable non-essential ones.

*Example:* Recommendation Service is down, but users can still browse products and place orders.

**How to achieve it:**

- **Fallback** — show default recommendations
- **Circuit Breaker** — stop calling the failing service
- **Timeout** — avoid waiting indefinitely
- **Cached data** — serve previously stored data

---

## Part 9 — Data Consistency & Distributed Transactions

### 9.1 Strong vs Eventual Consistency

#### Strong Consistency

Once a write succeeds, **every later read returns the latest value**, from any replica.

- ❌ Higher latency, lower availability during network failures
- **How:** ACID transactions (single DB), synchronous replication, 2PC (across services)

**Synchronous replication:**

```text
Withdraw ₹2,000 -> Node A (Primary) balance = ₹8,000
                -> Node B (Replica) confirms ₹8,000
                -> Write Acknowledged
```

#### Eventual Consistency

Data may be **temporarily inconsistent** but **becomes consistent eventually**.

```text
Now:          Order = CREATED    Payment = PROCESSING   Inventory = NOT_RESERVED
A bit later:  Order = CONFIRMED  Payment = SUCCESS      Inventory = RESERVED
```

**How:** asynchronous replication, Saga pattern.

---

### 9.2 CAP Theorem

During a **network partition**, a distributed DB can guarantee **at most two** of:

- **C — Consistency:** every read gets the latest written value.
- **A — Availability:** every request gets a response (possibly stale).
- **P — Partition Tolerance:** the system works even when the network between nodes breaks.

**Example:** Node A and Node B both have balance = ₹1,000. The network between them breaks. Node A processes a withdrawal (₹500), while Node B still has ₹1,000.

- **CP:** Node B **rejects** requests until consistency is restored.
- **AP:** Node B **responds with ₹1,000** (stale).

**Note:** Partitions will happen, so **P is mandatory**. The real choice is **C vs A**.

---

### 9.3 Transactions in Microservices

- **Single service:** `@Transactional` gives atomicity and consistency.

```java
@Transactional
public void createOrder(...) {
    // local database transaction
}
```

- **Distributed transaction:** touches **more than one service and database**. Either all steps succeed, or failures must be handled safely. Use **Saga** and **Transactional Outbox**.

---

### 9.4 Two-Phase Commit (2PC)

Coordinates a distributed transaction across participants (gives strong consistency).

❌ Expensive, with coordination/availability concerns, so it is rarely used in microservices.

---

### 9.5 Saga Pattern

Provides **eventual consistency**. Each service runs **its own local transaction**. If a later step fails, earlier steps are undone using **compensating actions**.

```text
Create Order (Success) -> Process Payment (Success) -> Reserve Inventory (Fail)
        -> [Compensation] -> Refund Payment -> Cancel Order
```

#### Choreography

Services communicate **through events**. Each service decides what to do when it receives an event.

```text
Order Service      -> publishes OrderCreated
Payment Service    -> publishes PaymentCompleted
Inventory Service  -> publishes InventoryReservationFailed
Payment Service    -> refunds, publishes PaymentRefunded
Order Service      -> cancels, publishes OrderCancelled
```

#### Orchestration

A **central orchestrator** tells each service what to do and handles failures/compensations.

```text
             Saga Orchestrator
              /      |       \
          Order   Payment  Inventory
```

---

### 9.6 Transactional Outbox Pattern

**Problem (dual write):** update the DB **and** publish an event; one can fail.

```text
1. Update DB -> success     |   1. Publish event -> success
2. Publish   -> failure     |   2. DB update     -> failure
```

**Solution:** Save the event in an **outbox table in the same local transaction**.

```text
BEGIN TRANSACTION
  Update Order
  Insert Outbox Event
COMMIT
```

A separate **Outbox Publisher** reads the outbox table and publishes to Kafka.

```text
Order DB (orders table + outbox table) -> Outbox Publisher -> Kafka
```

Outbox only guarantees **reliable delivery** of `OrderCreated`. If the payment later fails, compensation is Saga's job, not Outbox's.

---

### 9.7 Idempotency

Executing an operation **multiple times gives the same result as executing it once**.

**Problem:**

1. Order Service sends a payment request.
2. Payment Service deducts ₹5,000.
3. Because of a network issue, Order Service doesn't get the response.
4. Order Service retries.
5. Without idempotency, **another ₹5,000 is deducted**!

**Solution — Idempotency Key:**

```text
Request with key: ORDER-101-PAYMENT
First request : key not found -> process payment -> store key + result
Retry request : key exists    -> don't process   -> return stored result
```

```java
public PaymentResponse makePayment(PaymentRequest request, String key) {

    Payment payment = repository.findByIdempotencyKey(key);

    if (payment != null) {
        return payment.getResponse();
    }

    PaymentResponse response = processPayment(request);
    savePayment(key, response);

    return response;
}
```

**Handle Concurrent Requests:**

Suppose:
1. Request A checks findByIdempotencyKey -> not found
2. Request B checks findByIdempotencyKey -> not found
3. Both calls `processPayment()`.
4. Both try to save the payment with the same idempotency key.
5. DB UNIQUE constraints allows only one insert.
6. Before `processPayment()`, both requests should try to insert idempotency key with status `IN_PROGRESS`, If Insertion succeeds, proceed; otherwise, wait or fail (This prevent from the duplicate `processPayment()`).

**Important:**

- Add a **UNIQUE constraint** on the idempotency key.
- Handle **concurrent identical requests** (use a distributed lock).
- Reject the **same key used with a different request**.

---

### 9.8 Transactional Inbox / Idempotent Consumer

Prevents a service from **processing the same Kafka event multiple times**.

Payment Service keeps an `inbox` table:

| event_id | event_type | status |
|---|---|---|
| EVT-101 | OrderCreated | PROCESSED |

When an event arrives:

1. Check if its `event_id` exists in the inbox.
2. If it exists, **skip** it.
3. Otherwise, insert the event ID.
4. Process the business operation.
5. Mark it `PROCESSED`.

---

### 9.9 Distributed Lock

Ensures **only one instance/process** accesses a shared resource at a time.

```text
Instance-1 (Lock acquired) | Instance-2 (Waiting) | Instance-3 (Waiting)
        -> Distributed Lock Manager (Redis)
        -> Instance-1 processes payment -> releases lock
```

**Implementation (Redisson):**

```xml
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson-spring-boot-starter</artifactId>
    <version>3.20.0</version>
</dependency>
```

```java
public class PaymentService {

    private final RedissonClient redissonClient;

    public void processPayment(Long orderId) {
        // Create or get a lock for this order
        RLock lock = redissonClient.getLock("payment-lock-" + orderId);

        try {
            // Wait up to 5s to acquire; hold for at most 30s
            boolean acquired = lock.tryLock(5, 30, TimeUnit.SECONDS);

            if (!acquired) {
                throw new RuntimeException("Payment is already being processed");
            }

            // process payment
        }
        catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        finally {
            if (lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }
}
```

---

## Part 10 — Caching

### 10.1 What Is Caching?

Store **frequently accessed data** temporarily in **faster storage**, as **key–value pairs**.

| Type | Description |
|---|---|
| In-Memory Cache | In application memory |
| Distributed Cache | Shared across instances (Redis) |
| Browser Cache | Resources stored in the browser |

---

### 10.2 Caching Strategies

#### Cache-Aside (Lazy Loading)

The **application** manages the cache (`@Cacheable`).

1. Check Redis.
2. **Cache hit**: return the data.
3. **Cache miss**: read from MySQL.
4. Store it in Redis.
5. Return the data.

#### Read-Through

The **cache layer itself** loads missing data from the DB.

```text
Application <- [hit: read from cache] <- Cache <- [miss: read DB + store] <- Database
```

```java
public Product getProduct(Long id) {
    return cache.get(
        "product:" + id,
        () -> productRepository.findById(id).orElseThrow()
    );
}
```

**Use when:** you want cache-loading logic in one place.

#### Write-Through

A write goes through the cache, and the **DB is updated synchronously**. Success is returned after both are updated.

```text
Application -> Cache -> DB -> Acknowledge success
```

```java
public void updateProduct(Product product) {
    productRepository.save(product);
    redisTemplate.opsForValue().set("product:" + product.getId(), product);
}
```

**Use when:** updated data must be in the cache immediately.

#### Write-Behind (Write-Back)

Write to the **cache first**. The **DB is updated asynchronously later**.

```text
Application -> Cache (ack immediately) -> [async] -> Database
```

```java
public void updateProduct(Product product) {
    redisTemplate.opsForValue().set("product:" + product.getId(), product);
    kafkaTemplate.send("product-updates", product);
}

@KafkaListener(topics = "product-updates")
public void updateDatabase(Product product) {
    productRepository.save(product);
}
```

**Use when:** write volume is high and immediate DB updates are not required.

**Note: Unlike Cache-Aside, the loading responsibility belongs to the cache layer.**

---

### 10.3 Spring Caching Annotations

**`@Cacheable`** — checks the cache first; runs the method **only on a cache miss**.

```java
@Cacheable(value = "products", key = "#id")   // products = cache name, #id = key, Product = value
public Product getProduct(Long id) {
    return productRepository.findById(id).orElseThrow();
}
```

**`@CacheEvict`** — **removes** the entry from the cache.

```java
@CacheEvict(value = "products", key = "#id")
public void deleteProduct(Long id) {
    productRepository.deleteById(id);   // DB updated, then products[id] removed
}
```

**`@CachePut`** — **always runs** the method and **updates** the cache.

```java
@CachePut(value = "users", key = "#user.id")
public User updateUser(User user) {
    return userRepository.save(user);   // DB: John -> John Doe, cache: John -> John Doe
}
```

**`@Caching`** — combines multiple cache annotations.

```java
@Caching(evict = {
    @CacheEvict(value = "users", key = "#id"),
    @CacheEvict(value = "userList", allEntries = true)
})
public void deleteUser(Long id) {
    userRepository.deleteById(id);
}
```

---

### 10.4 Caching Challenges

| Challenge | What happens | Prevention |
|---|---|---|
| **Cache Invalidation** | Cache must be removed/updated when DB data changes | Evict/update on change |
| **Cache Stampede** | **One popular key** expires, and many requests hit the DB at once | **Distributed lock**: only one request reloads |
| **Cache Penetration** | Requests repeatedly ask for data **that doesn't exist** in the DB | Cache negative results (e.g., "not found") |
| **Cache Avalanche** | **Many different keys** expire at once | Random TTL (TTL jitter), avoid identical expiry, rate limiting |

---

## Part 11 — Security

### 11.1 Authentication vs Authorization

- **Authentication** — *Who are you?* (Failure: **401**)
- **Authorization** — *What are you allowed to do?* (Failure: **403**)

```text
USER  -> View orders
ADMIN -> View + cancel orders
```

Spring Security is commonly used for both.

**Common authentication methods:**

| Method | How it works |
|---|---|
| Username + Password | Verifies user credentials |
| JWT | Signed token identifies the user |
| OAuth 2.0 | Delegated authorization |
| API Key | Identifies an application/client |
| Multi-Factor Authentication | Multiple verification factors |

---

### 11.2 Username + Password Authentication

1. The user enters an email and password.
2. Spring Security receives the credentials.
3. It fetches the user from the DB.
4. It compares the password with the stored **hashed** password.
5. If they match, authentication succeeds.

---

### 11.3 JWT

After login, the server issues a **signed token**. The client sends it with every request instead of the username and password.

**Flow:**

1. The client sends credentials.
2. The server validates them and **generates a JWT**.
3. The server sends the JWT to the client.
4. The client stores it.
5. The client sends `Authorization: Bearer <JWT>` with every request.
6. A **JWT filter** validates the token. If it is valid, the request proceeds.

**Structure:** `Header.Payload.Signature`

| Part | Purpose |
|---|---|
| Header | Token type + signing algorithm (`{"alg": "HS256", "typ": "JWT"}`) |
| Payload | User info and claims |
| Signature | Verifies integrity and authenticity |

```jsonc
{
  "sub": "vrajesh@example.com", // Subject / User ID
  "name": "Vrajesh",            // Username
  "role": "ADMIN",              // Role
  "iat": 1690000000,            // Issued at
  "exp": 1790000000             // Expiry
}
```

**Tampering detection:** An attacker changes `"role": "USER"` to `"ADMIN"`.

```text
Signature = HMAC(Header + Payload, secretKey)
```

1. The server takes the header and payload.
2. It regenerates the signature with its secret key.
3. It compares that signature with the token's signature.
4. If they don't match, the token is **rejected**.

**Key points:**

- JWT is **stateless**.
- The signature **prevents unauthorized modification**.
- JWT **expires**. A new access token is obtained with a **Refresh Token**.
- JWT gives **authentication only**. Roles/permissions must still be checked (**Spring Security**).
- With multiple instances, store the secret key in **AWS Secrets Manager** / **Kubernetes Secret**.

---

### 11.4 OAuth 2.0

📌 *Pending — will be covered later.* (Authorization framework)

---

### 11.5 Service-to-Service Security

Services must also authenticate each other. **Don't assume internal traffic is trusted.**

- OAuth2 client credentials
- mTLS
- Signed service tokens
- Platform/service-mesh identity

---

### 11.6 Security at Multiple Layers

Secure **every layer**, not only the API Gateway.

**Least Privilege:** give each user/service **only the permissions it needs**.

---

### 11.7 Secrets Management

Never store `DB_PASSWORD=secret123` in source control.

**Use:** environment/secret management, Kubernetes Secrets, cloud secret managers, Vault, IAM mechanisms.

Rotate secrets where appropriate.

---

## Part 12 — Observability

### 12.1 What Is Observability?

```text
Logs    -> What happened?
Metrics -> How much / how often / how fast?
Traces  -> Where did the request go?

Logs + Metrics + Traces = Observability
```

---

### 12.2 Distributed Logging

Collect logs from **all services into one central place**.

```text
Order, Payment, Inventory Services
        -> Log Collector (Fluentd / Fluent Bit / Grafana Alloy)
        -> Central storage (Elasticsearch / Loki)
        -> Kibana / Grafana (search, filter, visualize)
```

| Stack | Components |
|---|---|
| **ELK** | Elasticsearch + Logstash + Kibana |
| **EFK** | Elasticsearch + Fluentd + Kibana |
| **Grafana Loki** | Grafana + Loki |

Fluentd and Logstash do similar log collection, but they are different tools.

#### Correlation ID

A **unique ID** assigned to an incoming request and **passed through all services**. It identifies which logs belong to the same request.

*Example:* A payment fails. Search the logs by Correlation ID to see the full request journey.

**Implementation:**

1. Generate the ID at the **API Gateway** (or the first service).
2. Pass it downstream in a header, e.g., `X-Correlation-ID`.
3. Store it in **MDC (Mapped Diagnostic Context)** so the logger prints it.
4. Search the logs in Elasticsearch/Loki.

---

### 12.3 Distributed Tracing

Tracks the **complete journey of one request** across services.

- **Trace ID** — the whole journey (**same** for the entire request).
- **Span ID** — one operation within the journey (**different** per operation).

```text
Request
  +-- Gateway       20ms
  +-- Order         50ms
  +-- Payment      500ms  <-- slow
  +-- Notification  30ms
```

**Use cases:** time taken per operation, which service is slow, where an error occurred.

**Tools:**

- **Micrometer Tracing** — instrumentation in Spring Boot
- **OpenTelemetry** — standard for collecting/propagating traces
- **Zipkin** — tracing UI

---

### 12.4 Metrics and Monitoring

- **Metrics** — numbers that measure the app's health and performance.
- **Monitoring** — continuously watching those metrics to detect problems.

**Key metrics:** CPU, Memory, Request count, Error rate, Latency, Throughput, DB connection usage, Kafka lag.

```text
Spring Boot App (exposes metrics) -> Prometheus (collects & stores) -> Grafana (dashboards)
```

---

### 12.5 Latency vs Throughput

- **Latency** = how long a request takes (ms).
- **Throughput** = how many requests the system handles per second.

**What causes high latency — and how to reduce it:**

| Cause | How to reduce |
|-------|---------------|
| Slow database queries | Optimize queries, add [indexes](../Database/Indexing.md) |
| Network delays | Reduce unnecessary network calls, use a CDN for static content |
| Heavy processing | Optimize application code, move work to async processing |
| Slow external API calls | Cache responses (Redis), set timeouts |
| Server overload | Scale horizontally, load balance |

Use **caching (Redis)** for frequently read data to avoid repeated DB/API calls.

**Key difference:** Low latency = fast individual responses (real-time apps). High throughput = more requests per second (batch/high-traffic systems).

---

## Part 13 — Deployment, Scaling & Operations

### 13.1 Health Checks: Liveness and Readiness

**Problem:** A crashed instance still receives requests.
**Solution:** **Spring Boot Actuator** + **Kubernetes health probes**.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: order-service:latest
          ports:
            - containerPort: 8080

          # Every 10s: is it alive? Repeated failure -> Kubernetes RESTARTS the container
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10

          # Every 5s: is it ready? Failure -> Pod REMOVED from traffic endpoints (no restart)
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
```

| | Liveness | Readiness |
|---|---|---|
| Checks | Is the app alive or stuck? | Is it ready to receive traffic? |
| On failure | **Restart** the container | **Stop sending traffic** (no restart) |
| Example | Deadlock | Starting up / can't reach a dependency |

---

### 13.2 Horizontal vs Vertical Scaling

- **Vertical** — increase the resources (CPU/RAM) of one instance.
- **Horizontal** — increase the **number of instances**.

Microservices prefer **horizontal scaling** because each service scales independently.

---

### 13.3 Stateless Services

Don't store user/session/request state in instance memory, so **any instance can handle any request**. This supports **horizontal scaling**.

**How:**

- Store data in a shared DB.
- Store sessions in **Redis**, not in local memory.
- Use **JWT**.

---

### 13.4 Twelve-Factor App Principles

A methodology for building scalable, maintainable, cloud-native microservices.

| # | Principle | Meaning |
|---|---|---|
| 1 | Codebase | One codebase in Git, many deployments |
| 2 | Dependencies | Declare explicitly (Maven/Gradle) |
| 3 | Config | Store config outside code (env variables) |
| 4 | Backing Services | DB, Kafka, Redis are attached resources |
| 5 | Build, Release, Run | Keep build, release, and run separate |
| 6 | Processes | Run as stateless processes |
| 7 | Port Binding | Expose the app through a port |
| 8 | Concurrency | Scale by running more instances |
| 9 | Disposability | Start fast, shut down gracefully |
| 10 | Dev/Prod Parity | Keep dev and prod similar |
| 11 | Logs | Treat logs as event streams |
| 12 | Admin Processes | Run maintenance tasks as separate processes |

---

### 13.5 CI/CD in Microservices

⏭️ *Skipped*

Each service has **its own pipeline**:

```text
Code -> Build -> Unit Tests -> Integration Tests -> Security/Quality Checks -> Docker Image -> Deploy
```

---

### 13.6 Deployment Strategies

⏭️ *Skipped*

**Rolling** — gradually replace old instances. This usually avoids downtime.

```text
Old Old Old -> New Old Old -> New New Old -> New New New
```

**Blue-Green** — two environments. Switch traffic to Green after validation. Rollback means switching back.

```text
Blue (current) <- traffic   ==>   Green (new) <- traffic
```

**Canary** — release to a small percentage first, then increase.

```text
95/5 -> 80/20 -> 0/100   (old/new)
```

---

### 13.7 Service Mesh

⏭️ *Skipped*

Moves service-to-service networking concerns **into the infrastructure** (sidecar proxies).

**Provides:** traffic management, mTLS, service identity, retries, observability, policy enforcement.
**Examples:** Istio, Linkerd.

```text
Service A -> Sidecar -> Network -> Sidecar -> Service B
```

Use it only if the operational complexity is justified.

---

## Part 14 — Testing Microservices

### 14.1 Test Levels

| Test | Purpose |
|---|---|
| Unit | One unit in isolation |
| Integration | With real/managed dependencies |
| Contract | Verifies service API/event contracts |
| Component | One whole service |
| End-to-End | Complete business flow |

Don't rely only on E2E tests. They are **slow and brittle**.

---

### 14.2 Testcontainers

Runs **real dependencies** (PostgreSQL, Kafka, Redis) in containers during tests, so tests are closer to production than mocks.

---

### 14.3 Distributed System Testing

Test **failure scenarios**, not only happy paths:

```text
Payment service down    Kafka unavailable      Database unavailable
Network timeout         Duplicate event        Delayed event
Out-of-order event      Invalid message        High traffic
```

---

## Part 15 — Common Pitfalls

### 15.1 Distributed Monolith

**Deployed as multiple services**, but it still **behaves like a monolith**.

```text
Service A -> must call B -> must call C -> must call D
```

The services must be deployed together and can't work independently.

**Warning signs:**

- Tight synchronous dependency chains
- Shared database
- Coordinated deployments / shared release cycles
- Strong coupling
- Services can't operate independently

---

### 15.2 Shared Libraries

**Useful for:** common logging, security utilities, carefully controlled API models, and infrastructure utilities.

**Risk:** if all services depend on one huge shared library, a small change requires **coordinated upgrades everywhere**, which creates coupling.

---

## Part 16 — Putting It All Together

### 16.1 E-commerce Architecture (Mental Map)

```text
                              CLIENT
                                |
                         +--------------+
                         | API GATEWAY  |
                         +--------------+
                                |
          +---------------------+---------------------+
          v                     v                     v
     User Service         Order Service        Product Service
          |                     |                     |
       User DB               Order DB             Product DB
                                |
                                | OrderCreated
                                v
                              KAFKA
                            /   |    \
                           v    v     v
                     Payment Inventory Notification
                     Service  Service   Service
                        |        |         |
                    Payment   Inventory   Email/SMS
                       DB        DB
```

**Cross-cutting concerns:**

```text
Security       -> Spring Security / OAuth2 / OIDC / JWT
Gateway        -> Spring Cloud Gateway
Discovery      -> Kubernetes / Eureka / Consul
HTTP Client    -> RestClient / WebClient / OpenFeign
Messaging      -> Kafka
Resilience     -> Timeout / Retry / Circuit Breaker / Bulkhead (Resilience4j)
Consistency    -> Saga / Outbox / Idempotency
Configuration  -> Externalized config / Secrets
Monitoring     -> Actuator / Metrics / Prometheus / Grafana
Tracing        -> OpenTelemetry
Logging        -> Centralized logs + Correlation/Trace ID
Deployment     -> Docker / Kubernetes
Scaling        -> Horizontal scaling
```

---

### 16.2 Full Order Flow

```text
1.  Client
2.  API Gateway
3.  Order Service
4.  Validate request
5.  Save Order = CREATED
6.  Insert OrderCreated into Outbox
7.  Commit local DB transaction
8.  Outbox Publisher -> Kafka
9.  Payment Service consumes event
10. Payment succeeds
11. PaymentCompleted event
12. Inventory consumes event
13. Inventory reserved
14. InventoryReserved event
15. Order Service updates order state
16. Notification Service sends confirmation

Failure: Inventory fails -> Compensate -> Refund Payment -> Cancel/adjust Order
```

This is a Saga-style workflow.

---

### 16.3 Design Checklist

```text
1. Business capability?          14. Need Saga?
2. Service boundary?             15. Need outbox?
3. Who owns the data?            16. How are logs correlated?
4. Independently deployable?     17. How are metrics collected?
5. Sync or async?                18. How is tracing done?
6. Service discovery?            19. How is it deployed?
7. Traffic routing?              20. How does it scale?
8. Authentication?               21. How are secrets managed?
9. Timeouts?                     22. How are APIs versioned?
10. Dependency failure?          23. How are contracts tested?
11. Is retry safe?               24. DB migrations?
12. Need idempotency?            25. How do we roll back?
13. Distributed consistency?
```

---

## Part 17 — Interview Preparation

### 17.1 Answer Template for Scenarios

```text
1. Identify the problem
2. Identify the failure/consistency requirement
3. Choose the communication style
4. Add a timeout
5. Add retry only if it is safe
6. Add a circuit breaker if dependency failure is possible
7. Add idempotency if duplicate processing is possible
8. Saga for distributed business transactions
9. Outbox for reliable DB + event publishing
10. Logging, metrics, tracing
11. Explain scaling/deployment
12. Mention trade-offs
```

---

### 17.2 Scenario Questions

**Payment Service is down. What will you do?**

```text
Timeout -> limited retries -> exponential backoff/jitter -> circuit breaker
-> don't block resources indefinitely -> return appropriate response/state
-> consider async payment -> Saga/compensation if needed -> monitor/log/trace
```

Don't say *"Retry until it works."*

**Kafka sends the same event twice?** Make the consumer **idempotent**: if the event ID was already processed, ignore it. Otherwise, process it and record the ID.

**Payment Service takes 30 seconds?** Timeout + Circuit Breaker + Monitoring + Tracing + an appropriate retry policy + Bulkhead. Then find the root cause using metrics and traces.

**Traffic suddenly increases?** Load Balancing + Horizontal Scaling + Caching + Async processing + Rate Limiting + DB optimization (Kubernetes helps with scaling).

**Reliable DB update + Kafka event?** Use the **Transactional Outbox**. It avoids the dual-write problem.

**Order + Payment + Inventory?** Use a **Saga**. On failure, compensate (refund payment, cancel order) according to business rules.

**Why Kafka instead of REST?** When there is no need for an immediate response, multiple consumers need the same event, async processing is desired, or buffering and independent consumer scaling are useful. Kafka does **not** replace REST everywhere.

**Why not one database?** A shared DB tightly couples schemas and data ownership. DB-per-service improves autonomy, but it adds distributed consistency and transaction complexity.

**What happens when a Pod dies?** The Deployment sees desired replicas ≠ actual, so Kubernetes schedules a replacement. The Service keeps routing traffic to healthy, ready Pods.

---

### 17.3 Concept Questions

| Question | Answer |
|---|---|
| What are microservices? | An architecture where an app is split into independently deployable services, each focused on a business capability. |
| Advantages? | Independent deployment & scaling, team autonomy, fault isolation, technology flexibility, smaller codebases. |
| Costs? | Network complexity, distributed transactions, observability, deployment complexity, eventual consistency. |
| How do services communicate? | REST/gRPC (sync), Kafka/RabbitMQ (async). |
| API Gateway? | A single entry point for routing and cross-cutting concerns (auth, rate limiting, filtering, observability). |
| Service Discovery? | Dynamically finds service instances instead of hardcoding hosts/ports. |
| Why DB per service? | Data ownership and reduced coupling. |
| Circuit Breaker? | Stops calls to an unhealthy dependency after repeated failures (OPEN, fail fast). After a wait it goes HALF-OPEN and allows test calls. |
| Saga? | A sequence of local transactions, with compensating actions when a later step fails. |
| Idempotency? | Safe to repeat with no extra business effect. Key for retries, payments, and at-least-once events. |
| Kafka? | A distributed event streaming platform for async communication and EDA. |
| Handle service failure? | Timeout, retry/backoff, circuit breaker, bulkhead, fallback, monitoring. |
| Secure microservices? | TLS, Spring Security, OAuth2/OIDC, JWT, roles/scopes, service-to-service auth, secrets management, least privilege. |
| Monitor microservices? | Actuator + Metrics + Centralized logs + Tracing + Dashboards + Alerts (Prometheus/Grafana, OpenTelemetry). |
| Deploy microservices? | Independently via CI/CD as container images, orchestrated by Kubernetes (scaling, discovery, health checks, rolling deploys). |
| Distributed transactions? | Local transactions per service + Saga + Transactional Outbox. |
| Distributed monolith? | Services split technically but tightly coupled (shared DB, synchronized deployments, long sync call chains). |
| Readiness? | Is the instance ready for traffic? If it fails, the instance keeps running but is removed from traffic. |
| Liveness? | Is the process alive? If it fails, the container is restarted. |

---

### 17.4 30-Second Summary

> Microservices is an architecture where the application is split into independently deployable services aligned with business capabilities. Each service owns its data and communicates through REST/gRPC or asynchronous messaging such as Kafka. In Spring Boot, we use Spring Web, Spring Security, Spring Cloud Gateway, OpenFeign, Actuator, and Resilience4j. Distributed concerns need service discovery, load balancing, timeouts, retries, circuit breakers, observability, and secure communication. For distributed transactions we use Saga and the transactional outbox, while idempotency handles retries and duplicate messages. Services are containerized with Docker and deployed/scaled with Kubernetes.

---

## Part 18 — Quick Revision

### 18.1 One-Line Definitions

| Concept | Meaning |
|---|---|
| Microservice | Independently deployable service focused on a business capability |
| Monolith | One deployable app containing multiple capabilities |
| Bounded Context | Domain boundary where a model has a defined meaning |
| High Cohesion | Related functionality stays together |
| Loose Coupling | Minimal dependency on other services' internals |
| Database per Service | Service owns and controls its data |
| API Gateway | Common entry point for clients |
| Service Discovery | Finds service instances dynamically |
| Load Balancer | Distributes traffic among instances |
| REST | HTTP-based request/response API style |
| gRPC | Strongly typed RPC over HTTP/2 with Protobuf |
| Kafka | Distributed event streaming platform |
| Producer / Consumer | Sends / reads Kafka records |
| Topic | Logical Kafka stream/category |
| Partition | Ordered unit within a topic |
| Offset | Record position in a partition |
| Consumer Group | Consumers cooperating to process a topic |
| Timeout | Stop waiting after a limit |
| Retry | Attempt a failed operation again |
| Backoff | Wait progressively longer between retries |
| Circuit Breaker | Stop calls to a failing dependency |
| Bulkhead | Isolate resources to limit failure impact |
| Rate Limiting | Control the request rate |
| Fallback | Alternative behavior on failure |
| Saga | Local transactions + compensations |
| Choreography | Services coordinate through events |
| Orchestration | A central coordinator manages the workflow |
| Eventual Consistency | Data converges over time |
| Idempotency | Repetition causes no extra effect |
| Outbox | DB change + event in one local transaction |
| Authentication / Authorization | Who are you? / What can you do? |
| JWT | Signed token often used for access tokens |
| OAuth2 / OIDC | Authorization framework / identity layer on OAuth2 |
| Actuator | Spring Boot monitoring/management features |
| Metrics | Numerical measurements of system behavior |
| Trace | Request journey across services |
| Correlation ID | Connects all logs of one request |
| Docker | Container packaging/runtime |
| Kubernetes | Container orchestration platform |
| Pod | Kubernetes execution unit |
| Deployment (K8s) | Manages desired Pod replicas/rollouts |
| Service (K8s) | Stable networking endpoint |
| Liveness / Readiness | Is the process alive? / Is it ready for traffic? |
| Horizontal / Vertical Scaling | Add instances / add resources |
| Rolling / Blue-Green / Canary | Gradual replace / switch environments / gradual % rollout |

---

### 18.2 Revision Priority

```text
P1: Microservice vs Monolith, Service boundaries, REST, Kafka, API Gateway, DB per Service
P2: Service Discovery, Load Balancing, Timeout, Retry, Circuit Breaker, Bulkhead, Idempotency
P3: Saga, Choreography, Orchestration, Transactional Outbox, Eventual Consistency
P4: Spring Security, OAuth2/JWT, Actuator, Logging, Tracing, Metrics
P5: Docker, Kubernetes, Pods, Deployments, Liveness, Readiness, Scaling, CI/CD
P6: Caching, BFF, Service Mesh, Contract Testing, CAP, Twelve-Factor, Distributed Monolith
```

**For every concept, be able to answer:** What is it? Why is it needed? What problem does it solve? Can you give an example? What happens when it fails? What are the trade-offs?

---

## Appendix — OOP: IS-A and HAS-A

### A.1 IS-A

One class **is a type of** another class. It is achieved through **class inheritance** and **interface implementation**.

```java
class Animal { }
class Dog extends Animal { }   // Dog IS-A Animal
```

### A.2 HAS-A

One class **contains/uses** an object of another class.

**Aggregation (Weak HAS-A):** the contained object **can exist independently**.

```java
class Employee { }
class Department {
    private List<Employee> employees;   // Department deleted -> Employees still exist
}
```

**Composition (Strong HAS-A):** the contained object's **lifecycle depends on the owner**.

```java
class Engine { }
class Car {
    private Engine engine;   // Car deleted -> Engine deleted
}
```
