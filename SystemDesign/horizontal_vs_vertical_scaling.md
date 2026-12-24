# Horizontal vs Vertical Scaling

Scaling is a core system-design and distributed-systems concept. When an
application receives more users, API requests, or transactions, its
infrastructure must handle the increased workload without becoming slow
or unavailable.

There are two primary approaches:

1.  **Vertical scaling (scale up):** Increase the resources of an
    existing server.
2.  **Horizontal scaling (scale out):** Add more servers or application
    instances to distribute the workload.

This guide explains both approaches using architecture diagrams, banking
examples, load balancing, Redis, Kafka, and practical SDET testing
scenarios.

------------------------------------------------------------------------

## 1. What is scaling?

Scaling means increasing or adjusting infrastructure capacity so an
application can handle a larger workload.

Imagine a banking application initially handles 1,000 requests per
minute. As the number of customers grows, it starts receiving 50,000
requests per minute.

The existing infrastructure may experience:

-   High CPU utilization.
-   High memory usage.
-   Increased API response time.
-   Database bottlenecks.
-   Request timeouts.
-   Failed or delayed transactions.

Scaling helps the system handle additional traffic while maintaining
acceptable performance and availability.

**Important:** More servers do not automatically mean better
performance. The application, database, cache, network, and messaging
layer must all be able to handle the additional workload.

## 2. Vertical scaling (scale up)

Vertical scaling means increasing the hardware resources of an existing
server.

Instead of adding more servers, we make the current server more
powerful. Resources can include:

-   More CPU cores.
-   More RAM.
-   More storage capacity.
-   Faster storage or networking.

### Architecture

**Before scaling**

``` text
             Client Requests
                    |
                    v
          +-------------------+
          | Application      |
          | Server            |
          | 4 CPU / 8 GB RAM  |
          +-------------------+
```

**After vertical scaling**

``` text
             Client Requests
                    |
                    v
          +----------------------+
          | Upgraded Application |
          | Server               |
          | 16 CPU / 64 GB RAM   |
          +----------------------+
```

The application continues running on one server, but that server has
more resources.

### Banking example

Suppose a banking application runs on a server with the following
configuration:

  Resource      Before      After
  ---------- --------- ----------
  CPU          4 cores   16 cores
  RAM             8 GB      64 GB
  Storage       100 GB     500 GB

The upgraded server can generally process more concurrent work,
depending on the application's bottlenecks.

### Advantages

-   Simple to implement.
-   No need to distribute application traffic across multiple instances.
-   Less deployment and infrastructure complexity.
-   Often easier for applications that are not designed for distributed
    execution.

### Disadvantages

-   Hardware upgrades have limits.
-   More powerful machines can become expensive.
-   The server may remain a single point of failure.
-   Scaling may require downtime or a restart, depending on the
    platform.
-   Eventually, one machine's resources may be insufficient.

## 3. Horizontal scaling (scale out)

Horizontal scaling means adding more servers or application instances to
handle increased workload.

Instead of upgrading one server, we distribute requests across multiple
servers. A load balancer commonly distributes incoming requests among
healthy instances.

### Architecture

``` text
                 Multiple Clients
                        |
                        v
                +---------------+
                | Load Balancer |
                +---------------+
                   /     |     \
                  v      v      v
             +------+ +------+ +------+
             | App 1| | App 2| | App 3|
             +------+ +------+ +------+
                  \      |      /
                   \     |     /
                    v    v    v
                +----------------+
                | Shared Data    |
                | Services       |
                +----------------+
```

### Banking example

Suppose one application instance can handle approximately 1,000 requests
per minute.

    Application instances   Illustrative total capacity
  ----------------------- -----------------------------
                        1            1,000 requests/min
                        2            2,000 requests/min
                        3            3,000 requests/min
                        5            5,000 requests/min

These estimates assume equal instance capacity and ideal distribution.
Real systems have overhead, uneven traffic, and shared dependencies that
may limit throughput.

### Advantages

-   Supports large-scale traffic growth.
-   Can improve availability when instances are distributed across
    failure domains.
-   Allows flexible capacity expansion.
-   Works well with load balancing and autoscaling.
-   Enables independent scaling of services in microservice
    architectures.

### Disadvantages

-   More infrastructure and operational complexity.
-   Requires load balancing, health checks, and often service discovery.
-   Shared state and session management need careful design.
-   Distributed systems introduce network failures, latency, and
    consistency challenges.
-   Databases and other shared dependencies may become bottlenecks.

## 4. Vertical vs horizontal scaling

  -----------------------------------------------------------------------
  Comparison              Vertical scaling        Horizontal scaling
  ----------------------- ----------------------- -----------------------
  Meaning                 Increase resources on   Add more machines or
                          one machine             instances

  Also called             Scale up / scale down   Scale out / scale in

  Infrastructure          One larger server       Multiple servers

  Capacity limit          Limited by machine size Can grow by adding
                                                  instances, subject to
                                                  system limits

  Complexity              Usually lower           Usually higher

  Availability            A single machine may be Can improve resilience
                          a failure point         if designed correctly

  Cost                    Larger machines can be  Capacity can be added
                          expensive               incrementally, with
                                                  extra operational cost

  Typical fit             Workloads that benefit  Distributed services
                          from a larger machine   and variable traffic
  -----------------------------------------------------------------------

## 5. What is a load balancer?

A load balancer distributes incoming requests across multiple backend
servers or application instances.

Without a load balancer, clients may need to know which server to call.
This can overload one instance while others remain underused.

### Common load-balancing approaches

-   **Round Robin:** Sends requests to instances in sequence.
-   **Least Connections:** Sends a request to the instance with the
    fewest active connections.
-   **Weighted Round Robin:** Sends more traffic to instances with
    higher assigned weights.
-   **IP Hash:** Uses a client IP-derived hash to select an instance.
    This can provide affinity, but it is not a substitute for robust
    shared session storage.

### Example

``` text
             Customer API Requests
                       |
                       v
               +---------------+
               | Load Balancer |
               +---------------+
                /      |      \
               v       v       v
           App A     App B    App C
           Healthy   Healthy  Unhealthy

       Requests go only to healthy instances.
```

A production load balancer typically uses health checks to stop routing
traffic to an unhealthy instance.

### What should an SDET validate?

1.  Requests reach multiple healthy instances.
2.  An unhealthy instance stops receiving new traffic.
3.  Requests continue through healthy instances after one instance
    fails.
4.  Traffic is distributed according to the configured algorithm and
    weights.
5.  Retries do not cause duplicate financial transactions.
6.  Response times and error rates remain within agreed service-level
    objectives.

## 6. Why stateless applications matter

Horizontal scaling works best when application instances are stateless.

A stateless application instance does not keep important user session
data only in its own local memory. Any instance can handle the next
request from the same customer.

### Problem with local session storage

``` text
Request 1 --> Load Balancer --> App A
                                  |
                           Session stored locally

Request 2 --> Load Balancer --> App B
                                  |
                         Session not available
```

The customer may unexpectedly appear logged out if the session exists
only on App A.

### Using shared session storage

``` text
              Load Balancer
               /         \
              v           v
           App A         App B
              \           /
               v         v
             +-------------+
             | Redis       |
             | Shared      |
             | Session     |
             +-------------+
```

Both instances can access the shared session store.

## 7. Where does Redis fit?

**Redis** is an in-memory data store commonly used as a cache, session
store, rate-limiting store, or short-lived coordination mechanism.

In a horizontally scaled banking application, Redis may be used for:

-   Shared user sessions.
-   Frequently accessed account or configuration data, where caching is
    safe.
-   Rate-limiting counters.
-   Short-lived tokens or temporary data, subject to security design.

### Example: shared session

1.  Customer logs in through App A.
2.  App A stores the session in Redis.
3.  The next request reaches App B.
4.  App B retrieves the session from Redis.
5.  The customer remains authenticated.

### SDET test scenarios for Redis

-   Verify a session created through one instance can be used through
    another.
-   Verify expired sessions are rejected.
-   Verify logout or revocation takes effect across instances.
-   Test behavior when Redis is slow or unavailable.
-   Verify cache invalidation after account-data changes.
-   Ensure sensitive data is not exposed through cache keys, logs, or
    responses.

**Important:** Redis should not become the source of truth for a bank's
financial ledger. The authoritative transaction record belongs in the
system's durable data layer.

## 8. Where does Kafka fit?

**Apache Kafka** is a distributed event-streaming platform. It allows
services to publish and consume events asynchronously.

For example, after a successful money transfer, a payment service may
publish an event that other services consume.

``` text
             Payment API
                 |
                 v
          Payment Service
                 |
          Transaction DB
                 |
                 v
           Kafka Topic
          payment-events
             /       \
            v         v
      Notification  Analytics
        Service      Service
```

Kafka helps decouple services and handle event streams. It does not
itself distribute synchronous HTTP requests across application servers;
that is commonly handled by a load balancer or gateway.

### How Kafka supports scale

-   Topics are divided into partitions.
-   Partitions can be distributed across brokers.
-   Consumer groups allow multiple consumers to process partitions in
    parallel.
-   More consumers can increase processing capacity, up to the available
    partition parallelism.

### Example

Suppose a payment service publishes 100,000 payment events during a busy
period.

A notification consumer group can use multiple consumer instances to
process events in parallel, provided the topic has enough partitions and
the consumers can keep up.

### SDET test scenarios for Kafka

-   Verify every valid transaction event is published.
-   Verify consumers process events correctly.
-   Test duplicate event delivery and idempotent processing.
-   Verify retry and dead-letter handling.
-   Test consumer restart and recovery.
-   Verify ordering where ordering is required, typically within a
    partition.
-   Monitor consumer lag.
-   Verify that a failed downstream consumer does not corrupt the source
    transaction.

**Banking caution:** Kafka consumers should be designed for duplicate
delivery and safe retries. For money movement, validate idempotency and
ledger correctness rather than assuming an event is delivered exactly
once end-to-end.

## 9. Autoscaling

Autoscaling automatically increases or decreases the number of
application instances based on configured metrics or schedules.

Common scaling signals include:

-   CPU utilization.
-   Memory utilization.
-   Requests per second.
-   Queue depth or Kafka consumer lag.
-   Response time, when supported and configured appropriately.

### Example

``` text
             Incoming Traffic
                    |
                    v
              Load Balancer
                    |
          +---------+---------+
          |         |         |
         App 1     App 2     App 3
          |
     Traffic rises
          |
          v
     Autoscaling policy
          |
          v
     App 4 and App 5 added
```

When traffic decreases, the autoscaler may remove excess instances while
maintaining the configured minimum capacity.

### SDET test scenarios

-   Verify new instances become healthy before receiving traffic.
-   Verify traffic is distributed to newly added instances.
-   Verify scale-in does not interrupt in-flight requests or
    transactions.
-   Verify minimum and maximum instance limits.
-   Verify cooldown or stabilization behavior prevents rapid repeated
    scaling.
-   Verify the system recovers after a traffic spike.

## 10. Can we use vertical and horizontal scaling together?

Yes. Many production systems use both approaches. This is sometimes
called hybrid scaling.

For example:

-   Increase each application instance from 2 CPU cores to 4 CPU cores.
-   Increase the number of instances from 3 to 6.

The right combination depends on workload characteristics, cost,
architecture, and reliability requirements.

## 11. SDET performance-testing approach

As an SDET 3 or SDET Lead, validate not only whether the system can
handle more traffic, but also whether it remains correct and
recoverable.

### Key performance metrics

  -----------------------------------------------------------------------
  Metric                              What it tells you
  ----------------------------------- -----------------------------------
  Throughput                          Requests or transactions processed
                                      per second

  Response time                       Time taken to respond to a request

  p95 / p99 latency                   Response-time experience for slower
                                      requests

  Error rate                          Percentage of failed requests

  CPU utilization                     Processor usage

  Memory utilization                  Memory consumption and pressure

  Database connections                Connection-pool usage

  Queue depth / consumer lag          Whether asynchronous processing is
                                      falling behind

  Availability                        Whether the service is reachable
                                      and healthy
  -----------------------------------------------------------------------

### Suggested test scenarios

  -----------------------------------------------------------------------
  Scenario                            Test objective
  ----------------------------------- -----------------------------------
  Baseline test                       Establish normal throughput and
                                      latency

  Load test                           Validate expected production
                                      traffic

  Stress test                         Find the system's breaking point

  Spike test                          Validate sudden traffic increases

  Soak test                           Detect memory leaks and gradual
                                      degradation

  Failover test                       Validate behavior when an instance
                                      or dependency fails

  Autoscaling test                    Verify scale-out and scale-in
                                      behavior

  Recovery test                       Confirm the system recovers after
                                      overload or failure
  -----------------------------------------------------------------------

### Banking-specific correctness checks

Performance is not enough for a payment system. Validate:

-   No duplicate debit or credit for a retried request.
-   Idempotency keys are handled consistently across instances.
-   Debit and credit entries remain balanced.
-   Transaction status transitions are valid.
-   Concurrent requests do not cause lost updates.
-   Events are not silently lost during service restarts.
-   Reconciliation can identify missing or duplicated downstream
    processing.
-   Timeouts and retries do not create ambiguous payment outcomes.

## 12. Practical interview scenario

**Interviewer:** Your banking application receives a sudden increase in
traffic from 5,000 to 50,000 requests per minute. What would you do?

**Suggested answer:**

First, I would identify the bottleneck using monitoring and
observability data. I would check CPU, memory, application latency,
error rates, database performance, connection pools, cache behavior, and
Kafka consumer lag.

If the application instances are CPU- or memory-constrained, I would
consider vertical scaling for a quick capacity increase. If the service
supports distributed execution, I would scale horizontally by adding
instances behind a load balancer.

I would verify that application instances are stateless or use shared
session storage such as Redis. I would also check whether the database,
cache, or Kafka consumers can support the additional workload, because
scaling only the application tier can move the bottleneck downstream.

From an SDET perspective, I would run load, stress, spike, and failover
tests. I would validate latency, throughput, error rate, load
distribution, autoscaling, session continuity, idempotency, and
transaction consistency. Finally, I would compare the results against
the system's service-level objectives.

## 13. Common interview questions

### Q1. Which is better: horizontal or vertical scaling?

Neither is universally better. Vertical scaling is simpler and can be
useful for workloads that benefit from a larger machine. Horizontal
scaling can provide greater capacity and resilience for distributed
applications, but requires more architectural work.

### Q2. Does adding more application servers always improve performance?

No. A shared database, cache, external API, network, or message broker
may become the bottleneck. Additional instances can even increase
pressure on those dependencies.

### Q3. What happens if one application instance goes down?

If the system is configured correctly, health checks detect the failure
and the load balancer stops sending new requests to that instance. Other
healthy instances continue serving traffic. In-flight requests may still
fail, so retry and transaction-safety behavior must be designed
carefully.

### Q4. Why is statelessness important for horizontal scaling?

Any healthy instance can handle a request without depending on session
data stored only on another instance. This makes load distribution,
failover, and autoscaling easier.

### Q5. Can a database be horizontally scaled?

Yes, using techniques such as read replicas, partitioning, and sharding.
Each approach has trade-offs involving consistency, query routing,
transactions, and operational complexity.

### Q6. What is the difference between load balancing and autoscaling?

Load balancing distributes traffic across existing healthy instances.
Autoscaling changes the number of instances based on demand or policy.
They are complementary capabilities.

### Q7. How do you test horizontal scaling?

Validate request distribution, health checks, session continuity,
instance failure, autoscaling, shared dependency capacity, performance,
and data correctness under concurrent load.

## 14. Quick revision

-   **Vertical scaling:** Make one server bigger.
-   **Horizontal scaling:** Add more servers and distribute the
    workload.
-   **Load balancer:** Routes requests across healthy instances.
-   **Redis:** Can provide shared sessions, caching, and counters.
-   **Kafka:** Supports asynchronous event streaming and parallel
    consumers.
-   **Autoscaling:** Adds or removes instances based on configured
    policies.
-   **Stateless services:** Make horizontal scaling easier.
-   **SDET focus:** Validate performance, availability, failure
    handling, idempotency, and data consistency.

## 15. One-minute interview answer

Vertical scaling means increasing the resources of an existing server,
such as CPU, RAM, or storage. It is also called scale up. Horizontal
scaling means adding more servers or application instances and
distributing traffic between them, usually through a load balancer. It
is also called scale out.

Vertical scaling is generally simpler, but it is limited by the capacity
of one machine and may leave a single point of failure. Horizontal
scaling can provide greater capacity and resilience, but introduces
distributed-system concerns such as load balancing, session management,
network failures, and data consistency.

In a banking application, I would use horizontal scaling for stateless
API services, Redis for shared session or cache use cases, and Kafka for
asynchronous event processing. As an SDET Lead, I would validate load
distribution, autoscaling, failover, latency, throughput, idempotency,
and transaction correctness under concurrent load.
