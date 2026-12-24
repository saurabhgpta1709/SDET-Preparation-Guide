# Load Balancer

## 1. What is a Load Balancer?

A **Load Balancer** distributes incoming network traffic across multiple backend servers or service instances so that no single server handles all requests.

Its main goals are:
- Availability
- Scalability
- Performance
- Fault tolerance
- Efficient use of backend resources

### Simple example

A banking application receives 10,000 API requests per second. If all requests go to one Payment Service instance, that instance may become overloaded. A Load Balancer can distribute traffic across several healthy instances.

```text
                  Clients
                     |
                     v
               Load Balancer
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Server 1   Server 2   Server 3
          |          |          |
          +----------+----------+
                     |
                     v
                  Database
```

The Load Balancer chooses a backend according to its configured algorithm and health information.

## 2. How does a Load Balancer work?

1. Clients send requests to the Load Balancer's address.
2. The Load Balancer receives the incoming traffic.
3. It determines which backend instances are eligible, using health checks and configuration.
4. It selects an instance using a configured algorithm.
5. It forwards the request or connection to that instance.
6. The backend processes the request.
7. The response returns through the Load Balancer or, in some designs, follows a direct/server-return path.

The exact behavior depends on the load-balancing mode, protocol, and product.

## 3. Why do we need a Load Balancer?

Without a Load Balancer:
- One server can become a bottleneck.
- CPU, memory, threads, and connections can be exhausted.
- Response time may increase under load.
- A server failure can make the service unavailable.
- Scaling and maintenance become harder.

With a Load Balancer:
- Traffic can be shared across multiple instances.
- Unhealthy instances can be removed from new traffic.
- More instances can be added to increase capacity.
- Instances can be maintained or replaced with less disruption.
- The system can be more resilient to individual instance failures.

A Load Balancer does not automatically make an application highly available. The Load Balancer itself, backend instances, network, data stores, and dependencies also need resilient designs.

## 4. Types of Load Balancers by OSI layer

### Layer 4 Load Balancer — Transport Layer

Works mainly with TCP/UDP connection information, such as IP addresses and ports. It does not need to understand HTTP paths or application payloads.

Example:
- Distribute TCP traffic for `10.0.0.10:443` across a pool of servers.
- Route UDP traffic across eligible endpoints.

Typical characteristics:
- Lower protocol-level processing overhead.
- Suitable for TCP/UDP traffic beyond HTTP.
- Routing decisions generally do not use HTTP URL paths or headers.

### Layer 7 Load Balancer — Application Layer

Understands application protocols such as HTTP/HTTPS and can make routing decisions using application-level information.

Example:
- `/payments` → Payment Service pool
- `/accounts` → Account Service pool
- `admin.example.com` → Admin application pool

Typical characteristics:
- Can route based on host, path, headers, or other HTTP attributes.
- May support TLS termination, HTTP-aware health checks, and request-level policies.
- Requires more application-level processing than a simple Layer 4 forwarding decision.

| Layer 4 | Layer 7 |
|---|---|
| Transport layer | Application layer |
| TCP/UDP connection information | HTTP/HTTPS request information |
| IP and port based decisions | Host, path, header, and request based decisions |
| Does not need to parse HTTP paths | Can inspect HTTP routing attributes |
| Useful for non-HTTP TCP/UDP traffic too | Useful for HTTP-aware routing |

## 5. Load Balancing algorithms

### A. Round Robin

Distributes new requests or connections across servers in a repeating sequence.

```text
Request 1 -> Server 1
Request 2 -> Server 2
Request 3 -> Server 3
Request 4 -> Server 1
Request 5 -> Server 2
Request 6 -> Server 3
```

Good when servers have similar capacity and requests have roughly similar costs.

### B. Weighted Round Robin

Assigns a weight to each server. A server with a higher weight receives a larger share of traffic.

Example:
- Server 1 weight = 5
- Server 2 weight = 3
- Server 3 weight = 2

The approximate distribution is 50%, 30%, and 20%, respectively, over a sufficiently large number of selections.

Useful when instances have different capacities.

### C. Least Connections

Selects the eligible server with the fewest active connections.

Useful when requests have different durations and connection counts are a useful approximation of workload.

### D. Weighted Least Connections

Considers both active connections and configured server capacity or weight.

Useful when servers have different processing capacity.

### E. IP Hash

Uses a hash of the client's IP address to select a backend. This can help keep a client mapped to the same server while the pool and hash configuration remain stable.

Limitations:
- Many users may share one public IP through NAT.
- Backend membership changes can remap clients.
- It is not a replacement for proper session storage or application-level consistency.

### F. Random

Selects an eligible backend randomly. Some implementations use variants such as power-of-two choices, where two candidates are sampled and the less-loaded one is selected.

### Algorithm comparison

| Algorithm | Selection basis | Suitable situation |
|---|---|---|
| Round Robin | Sequence | Similar server capacity and request cost |
| Weighted Round Robin | Configured weights | Different server capacity |
| Least Connections | Active connections | Variable connection duration |
| Weighted Least Connections | Connections and weights | Different capacity and variable connection duration |
| IP Hash | Client IP hash | Some client affinity use cases |
| Random | Random selection | Simple distribution or implementation-specific variants |

Important: A load balancer may distribute connections rather than individual HTTP requests. With HTTP keep-alive, HTTP/2 multiplexing, or connection reuse, one connection can carry many requests. Understand the product's actual balancing unit.

## 6. Health Checks: Liveness vs Readiness

A Load Balancer needs to know which instances should receive new traffic.

### Health check

It may periodically call an endpoint such as:

```http
GET /health
```

A successful response might be `200 OK`, while an error or timeout may mark the instance unhealthy according to the configured thresholds.

### Liveness

Answers: Is the application process alive, or is it stuck and in need of restart?

### Readiness

Answers: Is the instance ready to receive production traffic right now?

For example, an application may be alive but not ready because it has not completed startup or cannot access a critical dependency.

```text
                Load Balancer
                      |
           +----------+----------+
           |          |          |
           v          v          v
        Server 1   Server 2   Server 3
        READY      NOT READY  READY
           |          X          |
           +--------------------+
             New traffic goes to
             Server 1 and Server 3
```

Good health-check design:
- Use a lightweight endpoint.
- Distinguish liveness from readiness where appropriate.
- Configure sensible intervals and failure thresholds.
- Avoid marking every instance unhealthy due to a non-critical dependency.
- Ensure recovery is detected and traffic is safely restored.

## 7. Active-active vs Active-passive

### Active-active

Multiple instances actively handle traffic at the same time.

```text
             Load Balancer
               /       \
              v         v
          Active 1   Active 2
```

Advantages:
- Uses capacity across instances.
- Can handle more traffic.
- Can continue serving if one instance fails, provided enough capacity remains.

### Active-passive

One instance handles traffic while another waits as standby, ready to take over.

```text
             Load Balancer
                   |
                   v
              Active 1

              Standby 2
             (on failover)
```

Advantages:
- Can provide failover for some systems.
- Useful when active-active operation is not supported or is unsuitable.

| Active-active | Active-passive |
|---|---|
| Multiple instances serve traffic | Primary serves; standby waits |
| Capacity is used continuously | Standby capacity may be unused |
| Failover can be distributed | Requires promotion/failover |
| Needs safe shared-state or stateless design | Needs reliable failover and state handling |

## 8. Load Balancer vs API Gateway

| Load Balancer | API Gateway |
|---|---|
| Distributes traffic across backend instances | API entry point and policy layer |
| Focuses on availability and traffic distribution | Focuses on API routing and governance |
| Uses health checks and balancing algorithms | Can apply authentication, authorization, quotas, and transformations |
| Can operate at Layer 4 or Layer 7 | Usually understands API/application protocols |
| May distribute traffic within one service pool | Can route to different services and versions |

They can be used together. Some Layer 7 load balancers and API Gateway products overlap in features.

Example:

```text
Mobile App
    |
    v
API Gateway
    |
    v
Payment Service Load Balancer
    |
    +------ Payment Instance 1
    +------ Payment Instance 2
    +------ Payment Instance 3
```

## 9. Load Balancer vs Reverse Proxy

A reverse proxy receives client traffic and forwards it to backend servers. A Load Balancer is a traffic distribution role that often operates as a reverse proxy, but not all reverse proxies perform load balancing.

| Reverse Proxy | Load Balancer |
|---|---|
| Forwards traffic on behalf of backend servers | Distributes traffic across multiple eligible backends |
| May provide TLS termination, caching, and routing | Focuses on backend selection, health, and availability |
| Can forward to one backend | Commonly uses a pool of backends |

## 10. Banking example: Payment Service

Suppose Payment Service has three instances:

```text
             Mobile Banking App
                      |
                      v
                Load Balancer
                      |
           +----------+----------+
           |          |          |
           v          v          v
       Payment 1  Payment 2  Payment 3
           |          |          |
           +----------+----------+
                      |
                      v
                Payment DB
```

A client submits a payment request. The Load Balancer selects a healthy Payment Service instance. If Payment 2 becomes unhealthy, new requests should be sent to Payment 1 and Payment 3 according to the configured policy.

The Load Balancer does not decide whether the payment is valid, whether the account has sufficient funds, or whether the beneficiary is eligible. Those are business responsibilities of backend services.

## 11. Session persistence / Sticky Sessions

Some applications store user session state locally on a particular server. If subsequent requests reach a different server, the user may appear logged out or lose session context.

**Sticky sessions** (session affinity) attempt to route a client to the same backend for a period.

Possible mechanisms:
- Load-balancer cookie.
- Application session cookie.
- Source IP affinity.

Limitations:
- Can cause uneven load.
- A server failure can disrupt the session.
- IP affinity can be inaccurate when many clients share an IP.
- It can make horizontal scaling less flexible.

For modern distributed systems, prefer stateless application instances and shared session storage where appropriate. Do not rely on sticky sessions to solve data consistency.

## 12. What happens when a server goes down?

1. Health checks detect a failed or unready instance.
2. The Load Balancer marks it unavailable after configured thresholds.
3. New traffic is routed to remaining healthy instances.
4. The failed instance is repaired or replaced.
5. Health checks confirm that it is ready.
6. The Load Balancer adds it back to the eligible pool.

Important considerations:
- In-flight requests may fail when an instance crashes.
- Existing connections may be reset.
- Failover does not guarantee that a request was not processed before the connection failed.
- Retrying a non-idempotent operation, such as a payment, can create duplicate effects unless the application supports idempotency.

## 13. What happens if the Load Balancer itself fails?

The Load Balancer can become a single point of failure if deployed without redundancy.

Common protections:
- Multiple Load Balancer instances or a managed highly available service.
- Deployment across availability zones or failure domains.
- Redundant network paths.
- Health checks and automatic failover.
- Monitoring and alerting.
- Safe configuration changes and rollback.
- Capacity planning for failover traffic.

Test both backend instance failure and Load Balancer failure; they are different failure scenarios.

## 14. Timeouts, retries, draining, and connection handling

### Timeouts
Configure connection and response timeouts so connections do not remain stuck indefinitely. The values should reflect application behavior and downstream service limits.

### Retries
Some load balancers can retry or fail over requests in specific situations. Retrying is safe only when request semantics permit it. A payment POST may have reached the backend even if the response was lost. Use idempotency controls and carefully designed retry policies.

### Connection draining / deregistration delay
When an instance is being removed for deployment or maintenance, the Load Balancer can stop sending it new traffic while allowing existing requests or connections to finish for a configured period.

Test:
- New requests stop reaching the draining instance.
- In-flight requests get a chance to finish.
- The instance is removed after the drain period.
- Long-running requests behave according to the documented policy.

### TLS termination
A Load Balancer may terminate client TLS and forward traffic to backend instances. Depending on the design, traffic from the Load Balancer to the backend may also use TLS. Verify encryption requirements on both legs.

## 15. How to test a Load Balancer as an SDET

### A. Distribution tests

| Scenario | Expected result |
|---|---|
| Several healthy instances | Traffic is distributed according to the configured algorithm |
| Round Robin configured | New selections follow the configured sequence, subject to connection behavior |
| Weighted distribution configured | Higher-weight instances receive a larger share over enough traffic |
| Least connections configured | Selection reflects active connection counts |
| One instance removed | No new traffic is sent to the removed instance |
| Instance added | New instance becomes eligible after passing health checks |

Do not assume each HTTP request is independently balanced. Check whether the product balances TCP connections, HTTP requests, or another unit.

### B. Health-check tests

| Scenario | Expected result |
|---|---|
| Health endpoint returns success | Instance remains eligible |
| Health endpoint returns failure | Instance is marked unhealthy after configured thresholds |
| Health endpoint times out | Instance is treated according to failure policy |
| Instance recovers | It is restored after passing recovery checks |
| Liveness passes but readiness fails | Unready instance does not receive new traffic when readiness is configured |

### C. Failover tests

1. Send traffic to multiple healthy instances.
2. Stop or isolate one backend instance.
3. Verify health detection.
4. Verify new traffic reaches healthy instances.
5. Check error rate and response time during failover.
6. Restore the failed instance.
7. Verify it receives traffic only after becoming healthy.

### D. Performance and load tests

Measure:
- Requests per second / connections per second.
- Throughput.
- P50, P95, and P99 latency.
- Error rate.
- Backend distribution.
- CPU, memory, network, and connection count.
- Queue/thread pool saturation in backend instances.
- Behavior under burst and sustained load.
- Recovery after traffic decreases or an instance returns.

Test uneven workloads too. Equal request counts do not necessarily mean equal CPU or processing load.

### E. Session affinity tests

- Verify a client is routed consistently when affinity is enabled.
- Verify behavior when the selected backend becomes unhealthy.
- Verify session continuity or expected re-authentication.
- Verify that affinity does not create severe traffic imbalance.

### F. Security tests

- Verify TLS configuration and certificate validation.
- Verify only intended ports and protocols are exposed.
- Verify client IP forwarding headers are handled safely.
- Verify untrusted clients cannot spoof trusted forwarding headers.
- Verify backend instances cannot be accessed directly if they are meant to be private.
- Verify sensitive information is not logged.

## 16. Practical SDET checklist

- [ ] Traffic reaches only configured backend instances.
- [ ] Distribution matches the configured algorithm.
- [ ] Health checks correctly identify healthy and unhealthy instances.
- [ ] Unhealthy instances stop receiving new traffic.
- [ ] Recovered instances rejoin only when ready.
- [ ] Failover behavior is verified.
- [ ] In-flight request behavior is understood.
- [ ] Connection draining works during deployments.
- [ ] Sticky-session behavior is verified if enabled.
- [ ] TLS and forwarded headers are secure.
- [ ] Performance is measured at expected and peak load.
- [ ] No instance becomes overloaded due to uneven traffic.
- [ ] Load Balancer redundancy and failover are tested.
- [ ] Retries do not cause duplicate business transactions.

## 17. Observability and metrics

Useful metrics include:
- Incoming requests or connections.
- Active connections.
- Backend requests per instance.
- Healthy and unhealthy host count.
- Backend response time.
- Load Balancer processing latency.
- 4xx and 5xx response rates.
- Connection errors and resets.
- Bytes in/out.
- TLS handshake failures.
- Queue depth or pending connections, where applicable.

For distributed tracing, propagate a trace or correlation ID through the Load Balancer and backend services. Avoid logging credentials, tokens, or sensitive payment data.

## 18. Common Load Balancer products

Examples:
- AWS Elastic Load Balancing: Application Load Balancer, Network Load Balancer, Gateway Load Balancer
- Azure Load Balancer and Azure Application Gateway
- Google Cloud Load Balancing
- HAProxy
- NGINX
- F5 BIG-IP

Products differ in supported layers, protocols, health checks, algorithms, TLS features, and deployment models. Confirm product-specific behavior from its documentation.

## 19. Interview questions and sample answers

### Q1. What is a Load Balancer?
A Load Balancer distributes incoming traffic across multiple backend instances to improve availability, scalability, and resource utilization. It can also stop routing new traffic to unhealthy instances.

### Q2. What is the difference between Layer 4 and Layer 7 Load Balancing?
Layer 4 uses transport-level information such as IP addresses, ports, and TCP/UDP connections. Layer 7 understands application protocols such as HTTP and can route using hostnames, paths, or headers.

### Q3. What is Round Robin?
Round Robin selects backend instances in a repeating sequence. It works well when instances have similar capacity and request costs.

### Q4. What is Least Connections?
It selects an eligible backend with the fewest active connections. It can help when connection durations vary, though connection count is only an approximation of workload.

### Q5. What is a health check?
A health check periodically tests an instance to determine whether it should receive traffic. Readiness checks are especially useful for determining whether an instance can safely handle requests.

### Q6. What happens if one backend server goes down?
The Load Balancer detects the failure based on its health-check policy and stops sending new traffic to that instance. Remaining healthy instances handle new traffic, subject to available capacity.

### Q7. What is session persistence?
Session persistence, or sticky sessions, attempts to send a client to the same backend instance across requests. It can support legacy stateful applications but may cause uneven load and complicate failover.

### Q8. What is connection draining?
Connection draining stops new traffic from being sent to an instance while allowing existing requests or connections to finish during a configured removal period.

### Q9. Can a Load Balancer become a single point of failure?
Yes, if deployed without redundancy. Use a highly available deployment across failure zones, health checks, monitoring, and tested failover.

### Q10. Does a Load Balancer prevent duplicate payments?
No. It distributes traffic. Duplicate prevention belongs in application-level idempotency and transaction design. Retries after ambiguous failures must be handled carefully.

### Q11. What is the difference between a Load Balancer and an API Gateway?
A Load Balancer distributes traffic across backend instances. An API Gateway manages API entry policies such as authentication, authorization, quotas, and API routing. They can be used together.

### Q12. How would you test a Load Balancer?
I would test traffic distribution, algorithm behavior, health checks, failover, recovery, connection draining, session affinity, TLS, performance, and observability. I would also verify that retries and failover do not cause duplicate business operations.

## 20. One-minute interview answer

“A Load Balancer distributes incoming requests or connections across multiple backend instances. It improves availability and scalability by preventing a single instance from becoming a bottleneck. It uses algorithms such as Round Robin, Weighted Round Robin, and Least Connections, and health checks help it stop routing new traffic to unhealthy instances. Layer 4 balancing uses transport-level information, while Layer 7 can route using HTTP paths, hosts, and headers. As an SDET, I test distribution, health checks, failover, recovery, connection draining, session affinity, performance, TLS, and the behavior of in-flight requests. I also verify that retries do not create duplicate business transactions.”

## 21. Quick revision

| Term | Remember |
|---|---|
| Load Balancer | Distributes traffic across backend instances |
| Layer 4 | TCP/UDP, IP and port information |
| Layer 7 | HTTP-aware routing using paths, hosts, headers |
| Round Robin | Repeating sequence |
| Weighted Round Robin | Distribution based on configured weights |
| Least Connections | Fewest active connections |
| IP Hash | Selects backend using client IP hash |
| Health check | Determines backend eligibility |
| Readiness | Can the instance serve traffic now? |
| Liveness | Is the process alive? |
| Active-active | Multiple instances serve traffic |
| Active-passive | Standby takes over after failure |
| Sticky session | Attempts to keep a client on one backend |
| Connection draining | Lets existing work finish before removal |
| Failover | Moves traffic away from failed components |

## 22. Practice scenarios for an SDET 3

1. Round Robin is configured, but one server receives much more traffic. What could explain this if HTTP keep-alive is enabled?
2. All backend instances are healthy, but response time is high. What would you investigate?
3. One instance becomes unhealthy during a payment request. How do you determine whether the payment was processed?
4. A new instance is added but receives no traffic. What configuration and health signals would you inspect?
5. Sticky sessions are enabled and one server is overloaded. What are the risks and alternatives?
6. A deployment removes an instance while long-running requests are active. How would you test connection draining?
7. The Load Balancer retries a timed-out payment request. How would you verify idempotency?
8. The Load Balancer is deployed across two availability zones, and one zone fails. What behavior and metrics would you validate?

---

**Key interview distinction:** A Load Balancer distributes traffic; it does not own business logic or guarantee exactly-once processing. Application-level idempotency, safe retries, and resilient data design are still required.
