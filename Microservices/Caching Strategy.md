# Write-Around

Data is written directly to the database, bypassing the cache.

Use when data is frequently written but not frequently read.

Disadvantage: If an existing value already present in the cache and you update only the database, the cache can return stale data.

Solution: delete the cache entry after a successful DB update.

# Refresh Ahead

Cache automatically refreshes frequently accessed data before it expires.


How does it work?
Suppose employee data is stored in Redis with a TTL of 10 minutes.
1. Application loads employee data into Redis.
2. Redis stores it for 10 minutes.
3. Before it expires, the caching system detects that the data is frequently accessed.
4. It fetches the latest data from the database and refreshes the cache.
5. Users continue getting data from the cache without waiting for a cache miss.

Advantage:
Reduce cache misses.
Avoids users waiting for DB queries.

Disadvantage:
Extra DB requests, even when cached data might not be needed.
