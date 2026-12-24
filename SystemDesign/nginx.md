# Nginx 

## 1. What is Nginx?

Nginx (pronounced “Engine-X”) is high-performance software commonly used as:
- A web server for static content.
- A reverse proxy in front of application servers.
- A load balancer across multiple backend instances.
- An HTTPS/TLS termination point.
- A caching layer.
- A request-routing layer.

Nginx receives client traffic and either serves the request itself (for example, a static file) or forwards it to an upstream application.

**Important:** Nginx does not inherently understand banking or payment business logic. It acts according to configured routing, proxying, security, and traffic-management rules.

## 2. Why do companies use Nginx?

Without a reverse proxy, clients may need to connect directly to application instances. This exposes internal topology and makes traffic management harder.

Nginx provides a controlled entry point that can:
1. Hide internal backend addresses.
2. Route requests to the correct service.
3. Distribute requests across instances.
4. Terminate HTTPS.
5. Serve static assets efficiently.
6. Apply connection and request limits.
7. Cache eligible responses.
8. Centralize access logging and some traffic controls.

## 3. Architecture: banking example

Imagine a banking application with three payment-service instances.

```text
                 Mobile App / Web Client
                           |
                     HTTPS :443
                           |
                     +-----------+
                     |   NGINX   |
                     | Reverse   |
                     | Proxy /   |
                     | LB / TLS  |
                     +-----------+
                       /    |    \
                      /     |     \
                 +------+ +------+ +------+
                 | Pay 1| | Pay 2| | Pay 3|
                 | :8081| | :8082| | :8083|
                 +------+ +------+ +------+
                      \     |     /
                       Payment DB / Other
                       dependencies
```

Example request:

```http
POST https://bank.example.com/payments
Content-Type: application/json
Authorization: Bearer <token>

{
  "accountId": "A1001",
  "amount": 1000,
  "currency": "INR"
}
```

Nginx accepts the HTTPS request and forwards it to a configured payment-service instance. The service performs payment validation and business processing. Its response travels back through Nginx to the client.

Nginx does not decide whether the account has sufficient funds unless a separate application or custom integration implements that business rule.

## 4. How Nginx processes a request

1. The client resolves the domain through DNS and connects to the Nginx endpoint.
2. Nginx accepts the connection on a configured listening port, commonly 80 (HTTP) or 443 (HTTPS).
3. Nginx selects a virtual server using the listening address/port and host name.
4. It selects a matching `location` rule based on the request URI.
5. It serves a local file or applies proxy rules.
6. For proxied requests, it selects an upstream server according to the configured policy.
7. The upstream application processes the request.
8. Nginx receives the response and sends it to the client.

## 5. Nginx as a web server

A web server can return static content directly without calling a backend service.

Examples:
- HTML pages
- CSS files
- JavaScript bundles
- Images
- Fonts

Example configuration:

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

If a client requests `/index.html`, Nginx looks for the file under the configured root directory and serves it if available.

## 6. Nginx as a reverse proxy

A reverse proxy receives requests on behalf of backend servers and forwards them.

```nginx
server {
    listen 80;
    server_name bank.example.com;

    location /payments/ {
        proxy_pass http://payment_service;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

upstream payment_service {
    server 10.0.0.11:8080;
    server 10.0.0.12:8080;
}
```

### Important directives

| Directive | Purpose |
|---|---|
| `listen` | Port/address on which Nginx listens |
| `server_name` | Host name handled by the server block |
| `location` | Matches a request URI path |
| `proxy_pass` | Forwards a request to an upstream or URL |
| `upstream` | Defines a group of backend servers |
| `proxy_set_header` | Sets or forwards headers to the backend |
| `proxy_connect_timeout` | Maximum time to establish an upstream connection |
| `proxy_read_timeout` | Maximum wait between reads from the upstream |
| `proxy_send_timeout` | Maximum wait between writes to the upstream |

**Interview point:** `proxy_read_timeout` is not necessarily a total end-to-end request deadline. It generally controls the interval between successive read operations from the upstream.

### Proxy path behaviour

Be careful with trailing slashes in `location` and `proxy_pass`: they can change how the URI is forwarded. Test the exact configured path rather than assuming the backend receives the original URI unchanged.

## 7. Nginx as a load balancer

Nginx can distribute requests across servers defined in an `upstream` group.

```nginx
upstream payment_service {
    server 10.0.0.11:8080;
    server 10.0.0.12:8080;
    server 10.0.0.13:8080;
}

server {
    listen 80;

    location /payments/ {
        proxy_pass http://payment_service;
    }
}
```

### Common load-balancing methods

| Method | How it works | Example use |
|---|---|---|
| Round Robin | Sends requests to servers in rotation; default for many upstream configurations | Similar-capacity stateless instances |
| Weighted Round Robin | Sends more traffic to servers with higher weights | One server has greater capacity |
| Least Connections | Chooses the server with fewer active connections | Requests have different durations |
| IP Hash | Uses client IP to help route a client consistently | Limited session affinity scenarios |
| Generic Hash | Uses a configured key to select a server | Routing by a chosen key |

Example weighted configuration:

```nginx
upstream payment_service {
    server 10.0.0.11:8080 weight=3;
    server 10.0.0.12:8080 weight=1;
}
```

The first server is assigned a larger share of traffic over time; this does not mean every four requests are guaranteed to be distributed in an exact 3:1 pattern under all conditions.

### Sticky sessions

Sticky sessions try to route a client repeatedly to the same backend. Nginx can achieve affinity using methods such as IP hash or additional modules/edition features.

For scalable microservices, prefer stateless services or shared session storage where practical. IP-based affinity can be unreliable when many clients share a NAT address or a client IP changes.

## 8. Health checks and failover

A load balancer should avoid sending traffic to unavailable instances.

Nginx Open Source has passive upstream failure handling through parameters such as `max_fails` and `fail_timeout`. Active health-check features are available in Nginx Plus and may also be implemented through external infrastructure or orchestration platforms.

Example passive failure configuration:

```nginx
upstream payment_service {
    server 10.0.0.11:8080 max_fails=3 fail_timeout=10s;
    server 10.0.0.12:8080 max_fails=3 fail_timeout=10s;
}
```

The exact behaviour depends on the upstream configuration and request outcomes. Do not assume this is equivalent to a dedicated active `/health` probe.

### Liveness vs readiness

- **Liveness:** Is the process alive, or should it be restarted?
- **Readiness:** Is the instance ready to receive production traffic?

A process can be alive but not ready because it cannot connect to a required dependency or has not completed startup.

## 9. Nginx vs related components

| Component | Main responsibility | Difference |
|---|---|---|
| Nginx | Web server, reverse proxy, traffic distribution | Can perform several edge-traffic roles |
| Load balancer | Distributes traffic across targets | A role/function; may be hardware, cloud-managed, or software |
| API Gateway | API policies, authentication, quotas, developer/API management | Usually richer API-specific governance |
| Forward proxy | Acts on behalf of clients to reach servers | Client-side proxy role |
| Reverse proxy | Acts on behalf of servers to receive client requests | Server-side proxy role |
| Service mesh | Service-to-service traffic, identity, telemetry, retries/policies | Usually manages east-west traffic inside a platform |

Nginx can provide some API gateway capabilities, such as routing, TLS, access controls, and rate limiting. It is not automatically a full-featured API management platform.

## 10. Nginx and API Gateway

A typical request path may look like:

```text
Client
  |
  v
Cloud Load Balancer
  |
  v
Nginx (Ingress / Reverse Proxy)
  |
  v
API Gateway
  |
  +------> User Service
  |
  +------> Payment Service
  |
  +------> Beneficiary Service
```

This is only one possible architecture. Some deployments use Nginx as the API gateway or ingress layer directly; others use a separate gateway, and some do not need both a cloud load balancer and Nginx.

## 11. HTTPS and TLS termination

TLS encrypts traffic between a client and an endpoint. Nginx can terminate TLS, decrypt the incoming connection, and proxy the request to an upstream.

Illustrative configuration:

```nginx
server {
    listen 443 ssl;
    server_name bank.example.com;

    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;

    location / {
        proxy_pass http://payment_service;
    }
}
```

If Nginx forwards traffic to the backend over plain HTTP, the Nginx-to-backend network segment is not encrypted. For sensitive environments, configure upstream TLS as required.

SDET checks:
- HTTP redirects to HTTPS when intended.
- Valid, expired, and untrusted certificates.
- Host-name and certificate mismatch.
- Supported TLS versions and cipher policy.
- Secure cookie and security-header behaviour.
- Whether upstream traffic is encrypted where required.

## 12. Rate limiting and connection limiting

Nginx can restrict request rates to protect services from excessive traffic.

Illustrative configuration:

```nginx
http {
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;

    server {
        location /api/ {
            limit_req zone=api_limit burst=10;
            proxy_pass http://payment_service;
        }
    }
}
```

This defines a rate of five requests per second per configured key, with a burst allowance. Exact handling depends on directives such as `burst` and `nodelay`.

Nginx can also limit concurrent connections using `limit_conn`.

**SDET checks:**
- Requests within the allowed rate succeed.
- Excess traffic is delayed or rejected according to configuration.
- Verify the expected response code (commonly 429 when configured to return it).
- Confirm the limiting key: client IP, authenticated identity, or another configured variable.
- Check whether NAT/shared IPs cause unrelated users to share a limit.
- Verify that limits are applied consistently across Nginx instances; local in-memory limits are not automatically a globally coordinated quota.

## 13. Caching

Nginx can cache eligible upstream responses and serve them without contacting the backend on every request.

Potential use cases:
- Static content
- Public product/catalog data
- Non-personalized reference data

Be careful with:
- Payment responses
- Account balances
- Personal information
- Authenticated or user-specific responses

Never assume sensitive responses are safe to cache. Cache behaviour must respect `Cache-Control`, authorization, cookies, cache keys, and explicit configuration.

SDET tests:
1. Make the first request and confirm it reaches the backend.
2. Repeat the request and inspect cache status/headers or backend hit counts.
3. Change the cache key input and verify the correct separate response.
4. Verify cache expiry and revalidation behaviour.
5. Verify that one user's private response is never served to another user.
6. Confirm `no-store` and other intended cache directives are respected by the deployment.

## 14. Timeouts, retries, and failure handling

Common failure situations:

| Situation | Possible symptom |
|---|---|
| Backend is down | 502 or 503, depending on the failure and configuration |
| Upstream connection cannot be established | Often 502 |
| Upstream takes too long to respond | Often 504 |
| Nginx itself is overloaded/unavailable | Connection failure or 5xx, depending on infrastructure |
| Client sends an invalid request | 4xx response |

Status codes are diagnostic clues, not guaranteed mappings for every configuration.

### Retry caution for payment APIs

Retries can create duplicate business operations if a request reached the backend and the response was lost. For non-idempotent payment operations:
- Use an idempotency key.
- Verify the same key cannot create duplicate transactions.
- Retry only under a clearly defined policy.
- Distinguish connection failure before request delivery from timeout after possible processing.
- Reconcile final transaction state through a trusted API or ledger.

Do not blindly retry payment POST requests at the proxy layer.

## 15. Nginx worker architecture

Nginx uses a master process and worker processes in its common process model.

- **Master process:** Reads configuration, manages workers, and handles control signals.
- **Worker processes:** Handle connections and requests.
- **Event-driven, asynchronous model:** Workers can handle many concurrent connections efficiently without requiring one dedicated process per connection.

Useful operational commands (availability depends on installation and permissions):

```bash
nginx -v                 # Show version
nginx -t                 # Test configuration syntax
nginx -s reload          # Reload configuration gracefully
nginx -s quit            # Graceful shutdown
systemctl status nginx   # Check service status on systemd systems
```

Always validate configuration before reloading in production.

## 16. Important logs and observability

Common log types:
- **Access log:** Request method, URI, status, bytes, request time, upstream information (if configured).
- **Error log:** Configuration, connection, upstream, and runtime errors.

Useful metrics:
- Request rate (requests/second)
- 4xx and 5xx rate
- Upstream response time
- Total request time
- Active connections
- Connections accepted/handled
- Upstream failures
- Cache hit/miss ratio
- CPU and memory use

For distributed tracing, propagate trace/correlation IDs through Nginx and backend services. Nginx access logs alone are not a replacement for end-to-end tracing.

## 17. SDET 3: What should you test?

### A. Routing tests

- Correct URL routes to the intended backend.
- Unknown path returns the expected 404 or configured fallback.
- HTTP method is preserved.
- Query parameters are preserved as intended.
- Path rewriting and trailing-slash behaviour are correct.
- Host and forwarded headers are correct.
- Requests for different domains reach the correct virtual server.

### B. Load-balancing tests

- Requests reach multiple eligible backend instances.
- Weighted distribution reflects configured weights over a sufficiently large sample.
- Least-connections behaviour is checked with controlled long-running requests.
- IP hash or other affinity behaves as configured.
- An unavailable instance stops receiving traffic according to the failure policy.
- Recovery after an instance becomes healthy is verified.
- No unexpected request loss or duplicate business operation occurs during failover.

Do not assert perfectly equal counts over a small sample when using probabilistic or connection-based distribution.

### C. Timeout and failure tests

- Stop one backend instance and send requests.
- Make an upstream slow and verify timeout behaviour.
- Return 500 from an upstream and verify proxy behaviour.
- Simulate connection refusal and connection reset.
- Verify 502/503/504 handling against the actual configuration.
- Check whether retries occur and which methods/statuses are retried.
- Verify that a payment operation is not duplicated during timeout/retry scenarios.

### D. Security tests

- HTTPS and certificate validation.
- HTTP-to-HTTPS redirect.
- Header forwarding and spoofed `X-Forwarded-For` handling.
- Sensitive headers are not leaked in responses or logs.
- Request-size limits and oversized payload handling.
- Rate limiting and connection limiting.
- Access restrictions for internal paths.
- Correct handling of malformed requests.

### E. Performance tests

Measure:
- Throughput (RPS)
- p50, p90, p95, p99 latency
- Error rate
- Active connections
- CPU and memory
- Upstream latency vs Nginx processing time

Test both Nginx-only/static-content performance and end-to-end performance with real backend services. Otherwise, it may be unclear whether the bottleneck is Nginx or the application.

### F. Cache tests

- Cache hit and miss.
- Cache expiration.
- Cache invalidation.
- Different query parameters and cache keys.
- Authenticated and user-specific response isolation.
- `Cache-Control: no-store` behaviour.

## 18. Banking / DBT example

Consider a DBT beneficiary onboarding flow:

```text
Airtel Thanks App
       |
       v
     Nginx
       |
       v
 Beneficiary API
       |
       +------> Aadhaar Validation Service
       |
       +------> NPCI Verification Service
       |
       +------> Beneficiary Database
       |
       +------> Kafka Event
```

Nginx may route `/beneficiaries/*` to the beneficiary API and `/payments/*` to the payment API. The application services perform Aadhaar validation, NPCI verification, duplicate checks, beneficiary creation, and event publishing.

SDET focus:
- Correct route to each service.
- Request and response integrity.
- Authentication and forwarded headers.
- Backend failure and timeout behaviour.
- No duplicate beneficiary/payment creation after retries.
- Correlation ID propagation for log investigation.
- Load distribution and service recovery.

## 19. Common Nginx interview questions and answers

### Q1. What is Nginx?
Nginx is a web server that can also act as a reverse proxy, load balancer, TLS termination point, and caching server.

### Q2. What is a reverse proxy?
A reverse proxy receives client requests and forwards them to backend servers, hiding the backend topology from clients.

### Q3. How is Nginx different from a load balancer?
Nginx is software that can perform load balancing. A load balancer is the broader role or component that distributes traffic; it can be software, hardware, or a managed cloud service.

### Q4. What is an upstream in Nginx?
An upstream is a named group of backend servers to which Nginx can proxy requests and across which it can distribute traffic.

### Q5. What is `proxy_pass`?
It is a directive that specifies the upstream or URL to which Nginx forwards a request.

### Q6. What is the difference between 502 and 504?
502 generally indicates Nginx received an invalid response or could not establish a valid upstream interaction. 504 generally indicates an upstream timeout. Inspect logs and configuration to identify the actual cause.

### Q7. Does Nginx support health checks?
Nginx Open Source supports passive upstream failure handling. Active health-check functionality is available in Nginx Plus and can also be supplied by external systems.

### Q8. What is TLS termination?
Nginx handles the incoming TLS connection, decrypts the request, and forwards it to the backend. The backend connection may need separate TLS configuration.

### Q9. What is the difference between Nginx and an API Gateway?
Nginx provides proxying, routing, load balancing, TLS, and some traffic controls. API gateways typically add richer API-specific policies and management features. Nginx can itself be used as an API gateway component.

### Q10. How would you test load balancing?
Send a sufficiently large set of requests, identify which backend handled each request using logs or response instrumentation, and verify the configured distribution policy. Then take an instance down and verify failover and recovery.

### Q11. How would you test a 504?
Make the upstream delay its response beyond the configured read timeout, send a request through Nginx, verify the observed response and logs, and confirm the client and business operation handle the timeout safely.

### Q12. Can Nginx retry a payment POST request?
It can be configured to retry certain upstream failures, but blindly retrying a payment POST is dangerous. Use idempotency keys and carefully define retry conditions to prevent duplicate transactions.

### Q13. What is the difference between a forward proxy and reverse proxy?
A forward proxy represents clients when accessing servers. A reverse proxy represents servers when receiving requests from clients.

### Q14. What is rate limiting?
It restricts how frequently a client or configured key can send requests, protecting backend services from excessive traffic.

### Q15. What is the role of Nginx in Kubernetes?
Nginx can be used as an ingress controller to accept external traffic and route it to Kubernetes services. The exact controller and feature set depend on the chosen implementation.

## 20. One-minute interview answer

“Nginx is a high-performance web server that is also widely used as a reverse proxy and load balancer. It receives client requests, routes them to the appropriate backend service, and can distribute traffic across multiple instances. It also supports capabilities such as TLS termination, caching, rate limiting, and request logging. From an SDET perspective, I would validate routing, load distribution, health and failover behaviour, timeout handling, security headers, rate limits, caching, and end-to-end latency. In a banking system, for example, Nginx could route payment and beneficiary API requests to their respective microservices while keeping backend instances hidden from clients.”

## 21. Quick revision

| Term | Remember |
|---|---|
| Nginx | Web server + reverse proxy + load balancer |
| Reverse proxy | Forwards client requests to backend servers |
| Upstream | Group of backend servers |
| `proxy_pass` | Forwards request to an upstream/URL |
| `location` | Matches request URI |
| TLS termination | Handles HTTPS at Nginx |
| Round Robin | Distributes requests in rotation |
| Least Connections | Chooses server with fewer active connections |
| IP Hash | Uses client IP for affinity |
| 502 | Upstream/proxy interaction failure |
| 503 | Service unavailable |
| 504 | Upstream timeout |
| Access log | Request-level record |
| Error log | Runtime and upstream errors |

## 22. Practice scenarios

1. Nginx is returning 502 for every payment request. What logs and dependencies would you inspect?
2. Only one of three backend instances receives traffic. What configuration and evidence would you check?
3. Payment requests sometimes return 504, but the payment is completed in the database. How would you prevent duplicate payments on retry?
4. Users behind the same corporate NAT are unexpectedly sharing rate limits. What might explain this?
5. One user's cached account response is returned to another user. What cache-key or cache-control issue could cause this, and how would you test for it?
6. Nginx is healthy, but all upstreams are unavailable. What response should the client receive, and how should the application recover?
7. p99 latency rises while Nginx CPU remains low. How would you distinguish network, upstream, and application bottlenecks?

## 23. Suggested hands-on practice

1. Install Nginx locally or run it in a container.
2. Configure a static web page.
3. Create two small backend services on different ports.
4. Configure an upstream group and proxy requests to it.
5. Add a third instance with a different weight.
6. Stop one backend and observe failover behaviour.
7. Configure a timeout and simulate a slow backend.
8. Inspect access and error logs.
9. Add rate limiting and test the threshold.
10. Add TLS using a local development certificate.

**Key SDET 3 takeaway:** Do not stop at knowing that Nginx routes requests. Be able to explain how you would prove that routing, balancing, security, resilience, and performance behave correctly under normal and failure conditions.
