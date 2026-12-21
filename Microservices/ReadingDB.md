# READ_COMMITED

Transaction B reads 5000.
Transaction A reads 5000 and commit 3000.
Again Transaction A reads 3000 within the same transaction of Transaction B. This is called Non-Repetable Read (Same row returns a different value within a Transaction. Cause: Update by another transaction)

# REPETABLE_READ

Transaction B reads 5000.
Transaction A reads 5000 and commit 3000.
Again Transaction B reads 5000 within the same transaction of Transaction B. This prevents Non-Repetable Read.

# Phatntom Read

Transaction A reads 5 rows.
Transaction B commit a row.
Transaction A reads 6 rows within the same Transaction. This is called Phantom Read.

---
---

The easiest way to understand transaction isolation is to remember 3 reading problems and which isolation level prevents them.

Let's use one simple example throughout: Bank account balance = ₹5,000.
1. Three reading problems
1. Dirty Read – Reading uncommitted data
Problem: Transaction B reads data that Transaction A has not committed yet.

Example:
Transaction A:
Changes balance = ₹3,000 (Not committed)

Transaction B:
Reads balance = ₹3,000

Transaction A:
ROLLBACK (Balance becomes ₹5,000)


Transaction B read incorrect data that was never actually saved.

Solution: READ COMMITTED

Only read data after another transaction commits it.
2. Non-Repeatable Read – Same row, different value
Problem: Reading the same row twice gives different values because another transaction updated it.

Example:
Transaction B:
First read  = ₹5,000

Transaction A:
Updates balance = ₹3,000
COMMIT

Transaction B:
Second read = ₹3,000


Transaction B got different values for the same row within its transaction.

Solution: REPEATABLE READ

Once a transaction reads a row, it continues seeing the same value for that row throughout the transaction.
3. Phantom Read – Same query, different rows
Problem: Executing the same query twice returns a different number of rows because another transaction inserted or deleted matching rows.

Example: Both transactions work with employees having salary above ₹50,000.
Transaction B:
SELECT * WHERE salary > 50000
Result: 5 employees

Transaction A:
Inserts another employee with salary ₹60,000
COMMIT

Transaction B:
Runs the same SELECT query
Result: 6 employees


An additional row appeared like a phantom!

Solution: SERIALIZABLE

Prevents other transactions from making changes that would alter the result of the current transaction's query until the transaction completes.
2. Isolation levels – What does each prevent?
Isolation Level	Dirty Read	Non-Repeatable Read	Phantom Read
READ UNCOMMITTED	Possible	Possible	Possible
READ COMMITTED	Prevented	Possible	Possible
REPEATABLE READ	Prevented	Prevented	Possible*
SERIALIZABLE	Prevented	Prevented	Prevented
Exact phantom-read behavior can vary by database engine and implementation.
3. Easy way to remember
READ UNCOMMITTED

Can read uncommitted data.

READ COMMITTED

Only read committed data → Prevents Dirty Read.

REPEATABLE READ

Same row gives same value → Prevents Non-Repeatable Read.

SERIALIZABLE

Transactions behave as if executed serially → Prevents all three.

Interview trick:
- Dirty Read → Uncommitted changes.
- Non-Repeatable Read → Same row, different value.
- Phantom Read → Same query, different rows.
That's the entire concept! Remember these three problems and their solutions, and transaction isolation becomes much easier.