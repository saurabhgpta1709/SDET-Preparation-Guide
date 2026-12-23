# Synchronous vs Asynchronous APIs 

## 1. Core difference

The most important difference is when the client receives a response and whether it must wait for the operation to finish.

- **Synchronous API:** The client sends a request and waits for the server to finish the requested operation and return a response.
- **Asynchronous API:** The client submits a request and can receive an acknowledgement before the business operation finishes. The result is delivered or retrieved later through polling, a callback, a webhook, an event, or another mechanism.

An asynchronous API is not automatically faster. It changes how the work is coordinated and how the client waits for the result.

## 2. Synchronous API

A synchronous API generally follows a request-response model. The client waits for the response before continuing the dependent part of its workflow.

### Example: Check account balance

1. Client sends `GET /accounts/123/balance`.
2. Server validates the request.
3. Server fetches the balance from the database.
4. Server returns the balance.
5. Client receives the response and continues.

```text
Client                  API Server                 Database
  |                         |                         |
  |---- GET balance ------->|                         |
  |                         |---- Fetch balance ----->|
  |                         |<--- Balance data -------|
  |<--- 200 OK + balance ---|                         |
  |                         |                         |
  | Continues processing    |                         |
```

### Example request and response

Request:

```http
GET /accounts/123/balance HTTP/1.1
Host: api.bank.com
Authorization: Bearer <token>
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "accountId": "123",
  "availableBalance": 25000.00,
  "currency": "INR"
}
```

### Characteristics

- Client waits for the response.
- The result is usually returned in the same HTTP exchange.
- The client can immediately use the returned result.
- Long-running work can cause client or gateway timeouts.
- A timeout does not always mean the server failed; the operation may have completed but the response may have been lost.

### Common use cases

- Fetch account balance.
- Validate an Aadhaar or customer identifier when validation is quick.
- Retrieve customer profile details.
- Check payment eligibility.
- Read product or order details.
- Perform a quick database-backed query.

## 3. Asynchronous API

An asynchronous API lets the server acknowledge a request before the complete business operation finishes.

### Example: DBT beneficiary onboarding

1. Client submits a beneficiary onboarding request.
2. Server validates the request and accepts it.
3. Server returns `202 Accepted` with a request ID.
4. Background processing continues, possibly using Kafka and other services.
5. Client checks the status later or receives a notification.
6. The final status becomes `COMPLETED` or `FAILED`.

```text
Client              API Server             Kafka          Worker
  |                     |                    |               |
  |-- Submit request -->|                    |               |
  |                     |-- Publish event -->|               |
  |<-- 202 Accepted ----|                    |               |
  |   requestId         |                    |-- Consume --->|
  |                     |                    |               |
  |                     |                    |<-- Process ---|
  |                     |                    |               |
  |-- Check status ---->|                    |               |
  |<-- COMPLETED -------|                    |               |
```

### Example initial request

```http
POST /beneficiaries HTTP/1.1
Host: api.bank.com
Content-Type: application/json
Authorization: Bearer <token>

{
  "customerId": "C1001",
  "accountNumber": "1234567890",
  "scheme": "PM-KISAN"
}
```

Possible initial response:

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{
  "requestId": "REQ-9001",
  "status": "PENDING",
  "message": "Request accepted for processing"
}
```

The client can later call:

```http
GET /beneficiaries/requests/REQ-9001
```

Possible final response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "requestId": "REQ-9001",
  "status": "COMPLETED",
  "beneficiaryId": "BEN-7001"
}
```

### Characteristics

- The initial response may only acknowledge acceptance.
- Business processing continues after the initial response.
- The final outcome is obtained separately.
- Queues or event brokers such as Kafka, RabbitMQ, or cloud queues are often used, but asynchronous APIs do not require a message broker.
- The system must handle pending states, duplicate submissions, retries, failures, and eventual consistency.

### Common ways to get the final result

1. **Polling:** Client periodically calls a status endpoint.
2. **Webhook:** Server calls a client-provided URL when the operation reaches a relevant state.
3. **Callback:** A registered callback mechanism notifies the client.
4. **Event subscription:** Client consumes an event from a broker or event stream.
5. **Notification:** Client receives a push, email, SMS, or in-app notification.

## 4. Synchronous vs asynchronous comparison

| Area | Synchronous API | Asynchronous API |
|---|---|---|
| Client behavior | Waits for response | Receives acknowledgement and continues |
| Completion | Usually completes before response | Completes later |
| Initial response | Usually contains the result | Often contains request ID and accepted/pending status |
| Common HTTP status | `200`, `201`, `400`, `404`, `500` | Often `202` for accepted work; later status retrieval may return `200` |
| Client connection | Often remains open while processing | Usually released after acknowledgement |
| Long-running work | More likely to hit timeouts | Better suited to background processing |
| Complexity | Usually simpler | More moving parts and state management |
| Failure handling | Handle request errors and ambiguous timeouts | Handle processing failures, retries, duplicate events, and status transitions |
| Consistency | Result is often available immediately | May be eventually consistent |
| Example | Get account balance | Process a bulk payment file |

## 5. Important HTTP status codes

HTTP status codes describe the HTTP request outcome; they do not by themselves define whether an architecture is synchronous or asynchronous.

| Status | Meaning | Typical use |
|---|---|---|
| `200 OK` | Request succeeded | Read result or successful operation |
| `201 Created` | Resource created | Synchronous resource creation |
| `202 Accepted` | Request accepted, processing not necessarily complete | Asynchronous job submission |
| `204 No Content` | Successful request with no response body | Successful update/delete |
| `400 Bad Request` | Invalid request | Validation failure |
| `401 Unauthorized` | Authentication missing or invalid | Token/authentication failure |
| `403 Forbidden` | Authenticated but not permitted | Authorization failure |
| `404 Not Found` | Resource not found | Unknown request or account ID |
| `409 Conflict` | Conflict with current state | Duplicate or conflicting operation |
| `429 Too Many Requests` | Rate limit exceeded | Throttling |
| `500 Internal Server Error` | Unexpected server error | Server-side failure |
| `503 Service Unavailable` | Service temporarily unavailable | Overload or dependency outage |

**Interview point:** `202 Accepted` does not mean the business operation succeeded. It means the request was accepted for processing. The final outcome must be checked separately.

## 6. Does asynchronous always mean Kafka?

No. Asynchronous behavior is broader than messaging.

- An HTTP endpoint can accept a job and process it in a background thread or worker.
- A queue can decouple the API from background processing.
- Kafka can distribute events to multiple consumers.
- A scheduled job can process submitted work later.
- A webhook can deliver the result to another system.

Kafka is one implementation option, not the definition of an asynchronous API.

## 7. Banking example: payment processing

### Synchronous payment

```text
Mobile App -> Payment API -> Validate -> Bank/Payment system
Mobile App <- Payment API <- Result: SUCCESS / FAILED
```

The client waits for the operation's response. This can be suitable when the payment flow can finish within the request timeout and the downstream systems support that interaction.

### Asynchronous payment

```text
Mobile App -> Payment API -> Accept request -> Queue/Kafka
Mobile App <- Payment API <- 202 + paymentRequestId

Worker -> Process payment -> Update payment status
Client -> GET /payments/{paymentRequestId}
Client <- PENDING / SUCCESS / FAILED
```

This can be useful for bulk payments, file processing, or operations that take a long time or depend on multiple systems.

Important: A payment system must clearly distinguish **accepted**, **processing**, **successful**, **failed**, and possibly **unknown/reconciliation required** states. Do not treat an acknowledgement as proof that money was transferred.

## 8. How to test synchronous APIs as an SDET

### Functional tests

- Verify correct status code and response body.
- Validate response schema and data types.
- Verify required and optional fields.
- Check positive, negative, boundary, and invalid-input scenarios.
- Validate authentication and authorization.
- Verify database changes where appropriate.
- Check business rules and error messages.

### Non-functional tests

- Measure response time and throughput.
- Test concurrent requests.
- Test rate limits and throttling.
- Verify behavior when a dependency is slow or unavailable.
- Check timeout behavior.
- Validate that sensitive data is not exposed in responses or logs.

### Example test cases

| Scenario | Expected result |
|---|---|
| Valid account ID | `200` with correct balance |
| Invalid account ID format | `400` |
| Unknown account ID | `404` or documented business error |
| Missing token | `401` |
| User lacks permission | `403` |
| Database unavailable | Controlled `5xx` response |
| Slow downstream service | Defined timeout or controlled error |
| Concurrent balance reads | Consistent, correct response |

## 9. How to test asynchronous APIs as an SDET

Asynchronous testing needs more than checking the initial response. You must verify the entire lifecycle from submission to final outcome.

### Step 1: Submit the request

- Send a valid request.
- Verify the initial response, often `202 Accepted`.
- Verify that a unique request ID or job ID is returned.
- Verify the initial status is `PENDING` or another documented accepted state.

### Step 2: Verify the request was accepted for processing

Depending on the architecture and test environment:

- Verify the expected event was published to Kafka or the queue.
- Validate event key, payload, headers, schema, and correlation ID.
- Verify that the event is routed to the correct topic or queue.
- Avoid depending on internal implementation details when testing through a public API contract.

### Step 3: Verify processing

- Verify the consumer or worker processes the request.
- Verify the expected downstream service interactions.
- Verify database updates.
- Verify state transitions.
- Verify that one accepted request does not create unintended duplicate business operations.

### Step 4: Verify the final result

- Poll the status endpoint or wait for a webhook/event.
- Verify the final status is correct.
- Verify the final business data is correct.
- Verify failure details are meaningful and safe.
- Verify that the status does not remain `PENDING` forever.

### Step 5: Verify failure and recovery scenarios

- Worker is unavailable.
- Kafka or queue is unavailable.
- Message processing fails.
- Dependency times out.
- Message is delivered more than once.
- Messages arrive out of order.
- Consumer restarts during processing.
- Dead-letter queue receives a poison message.
- Client submits the same request again.
- Status endpoint is temporarily unavailable.

### Example asynchronous test cases

| Scenario | Expected result |
|---|---|
| Valid job submission | `202` and request ID |
| Invalid payload | `400`; no job should be processed |
| Status queried immediately | `PENDING` or another documented in-progress state |
| Successful processing | Eventually `COMPLETED` |
| Business validation fails in worker | Eventually `FAILED` with a safe reason |
| Duplicate submission with same idempotency key | No duplicate business operation |
| Worker temporarily unavailable | Work remains recoverable and is retried according to policy |
| Poison message | Bounded retries and dead-letter handling |
| Unknown request ID | `404` or documented response |
| Processing exceeds expected limit | Defined timeout/escalation state; no endless pending state |

## 10. Polling: important testing concept

Polling means the client repeatedly calls a status endpoint until the operation reaches a terminal state or a timeout limit is reached.

Example:

```text
1. Submit request
2. Receive requestId = REQ-9001
3. GET /requests/REQ-9001 -> PENDING
4. Wait for configured interval
5. GET /requests/REQ-9001 -> PROCESSING
6. Wait for configured interval
7. GET /requests/REQ-9001 -> COMPLETED
8. Stop polling
```

Testing recommendations:

- Use a maximum overall wait time.
- Use a sensible polling interval or backoff.
- Stop when the state is terminal (`COMPLETED`, `FAILED`, or a documented terminal state).
- Fail with useful diagnostics if the maximum wait time expires.
- Avoid fixed long sleeps when a bounded polling helper is available.
- Ensure tests do not run indefinitely.

## 11. Idempotency and duplicate requests

Idempotency is especially important in asynchronous systems.

Imagine a client submits a payment request. The server accepts and processes it, but the response is lost due to a network issue. The client retries. Without duplicate protection, the payment could be processed twice.

A common solution is an **idempotency key**.

```http
POST /payments
Idempotency-Key: payment-req-1001
Content-Type: application/json
```

The server stores or otherwise tracks the key and ensures repeated submissions with the same key do not create a second business operation.

Test cases:

1. Submit a request with a new key: operation is accepted.
2. Submit the same payload with the same key: no duplicate operation.
3. Submit a different payload with the same key: follow the API's documented conflict behavior.
4. Submit the same payload with a new key: follow the business rules; a new operation may be created.
5. Retry after a simulated response loss: verify the original operation can be identified and is not duplicated.

Idempotency is not the same as exactly-once message delivery. Messaging systems can redeliver messages; consumers and business operations should be designed to handle duplicates safely.

## 12. Retries, timeouts, and backoff

### Synchronous APIs

- Set connection and response/read timeouts.
- Retry only when the operation and error are safe to retry.
- Be careful retrying non-idempotent operations such as payment creation.
- Use idempotency keys where supported.
- Do not assume a timeout means the server did not process the request.

### Asynchronous systems

- Retry transient processing failures according to a bounded policy.
- Use exponential backoff where appropriate.
- Avoid endless retries for permanent business validation failures.
- Use a dead-letter queue (DLQ) for messages that cannot be processed after the configured attempts.
- Monitor retry count, queue depth, consumer lag, and message age.

Example exponential backoff:

```text
Attempt 1 -> wait 1 second
Attempt 2 -> wait 2 seconds
Attempt 3 -> wait 4 seconds
Attempt 4 -> wait 8 seconds
```

Actual retry limits and delays must be defined by the system's requirements.

## 13. Eventual consistency

In an asynchronous workflow, one service may update before another service reflects the change.

Example:

1. Payment service accepts a payment.
2. Payment event is published.
3. Payment worker processes the transaction.
4. Account service updates the balance.
5. Notification service sends a message.

For a short period, the payment status and account balance view might not update at exactly the same time. This is an example of eventual consistency.

SDET validation:

- Verify the system reaches the expected final state within the agreed time.
- Verify intermediate states are valid.
- Verify no invalid state transitions occur.
- Verify the final state is consistent across relevant services.
- Avoid asserting that every service is updated immediately unless the contract promises that.

## 14. Common asynchronous failure patterns

### Duplicate message

A message is delivered more than once.

**Test:** Confirm that repeated processing does not create duplicate payments, beneficiaries, or notifications where duplicates are not allowed.

### Out-of-order message

An update event is processed before an earlier creation event.

**Test:** Verify versioning, sequence checks, or state validation prevents incorrect final data.

### Consumer failure

A worker crashes while processing a message.

**Test:** Verify the message can be retried or recovered without losing or duplicating the business operation.

### Poison message

A message repeatedly fails because its data is invalid or incompatible.

**Test:** Verify bounded retries, DLQ routing, useful diagnostics, and a recovery process.

### Queue backlog

Messages arrive faster than consumers can process them.

**Test:** Monitor queue depth, message age, throughput, consumer lag, and recovery time after load decreases.

## 15. API automation approach

A practical asynchronous API automation test can follow this pattern:

```java
@Test
public void shouldCompleteBeneficiaryOnboarding() {
    // 1. Submit request
    Response submitResponse = given()
        .contentType("application/json")
        .body(beneficiaryRequest)
        .when()
        .post("/beneficiaries");

    // 2. Verify acknowledgement
    submitResponse.then().statusCode(202);

    String requestId = submitResponse.jsonPath()
        .getString("requestId");

    // 3. Poll until terminal status or timeout
    String finalStatus = waitForTerminalStatus(requestId);

    // 4. Verify final business outcome
    assertEquals("COMPLETED", finalStatus);
}
```

`waitForTerminalStatus` is a helper you would implement with a maximum timeout, polling interval, and explicit handling for `FAILED` and unexpected states. The code is illustrative; adapt it to your framework and API contract.

For synchronous API automation, the test normally sends the request and validates the response directly:

```java
@Test
public void shouldReturnAccountBalance() {
    given()
        .pathParam("accountId", "123")
    .when()
        .get("/accounts/{accountId}/balance")
    .then()
        .statusCode(200)
        .body("accountId", equalTo("123"));
}
```

## 16. Interview questions and sample answers

### Q1. What is the difference between synchronous and asynchronous APIs?

A synchronous API makes the client wait for the operation's response. An asynchronous API acknowledges the request and allows processing to continue in the background, with the final result retrieved or delivered later.

### Q2. Is `202 Accepted` a success response?

It confirms that the request was accepted for processing. It does not guarantee that the business operation completed successfully. I would use the request ID to verify the final status.

### Q3. How do you test an asynchronous API?

I validate the initial acknowledgement and request ID, then verify processing and poll or subscribe for the final status. I also test retries, duplicate messages, idempotency, failure recovery, and timeouts.

### Q4. How do you avoid duplicate payment processing?

Use an idempotency key and ensure the business operation is safe against repeated delivery. I would test repeated submissions and message redelivery to confirm that only one intended payment is created.

### Q5. What happens if Kafka is down?

The expected behavior depends on the architecture. The API may reject the request, return a controlled error, or accept it only if it can durably store the work elsewhere. I would verify that the system does not falsely acknowledge work that it has lost, and that recovery works when Kafka returns.

### Q6. What is eventual consistency?

It means different services or data views may temporarily show different states, but they are expected to converge to a consistent final state. I test valid intermediate states and verify convergence within the agreed time.

### Q7. What is a dead-letter queue?

A DLQ stores messages that could not be processed successfully after the configured retry policy. It supports investigation and controlled recovery without blocking normal message processing.

### Q8. Can an asynchronous API return `200 OK`?

Yes, depending on the API contract. For example, a status-check endpoint can return `200 OK` with `PENDING` or `COMPLETED`. `202 Accepted` is commonly used for the initial submission of work that has not completed.

### Q9. What is the biggest challenge in asynchronous API testing?

The main challenge is verifying a workflow that completes over time across multiple components. I handle this using correlation IDs, bounded polling, event validation, state-transition checks, idempotency tests, and observability.

### Q10. Is asynchronous always better than synchronous?

No. Synchronous APIs are simpler and useful when a quick result is needed. Asynchronous APIs are useful for long-running, high-volume, or decoupled workflows, but they introduce additional complexity in state management and failure handling.

## 17. SDET 3 checklist

Before signing off an asynchronous API, check:

- [ ] Initial response code and schema are correct.
- [ ] Request ID or correlation ID is returned and traceable.
- [ ] Invalid requests are rejected before processing.
- [ ] Accepted work is durably recorded according to the system design.
- [ ] Correct event or job is created.
- [ ] State transitions follow the contract.
- [ ] Final success and failure states are verified.
- [ ] Duplicate submissions and redeliveries are safe.
- [ ] Retry and DLQ behavior is verified.
- [ ] Timeout and stuck-pending behavior are covered.
- [ ] Data consistency across services is verified.
- [ ] Logs, metrics, and traces allow the request to be investigated.
- [ ] Performance and backlog behavior are tested under load.

## 18. Quick revision

| Term | Remember |
|---|---|
| Synchronous | Client waits for the response |
| Asynchronous | Client gets acknowledgement; work may finish later |
| `202 Accepted` | Accepted for processing, not proof of completion |
| Request ID | Identifies the submitted job or operation |
| Polling | Client checks status repeatedly |
| Webhook | Server notifies a client endpoint |
| Kafka | Event streaming platform often used for async workflows |
| Idempotency | Repeated request/message does not create unintended duplicate effects |
| Eventual consistency | Services converge to a consistent state over time |
| DLQ | Holds messages that failed configured processing attempts |
| Correlation ID | Connects logs and events across a distributed workflow |

## 19. One-minute interview answer

“Synchronous APIs follow a request-response model where the client waits until the server returns the result. For example, when fetching an account balance, the client sends a request and receives the balance in the same interaction. Asynchronous APIs acknowledge the request first and process it in the background. For example, a bulk payment or DBT beneficiary onboarding request may return `202 Accepted` with a request ID, and the client checks the final status later. As an SDET, I validate not only the initial response but also the complete processing lifecycle, including state transitions, Kafka events where applicable, idempotency, retries, failure recovery, and eventual consistency.”

---

**Interview tip:** Do not describe synchronous as “one thread” and asynchronous as “multiple threads.” Those are implementation details, not the core API distinction. Focus on whether the client waits for the operation's result and how the final outcome is communicated.
