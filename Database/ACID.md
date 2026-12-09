# Atomicity - All or Nothing

Either all operations succeed or both fail.

**How to achieve ?**
- Using `@Transactional` annotation in Spring Boot.

# Consistency – Valid Data

Database should be consistent before and after executing a transaction with valid state.

**How to achieve ?**
    
- Using DB constraints.
- PK and FK constraints.
- NOT NULL constraints.
- CHECK constraints.

# Isolation – Transactions Don't Interfere

Multiple transactions executing simultaneously should not interfere with each other's intermediate changes.

**How to achieve ?**

```java
@Transactional(isolation = Isolation.SERIALIZABLE)  /*Transactions behave serially*/
public void withdraw(Long accountId, double amount){
    // Withdrawal logic
}
```

- We can also use Pessimistic Locking and Optimistic Locking.

## Isolation levels

Isolation level ensure that what changes made by one transaction can be seen by another transaction.

### READ_UNCOMMITED

Allow a transaction to read changes made by another transaction even before they are commited.

Example:

```
Transaction A:
Balance = 3000 (not committed yet)

Transaction B:
Reads balance = 3000
```

If Transaction A rolls back, Transaction B has read incorrect data. This is called **Dirty Read**.

### READ_COMMITED

A transaction can read only committed changes from other transactions.

```
Transaction A:
Balance = 3000 (not committed)

Transaction B:
Reads balance = 5000
```

If Transaction A commits, Transaction B will see 3000. This is called **Non-Repeatable Read (Same row returns a different value. Cause: Update by another transaction)**.

### REPEATABLE_READ

If a transaction reads a particular row, reading that same row again within the transaction returns the same value.

```
Transaction B:
First read  = 5000

Transaction A:
Updates balance = 3000
Commits

Transaction B:
Second read = 5000
```

Transaction B continues seeing the same value. This **prevents Non-Repeatable Reads**.

### SERIALIZABLE

Strict isolation level.

It will executed one after other instead of simultaneously.

This prevents **Dirty Reads**, **Non-Repeatable Reads** and **Phantom Reads(Same query returns a different set of rows. Cause: Insert or delete by another transaction)**.

Can reduce performance due to locking or transaction retries.

# Durability – Permanent Changes

Once a transaction has been committed, it will remain so, even in the event of power loss, crashes, or errors.

**How to achieve ?**

Using DB commit.