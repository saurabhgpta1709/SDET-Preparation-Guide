# Service-to-Service Communication 

## 1. What is Service-to-Service Communication?

Service-to-Service Communication is the process through which backend services communicate to exchange data, request operations, publish events, and coordinate business workflows.

In a microservices architecture, each service owns a business capability. For example, a banking payment flow may involve:
- API Gateway: receives client requests.
- Payment Service: initiates payment.
- Account Service: validates account and available balance.
- Fraud Service: evaluates transaction risk.
- Ledger Service: records financial entries.
- Notification Service: sends customer updates.

The SDET 3 responsibility is to verify that services communicate correctly, handle failures safely, maintain data consistency, and recover without duplicate business operations.

## 2. High-level architecture

```text
Mobile App / Web Client
        |
        | HTTPS
        v
    API Gateway
        |
        v
  Payment Service
     |       |
     |       +------> Fraud Service
     |
     +--------------> Account Service
     |
     +--------------> Ledger Service
     |
     +--------------> Kafka / Message Broker
                         |
              +----------+----------+
              |          |          |
              v          v          v
         Notification  Analytics  Reconciliation
           Service     Service       Service
```

This is an illustrative architecture. Services may communicate directly, through a gateway, through a broker, or using a combination.

## 3. Two major communication patterns

### 3.1 Synchronous communication

In synchronous communication, one service sends a request to another service and waits for its response before continuing.

Example:
1. Payment Service receives a payment request.
2. Payment Service calls Account Service.
3. Account Service validates the account and balance.
4. Account Service returns a response.
5. Payment Service continues processing.

Common technologies:
- REST APIs over HTTP.
- gRPC over HTTP/2.
- SOAP web services.

Advantages:
- Immediate response.
- Straightforward request-response flow.
- Suitable when the caller needs a result before continuing.

Disadvantages:
- Caller depends on the called service being available.
- Sequential calls increase latency.
- Timeouts and cascading failures can affect the whole request.

### 3.2 Asynchronous communication

In asynchronous communication, a service publishes a message or event and does not need to wait for every consumer to finish processing it.

Example:
1. Payment Service completes a payment operation.
2. It publishes a `PaymentCompleted` event to Kafka.
3. Notification Service consumes the event.
4. Analytics Service consumes the same event.
5. Each consumer processes it independently.

Common technologies:
- Apache Kafka.
- RabbitMQ.
- AWS SQS/SNS.
- Other message brokers.

Advantages:
- Loose coupling.
- Consumers can process independently.
- Temporary consumer downtime can be absorbed by a durable broker, depending on configuration.
- Consumers can scale independently.

Disadvantages:
- Eventual consistency.
- Duplicate message delivery.
- Ordering and replay challenges.
- More complex end-to-end debugging and testing.

### 3.3 Synchronous vs asynchronous

| Feature | Synchronous | Asynchronous |
|---|---|---|
| Response | Caller waits | Caller need not wait for consumer |
| Coupling | Often tighter runtime dependency | Usually looser temporal coupling |
| Latency | May include downstream response time | Initial acknowledgement can be quick; completion is later |
| Failure handling | Timeout, retry, circuit breaker | Retry, redelivery, DLQ, replay |
| Consistency | Often immediate within a request, but not guaranteed across services | Often eventual |
| Technologies | REST, gRPC, SOAP | Kafka, RabbitMQ, queues |
| Best suited for | Immediate decisions and reads | Events, background work, fan-out |

Important: asynchronous does not automatically mean reliable, and synchronous does not automatically mean strongly consistent. Reliability and consistency depend on implementation.

## 4. REST vs gRPC vs messaging in service communication

### REST
- Usually HTTP request-response.
- Often JSON payloads.
- Resource-oriented endpoints.
- Easy to inspect and integrate.
- Common for public APIs and many internal services.

### gRPC
- RPC method-oriented model.
- Commonly uses Protobuf and HTTP/2.
- Supports unary and streaming communication.
- Strongly typed contracts and generated clients.
- Often used for internal service-to-service calls.

### Messaging
- Producer publishes a message or event to a broker.
- Consumer processes it independently.
- Supports fan-out and buffering.
- Useful for asynchronous workflows and event-driven architectures.

The right choice depends on latency, client compatibility, throughput, streaming, reliability, operational maturity, and business requirements.

## 5. Service discovery

### 5.1 What is service discovery?

In microservices, service instances can start, stop, scale, or move. A service should not depend on a hardcoded IP address for another service.

Service discovery allows a caller to find a healthy instance of the required service.

Example:
- Payment Service needs Account Service.
- It resolves `account-service`.
- Discovery returns one or more healthy instances.
- Traffic is routed to an appropriate instance.

Types:

**Client-side discovery**
- Client queries a registry.
- Client chooses an instance and sends the request.

**Server-side discovery**
- Client calls a stable load balancer or proxy.
- That component resolves and selects a service instance.

Common components:
- Kubernetes Services and DNS.
- Consul.
- Eureka.
- Service mesh control planes.

### 5.2 QA tests for service discovery

- Verify the service resolves using the expected service name.
- Stop one instance and verify traffic moves to healthy instances.
- Scale instances up and down.
- Verify stale or unhealthy instances are removed from routing.
- Test DNS caching and delayed registry updates.
- Test behavior when no healthy instance exists.
- Verify discovery does not route requests to the wrong environment or service version.

## 6. Load balancing between services

Load balancing distributes requests across multiple instances of a service.

Example:

```text
                  Payment Service
                        |
                  Load Balancer
                 /      |      \
                v       v       v
             Account  Account  Account
             Pod 1    Pod 2    Pod 3
```

Common algorithms:
- Round robin.
- Weighted round robin.
- Least connections.
- Random or power-of-two choices.
- Consistent hashing.

QA validation:
- Confirm requests reach multiple healthy instances as expected.
- Stop an instance and verify it is removed from rotation.
- Check distribution under sustained load.
- Validate sticky-session behavior if required.
- Verify health checks do not mark a failing instance healthy.
- Check whether one slow instance causes uneven latency.

Do not assume traffic must be exactly equal; algorithm, weights, connection duration, and request cost affect distribution.

## 7. Timeouts, retries, and backoff

### 7.1 Timeout

A timeout limits how long a caller waits for a downstream operation.

Example:
- Payment Service calls Fraud Service.
- Fraud Service does not respond within the configured deadline.
- Payment Service stops waiting and applies its defined fallback or failure behavior.

QA tests:
- Downstream responds before timeout.
- Downstream responds just after timeout.
- Downstream never responds.
- Verify caller returns within the expected time budget.
- Verify resources and connections are released.
- Verify the payment is not left in an ambiguous or inconsistent state.

### 7.2 Retry

A retry repeats a failed request, usually for transient failures.

Potential retry candidates:
- Temporary network error.
- Connection reset.
- Selected 5xx responses.
- Broker delivery failure.

Usually do not blindly retry:
- Invalid input.
- Authentication or authorization failure.
- Business rejection such as insufficient funds.
- Any non-idempotent operation without a safe deduplication design.

### 7.3 Exponential backoff and jitter

Exponential backoff increases the wait between attempts. Jitter adds randomness to reduce synchronized retries from many clients.

Illustrative schedule:
- Attempt 1: immediate.
- Attempt 2: wait around 200 ms.
- Attempt 3: wait around 400 ms.
- Attempt 4: wait around 800 ms.

Actual values must follow service policy and overall deadline.

### 7.4 Retry testing

- Verify only configured errors are retried.
- Verify maximum attempt count.
- Verify backoff timing and jitter within reasonable bounds.
- Verify no retry after non-retryable business errors.
- Verify the overall deadline is respected.
- Verify retries do not create duplicate payments.
- Verify retry storms do not overload a recovering service.

## 8. Circuit breaker

A circuit breaker protects a service from repeatedly calling a failing dependency.

Three common states:

1. **Closed:** requests are allowed; failures are monitored.
2. **Open:** calls are blocked or failed fast after the configured failure threshold.
3. **Half-open:** a limited number of probe requests are allowed to check recovery.

Example:
- Payment Service calls Fraud Service.
- Fraud Service repeatedly times out.
- Circuit breaker opens.
- Payment Service stops sending normal traffic to Fraud Service.
- After a wait period, probe calls test whether Fraud Service has recovered.

QA tests:
- Trigger the configured failure threshold.
- Verify the circuit opens.
- Verify calls fail fast or use the documented fallback.
- Verify half-open probe behavior.
- Recover the dependency and verify the circuit closes.
- Verify metrics and logs report state transitions.

A circuit breaker is not a substitute for timeouts, bulkheads, or a correct business fallback.

## 9. Bulkhead pattern

Bulkheads isolate resources so that one failing dependency does not consume all resources of the caller.

Examples:
- Separate thread pools for different downstream services.
- Separate connection pools.
- Per-dependency concurrency limits.

QA tests:
- Make one dependency slow.
- Verify calls to unrelated dependencies continue.
- Verify thread and connection pools remain bounded.
- Verify rejected or queued requests follow the expected policy.

## 10. Authentication and authorization between services

Services must verify the identity of the calling service and whether it is allowed to perform the requested operation.

Common approaches:
- OAuth 2.0 client credentials.
- Short-lived access tokens.
- Mutual TLS (mTLS).
- Service identities in a service mesh.
- Signed service credentials, depending on architecture.

Authentication answers: **Who is calling?**

Authorization answers: **What is this caller allowed to do?**

QA tests:
- Valid service identity.
- Missing, expired, malformed, or invalid token.
- Wrong audience or issuer.
- Token with insufficient scope or role.
- Revoked or rotated credentials.
- Certificate expiry and trust failure for mTLS.
- Service A attempts an operation allowed only to Service B.
- Verify secrets and tokens are not exposed in logs.

Do not assume that traffic inside a private network is automatically trusted.

## 11. Data consistency between services

In microservices, each service may own its own database. A business operation can update multiple services, so consistency must be designed.

Example:
- Payment Service records a payment.
- Account Service updates balance.
- Ledger Service records debit and credit entries.
- Notification Service sends a confirmation.

These operations may not happen in one shared database transaction.

### 11.1 Strong consistency

A read observes the latest committed state according to the system's consistency guarantees.

### 11.2 Eventual consistency

Different services may temporarily show different states, but are expected to converge after event processing completes.

Example:
- Payment status becomes `SUCCESS`.
- Notification is sent a few seconds later.
- Analytics dashboard updates later still.

QA should validate:
- Expected state transitions.
- Maximum acceptable convergence time.
- No permanent divergence.
- Correct handling of delayed and out-of-order events.
- Reconciliation and repair mechanisms.

Do not assert immediate consistency for an eventually consistent workflow unless the contract promises it.

## 12. Distributed transaction patterns

### 12.1 Saga pattern

A Saga breaks a long business transaction into smaller local transactions. If a later step fails, compensating actions may reverse the business effects of earlier steps.

Example payment workflow:
1. Reserve funds.
2. Confirm merchant order.
3. Capture payment.
4. If merchant confirmation fails, release the reservation.

A compensation is a new business action, not necessarily a database rollback.

**Choreography**
- Services react to events.
- No central coordinator controls every step.

**Orchestration**
- A central orchestrator directs the workflow and invokes each step.

QA tests:
- Every successful step.
- Failure at each step.
- Compensation behavior.
- Duplicate event and command handling.
- Delayed compensation.
- Orchestrator restart and recovery.
- Final business state after partial failure.

### 12.2 Transactional outbox pattern

Problem: a service updates its database and publishes an event. If the database commit succeeds but event publishing fails, other services never learn about the change.

Outbox solution:
1. Write business data and an outbox event in the same local database transaction.
2. A publisher reads pending outbox records.
3. It publishes events to the broker.
4. It marks records as published or tracks delivery state.

QA tests:
- Business update and outbox record commit together.
- Rollback leaves neither business update nor outbox event.
- Publisher retries after broker outage.
- Duplicate publication is handled safely.
- Old pending records are eventually processed.
- Outbox backlog and publishing latency are monitored.

## 13. Message delivery guarantees

Common delivery semantics:

**At-most-once**
- A message is delivered zero or one time.
- No redelivery; loss may be possible.

**At-least-once**
- A message is delivered one or more times.
- Duplicates are possible.
- Consumers need idempotent processing or deduplication.

**Effectively-once business processing**
- Duplicate deliveries may occur, but durable deduplication and atomic state changes prevent duplicate business effects.

Be careful with the phrase “exactly once.” Broker-level guarantees do not automatically make a complete multi-service business workflow exactly once.

### QA tests for delivery

- Publish one event and verify expected processing.
- Force consumer failure before commit.
- Force failure after business commit but before acknowledgement.
- Redeliver the same message.
- Verify one business effect.
- Verify offset or acknowledgement behavior.
- Test poison messages and dead-letter handling.
- Replay events and verify safe reprocessing.

## 14. Message ordering and partitioning

In event-driven systems, ordering may be guaranteed only within a partition or message group, not globally.

Example:
- `PaymentCreated`
- `PaymentAuthorized`
- `PaymentCompleted`

If events for the same payment must be ordered, they should be routed using a consistent key such as `paymentId`, subject to broker semantics.

QA tests:
- Verify events with the same key are processed in the required order.
- Verify independent keys can be processed concurrently.
- Send delayed and out-of-order events.
- Verify consumer rejects, buffers, or reconciles events according to design.
- Test partition reassignment and consumer restart.

## 15. Dead Letter Queue (DLQ)

A DLQ stores messages that cannot be processed after configured retries or due to permanent errors.

QA tests:
- Send a valid message and verify normal processing.
- Send a poison message and verify retry policy.
- Verify the message moves to DLQ after the configured attempts.
- Verify original payload and useful metadata are retained securely.
- Verify operators can inspect and replay the message using approved procedures.
- Verify replay does not create duplicate business effects.
- Verify alerting for DLQ growth.

## 16. Idempotency in service-to-service communication

A service may receive the same request or event more than once because of retries, client resubmission, broker redelivery, or uncertain network outcomes.

Idempotent processing ensures repeated handling of the same logical operation does not create repeated business effects.

Example:
- Payment Service publishes `PaymentCompleted`.
- Ledger Service processes it.
- Ledger Service commits the ledger entry but crashes before acknowledging the message.
- Broker redelivers the event.
- Ledger Service must detect the duplicate and avoid creating a second ledger entry.

QA should verify:
- Stable event ID or idempotency key.
- Atomic deduplication with the business update.
- Same ID with conflicting payload is handled safely.
- Concurrent duplicate deliveries do not create duplicates.
- Deduplication retention covers the expected replay window.

## 17. Observability: logs, metrics, and distributed tracing

A request can cross multiple services. A single service log is not enough to understand the full journey.

### 17.1 Correlation ID

A correlation ID links logs and events belonging to one business request or workflow.

QA:
- Send a request with a known correlation ID.
- Verify it is propagated to downstream calls and events.
- Verify it is searchable in logs.
- Ensure unrelated requests do not share the same ID accidentally.

### 17.2 Distributed tracing

A trace represents an end-to-end operation. Each service operation is usually represented by a span.

Example:

```text
Trace: payment-123
 |
 +-- API Gateway span
 |
 +-- Payment Service span
      |
      +-- Account Service span
      |
      +-- Fraud Service span
      |
      +-- Ledger Service span
```

Tools and standards:
- OpenTelemetry.
- Jaeger.
- Zipkin.
- Datadog or other tracing platforms.

QA:
- Verify trace context propagates across HTTP/gRPC calls.
- Verify trace context is carried in messages where supported.
- Check spans represent the correct service and dependency.
- Verify errors and latency are visible.
- Verify sensitive information is not placed in span attributes.

### 17.3 Metrics

Useful service-to-service metrics:
- Request rate.
- Error rate.
- p50, p95, and p99 latency.
- Timeout count.
- Retry count.
- Circuit breaker state.
- Connection pool usage.
- Consumer lag.
- Queue depth.
- DLQ count.
- Event processing duration.

## 18. Failure scenarios SDET must understand

| Failure | Expected design behavior | QA validation |
|---|---|---|
| Downstream service unavailable | Timeout, retry or fail fast | Correct error and no duplicate side effect |
| Slow dependency | Deadline and resource limits | Caller respects time budget |
| Network interruption | Controlled retry/recovery | No inconsistent business state |
| Duplicate request/event | Idempotent handling | One logical business effect |
| Out-of-order event | Ordering or state validation | Invalid transition is not applied |
| Broker unavailable | Buffer/outbox/retry | Event is not silently lost |
| Consumer crash | Redelivery/restart | No duplicate business effect |
| Partial workflow failure | Saga compensation or recovery | Final state is correct |
| Invalid service credentials | Reject call | No unauthorized operation |
| One instance unhealthy | Load balancer removes it | Healthy instances continue serving |

## 19. How to design an SDET 3 test strategy

### Step 1: Understand the business workflow
- Identify services involved.
- Identify request and event flow.
- Identify data ownership.
- Identify business invariants.
- Identify expected success and failure states.

### Step 2: Build a dependency map
For every service-to-service edge, record:
- Protocol: REST, gRPC, SOAP, or messaging.
- Endpoint or topic.
- Contract/schema.
- Authentication method.
- Timeout and retry policy.
- Idempotency behavior.
- Owner and observability signals.

### Step 3: Test each service contract
- Request and response schema.
- Required and optional fields.
- Enum and version compatibility.
- Error behavior.
- Authentication and authorization.

### Step 4: Test dependency failures
- Delay downstream response.
- Stop downstream service.
- Return 4xx/5xx or gRPC errors.
- Disconnect broker.
- Restart consumer.
- Inject malformed or duplicate messages.

### Step 5: Test business invariants
Examples:
- A payment must not debit the customer twice.
- Ledger debit and credit entries must balance.
- A failed payment must not be shown as completed.
- A compensation must restore the appropriate business state.
- Notification should reflect the final payment state.

### Step 6: Test scale and resilience
- Increase request rate.
- Scale service instances.
- Observe latency and error rate.
- Check queue depth and consumer lag.
- Verify circuit breakers, bulkheads, and rate limits.
- Confirm recovery after load or dependency failure.

### Step 7: Validate observability
- Correlation IDs.
- Distributed trace.
- Structured logs.
- Metrics and alerts.
- Error details without secrets or personal data.

## 20. Example end-to-end payment test scenarios

| # | Scenario | Expected result |
|---|---|---|
| 1 | Valid payment and all services healthy | Payment succeeds and ledger is correct |
| 2 | Account Service returns insufficient funds | Payment rejected; no debit or success event |
| 3 | Fraud Service times out | Defined timeout/fallback behavior; no unsafe completion |
| 4 | Ledger Service unavailable | Payment remains in a recoverable state; no false success |
| 5 | Same payment event delivered twice | One ledger business effect |
| 6 | Consumer crashes after database commit | Redelivery does not duplicate ledger entry |
| 7 | Notification Service unavailable | Payment outcome remains correct; notification retries if designed |
| 8 | Events arrive out of order | Invalid state transition is prevented or reconciled |
| 9 | Service token expires | Call is rejected or refreshed according to policy |
| 10 | One service instance becomes unhealthy | Traffic shifts to healthy instances |
| 11 | Broker is unavailable during DB update | Outbox or documented failure strategy preserves event |
| 12 | Saga step fails after funds reservation | Compensation releases reservation |

## 21. Java automation approach

### 21.1 Testing synchronous REST service calls

```java
Response response =
    given()
        .baseUri("http://payment-service")
        .contentType(ContentType.JSON)
        .body(paymentRequest)
    .when()
        .post("/payments");

response.then()
    .statusCode(201)
    .body("status", equalTo("SUCCESS"));
```

For a real distributed integration test, avoid relying only on the HTTP response. Verify payment state, ledger entries, and expected downstream effects.

### 21.2 Concurrent requests

Use Java `ExecutorService` and `CountDownLatch` to release multiple requests at approximately the same time.

```java
int requestCount = 20;

ExecutorService executor =
    Executors.newFixedThreadPool(requestCount);

CountDownLatch ready = new CountDownLatch(requestCount);
CountDownLatch start = new CountDownLatch(1);

for (int i = 0; i < requestCount; i++) {
    executor.submit(() -> {
        ready.countDown();
        start.await();

        // Send request using the same logical operation ID
        // or different IDs, depending on the test scenario.
        // Capture response and assert persisted state.
        return null;
    });
}

ready.await();
start.countDown();

executor.shutdown();
```

Use the same idempotency key to test duplicate delivery of one logical operation. Use distinct keys to test concurrent independent operations. Assert the database and ledger invariants after all requests finish.

### 21.3 Asynchronous event testing

A robust event-driven test should:
1. Create a unique test operation ID.
2. Trigger the producer operation.
3. Wait for the expected event using a bounded timeout.
4. Assert event key, headers, schema, and payload.
5. Verify the consumer's business effect.
6. Verify duplicate and replay behavior.
7. Clean up test data or use isolated test identifiers.

Avoid arbitrary long sleeps. Prefer polling with a deadline or a deterministic test hook.

## 22. Important SDET 3 interview questions and answers

### Q1. What is service-to-service communication?
It is communication between backend services to exchange data or execute business operations. It can be synchronous, such as REST or gRPC, or asynchronous, such as Kafka messaging.

### Q2. What is the difference between synchronous and asynchronous communication?
Synchronous communication waits for the downstream response. Asynchronous communication allows the producer to continue after publishing or handing off a message, while consumers process it separately.

### Q3. Why use Kafka instead of REST?
Kafka is useful when producers and consumers should be decoupled, events need to be retained or replayed, or multiple consumers need independent processing. REST is suitable when the caller needs an immediate response.

### Q4. What is service discovery?
It is the mechanism that allows services to locate available instances dynamically instead of depending on fixed IP addresses.

### Q5. What is a circuit breaker?
It prevents repeated calls to a failing dependency by opening after a configured failure threshold, then allowing limited probes during recovery.

### Q6. Why are timeouts important?
They prevent callers from waiting indefinitely and help bound resource usage. Timeouts should fit within an end-to-end deadline.

### Q7. Why can retries be dangerous?
A retry may repeat an operation that actually succeeded but whose response was lost. Without idempotency or deduplication, it can create duplicate business effects.

### Q8. What is exponential backoff?
It increases the delay between retry attempts, usually with jitter, to avoid overwhelming a recovering service.

### Q9. What is eventual consistency?
It means services may temporarily hold different views of data, but they are expected to converge after asynchronous updates complete.

### Q10. What is a Saga?
A Saga is a sequence of local transactions across services, with compensating actions or recovery logic when a later step fails.

### Q11. What is the transactional outbox pattern?
It writes the business change and an event record in one local database transaction, then publishes the event asynchronously. This reduces the risk of committing data without publishing its event.

### Q12. What is at-least-once delivery?
The broker or delivery mechanism may redeliver a message. Consumers must safely handle duplicates.

### Q13. How do you prevent duplicate event processing?
Use a stable event ID, durable deduplication, and an atomic transaction that combines deduplication with the business state change.

### Q14. What is a DLQ?
A Dead Letter Queue stores messages that cannot be processed after the configured retry or failure policy, allowing investigation and controlled replay.

### Q15. How do you test service discovery?
Stop or scale service instances and verify that callers route to healthy instances, handle no-instance scenarios, and recover from registry or DNS changes.

### Q16. How do you test a downstream timeout?
Inject controlled delay or a non-responsive dependency, verify the caller's deadline and error behavior, and check that retries do not cause duplicate side effects.

### Q17. What is distributed tracing?
It follows one request across multiple services using a trace made up of spans, helping engineers identify where latency or failure occurs.

### Q18. What is the difference between authentication and authorization?
Authentication verifies the caller's identity. Authorization determines what that identity is permitted to do.

### Q19. How do you test a Saga?
Test every step, force failure at each step, verify compensating actions, test duplicate and delayed events, restart components, and validate the final business state.

### Q20. How do you test eventual consistency?
Trigger the operation, poll the relevant read models with a bounded deadline, verify they converge within the agreed SLO, and check that they do not remain permanently inconsistent.

### Q21. What is a bulkhead?
It isolates resources such as thread pools or connection pools so that one slow dependency cannot exhaust all resources and affect unrelated operations.

### Q22. What is the difference between a command and an event?
A command asks a specific component to perform an action. An event states that something has happened and may be consumed by multiple interested services.

### Q23. What is consumer lag?
It is the gap between the latest available message position and the consumer's processed position. Increasing lag can indicate insufficient consumer capacity or slow processing.

### Q24. How do you validate a service-to-service contract?
Validate schemas and compatibility, required fields, error behavior, authentication metadata, and consumer/provider expectations. Use contract tests and integration tests.

### Q25. How do you investigate a production payment failure across services?
Start with the payment or correlation ID, follow its trace across services, inspect structured logs and error metrics, check downstream latency and retry history, inspect broker lag or DLQ where applicable, and reconcile payment, account, and ledger state.

## 23. Sample 60–90 second interview answer

“Service-to-service communication is how microservices exchange data and coordinate business operations. There are two main patterns: synchronous communication, such as REST or gRPC, where the caller waits for a response, and asynchronous communication, such as Kafka, where a producer publishes an event and consumers process it independently.

In a banking payment flow, Payment Service may call Account Service and Fraud Service synchronously for immediate decisions, then publish a payment event for Ledger, Notification, and Analytics services. The main challenges are service discovery, load balancing, authentication, timeouts, retries, circuit breakers, duplicate messages, ordering, and eventual consistency.

As an SDET, I test both the API or message contract and the complete business workflow. I inject downstream failures, delays, duplicate and out-of-order events, verify idempotency and compensation, and validate database and ledger state. I also check distributed traces, correlation IDs, latency, error rates, consumer lag, and recovery behavior. My goal is to prove that the workflow remains correct even when individual services or the network fail.”

## 24. SDET 3 revision checklist

- [ ] Explain service-to-service communication.
- [ ] Compare synchronous and asynchronous communication.
- [ ] Explain REST, gRPC, and message brokers.
- [ ] Understand service discovery and load balancing.
- [ ] Explain timeout, retry, exponential backoff, and jitter.
- [ ] Explain circuit breaker and bulkhead patterns.
- [ ] Understand service authentication and authorization.
- [ ] Explain strong and eventual consistency.
- [ ] Understand Saga choreography and orchestration.
- [ ] Explain transactional outbox.
- [ ] Understand at-most-once and at-least-once delivery.
- [ ] Explain idempotency and deduplication.
- [ ] Understand message ordering, partitioning, and consumer lag.
- [ ] Explain DLQ and safe replay.
- [ ] Understand correlation IDs and distributed tracing.
- [ ] Design failure-injection and end-to-end tests.
- [ ] Validate business invariants in database and ledger.
- [ ] Measure latency, throughput, error rate, and recovery.

## 25. Final takeaway

For an SDET 3, service-to-service testing is not just checking whether Service A received HTTP 200 from Service B.

You must verify:
1. The correct service was called with the correct contract.
2. Authentication and authorization were enforced.
3. Timeouts, retries, and circuit breakers behaved correctly.
4. Duplicate and out-of-order requests or events did not corrupt state.
5. Data eventually reached the correct state across services.
6. Failures were observable and recoverable.
7. The end-to-end business invariant remained true.

**Interview mindset:** test the complete business workflow, including failure and recovery—not just individual API responses.
