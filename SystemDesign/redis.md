# Redis

## 1. What is Redis?

Redis (Remote Dictionary Server) is an open-source, in-memory data store. It supports key-value access and several data structures, and is commonly used for caching, session storage, counters, rate limiting, queues, and real-time data processing.

Redis keeps frequently accessed data in memory, which can make reads and writes very fast. Redis can also persist data to disk using configurable persistence mechanisms.

**Interview definition:** Redis is an in-memory data store that applications commonly use as a cache or for fast access to data structures such as hashes, lists, sets, sorted sets, and streams.

## 2. Why do applications use Redis?

Common use cases:

1. **Caching:** Store frequently accessed data and reduce repeated database queries.
2. **Session management:** Store session identifiers and temporary session state.
3. **Rate limiting:** Count requests over a time window.
4. **Counters:** Maintain views, attempts, or transaction counters.
5. **Distributed coordination:** Use locks or leases carefully to coordinate work across instances.
6. **Queues and messaging:** Use lists or Redis Streams for work distribution and event processing.
7. **Temporary state:** Store short-lived verification or workflow state with suitable security controls.

Redis is not automatically a replacement for a durable relational database. In a banking system, the primary database should normally remain the source of truth for account balances and financial transactions.

## 3. Architecture: application with and without Redis

### Without Redis

```text
Mobile App
    |
    v
Banking API
    |
    v
Primary Database
```

Each request that needs the data queries the database.

### With Redis cache

```text
Mobile App
    |
    v
Banking API
    |
    v
Redis Cache
   / \
  /   \
Hit   Miss
 |      |
 v      v
Return  Primary Database
data       |
            v
       Store in Redis
            |
            v
       Return response
```

Redis is commonly placed between the application and its primary data source. The application decides what to cache, when to read it, and how to invalidate or refresh it.

## 4. Redis vs traditional database

| Feature | Redis | Traditional relational database |
|---|---|---|
| Main storage model | Key-value and data structures | Tables and rows |
| Typical access | Key and data-structure operations | SQL queries |
| Performance | Very fast for supported in-memory operations | Depends on query, indexes, storage, and workload |
| Persistence | Configurable RDB/AOF options | Durable storage is central |
| Relationships and joins | Not designed for relational joins | Supports relationships and joins |
| Typical use | Cache, sessions, counters, coordination | Core business records and transactions |

**Key point:** Redis may be configured with persistence, replication, and backups, but caching data should still be treated differently from authoritative financial records.

## 5. Redis data types

| Data type | Description | Example use |
|---|---|---|
| String | Text, numbers, or binary-safe value | Token, counter, simple cached value |
| Hash | Fields and values under one key | Customer profile |
| List | Ordered sequence | Simple queue |
| Set | Unique unordered members | Unique user IDs |
| Sorted Set | Unique members ordered by score | Ranking, scheduled tasks |
| Stream | Append-only event log with consumer groups | Event processing |
| Bitmap | Bit-level operations | Feature flags or daily activity |
| HyperLogLog | Approximate distinct-count structure | Unique visitor estimate |

### String commands

```redis
SET customer:101 "Saurabh"
GET customer:101

SET otp:txn:9001 "482193" EX 120
TTL otp:txn:9001

INCR api:request_count
DECR api:request_count
```

`EX 120` sets a 120-second expiry. Avoid storing real OTPs or secrets without an approved security design; use appropriate encryption, access controls, and short retention.

### Hash commands

```redis
HSET customer:101 name "Saurabh" status "ACTIVE"
HGET customer:101 name
HGETALL customer:101
HDEL customer:101 status
```

Hashes are useful for representing a small object with multiple fields.

### List commands

```redis
LPUSH payment:queue payment-101
LPUSH payment:queue payment-102
RPOP payment:queue
LRANGE payment:queue 0 -1
```

Lists can support simple queue patterns. For more advanced processing, delivery tracking, and consumer groups, consider Redis Streams or a dedicated messaging platform.

### Set commands

```redis
SADD active:users user101 user102 user103
SISMEMBER active:users user101
SMEMBERS active:users
SREM active:users user102
```

A Set stores unique members.

### Sorted Set commands

```redis
ZADD leaderboard 100 user101
ZADD leaderboard 250 user102
ZRANGE leaderboard 0 -1 WITHSCORES
ZREVRANGE leaderboard 0 2 WITHSCORES
```

A Sorted Set orders members by score.

### Stream commands

```redis
XADD payments:events * paymentId P101 status SUCCESS
XRANGE payments:events - +
```

Redis Streams support consumer groups, pending entries, and acknowledgement workflows. Understand delivery and retry semantics before using them for critical event processing.

## 6. Cache hit vs cache miss

- **Cache hit:** The requested key exists and the cached value can be used.
- **Cache miss:** The key is absent or unusable, so the application retrieves the data from the source of truth or another authoritative service.

Example: a customer opens the account summary.

1. Application checks Redis for `account:101`.
2. If present and valid, the application returns the cached summary.
3. If absent, the application reads the primary database.
4. Application stores an appropriate representation in Redis with a TTL.
5. Application returns the response.

This is the **cache-aside** or **lazy-loading** pattern.

## 7. Common caching strategies

### Cache-aside

The application checks the cache first. On a miss, it reads the database and populates the cache.

```text
Application -> Redis
                |
             Cache miss
                |
                v
           Database
                |
                v
         Populate Redis
```

Advantages: simple and widely used.  
Risk: stale data can remain unless invalidation or refresh is handled correctly.

### Read-through

The application reads through a cache abstraction; the cache layer loads missing data from the backing store.

### Write-through

The application writes through a cache layer that updates the cache and backing store as part of the write flow.

### Write-behind / write-back

The application writes to the cache first and persistence happens later. This can improve write performance but introduces durability and data-loss risks if not designed carefully.

## 8. TTL and cache expiration

TTL means **Time To Live**. It defines how long a key remains available before it expires.

```redis
SET customer:101 "Saurabh"
EXPIRE customer:101 300
TTL customer:101
```

Alternative:

```redis
SET customer:101 "Saurabh" EX 300
```

Useful commands:

- `EXPIRE key seconds` — set expiry in seconds.
- `PEXPIRE key milliseconds` — set expiry in milliseconds.
- `TTL key` — remaining lifetime in seconds.
- `PTTL key` — remaining lifetime in milliseconds.
- `PERSIST key` — remove the expiry.

TTL is useful for temporary data, but it does not by itself guarantee consistency. Choose expiry values based on the data's freshness and security requirements.

## 9. Cache invalidation and stale data

**Cache invalidation** means removing or refreshing cached data when the underlying source data changes.

Example: an account profile is updated in the database, but Redis still contains the old profile.

Possible strategies:

1. **Delete on write:** Update the database, then delete the corresponding cache key.
2. **Update on write:** Update both the database and cache under a carefully designed consistency strategy.
3. **Short TTL:** Limit how long stale data can remain.
4. **Event-based invalidation:** Publish an update event and let consumers invalidate or refresh cache entries.

Testing should verify that an update is visible according to the system's documented consistency contract.

## 10. Redis eviction policies

When Redis reaches its configured memory limit, it may evict keys according to the configured policy.

Common policies include:

- `noeviction`: Do not evict keys; writes that need more memory can fail.
- `allkeys-lru`: Evict least-recently-used keys among all keys.
- `volatile-lru`: Evict least-recently-used keys among keys with an expiry.
- `allkeys-lfu`: Evict least-frequently-used keys among all keys.
- `volatile-lfu`: Evict least-frequently-used keys among keys with an expiry.
- `allkeys-random`: Evict random keys.
- `volatile-random`: Evict random keys with an expiry.
- `volatile-ttl`: Prefer keys with the shortest remaining TTL.

The exact available policies depend on Redis version/configuration. Eviction is not the same as expiration: expiration is based on TTL, while eviction is a memory-management decision.

## 11. Persistence: RDB vs AOF

Redis supports persistence options so data can survive restarts.

### RDB (Redis Database Backup)

RDB creates point-in-time snapshots of the dataset.

Advantages:
- Compact snapshot files.
- Efficient for backups and recovery.
- Often faster to restore for large datasets.

Trade-off:
- Changes since the last snapshot may be lost after an unexpected failure.

### AOF (Append Only File)

AOF records write operations so Redis can reconstruct data by replaying them.

Advantages:
- Can provide lower data-loss windows depending on fsync configuration.
- Append log can be rewritten to reduce its size.

Trade-off:
- File may be larger and recovery may take longer than loading a snapshot.

| Feature | RDB | AOF |
|---|---|---|
| Mechanism | Dataset snapshots | Records write operations |
| Recovery | Load snapshot | Replay log |
| File size | Often compact | Can be larger |
| Data-loss window | Since last snapshot | Depends on fsync policy |
| Common use | Backups and snapshots | More granular durability |

RDB and AOF can be used together. Understand the configured persistence and recovery objectives rather than assuming Redis data is always durable.

## 12. Replication, Sentinel, and Cluster

### Replication

A primary node can replicate data to one or more replicas. Replicas can help with read scaling and recovery designs.

Replication is generally asynchronous, so a recently acknowledged write may not yet be present on a replica. Do not assume every replica read is immediately consistent.

### Redis Sentinel

Sentinel monitors Redis instances and can coordinate automatic failover when a primary is unavailable.

It provides monitoring, notifications, and primary discovery/failover. Sentinel is not the same as Redis Cluster.

### Redis Cluster

Redis Cluster distributes keys across multiple primary nodes using hash slots. It supports horizontal data partitioning and availability through replicas.

| Concept | Purpose |
|---|---|
| Replication | Copy data from primary to replicas |
| Sentinel | Monitor and coordinate failover |
| Cluster | Shard data across multiple nodes and support availability |

## 13. Redis in a banking application

Example: a banking app displays an account summary.

- Primary database stores authoritative account and transaction records.
- Redis caches suitable account-summary data for faster reads.
- Application uses a TTL and invalidates or refreshes the cache after relevant updates.
- Payment processing still validates and commits financial state through authoritative services and storage.

Other possible uses:
- Temporary workflow state for DBT beneficiary onboarding.
- Short-lived request counters for API rate limiting.
- Session data for authenticated users.
- Deduplication markers with carefully selected keys and expiry.
- Lightweight real-time counters.

**Important:** Do not rely on a cache value alone to authorize or finalize a financial transaction. Validate critical balances, payment status, and transaction invariants against the authoritative system.

## 14. Redis and rate limiting

Redis atomic operations make it useful for counting requests across multiple application instances.

A simple fixed-window idea:

```text
Key: rate:user101:minute-20261224T2311
INCR key
If first increment:
    EXPIRE key 60
If count exceeds limit:
    reject request
Else:
    allow request
```

In production, the increment and expiry logic should be atomic, for example through a Lua script or an appropriate Redis command pattern. Consider race conditions, clock boundaries, key cardinality, and what happens when Redis is unavailable.

## 15. Redis and distributed locks

A distributed lock can help coordinate work across multiple application instances. A common acquisition pattern uses:

```redis
SET lock:payment:P101 unique-token NX PX 10000
```

- `NX` means set only if the key does not already exist.
- `PX 10000` sets a 10-second expiry.
- `unique-token` identifies the lock owner.

A safe design must also ensure that only the owner can release the lock, typically with an atomic compare-and-delete operation. Consider lease expiry, process pauses, network partitions, and fencing tokens for high-impact operations. A simple Redis lock should not be treated as a universal guarantee of exactly-once financial processing.

## 16. Redis performance and monitoring

Useful operational concepts and metrics:

- Memory used and memory fragmentation.
- Cache hit and miss ratio.
- Commands per second.
- Command latency and slow log.
- Connected clients.
- Evicted and expired keys.
- Replication lag.
- Keyspace size.
- Blocked clients.
- Persistence and failover health.

A high cache hit ratio is useful, but it does not prove the cache is correct. Also test freshness, invalidation, and error behaviour.

## 17. Redis failure scenarios

### Redis is unavailable

Questions to answer:
- Does the application fail open and query the database?
- Does it fail closed for security-sensitive operations?
- Are timeouts bounded?
- Can database traffic spike and overload the primary store?
- Are retries limited with backoff?

### Redis contains stale data

Check:
- Is invalidation triggered after updates?
- Can an event be delayed or lost?
- Does TTL eventually correct the state?
- Is the consistency contract documented?

### Redis memory is full

Check:
- Which eviction policy is configured?
- Can writes fail under `noeviction`?
- Are keys missing unexpectedly?
- Is memory usage monitored and capacity planned?

### Replica is behind

Check:
- Does the application read stale values from replicas?
- Is read-after-write consistency required?
- Does the system route critical reads to the primary?

## 18. SDET testing strategy for Redis

As an SDET 3, test not only whether Redis returns values, but also how the application behaves when data expires, becomes stale, or Redis is unavailable.

| Test area | Test scenario | Expected result |
|---|---|---|
| Cache hit | Request an existing key | Cached response returned |
| Cache miss | Request a missing key | Source is queried and cache populated |
| TTL | Wait for key expiry | Key expires as configured |
| Invalidation | Update customer data | Old cached data is not served beyond the contract |
| Eviction | Simulate memory pressure | Configured eviction behaviour occurs |
| Redis unavailable | Stop or block Redis | Application follows documented fallback |
| Timeout | Make Redis slow | Request fails or falls back within bounded time |
| Concurrent access | Many requests update same counter | Atomic count is correct |
| Rate limiting | Exceed configured request limit | Excess requests are rejected or throttled |
| Replication | Read after primary write | Behaviour matches consistency expectations |
| Failover | Trigger primary failure | Service recovers within expected objectives |
| Data isolation | Use different customer keys | One customer's data never leaks to another |

### Important banking test scenarios

1. **Account summary:** Update account details and verify cache invalidation.
2. **Payment status:** Ensure a cached old status does not mislead a critical transaction flow.
3. **Duplicate requests:** Verify idempotency is enforced by the authoritative transaction workflow, not only by a short-lived cache key.
4. **DBT onboarding:** Verify temporary workflow state expires appropriately and cannot be reused by another beneficiary.
5. **Rate limiting:** Verify limits are enforced across multiple API instances, not separately per instance.
6. **Redis outage:** Verify critical transactions remain safe and the fallback does not overload the database.

## 19. Example API testing flow

Suppose an account-summary endpoint uses Redis caching.

```text
1. Clear or invalidate account:101 cache key.
2. Call GET /accounts/101/summary.
3. Verify response matches authoritative account data.
4. Verify application populated the cache (through an approved test hook or Redis inspection).
5. Call the endpoint again.
6. Verify response is correct and cache hit behaviour is observable.
7. Update the account through the supported API.
8. Call the summary endpoint again.
9. Verify the updated value is returned within the documented consistency window.
```

Avoid making tests dependent on internal cache keys unless the team has agreed to expose those as part of the test contract. Prefer observable API behaviour and metrics.

## 20. Interview questions and answers

### Q1. What is Redis?

Redis is an in-memory data store that supports key-value access and data structures. It is commonly used for caching, session management, counters, rate limiting, and real-time workloads.

### Q2. Why is Redis fast?

Redis primarily serves data from memory and uses efficient data structures and command implementations. Actual performance depends on workload, network, persistence, and deployment configuration.

### Q3. What is a cache hit and cache miss?

A cache hit occurs when requested data is available in the cache. A cache miss occurs when it is not available, so the application fetches it from the backing source.

### Q4. What is TTL?

TTL means Time To Live. It specifies how long a key remains available before it expires.

### Q5. What is cache invalidation?

It is the process of deleting or refreshing cached data when the underlying data changes, to prevent stale values from being served.

### Q6. What is the difference between RDB and AOF?

RDB stores point-in-time snapshots. AOF records write operations so the dataset can be reconstructed by replaying them. Their durability and recovery characteristics depend on configuration.

### Q7. What is Redis eviction?

Eviction is the removal of keys to free memory when Redis reaches its configured memory limit, according to its eviction policy.

### Q8. What is Redis Sentinel?

Sentinel monitors Redis instances and helps coordinate primary discovery and automatic failover.

### Q9. What is Redis Cluster?

Redis Cluster distributes keys across multiple nodes using hash slots and supports replication for availability.

### Q10. What happens if Redis goes down?

The application behaviour depends on its design. It may fall back to the primary database for cache reads, reject certain operations, or use a controlled degraded mode. Timeouts, bounded retries, and database protection are important.

### Q11. Can Redis be used as a message broker?

Yes. Redis Lists and Streams can support messaging patterns. Redis Streams offer consumer groups and acknowledgement-related features. Select the technology based on delivery, retention, replay, ordering, and operational requirements.

### Q12. How would you test Redis caching?

I would test cache hit and miss, TTL, invalidation, stale data, concurrent access, eviction, Redis outage, fallback behaviour, and consistency after updates. I would also validate latency and operational metrics.

### Q13. Is Redis a database?

Redis is a data store and can be used as a database, cache, or message broker depending on the design. It supports persistence, but its role must be chosen based on durability, consistency, and data-model requirements.

### Q14. Does Redis guarantee exactly-once payment processing?

No. Redis alone does not guarantee exactly-once financial processing. Payment safety requires idempotency, durable transaction state, atomic business operations, and reconciliation in the authoritative system.

## 21. One-minute interview explanation

“Redis is an in-memory data store commonly used for caching and fast data access. In a typical banking application, when a customer requests an account summary, the application first checks Redis. If the data is available, it returns the cached response; otherwise, it fetches the data from the primary database and stores it in Redis with a TTL. Redis can also support sessions, counters, rate limiting, and distributed coordination. From an SDET perspective, I focus on cache hit and miss, expiry, invalidation, stale data, concurrent requests, failover, and application behaviour when Redis is unavailable. For financial transactions, I ensure the authoritative database and transaction workflow remain the source of truth.”

## 22. Quick revision

- Redis is an in-memory data store.
- Common use cases: caching, sessions, counters, rate limiting, and streams.
- Data types: String, Hash, List, Set, Sorted Set, Stream, Bitmap, HyperLogLog.
- Cache hit: data found in cache.
- Cache miss: data fetched from backing source.
- TTL: key expiry duration.
- Cache invalidation: remove or refresh stale cached data.
- Eviction: remove keys under memory pressure.
- RDB: snapshots.
- AOF: append-only write log.
- Replication: primary-to-replica data copying.
- Sentinel: monitoring and failover coordination.
- Cluster: sharding across nodes.
- SDET focus: correctness, freshness, expiry, failure handling, concurrency, and performance.

## 23. Practice interview scenarios

1. Redis has the old account balance after a successful transaction. How would you investigate?
2. Redis is unavailable during a traffic spike. How do you prevent the database from being overloaded?
3. Two API instances increment the same request counter simultaneously. How do you verify correctness?
4. A Redis key expires before a workflow finishes. What should the application do?
5. A payment API is retried and a Redis idempotency key has expired. How do you prevent a duplicate financial transaction?
6. Redis primary fails and the replica is promoted. What consistency and recovery tests would you perform?
7. The cache hit ratio drops suddenly. Which metrics and application changes would you investigate?

## 24. Final SDET 3 takeaway

Do not prepare Redis only as a list of commands. Be ready to explain:

1. Why Redis is introduced into a distributed architecture.
2. How cache-aside works.
3. How TTL and invalidation prevent stale data.
4. How Redis handles memory pressure and persistence.
5. How replication, Sentinel, and Cluster differ.
6. How the application behaves during Redis failure.
7. How to test correctness, consistency, concurrency, and performance.

For SDET Lead interviews, connect each Redis concept to a real system behaviour, a failure scenario, and a test strategy.
