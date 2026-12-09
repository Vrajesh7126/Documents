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

## Entity states in Persistence Context

| State     | Meaning                            |
| --------- | ---------------------------------- |
| Transient | Newly created object, not managed  |
| Managed   | Tracked by Persistence Context     |
| Detached  | Was managed, but no longer tracked |
| Removed   | Marked for deletion                |

Example:

```
Employee emp = new Employee(); // Transient

entityManager.persist(emp);    // Managed

entityManager.detach(emp);     // Detached
```