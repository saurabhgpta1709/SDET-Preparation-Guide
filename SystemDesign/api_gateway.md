# API Gateway

## 1. What is an API Gateway?

An **API Gateway** is a single entry point through which clients access backend services in a system.

Instead of allowing a mobile app, web application, or external system to communicate directly with multiple microservices, requests first go through the API Gateway. The gateway routes each request to the correct service and can handle common responsibilities such as authentication, authorization, rate limiting, logging, monitoring, and request/response transformation.

### Banking example

A banking application may have:
- User Service — customer details
- Account Service — account information
- Payment Service — payment transactions
- Beneficiary Service — beneficiary management
- Notification Service — SMS and email notifications

The mobile app calls one public API domain. The gateway routes each request to the appropriate backend service.

## 2. Why do we need an API Gateway?

### Without an API Gateway

```text
                    Mobile App
                  /     |      \\
                 /      |       \\
                v       v        v
          User Service Account  Payment
                        Service  Service
```

Possible problems:
1. The client must know multiple service URLs.
2. Authentication and authorization logic may be duplicated.
3. Each service may implement rate limiting and logging differently.
4. Changes in service addresses can affect client applications.
5. Exposing every microservice publicly increases the attack surface.
6. The client may need many network calls to build one screen.

### With an API Gateway

```text
                 Mobile App / Web App
                         |
                         v
                    API Gateway
                         |
          +--------------+---------------+
          |              |               |
          v              v               v
     User Service  Account Service  Payment Service
          |              |               |
          v              v               v
        User DB       Account DB      Payment DB
```

The client uses a consistent entry point. The gateway handles cross-cutting API concerns and routes requests to backend services.

## 3. How does an API Gateway work?

Example request:

```http
GET https://api.bank.com/accounts/123
Authorization: Bearer <JWT>
```

Request flow:
1. The client sends a request to the API Gateway.
2. The gateway receives it and applies configured checks, such as TLS handling, authentication, request-size limits, and rate limits.
3. It matches the route, such as `/accounts/{id}`.
4. It forwards the request to the Account Service, potentially through an internal load balancer or service discovery.
5. The Account Service processes the request and returns a response.
6. The gateway may apply response policies, logging, or transformation.
7. The gateway returns the response to the client.

```text
Client
  |
  | GET /accounts/123 + JWT
  v
API Gateway
  |
  |-- Validate token / apply policies
  |-- Match route
  |-- Add or forward correlation ID
  |
  v
Account Service
  |
  v
Account Database
  |
  v
Account Service response
  |
  v
API Gateway
  |
  v
Client
```

The gateway does not necessarily execute banking business logic. That normally belongs to the relevant backend service.

## 4. Main responsibilities of an API Gateway

| Responsibility | Explanation | Example |
|---|---|---|
| Request routing | Sends requests to the correct service | `/accounts` → Account Service |
| Authentication | Verifies the caller's identity | JWT or OAuth token validation |
| Authorization | Checks what the caller can do | Customer can access permitted accounts |
| Rate limiting | Restricts request frequency | 100 requests per minute per client |
| Throttling | Controls excess traffic | Slow down or reject excess requests |
| Load balancing | Distributes traffic across instances when supported or integrated | Routes to a healthy instance |
| TLS termination | Handles HTTPS/TLS at the gateway | Client HTTPS connection |
| Logging | Records request metadata and outcomes | Request ID, route, status |
| Monitoring | Tracks latency, traffic, and errors | P95 latency and 5xx rate |
| Request transformation | Modifies headers, paths, or payloads | Adds a correlation ID |
| Response transformation | Adjusts response format or headers | Maps backend response to public contract |
| Response aggregation | Combines results from multiple services | Dashboard API |
| Caching | Reuses eligible responses | Cache public product catalogue |
| IP filtering / WAF integration | Applies network security policies | Block disallowed sources |

Not every gateway product supports every capability natively. Some features may be provided by an integrated load balancer, WAF, identity provider, or service mesh.

## 5. API Gateway vs Load Balancer

| API Gateway | Load Balancer |
|---|---|
| API-aware entry point | Distributes traffic across server instances |
| Can route based on paths, methods, headers, or rules | Commonly distributes traffic using network or application-level rules |
| Can enforce authentication and rate limits | Primarily handles traffic distribution and health checks |
| Can transform requests and responses | Usually does not perform API-specific transformations |
| Can route to different backend services | Usually distributes traffic among instances in a target group |

Example:

```text
Client
  |
API Gateway
  |
Payment Service route
  |
Load Balancer
  |
  +---- Payment Instance 1
  +---- Payment Instance 2
  +---- Payment Instance 3
```

An architecture can use both. Some gateway products also include load-balancing capabilities.

## 6. API Gateway vs Reverse Proxy

A reverse proxy accepts requests on behalf of backend servers and forwards them. An API Gateway is generally a specialized API-facing gateway that may provide reverse-proxy behavior plus API-specific features.

| Reverse Proxy | API Gateway |
|---|---|
| Forwards client traffic to backend servers | Routes and governs API traffic |
| Often handles TLS, routing, caching | May additionally handle API authentication, quotas, API keys, and transformations |
| Can be used for websites and applications | Primarily designed around APIs |
| Can be a building block of a gateway | Often includes reverse-proxy functionality |

A reverse proxy can be configured to perform many gateway functions, so the distinction depends on the product and architecture.

## 7. API Gateway vs Service Discovery

- **API Gateway:** Entry point for client/API traffic; applies policies and routes requests.
- **Service discovery:** Helps services find the current network locations of other service instances.

The gateway may route `/payments` to a Payment Service name. A service registry or platform DNS can resolve that name to healthy instances.

## 8. API Gateway vs Service Mesh

| API Gateway | Service Mesh |
|---|---|
| Commonly manages north-south traffic (client to system) | Commonly manages east-west traffic (service to service) |
| Public or partner-facing API entry point | Internal service communication layer |
| API policies, authentication, quotas, routing | Often provides mTLS, service identity, retries, telemetry, and traffic management |
| Mobile app → Gateway → Account Service | Account Service → Customer Service |

They can coexist. The gateway manages the external API boundary, while a service mesh can manage internal service-to-service communication.

## 9. Banking example: Account and payment APIs

Possible gateway routes:

| Public API | Backend destination |
|---|---|
| `GET /customers/{id}` | User Service |
| `GET /accounts/{id}` | Account Service |
| `GET /accounts/{id}/balance` | Account Service |
| `POST /beneficiaries` | Beneficiary Service |
| `POST /payments` | Payment Service |

Example payment request:

```http
POST /payments
Host: api.bank.com
Authorization: Bearer <JWT>
Content-Type: application/json
X-Correlation-ID: corr-1001

{
  "fromAccount": "ACC-100",
  "toAccount": "ACC-200",
  "amount": 1500,
  "currency": "INR"
}
```

The gateway can validate the token, enforce a request limit, attach or forward a correlation ID, and route the request to Payment Service. Payment Service remains responsible for payment business rules, balance checks, transaction recording, and payment processing.

**Security note:** Gateway authentication does not replace service-level authorization and business validation. Backend services must not blindly trust client-supplied identity or permissions.

## 10. Common API Gateway policies

### Authentication
Verifies who is calling the API.
- Validate JWT signature, issuer, audience, and expiry.
- Validate an API key.
- Integrate with an OAuth 2.0 / OpenID Connect identity provider.

### Authorization
Checks whether the authenticated caller is allowed to perform the action.
- A customer can view their own account.
- A support agent can access only accounts permitted by their role.
- A payment API requires a suitable scope or permission.

### Rate limiting
Restricts how many requests a caller can make over a defined period. Example: 100 requests per minute per API key. Excess traffic may receive `429 Too Many Requests`.

### Throttling
Controls traffic to protect the system when request volume is high. Depending on the implementation, requests may be delayed, queued, or rejected.

### Caching
Can reduce repeated backend calls for data that is safe to cache. Public or slowly changing reference data may be suitable. Personal account balances and sensitive customer data require careful cache-key design and privacy controls; they often should not be cached at a shared gateway.

### Request and response transformation
Examples:
- Add a correlation ID.
- Rewrite `/v1/customer` to an internal route.
- Remove or add selected headers.
- Map an internal response to a stable public API contract.

Transformation should not silently change business meaning or weaken validation.

## 11. Important HTTP status codes at the gateway

| Status | Meaning | Example |
|---|---|---|
| `200 OK` | Request succeeded | Backend returns account details |
| `201 Created` | Resource created | Beneficiary created |
| `202 Accepted` | Work accepted for processing | Asynchronous payment submission |
| `400 Bad Request` | Request is invalid | Malformed JSON |
| `401 Unauthorized` | Authentication missing or invalid | Expired or invalid token |
| `403 Forbidden` | Caller is not allowed | Insufficient permission |
| `404 Not Found` | Route or resource not found | Unknown endpoint |
| `405 Method Not Allowed` | HTTP method unsupported for route | POST on GET-only route |
| `408 Request Timeout` | Request timed out | Request timeout |
| `429 Too Many Requests` | Rate limit exceeded | Client exceeded quota |
| `500 Internal Server Error` | Unexpected server error | Gateway or backend internal failure |
| `502 Bad Gateway` | Invalid response from upstream | Backend connection closed unexpectedly |
| `503 Service Unavailable` | Service temporarily unavailable | No healthy backend instances |
| `504 Gateway Timeout` | Gateway did not receive an upstream response in time | Backend took too long |

The exact status code and response body depend on gateway configuration and the API contract. A `401` or `403` may originate from the gateway or backend service.

## 12. What happens if the API Gateway fails?

Because many clients depend on the gateway, it can become a critical availability component.

Common protections:
- Run multiple gateway instances across failure zones.
- Use health checks and a load balancer.
- Configure autoscaling where appropriate.
- Monitor CPU, memory, connection count, latency, and error rates.
- Use safe configuration rollout and rollback.
- Avoid making the gateway a stateful single point of failure.
- Define clear timeout and overload behavior.
- Secure and test administrative/configuration interfaces.

SDET scenarios:
1. One gateway instance goes down.
2. All gateway instances are unavailable.
3. Gateway cannot reach a backend service.
4. Gateway configuration is invalid.
5. Gateway is overloaded.
6. TLS certificate expires or is misconfigured.
7. Gateway's authentication provider is unavailable.

Expected behavior should be documented: fail safely, avoid exposing internal errors, and recover without losing or duplicating business operations.

## 13. Timeouts, retries, and circuit breakers

### Timeouts
The gateway should not wait indefinitely for a backend. Configure connection and response timeouts based on the API's expected processing time.

### Retries
Retries can help with transient failures, but careless retries can duplicate non-idempotent operations.

For example, retrying a payment POST after a timeout may create duplicate payments if the original request actually succeeded. Use idempotency keys and retry policies that account for the operation's semantics.

### Circuit breaker
A circuit breaker can stop sending requests to a failing dependency for a period, allowing it to recover and preventing cascading failures.

Typical states:
- **Closed:** Requests flow normally.
- **Open:** Requests are rejected or failed fast.
- **Half-open:** A limited number of test requests are allowed to check recovery.

A circuit breaker may be implemented at the gateway, client, service mesh, or another layer; it is not guaranteed to be built into every gateway.

## 14. How to test an API Gateway as an SDET

Test both the gateway's public contract and its interaction with backend services.

### A. Routing tests

| Scenario | Expected result |
|---|---|
| Valid Account API route | Request reaches Account Service |
| Valid Payment API route | Request reaches Payment Service |
| Unknown route | Documented `404` response |
| Unsupported HTTP method | Documented `405` response |
| Path parameter supplied | Correct value reaches backend |
| Query parameter supplied | Correct value reaches backend |
| Trailing slash or case variation | Behavior matches route contract |

Verify that the request reaches the correct backend and that one service's route does not accidentally reach another service.

### B. Authentication and authorization tests

| Scenario | Expected result |
|---|---|
| Valid JWT | Request passes authentication |
| Missing token | `401` or documented response |
| Expired token | Rejected |
| Invalid signature | Rejected |
| Wrong issuer or audience | Rejected |
| Valid token, insufficient scope | `403` or documented response |
| Customer accesses another customer's account | Denied |
| Revoked API key | Rejected according to revocation policy |

Do not test only whether the gateway accepts a token. Verify that identity and authorization are enforced correctly throughout the request path.

### C. Rate limiting tests

Example: limit = 100 requests per minute.

1. Send requests within the allowed limit.
2. Verify allowed requests work.
3. Exceed the limit.
4. Verify excess traffic receives the documented response, often `429`.
5. Verify rate-limit headers if exposed.
6. Verify the quota resets according to policy.
7. Verify whether limits are per user, API key, IP, route, or another configured dimension.

Use controlled load and account for distributed gateway instances and the configured rate-limit algorithm.

### D. Request and response transformation tests

- Verify required headers are added or forwarded.
- Verify correlation IDs are propagated.
- Verify path rewriting works correctly.
- Verify query parameters are preserved.
- Verify payload transformations preserve meaning.
- Verify sensitive headers and internal details are not leaked.
- Verify response schema remains compatible with the public contract.

### E. Timeout and failure tests

- Backend responds within the configured timeout.
- Backend responds after the timeout.
- Backend is unavailable.
- Backend returns `500`.
- Backend returns malformed or unexpected content.
- Gateway cannot resolve the backend service.
- Gateway returns a controlled error without exposing stack traces or secrets.

### F. Performance tests

Measure:
- Gateway throughput (requests per second).
- Gateway-added latency.
- P50, P95, and P99 response times.
- 4xx and 5xx rates.
- CPU and memory utilization.
- Connection count.
- Behavior under bursts and sustained load.
- Recovery after traffic spikes.

Compare end-to-end latency with and without the gateway in a controlled environment to understand gateway overhead.

### G. Security tests

- Confirm HTTPS/TLS requirements.
- Check for sensitive data in logs.
- Verify CORS policy where browser clients are involved.
- Test request-size limits.
- Test malformed headers and payloads.
- Verify internal service addresses are not unnecessarily exposed.
- Verify administrative endpoints are protected.
- Confirm clients cannot bypass the gateway to access services that should be private.

## 15. API Gateway test strategy: practical checklist

- [ ] Route maps to the correct service.
- [ ] Unknown route returns the documented error.
- [ ] HTTP method restrictions work.
- [ ] Path and query parameters are forwarded correctly.
- [ ] Authentication is validated.
- [ ] Authorization and scopes are enforced.
- [ ] Rate limits and throttling work.
- [ ] Request and response transformations are correct.
- [ ] Correlation ID is propagated across services.
- [ ] Timeout behavior is correct.
- [ ] Backend failures are handled safely.
- [ ] Retries do not duplicate non-idempotent operations.
- [ ] Sensitive information is not exposed.
- [ ] Performance overhead is within the target.
- [ ] Gateway instance failure and recovery are tested.
- [ ] Public API contract remains backward compatible.

## 16. Observability: logs, metrics, and tracing

When a request passes through a gateway and several microservices, it is important to trace the same request across the system.

Useful fields and signals:
- Correlation ID or trace ID.
- Route and HTTP method.
- Response status code.
- Gateway latency and upstream latency.
- Backend service name.
- Retry count.
- Rate-limit decision.
- Error category.

Example:

```text
Client
  |
  | X-Correlation-ID: corr-1001
  v
API Gateway
  |
  | corr-1001
  v
Payment Service
  |
  | corr-1001
  v
Account Service
```

The same correlation or trace context should be propagated according to the tracing design. Avoid logging access tokens, passwords, full card numbers, or other sensitive data.

## 17. Common API Gateway products

Examples include:
- Amazon API Gateway
- Azure API Management
- Google Cloud API Gateway
- Kong Gateway
- Apigee
- NGINX
- Spring Cloud Gateway

These products differ in deployment model, policy features, integrations, and operational responsibilities. Do not assume every feature described here is available in every product or edition.

## 18. Common interview questions and answers

### Q1. What is an API Gateway?
An API Gateway is a single entry point for client requests in a microservices architecture. It routes requests to backend services and can handle cross-cutting concerns such as authentication, rate limiting, logging, and request transformation.

### Q2. Why do we need an API Gateway in microservices?
Without a gateway, clients may need to manage multiple service endpoints and duplicated cross-cutting logic. A gateway centralizes API entry policies and hides internal service topology from clients.

### Q3. What happens when a request reaches an API Gateway?
The gateway applies configured policies, matches the route, forwards the request to the appropriate backend, receives the backend response, and returns it to the client. The exact processing order depends on the product and configuration.

### Q4. What is the difference between an API Gateway and a Load Balancer?
A load balancer distributes traffic across instances. An API Gateway is API-aware and can additionally route by API path or method, enforce authentication, apply quotas, and transform requests or responses. Some products combine these capabilities.

### Q5. What happens if the backend service is down?
The gateway may return a controlled `502`, `503`, or another documented error, depending on the failure and configuration. I would test health handling, timeout behavior, observability, and recovery.

### Q6. What is rate limiting?
Rate limiting restricts how many requests a caller can make in a given time window. It protects backend services from excessive traffic and helps enforce usage quotas.

### Q7. What is the difference between `401` and `403`?
`401` means the caller is not successfully authenticated. `403` means the caller is authenticated but is not permitted to perform the requested action.

### Q8. How do you test an API Gateway?
I test routing, authentication, authorization, rate limiting, transformations, timeout behavior, backend failures, security, performance, and trace propagation. I also verify that the public API contract remains stable.

### Q9. Can an API Gateway become a single point of failure?
Yes, if deployed as a single instance without redundancy. Production deployments generally use multiple instances, health checks, resilient infrastructure, and safe configuration rollout.

### Q10. Does an API Gateway contain business logic?
It should generally handle cross-cutting API concerns rather than own core business workflows. Business rules such as payment eligibility, balance validation, or beneficiary creation belong in the appropriate domain service.

### Q11. What is response aggregation?
The gateway or a dedicated backend-for-frontend layer can call multiple services and combine their responses into one client-facing response. This reduces client round trips but introduces dependency and latency considerations.

### Q12. Should every microservice be exposed publicly through the gateway?
Usually no. Only required public APIs should be exposed. Internal services should remain on private networks and use appropriate service-to-service security.

## 19. One-minute interview answer

“An API Gateway is a single entry point for clients in a microservices architecture. Instead of a mobile application calling User, Account, Payment, and Beneficiary services separately, it calls the gateway, which routes each request to the correct service. The gateway can also handle authentication, authorization, rate limiting, TLS termination, logging, monitoring, and request transformation. As an SDET, I test correct routing, token validation, access control, rate limits, error handling, timeouts, backend failures, performance overhead, and correlation-ID propagation. I also verify that business logic remains in backend services and that gateway failures do not expose sensitive information or cause duplicate transactions.”

## 20. Quick revision

| Term | Remember |
|---|---|
| API Gateway | Single entry point for API clients |
| Routing | Sends a request to the correct backend |
| Authentication | Verifies who the caller is |
| Authorization | Verifies what the caller can do |
| Rate limiting | Limits request count over time |
| Throttling | Controls excess traffic |
| Load balancer | Distributes traffic across instances |
| Reverse proxy | Forwards requests to backend servers |
| TLS termination | Handles the client TLS connection |
| Response aggregation | Combines results from multiple services |
| Correlation ID | Helps trace a request across services |
| `429` | Too many requests |
| `502` | Invalid response from upstream |
| `503` | Service unavailable |
| `504` | Gateway timed out waiting for upstream |

## 21. Practice scenarios for an SDET 3

1. A valid JWT is accepted, but the customer requests another customer's account. What should happen, and which layer should enforce it?
2. The Payment Service is healthy, but the gateway returns `504`. What metrics and logs would you inspect?
3. A client sends 150 requests in a minute against a limit of 100. How would you test the configured rate limit?
4. The gateway retries a payment POST after a timeout. How would you check for duplicate transactions?
5. One gateway instance crashes during a load test. What should happen to in-flight and new requests?
6. The gateway adds a correlation ID, but it is missing in the Account Service logs. How would you investigate propagation?
7. A new gateway route accidentally sends `/beneficiaries` requests to Payment Service. Which automated tests would catch this?
8. The gateway logs full authorization headers. What is the security risk and how would you validate the fix?

---

**Key interview distinction:** An API Gateway is not simply a URL router. It is an API entry and policy enforcement layer. Keep routing and cross-cutting concerns at the gateway, while core domain and business rules remain in backend services.
