# HikariCP

JDBC connection pool used in Spring Boot app.

Suppose 100 users send requests to your application.

Without connection pooling:
- Application may create 100 database connections.
- Creating connections repeatedly consumes resources and time.
With HikariCP:
- It maintains a pool of reusable database connections.
- Requests borrow an available connection.
- After completing database operations, connections return to the pool.

**Configuration:**

```properties
spring.datasource.hikari.maximum-pool-size=10
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
```

**maximum-pool-size:** Maximum 10 connections

**minimum-idle:** Minimum 5 idle connections

**connection-timeout:** Connection timeout in milliseconds. If HikariCP cannot provide a connection within 30 seconds, it throws an exception.