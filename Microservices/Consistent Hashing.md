Consistent Hashing is a technique used to **distributed data across multiple servers** while minimizing data movement when servers are added or removed.

**Why do we need it?**

Imagine you have 3 Redis servers storing cached data.

You need to decide which server should store each key.

A simple approach is:

```java
server = hash(key) % numberOfServers
```

**Problem:** Suppose you add a 4th server.

The modulo changes from 3 to 4, so many keys get assigned to different servers and needs to reassign existing ones. it cause massive cache redistribution.

**How it works:**
1. Each server gets a position on the hash ring.
2. Each data key also gets a position on the ring.
3. Starting from the key's position, move clockwise.
4. The first server you encounter stores that key.

**What happens when a server is added?**

Only some keys need to the newly added server instead of redistributing almost all keys.

**Real-world use cases**
- Redis distributed caching
- Distributed databases.
- Load distribution across servers.

We can add **multiples of virtual nodes** for **each server** evenly across the hash ring to equally distributes the request load.

