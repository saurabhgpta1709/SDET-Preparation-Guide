# External NGINX vs Internal NGINX 

## 1. The short interview answer

**External NGINX** sits at the edge of an application environment. It receives requests from clients outside the internal application network, applies edge-level controls such as TLS termination, routing, request-size limits and rate limiting, and forwards valid requests into the application infrastructure.

**Internal NGINX** sits inside the private application network. It routes traffic between internal components or services, and may provide service-level load balancing, reverse proxying, TLS/mTLS handling, and connection management.

They are not separate NGINX products. “External” and “internal” describe the role and network placement of an NGINX instance. Both can run the same NGINX software with different configuration, network access, and security policies.

A useful distinction:

- External NGINX: **north–south traffic** — traffic entering or leaving the application environment.
- Internal NGINX: **east–west traffic** — traffic moving between services inside the environment.

## 2. What is NGINX?

NGINX (pronounced “Engine-X”) is commonly used as a web server, reverse proxy, and load balancer.

Typical capabilities include:

- Reverse proxying HTTP/HTTPS requests.
- Distributing requests across upstream servers.
- TLS termination and, where configured, TLS between proxy and upstream.
- Routing based on hostnames, paths, and other request attributes.
- Rate limiting and connection limiting.
- Request and response header manipulation.
- Static content delivery and caching.
- Access logging and error logging.

A **reverse proxy** receives a request on behalf of a backend server and forwards it to that server. The client communicates with the proxy rather than directly with the backend.

A **load balancer** distributes requests or connections across multiple backend instances. NGINX can perform both roles in the same deployment.

## 3. External NGINX

### 3.1 Where it sits

External NGINX is commonly deployed at the boundary between clients and the private application environment. It may be behind a cloud load balancer, firewall, CDN, or DDoS protection service.

Typical clients include:

- Web browsers.
- Android and iOS applications.
- Partner systems and third-party integrations.
- Public APIs and external consumers.

### 3.2 Responsibilities

1. **Entry-point routing:** Routes a request to the correct application gateway, ingress, or backend pool based on hostname or path.
2. **TLS termination:** Accepts HTTPS from clients and decrypts traffic at the proxy when configured to terminate TLS.
3. **Load balancing:** Distributes requests across multiple gateway or application instances.
4. **Rate limiting:** Limits request rates to reduce abuse and protect downstream systems.
5. **Request filtering:** Can reject malformed requests, disallowed methods, oversized bodies, or unwanted paths according to configured rules.
6. **Header handling:** Sets or forwards headers such as `Host`, `X-Forwarded-For`, and `X-Forwarded-Proto`.
7. **Logging:** Records request metadata, response status, latency, and upstream information when the log format is configured to include them.

### 3.3 Example

A customer opens a banking app and requests an account balance:

```text
Mobile App
    |
    | HTTPS request
    v
External NGINX
    |
    | Route to application entry point
    v
API Gateway
    |
    v
Account Service
    |
    v
Database
```

The mobile app does not need to know the private address of the Account Service. It calls the public application endpoint. External NGINX forwards the request into the application environment.

### 3.4 Example request

```http
GET /api/accounts/12345/balance HTTP/1.1
Host: api.bank.example
Authorization: Bearer <token>
```

External NGINX may select an upstream based on the host and path, then proxy the request to an API gateway or ingress service.

Important: NGINX does not automatically validate a JWT just because it is acting as a reverse proxy. Authentication must be implemented through an appropriate module, auth service, API gateway, or application component.

## 4. Internal NGINX

### 4.1 Where it sits

Internal NGINX runs within the private application environment. It may sit between an API gateway and a set of services, between application tiers, or in front of a group of internal service instances.

It is generally not directly reachable from the public internet. Network policies, firewalls, private subnets, or Kubernetes network controls should restrict who can connect to it.

### 4.2 Responsibilities

1. **Internal service routing:** Routes requests to the correct internal service or application component.
2. **Service-level load balancing:** Distributes traffic across multiple instances of an internal service.
3. **Reverse proxying:** Provides a stable internal endpoint while backend instances change.
4. **Connection management:** Controls upstream connection behavior, timeouts, and keep-alive settings.
5. **Internal TLS:** Can encrypt traffic between internal components. Mutual TLS requires suitable TLS configuration and certificate handling.
6. **Internal access control:** Can restrict access by source network, address, or configured authentication mechanisms.
7. **Observability:** Can log upstream address, response status, timing, and failures to help investigate service communication.

### 4.3 Example

The Payment Service needs to call the Account Service to verify account details:

```text
Payment Service
    |
    | Internal HTTP/HTTPS request
    v
Internal NGINX
    |
    | Load balance / route
    +----------------------+
    |                      |
    v                      v
Account Service 1    Account Service 2
    |                      |
    +----------+-----------+
               |
               v
           Database
```

The Payment Service calls a stable internal endpoint. Internal NGINX selects an available Account Service instance according to its upstream configuration.

Internal NGINX is not necessarily present in every microservice architecture. Service discovery, Kubernetes Services, a service mesh, an API gateway, or direct client-side load balancing may perform similar functions.

## 5. External vs Internal NGINX — comparison

| Area | External NGINX | Internal NGINX |
|---|---|---|
| Main position | Application/network edge | Inside private application network |
| Traffic type | Primarily north–south | Primarily east–west |
| Main callers | Browsers, mobile apps, partners | Backend services and internal components |
| Main purpose | Secure and route incoming traffic | Route and balance internal traffic |
| Exposure | Public-facing or reachable from edge network | Normally private/restricted |
| TLS | Often terminates client HTTPS | May use internal TLS or mTLS |
| Load balancing | Across gateways or application entry points | Across internal service instances |
| Security focus | Internet-facing attack surface | Lateral movement and service-to-service access |
| Rate limiting | Often protects public endpoints | May protect internal services from excessive callers |
| Logging | Client-facing request and edge behavior | Service-to-service and upstream behavior |
| Failure impact | May affect many or all external users | May affect a particular internal route or service path |

The exact responsibilities depend on the architecture. For example, TLS termination can happen at a CDN or cloud load balancer before traffic reaches External NGINX.

## 6. Complete request flow: external to internal

Consider a banking application with an Account Service and Payment Service.

```text
                 EXTERNAL CLIENT
                (Mobile / Browser)
                       |
                       | 1. HTTPS request
                       v
              +-------------------+
              |   External NGINX  |
              | Edge routing      |
              | TLS / rate limits |
              +-------------------+
                       |
                       | 2. Forward request
                       v
              +-------------------+
              |    API Gateway    |
              | Auth / API routing|
              +-------------------+
                       |
                       | 3. Route to service
                       v
              +-------------------+
              |   Payment Service |
              +-------------------+
                       |
                       | 4. Internal API call
                       v
              +-------------------+
              |   Internal NGINX  |
              | Service routing   |
              | Internal balancing|
              +-------------------+
                    /       \
                   v         v
              Account 1  Account 2
                   \         /
                    \       /
                     v     v
                     Database
```

### Step-by-step explanation

1. The mobile application sends an HTTPS request to the public API hostname.
2. External NGINX receives the request and applies configured edge policies.
3. External NGINX forwards the request to the API Gateway or another application entry point.
4. The API Gateway performs its configured responsibilities, such as authentication, authorization, throttling, and API routing.
5. The Payment Service processes the request.
6. Payment Service calls an internal endpoint to obtain account information.
7. Internal NGINX receives the internal request and selects an Account Service instance.
8. The Account Service reads the required information and returns a response.
9. The response travels back through the internal proxy and calling service, then through the API Gateway and External NGINX to the client.

This is an illustrative architecture. A real system may omit either NGINX layer, place components in a different order, or use other infrastructure for some responsibilities.

## 7. Reverse proxy vs load balancer

These terms are related but not identical.

### Reverse proxy

A reverse proxy receives a client request and forwards it to a backend server. It hides backend topology and can centralize routing, TLS, and logging.

### Load balancer

A load balancer distributes incoming traffic across multiple backend instances to improve availability and capacity.

### How NGINX does both

NGINX can define an upstream group and proxy requests to it:

```nginx
upstream account_service {
    server 10.0.1.10:8080;
    server 10.0.1.11:8080;
}

server {
    listen 8080;

    location /accounts/ {
        proxy_pass http://account_service;
    }
}
```

Here, NGINX acts as a reverse proxy and distributes requests to the configured upstream group.

## 8. NGINX load-balancing algorithms

Common NGINX upstream methods include:

### 8.1 Round robin

Requests are distributed across upstream servers in turn. This is the default behavior when no other method is specified.

Example:

```text
Request 1 -> Server A
Request 2 -> Server B
Request 3 -> Server C
Request 4 -> Server A
```

### 8.2 Least connections

Routes a new request to the upstream server with the fewest active connections.

```nginx
upstream account_service {
    least_conn;
    server 10.0.1.10:8080;
    server 10.0.1.11:8080;
}
```

This can help when requests have different processing durations, although connection count is not always the same as actual CPU or workload.

### 8.3 IP hash

Uses the client IP address to choose an upstream server. This can provide a form of affinity, but it is not a guarantee of application session persistence in every network topology.

```nginx
upstream account_service {
    ip_hash;
    server 10.0.1.10:8080;
    server 10.0.1.11:8080;
}
```

Be aware that NAT, proxies, changing client IPs, and uneven client distribution can affect this behavior.

### Interview point

Do not say that round robin always sends exactly the same amount of work to each server. It distributes selections, but differences in request duration, server capacity, weights, and failures can produce uneven load.

## 9. Important NGINX configuration concepts

### 9.1 `upstream`

Defines a group of backend servers.

```nginx
upstream payment_service {
    server 10.0.2.10:8080;
    server 10.0.2.11:8080;
}
```

### 9.2 `server`

Defines a virtual server that listens on an address/port and processes matching requests.

```nginx
server {
    listen 80;
    server_name api.example.com;
}
```

### 9.3 `location`

Defines how requests matching a URI pattern are handled.

```nginx
location /payments/ {
    proxy_pass http://payment_service;
}
```

### 9.4 `proxy_pass`

Forwards a request to an upstream or specified server.

The interaction between `location` and the URI in `proxy_pass` can change the URI sent upstream. Test the exact configuration rather than assuming paths are always preserved.

### 9.5 Forwarded headers

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

These headers help an upstream understand the original host, client address chain, and original scheme. They must be configured and trusted carefully: an application should not blindly trust client-supplied forwarding headers from arbitrary sources.

### 9.6 Timeouts

```nginx
proxy_connect_timeout 5s;
proxy_send_timeout 30s;
proxy_read_timeout 30s;
```

These settings affect different stages of proxy communication. A timeout is not the same thing as an application-level request deadline, and the effective end-to-end timeout depends on all components in the request path.

### 9.7 Request-size limit

```nginx
client_max_body_size 10m;
```

This limits the allowed request body size for the applicable context. A request exceeding the limit commonly receives HTTP 413.

## 10. Security differences

### External NGINX security

Test and review:

- HTTPS enforcement and certificate validity.
- TLS protocol and cipher configuration.
- Request-size limits.
- Rate limiting and connection limiting.
- Host and path routing restrictions.
- Rejection of unexpected methods, if configured.
- Safe handling of forwarding headers.
- Exposure of internal IPs, server headers, or stack traces.
- Access to administrative and internal-only paths.
- Protection against direct access to backend services.

### Internal NGINX security

Test and review:

- Only authorized services can reach internal listeners.
- Internal endpoints are not accidentally exposed publicly.
- TLS or mTLS is used where required by the security design.
- Service identity and authorization are enforced at the appropriate layer.
- Network policies prevent unnecessary lateral access.
- Secrets and private keys are protected.
- Forwarded client identity is trustworthy.
- Logs do not expose tokens, passwords, or sensitive customer data.

Important: being on a private network does not automatically make a request trusted. Internal traffic still needs appropriate authentication, authorization, and network controls.

## 11. Health checks and failure handling

A load balancer must avoid sending traffic to unhealthy instances where its configured health/failure mechanisms support that behavior.

### Passive failure handling

NGINX Open Source can use passive upstream failure parameters such as `max_fails` and `fail_timeout` in applicable upstream configurations.

Example:

```nginx
upstream account_service {
    server 10.0.1.10:8080 max_fails=3 fail_timeout=10s;
    server 10.0.1.11:8080 max_fails=3 fail_timeout=10s;
}
```

These parameters are not a full application-aware health-check system. Behavior depends on the upstream configuration and failure conditions.

### Active health checks

Active health checks periodically probe upstream servers. They are available in NGINX Plus and may also be implemented through other infrastructure, such as Kubernetes probes or an external health-check system.

Do not claim that every NGINX Open Source deployment automatically performs active HTTP health checks.

### Failure scenarios

| Failure | Possible observation | What to validate |
|---|---|---|
| One upstream instance stops | Requests may be retried or fail, depending on configuration | Whether traffic avoids the failed instance |
| All upstream instances stop | 502/504 or another configured error response | Error behavior, alerting, recovery |
| Backend is slow | Increased latency; possible timeout | Timeout behavior and error mapping |
| NGINX process stops | Connection failures or edge load-balancer failover | Redundancy and recovery |
| DNS/upstream discovery is stale | Requests may target old addresses | DNS refresh and service discovery behavior |
| Network partition | Connect/read timeouts | Retry safety and recovery |

### Common HTTP status codes

- **502 Bad Gateway:** Proxy received an invalid response or could not successfully communicate with an upstream in a way mapped to 502.
- **503 Service Unavailable:** Service is unavailable; may be returned by NGINX or an upstream according to configuration.
- **504 Gateway Timeout:** Proxy did not receive a timely response from an upstream.

A 502, 503, or 504 does not by itself prove which component failed. Correlate proxy logs, upstream logs, traces, and metrics.

## 12. SDET 3: What should you test?

An SDET 3 should test the behavior of the complete request path, not just whether an NGINX process is running.

### 12.1 External NGINX test scenarios

| Test | Action | Expected result |
|---|---|---|
| Valid HTTPS request | Call a valid public API | Request reaches the correct backend |
| HTTP request | Call endpoint over HTTP | Redirect or rejection, as designed |
| Invalid hostname | Send unknown Host header | Default/rejection behavior, not unintended routing |
| Invalid path | Call an unmapped path | Expected 404/route response |
| Unsupported method | Send an unsupported HTTP method | Expected rejection if configured |
| Large request body | Send body above configured limit | 413 or documented behavior |
| Rate limit | Send requests above configured threshold | Requests are throttled according to policy |
| Backend unavailable | Stop or isolate an upstream | Controlled failure response |
| Slow backend | Delay upstream response | Timeout behavior matches configuration |
| Forwarded IP | Send request through trusted proxy chain | Correct client IP handling |
| TLS certificate | Test valid, expired, and hostname-mismatch cases | Correct TLS validation behavior |

### 12.2 Internal NGINX test scenarios

| Test | Action | Expected result |
|---|---|---|
| Service routing | Payment Service calls Account endpoint | Request reaches Account Service |
| Load balancing | Send multiple requests | Distribution follows configured policy |
| One instance down | Stop Account Service instance 1 | Healthy instance continues receiving traffic as configured |
| All instances down | Stop all Account instances | Controlled error; no indefinite hang |
| Slow service | Add latency to Account Service | Timeout and error propagation are correct |
| Unauthorized caller | Call from an unapproved workload | Access is denied by the relevant control |
| Internal TLS | Connect with invalid certificate | Connection is rejected when certificate validation is required |
| Path rewrite | Call endpoint with a path prefix | Backend receives the expected URI |
| Header propagation | Inspect upstream request | Required headers are correct and spoofing is controlled |
| Recovery | Restore failed instance | Traffic resumes according to recovery behavior |

### 12.3 End-to-end scenarios

1. A customer requests an account balance and receives the correct response.
2. External NGINX routes to the correct API entry point.
3. The API Gateway forwards to the correct business service.
4. The business service calls another service through the internal route.
5. The internal proxy selects a healthy instance.
6. The response returns to the customer without corruption.
7. Correlation IDs are available across logs and traces.
8. A failure in one service produces the expected error without exposing internal details.
9. Retries do not create duplicate payments or other duplicate side effects.
10. Recovery restores normal request handling.

For a payment workflow, specifically validate idempotency and duplicate transaction prevention. A proxy retry can be dangerous if the upstream performed the operation but the response was lost.

## 13. How to test load balancing

Suppose there are three Account Service instances:

```text
                 Internal NGINX
                       |
            +----------+----------+
            |          |          |
            v          v          v
        Account 1  Account 2  Account 3
```

### Testing approach

1. Configure each test instance to return a distinguishable instance identifier.
2. Send a controlled set of requests through the NGINX endpoint.
3. Record which instance handled each request.
4. Compare observed distribution with the configured algorithm and weights.
5. Repeat with one instance stopped.
6. Compare error rate, latency, and distribution before and after failure.
7. Restore the instance and verify recovery.

Do not assert exact equal distribution for a small sample unless the configuration and algorithm guarantee it. Use a sufficiently large sample and account for connection reuse, keep-alive, weights, affinity, and request duration.

## 14. Observability: logs, metrics, and tracing

### NGINX logs

Useful access-log fields include:

- Request method and URI.
- Response status.
- Request processing time.
- Upstream address.
- Upstream response time.
- Upstream status.
- Request ID or correlation ID, where configured.

Example custom log format:

```nginx
log_format upstream_timing
    '$remote_addr "$request" status=$status '
    'request_time=$request_time '
    'upstream_addr=$upstream_addr '
    'upstream_status=$upstream_status '
    'upstream_response_time=$upstream_response_time';
```

### Metrics to monitor

- Requests per second.
- 2xx, 4xx, and 5xx response rates.
- P95 and P99 latency.
- Active connections.
- Upstream response time.
- Connection errors and timeouts.
- CPU and memory usage.
- Traffic distribution across instances.

### Distributed tracing

A trace should help connect the request across:

```text
Client -> External NGINX -> API Gateway -> Payment Service
       -> Internal NGINX -> Account Service -> Database
```

NGINX does not automatically create a complete distributed trace across all services. Instrumentation and propagation of trace context must be configured across the components.

## 15. Performance testing

For SDET 3, understand how NGINX affects end-to-end performance.

### Load testing

Gradually increase traffic and measure:

- Throughput (requests per second).
- P50, P95, and P99 latency.
- Error rate.
- Active connections.
- CPU and memory.
- Upstream latency and saturation.

### Stress testing

Increase traffic beyond expected capacity to identify:

- Maximum sustainable throughput.
- Point at which latency increases sharply.
- Connection exhaustion.
- Queueing or backlog in downstream services.
- Error behavior under overload.

### Spike testing

Suddenly increase request volume and observe:

- How quickly NGINX accepts and forwards traffic.
- Whether downstream services become overloaded.
- Whether rate limits work.
- How quickly the system recovers.

### Bottleneck diagnosis

If NGINX CPU is low but response latency is high, investigate upstream services, databases, network delays, and connection waits. If NGINX itself is saturated, inspect connection limits, worker configuration, CPU, file descriptors, and traffic patterns.

## 16. Practical troubleshooting scenarios

### Scenario 1: API returns 502

Possible causes:

- Backend process is down.
- NGINX cannot connect to the upstream.
- Upstream closed the connection unexpectedly.
- Incorrect upstream address or port.
- Network policy or firewall blocks traffic.

SDET investigation:

1. Capture the request ID and timestamp.
2. Check External NGINX or Internal NGINX access/error logs.
3. Inspect the upstream address and upstream status.
4. Check whether the backend is healthy and reachable.
5. Correlate with service logs and infrastructure metrics.
6. Verify whether the failure is reproducible and whether recovery works.

### Scenario 2: API returns 504

Possible causes:

- Backend processing is too slow.
- Network latency or packet loss.
- Upstream is blocked waiting for a dependency.
- Proxy timeout is shorter than the legitimate operation duration.

SDET investigation:

1. Compare total request time with upstream response time.
2. Inspect service traces to identify the slow dependency.
3. Check configured connect, send, and read timeouts.
4. Determine whether the timeout is expected or a performance regression.
5. Verify retry behavior and ensure retries are safe.

### Scenario 3: Requests reach only one backend

Possible causes:

- Only one backend is configured or healthy.
- Sticky behavior such as IP hash affects distribution.
- A long-lived connection or keep-alive behavior affects observations.
- DNS or service discovery returns only one address.
- Traffic volume is too small to assess distribution.

SDET investigation:

1. Verify the upstream configuration.
2. Confirm all instances are healthy and reachable.
3. Identify the selected load-balancing method.
4. Generate a sufficiently large set of requests.
5. Inspect upstream-address logs rather than relying only on client responses.

### Scenario 4: Public API works but internal service call fails

Possible causes:

- Internal NGINX route is incorrect.
- Service DNS or upstream address is stale.
- Network policy blocks the caller.
- Internal TLS certificate validation fails.
- Backend service is unhealthy.

SDET investigation:

1. Identify the failing hop from logs or traces.
2. Test connectivity from the actual calling workload.
3. Validate hostname, port, path, and TLS settings.
4. Check internal proxy logs and backend health.
5. Verify the behavior after recovery.

## 17. SDET 3 interview questions and answers

### Q1. What is the difference between External and Internal NGINX?

External NGINX handles incoming traffic from clients outside the application network and routes it into the system. Internal NGINX routes traffic between internal services and may load balance requests across service instances.

### Q2. Why do we need both?

They can separate edge responsibilities from internal service routing. This allows different network exposure, security policies, routing rules, and scaling decisions. However, not every architecture needs both.

### Q3. What is north–south traffic?

Traffic entering or leaving the application environment, such as a mobile application calling a public API.

### Q4. What is east–west traffic?

Traffic between components inside the application environment, such as Payment Service calling Account Service.

### Q5. Is NGINX an API Gateway?

NGINX can provide reverse proxying and some gateway-like capabilities. A full API Gateway may additionally provide integrated authentication, authorization, API keys, quotas, developer management, analytics, and API lifecycle features. The actual capabilities depend on the product and configuration.

### Q6. What happens if External NGINX goes down?

If it is a single point of failure, incoming traffic may become unavailable. Production systems commonly use multiple instances or a managed edge/load-balancing layer with health checks and failover.

### Q7. What happens if Internal NGINX goes down?

Services relying on that internal route may fail to communicate. High availability, multiple proxy instances, service discovery, and appropriate failover can reduce the impact.

### Q8. How do you validate load balancing?

Send a controlled volume of requests, identify the backend instance handling each request, and compare distribution with the configured algorithm. Repeat with an instance unavailable and validate failover.

### Q9. How do you test NGINX failover?

Stop or isolate one upstream instance, send traffic through the proxy, and verify that healthy instances continue serving requests according to the configuration. Then restore the failed instance and verify recovery.

### Q10. What is the difference between 502 and 504?

502 generally indicates that the proxy could not obtain a valid response from the upstream. 504 indicates that the proxy timed out waiting for an upstream response. Logs and traces are needed to identify the actual root cause.

### Q11. Does NGINX provide service discovery?

NGINX can use configured upstream addresses and, depending on edition and configuration, DNS-based resolution. It is not automatically a complete service-discovery platform. Kubernetes Services, DNS, or dedicated discovery systems may provide service discovery.

### Q12. Does NGINX retry failed requests?

NGINX supports configurable upstream retry behavior. The exact conditions depend on directives such as `proxy_next_upstream`, request method, and whether a request has already been sent. Retries must be designed carefully for non-idempotent operations such as payments.

### Q13. How would you test rate limiting?

Send requests at a controlled rate below and above the configured threshold. Validate allowed requests, throttled responses, recovery after the limiting window, and behavior across client identities and proxy chains.

### Q14. How do you debug high latency?

Break down total latency into proxy processing and upstream response time, then correlate timestamps and trace spans across the gateway and services. Check CPU, memory, connections, network, and downstream dependencies.

### Q15. How do you ensure internal NGINX is not publicly accessible?

Validate network boundaries and firewall/security-group or Kubernetes network policies. Attempt access from an external test location and confirm that the internal listener cannot be reached. Also verify that no public route or DNS entry exposes it unintentionally.

## 18. Real-world banking example

Consider a customer initiating a fund transfer.

```text
Mobile App
    |
    v
External NGINX
    |
    v
API Gateway
    |
    v
Payment Service
    |
    v
Internal NGINX
    |
    +-------------------+
    |                   |
    v                   v
Account Service     Risk Service
    |                   |
    +---------+---------+
              |
              v
        Payment Processing
              |
              v
           Database
```

### What should an SDET validate?

1. External NGINX routes the transfer API request correctly.
2. TLS and configured edge security controls work.
3. API Gateway authentication and authorization behave correctly.
4. Payment Service receives the correct request.
5. Internal NGINX routes service calls to the intended services.
6. Account and Risk services return correct responses.
7. Failure in one dependency produces controlled behavior.
8. A retry does not create a duplicate transfer.
9. Correlation IDs allow the request to be traced across services.
10. Latency and error rates remain within service-level objectives under load.

## 19. Strong interview explanation (60–90 seconds)

“In a microservices architecture, we can use NGINX at two different layers.

External NGINX sits at the edge and handles north–south traffic coming from web, mobile, or third-party clients. It can terminate TLS, apply rate limits, route requests, and distribute traffic to API gateways or application entry points.

Internal NGINX sits inside the private network and handles east–west traffic between backend services. For example, when Payment Service needs account information, it can call an internal NGINX endpoint, which routes the request to one of the available Account Service instances.

From an SDET perspective, I validate routing, load-balancing behavior, TLS, header propagation, access restrictions, timeouts, failover, and performance. I also correlate NGINX logs with service logs and distributed traces to identify which hop is responsible for a failure.”

## 20. SDET 3 revision checklist

Before the interview, make sure you can explain and test:

- [ ] External vs Internal NGINX.
- [ ] North–south vs east–west traffic.
- [ ] Reverse proxy vs load balancer.
- [ ] NGINX upstream, server, location, and proxy_pass.
- [ ] Round robin, least connections, and IP hash.
- [ ] TLS termination vs TLS pass-through.
- [ ] Forwarded headers and trusted proxy chains.
- [ ] Rate limiting and request-size limits.
- [ ] Connect, send, and read timeouts.
- [ ] 502 vs 503 vs 504.
- [ ] Passive failure handling vs active health checks.
- [ ] High availability and single points of failure.
- [ ] Load, stress, and spike testing.
- [ ] Logs, metrics, correlation IDs, and distributed tracing.
- [ ] Retry behavior and idempotency for payment APIs.

## 21. Final takeaway

| External NGINX | Internal NGINX |
|---|---|
| Entry point into the application environment | Routing layer inside the application environment |
| Primarily north–south traffic | Primarily east–west traffic |
| Protects and routes incoming client traffic | Routes and balances internal service traffic |
| Focus on edge security, TLS, and public routing | Focus on service communication, access, and reliability |

**Interview tip:** Do not explain NGINX only as a load balancer. At SDET 3 level, explain where it sits, how a request flows through it, what happens when an upstream fails, how you investigate 502/504 errors, and how you prove routing and failover behavior through tests.
