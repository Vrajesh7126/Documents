# Cache in Hibernate

In Hibernate, **First-Level Cache** and **Second-Level Cache** are used to reduce database queries by storing previously fetched entities.

The main difference is **their scope (where they are available).**

## 1. First-Level Cache (L1)

- Available by default in Hibernate.
- Associated with a `Session` (or JPA `EntityManager`).
- Each session has its own cache.
- Cannot be shared between different sessions.

**Example:**

```java
Session session = sessionFactory.openSession();

// First database query
Employee e1 = session.get(Employee.class, 1);

// Same session, same employee ID
Employee e2 = session.get(Employee.class, 1);
```

What happens?

1. First `get()` → Fetches employee from the database and stores it in L1 cache.
2. Second `get()` → Returns employee from L1 cache. No database query.

No second DB query

## 2. Second-Level Cache (L2)

- Shared across multiple Hibernate sessions.
- Must be explicitly configured.
- Stores entity data beyond an individual session.
- Requires a cache provider, such as Ehcache or Infinispan.

**Example:**

```java
// Session 1
Session session1 = sessionFactory.openSession();

Employee e1 = session1.get(Employee.class, 1);

session1.close();

// Session 2
Session session2 = sessionFactory.openSession();

Employee e2 = session2.get(Employee.class, 1);
```

What happens?

1. Session 1 → Fetches employee from DB and stores it in L2 cache.
2. Session 1 closes.
3. Session 2 → Checks its L1 cache (empty).
4. Hibernate checks L2 cache and finds the employee.
5. Returns employee without querying the database.

Shared across sessions

## 3. Difference between L1 and L2

| Feature                 | First-Level      | Second-Level                 |
| ----------------------- | ---------------- | ---------------------------- |
| Default                 | Enabled          | Disabled                     |
| Scope                   | Session          | SessionFactory               |
| Shared between sessions | No               | Yes                          |
| Configuration           | No               | Yes                          |
| Lifetime                | Session lifetime | Cache configuration/eviction |

## 4. What about Spring Boot

In Spring Boot with JPA:

- **L1 Cache:** Automatically available through the persistence context (`EntityManager`).
- **L2 Cache:** Can be enabled using Hibernate cache configuration and a cache provider.

**Note: L2 cache can become stale if data is modified outside Hibernate without proper cache invalidation.**

---
---

# JPA vs Hibernate

- JPA defines **standard** (rules and interfaces) for ORM in Java.
- Hibernate is an **implementation** of those standards.

**JPA :**

It defines how Java app should:

	Map Java classes to DB tables.
	Perform CRUD operations.
	Manage ER (@OneToMany, @ManyToOne)
	Manage Transactions and persistence.
	
JPA defines interfaces and annotations, not the actual ORM implementation.

```java
@Entity
public class Employee {

    @Id
    private Long id;

    private String name;
}
```

@Entity and @Id are JPA annotations.

**Hibernate :**

Implements JPA specifications.

It actually performs the work:

	Generating SQL queries.
	Executing SQL queries.
	Manage caching.
	Mapping Java objects to DB.
	
```java
Employee employee = entityManager.find(Employee.class, 1L);
```

You write this using the JPA API, Hibernate can execute the operation internally and generate SQL:

```
SELECT * FROM employee WHERE id = 1;
```

---
---

# Persistence Context
- Persistence Context is associated with an `EntityManager`.
- Keeps **track of the persistent entities**.
- Act as the **First-Level Cache**.
- Hibernate stores and manages entity objects.

```java
Application
      |
      v
Persistence Context (Memory)
      |
      v
Database
```

```java
Employee emp = employeeRepository.findById(1L).get();
```

- Hibernate checks the Persistence Context.
- If object is not there, query to the DB.
- It stores the object in the Persistence Context.
- It returns the object to you.
- Second call return an object from the Persistence Context.

## Dirty Checking

```java
emp.setName("Vrajesh");
```

- We never call `employeeRepository.save(emp);`
- When hibernate ends the transactions, it notice new Name != oldName
- It automatically executes.

```java
UPDATE Employee
SET name = 'Vrajesh'
WHERE id = 1;
```

- This automatically change detection is called **dirty checking**.

**Persistence Context = First-Level Cache + Entity Management + Dirty Checking.**

## Entity States in an Entity Object

An entity has **4 states** relative to the Persistence Context.

| State | In Persistence Context? | Tracked by Hibernate? | DB Operation |
|-------|-------------------------|-----------------------|--------------|
| **Transient (New)** | No | No | None — not stored in DB |
| **Managed (Persistent)** | Yes | Yes | Insert/Update on flush |
| **Detached** | No (was managed earlier) | No | None automatically |
| **Removed** | Yes (marked for deletion) | Yes | Delete on flush/commit |

### **1. Transient**
```java
Employee emp = new Employee();   // Created with new — not in Persistence Context, not in DB
emp.setName("Rahul");
```

### **2. Managed**
```java
entityManager.persist(emp);   // Now in Persistence Context — tracked
emp.setName("Updated");       // Synchronized with DB on flush (dirty checking)
```

### **3. Detached**
```java
entityManager.detach(emp);    // No longer tracked (also after clear() / close())
emp.setName("New Name");      // Won't be saved to DB

emp = entityManager.merge(emp);  // Returns a managed copy again
```

### **4. Removed**
```java
entityManager.remove(emp);   // Still managed, but marked for deletion
entityManager.flush();       // DELETE executed (or at transaction commit)
```

### **State Transition Flow**

```text
new Employee()
     ↓
TRANSIENT ──persist()──→ MANAGED ──detach() / clear() / close()──→ DETACHED
                          │  ↑                                         │
                          │  └──────────────── merge() ────────────────┘
                       remove()
                          ↓
                       REMOVED ──flush / commit──→ deleted from DB
```

> **Interview Tip:** These are the states of an **Entity**, not the states of the Persistence Context itself. Only **Managed** and **Removed** entities are tracked by Hibernate.
>
> Remember: **Transient → Managed → Detached / Removed**

---

# Fetch Types: EAGER vs LAZY

## **Default Fetch Behavior**

| Association | Default | Impact |
|------------|---------|--------|
| `@ManyToOne` | EAGER | Loads related entity immediately |
| `@OneToOne` | EAGER | Loads related entity immediately |
| `@OneToMany` | LAZY | Related entities loaded on-demand |
| `@ManyToMany` | LAZY | Related entities loaded on-demand |

---

## **Problem: LazyInitializationException**

Thrown when you access an **unfetched LAZY relationship after the Hibernate session is closed**.

```java
@Entity
class Order {
    @Id
    private Long id;

    @OneToMany(fetch = FetchType.LAZY)
    private List<OrderItem> items;
}
```

```java
@Service
class OrderService {
    @Transactional(readOnly = true)
    public Order getOrder(Long id) {
        return orderRepository.findById(id).get();
    }
}
```

**What happens here?**
1. Spring opens a Hibernate session (within the transaction).
2. Hibernate fetches the `Order` from the DB.
3. `items` is LAZY, so `OrderItem`s are **not** fetched.
4. The method returns the `Order`.
5. The transaction ends and the session **closes**.

```java
@RestController
class OrderController {
    @GetMapping("/orders/{id}")
    public String getOrder(@PathVariable Long id) {
        Order order = orderService.getOrder(id);
        return order.getItems().toString();  // ❌ LazyInitializationException
    }
}
```

**Why?** `order.getItems()` makes Hibernate query `OrderItem`s, but the session is already closed.

> **Note:** Spring Boot enables `spring.jpa.open-in-view=true` by default, which keeps the session open until the response is written and **hides** this exception. Setting it to `false` is recommended; then the exception appears as shown above.

---

## **Solution 1: Fetch Inside the Transaction**

```java
@Transactional(readOnly = true)
public List<OrderItemDto> getOrderItems(Long id) {
    Order order = orderRepository.findById(id).orElseThrow();

    return order.getItems().stream()   // ✅ items loaded here, session still open
            .map(OrderItemDto::from)
            .toList();
}
```

⚠️ Just returning `order.getItems()` is **not** enough — it returns an uninitialized lazy collection. The items must be accessed (e.g., mapped to DTOs) **inside** the transaction.

---

## **Solution 2: Use JOIN FETCH**

```java
@Repository
interface OrderRepository extends JpaRepository<Order, Long> {
    @Query("""
        SELECT o FROM Order o
        LEFT JOIN FETCH o.items
        WHERE o.id = :id
    """)
    Optional<Order> findOrderWithItems(Long id);
}
```

**Result:** `Order` and its `items` are fetched together in a single query.

---

## **Problem: N+1 Query Problem**

Happens when you fetch **multiple parent entities** and then access their lazy relationships **one by one**.

```java
List<Order> orders = orderRepository.findAll();  // 1 query

for (Order order : orders) {
    order.getItems().size();  // N more queries (one per order) ❌
}
```

Total queries: **1 + N** (N = number of orders)

**Solution:** Fetch the related data in the same query using `JOIN FETCH` or [`@EntityGraph`](#entitygraph).

```java
@Query("""
    SELECT DISTINCT o FROM Order o
    LEFT JOIN FETCH o.items
""")
List<Order> findAllWithItems();  // 1 query instead of N+1
```

---

## **Quick Reference**

✅ EAGER = Fetches related data immediately (can load more than needed)

✅ LAZY = Fetches on-demand (can cause `LazyInitializationException` and N+1)

✅ Access lazy relationships **within an active transaction**

✅ Use `JOIN FETCH` / `@EntityGraph` to prevent N+1

---

# EntityGraph

`@EntityGraph` fetches related entities **along with the main entity in a single query**, even if they are marked `LAZY`. It helps solve the **N+1 query problem**.

```java
@Entity
public class Employee {
    @Id
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    private Department department;

    @ManyToOne(fetch = FetchType.LAZY)
    private Address address;

    @ManyToOne(fetch = FetchType.LAZY)
    private Manager manager;
}
```

**Single relationship:**

```java
public interface EmployeeRepository extends JpaRepository<Employee, Long> {

    @EntityGraph(attributePaths = {"department"})
    List<Employee> findAll();
}
```

Even though `department` is LAZY, `findAll()` now fetches each Employee's Department in the same query.

**Multiple relationships** — list all attributes:

```java
@EntityGraph(attributePaths = {"department", "address", "manager"})
List<Employee> findAll();
```

Now JPA fetches all three relationships along with `Employee`.

---

## **EntityGraph vs JOIN FETCH**

Both solve the N+1 problem.

```java
@Query("""
    SELECT e FROM Employee e
    JOIN FETCH e.department
""")
List<Employee> findAllEmployees();
```

| Feature | `@EntityGraph` | `JOIN FETCH` |
|---------|----------------|--------------|
| Syntax | Annotation on repository method | Inside a JPQL `@Query` |
| Best for | Simple cases, derived methods like `findAll()` | Complex queries with custom conditions |
| Multiple relationships | List them in `attributePaths` | Add multiple `JOIN FETCH` clauses |
