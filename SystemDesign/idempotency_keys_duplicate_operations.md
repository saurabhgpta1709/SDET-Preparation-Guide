# Idempotency Keys: Preventing Duplicate Operations & QA Testing

## 1. What is idempotency?

Idempotency means that repeating the same logical operation produces the same intended final effect as performing it once.

In API and distributed-system design, this is especially important when a client cannot tell whether a request completed. A timeout does not prove that the server failed to process the request.

Example:
1. A customer submits a payment of ₹5,000.
2. The server processes and commits the payment.
3. The response is lost due to a network interruption.
4. The client retries because it does not know whether the payment succeeded.

Without duplicate protection, the retry may create a second payment. With idempotency, the server recognizes the retry as the same logical operation and returns the original result or current operation status, without repeating the business side effect.

**Key interview definition:** An idempotency key is a client-supplied unique identifier for one logical operation. The server stores and coordinates the key with the operation result so repeated submissions using the same key do not execute the business operation more than once.

## 2. What is an idempotency key?

An idempotency key is a unique value sent with an API request to identify a particular business operation.

Example:

```http
POST /api/payments
Content-Type: application/json
Idempotency-Key: pay-9f2c7a1d-unique-001
```

```json
{
  "fromAccount": "101",
  "toAccount": "202",
  "amount": 5000,
  "currency": "INR"
}
```

The client should:
- Generate a key for a new logical operation.
- Reuse the same key when retrying that operation.
- Generate a new key for a genuinely new operation, even if its payload is identical.

The server should:
- Scope the key appropriately, for example by merchant/customer and operation type.
- Atomically register or claim the key.
- Associate it with a request fingerprint and operation state.
- Ensure concurrent duplicates cannot both perform the side effect.
- Return a consistent result for retries according to the API contract.

A UUID is commonly used, but the important property is uniqueness within the server's idempotency scope, not a particular key format.

## 3. How does idempotency prevent duplicate operations?

### 3.1 First request

The client sends:

```http
POST /api/payments
Idempotency-Key: payment-12345
```

The server:
1. Checks whether the key exists in the relevant scope.
2. If it is new, atomically reserves or creates an idempotency record.
3. Validates the request and executes the payment according to the business workflow.
4. Persists the payment result and the key's final state in a reliable manner.
5. Returns the result to the client.

### 3.2 Retry with the same key

The client sends the same logical request again:

```http
POST /api/payments
Idempotency-Key: payment-12345
```

The server finds the existing key and does not create a second payment. Depending on the API contract and operation state, it may:
- Return the original completed response.
- Return the current operation status.
- Return a documented conflict/in-progress response if the first request is still being processed.

The exact HTTP status and response body are contract-specific. Do not assume every API returns the same status code for a duplicate.

### 3.3 Flow diagram

```text
Client
  |
  | POST payment + Idempotency-Key K
  v
API / Payment Service
  |
  v
Atomically check or reserve key K
  |
  +---- Key already completed? ---- Yes ----> Return stored result
  |
  No
  |
  v
Create/process one payment
  |
  v
Persist operation result and key state
  |
  v
Return response
```

The critical implementation detail is that checking and reserving the key must itself be concurrency-safe. A simple “look up key, then insert if missing” sequence without a uniqueness constraint or equivalent atomic coordination can allow two simultaneous requests to both observe that the key is absent.

## 4. Why do duplicate requests happen?

Common causes include:

1. **Network timeout:** The server may have completed the operation but the response never reached the client.
2. **Client retry:** Mobile apps, web clients, or SDKs retry transient failures.
3. **User double-click:** A user clicks Pay or Submit more than once.
4. **Gateway or proxy retry:** Infrastructure may retry requests under configured conditions.
5. **Application retry:** A service retries after a connection reset or transient error.
6. **Message redelivery:** A consumer may receive a message again after not acknowledging it.
7. **Uncertain outcome:** The connection fails while the operation's commit status is unknown.

Important: retries are not inherently wrong. The system must distinguish a retry of the same logical operation from a genuinely new operation.

## 5. Idempotency key vs request ID vs transaction ID

| Identifier | Purpose | Example |
|---|---|---|
| Idempotency key | Identifies one logical client operation and deduplicates retries | `payment-12345` |
| Request ID | Identifies one HTTP/API attempt for logging and tracing | `req-a91f` |
| Transaction ID | Identifies the created business transaction | `txn-98765` |
| Correlation/trace ID | Connects activity across services and logs | `trace-abc123` |

A retry may have a new request ID but must reuse the same idempotency key. If the operation was already created, the retry should refer to the same transaction ID.

## 6. Same key vs different key

This distinction is central to QA.

### Same key, same payload

Two requests represent the same logical operation.

Expected:
- At most one business operation is created.
- No duplicate debit, order, booking, or ledger effect occurs.
- The retry receives the original result or documented in-progress response.

### Different keys, same payload

Two requests represent two distinct logical operations, even if the JSON bodies are identical.

Expected:
- Both may be processed if business rules permit.
- Two distinct business operations may be created.
- Business constraints still apply, such as available balance or inventory.

### Same key, different payload

The client reuses a key for a different operation or changes the request body.

Expected:
- The server should reject the key/payload mismatch according to the API contract.
- It must not silently treat the changed request as a new operation under the old key.
- It must not accidentally apply the original request's result to a materially different request without a clear contract.

A robust implementation stores a request fingerprint/hash or equivalent canonical representation with the key. The fingerprint should cover all fields that define the operation, with well-defined handling for field order, defaults, and irrelevant metadata.

## 7. Typical server-side data model

An idempotency store may contain fields such as:

| Field | Purpose |
|---|---|
| scope / tenant / customer | Defines the namespace in which the key is unique |
| idempotency_key | Client's unique logical-operation key |
| request_fingerprint | Detects reuse with a different payload |
| operation_id | Links to the payment/order/booking |
| status | IN_PROGRESS, COMPLETED, FAILED, or other defined states |
| response_status | Stored response status where applicable |
| response_body/reference | Stored result or a reference to it |
| created_at | Creation timestamp |
| expires_at | Retention/expiry boundary |

A uniqueness constraint on the appropriate scope and key is a common safeguard:

```sql
CREATE UNIQUE INDEX uq_idempotency_scope_key
ON idempotency_records (scope_id, idempotency_key);
```

This is illustrative SQL. Exact schema and database syntax vary.

### Why is the unique constraint important?

Suppose two identical requests arrive at exactly the same time:
- Request A checks whether the key exists: no.
- Request B checks whether the key exists: no.
- Both attempt to create the idempotency record.

Without atomic reservation or a unique constraint, both may proceed. A uniqueness constraint or equivalent atomic primitive ensures only one request wins the reservation.

The losing request must then read the existing record and follow the duplicate/in-progress behavior. It must not continue with a second payment.

## 8. Idempotency state management

A common conceptual state model is:

```text
NEW
 |
 v
IN_PROGRESS
 |
 +------> COMPLETED
 |
 +------> FAILED / REJECTED
```

The exact states and retry rules depend on the business contract.

Questions an SDET should ask:
- What happens if the process crashes while the key is IN_PROGRESS?
- How is an abandoned operation recovered?
- Is a failed validation stored as a final result?
- Can a transient failure be retried using the same key?
- Is the result replayed exactly, or is the current status returned?
- How long is the key retained?
- What happens after expiry?
- Is the key scoped per customer, merchant, endpoint, or operation type?

Do not assume every failure should be cached forever. The API contract must define which outcomes are retained and how a retry behaves.

## 9. How QA should test idempotency — step by step

### Step 1: Understand the API contract

Identify:
- Which endpoints support idempotency.
- Where the key is supplied (header or body).
- Key scope and uniqueness rules.
- Behavior for same key/same payload.
- Behavior for same key/different payload.
- Behavior while the first request is in progress.
- Which responses are stored/replayed.
- Retention and expiry policy.
- How to query the operation status.

### Step 2: Prepare isolated test data

For a payment example:
- Create a test payer account with a known balance, e.g. ₹20,000.
- Create a valid beneficiary.
- Record initial balance and ledger count.
- Generate one unique idempotency key for the test operation.
- Ensure no other test uses the same account or key.

### Step 3: Send the first request

Submit a ₹5,000 payment with key `payment-test-001`.

Validate:
- Response matches the API contract.
- One payment/transaction is created.
- One debit and the corresponding credit/ledger effects are recorded.
- The payer balance is reduced by ₹5,000.
- The operation is associated with the idempotency key.

### Step 4: Retry the exact same request

Send the same payload with the same key again.

Validate:
- No second payment is created.
- No second debit occurs.
- The final balance remains unchanged from after the first successful operation.
- The response is the original result or the documented duplicate response.
- The returned operation/transaction identifier is consistent.

### Step 5: Send same key with a different payload

Change the amount from ₹5,000 to ₹7,000 but reuse the same key.

Validate:
- The request is rejected according to the contract.
- No new payment or debit occurs.
- The original payment remains unchanged.
- The system does not silently process the changed payload.

### Step 6: Send same payload with a new key

Send the same amount and accounts with a different key.

This is a new logical operation.

Validate:
- It is processed as a separate operation if business rules allow.
- It receives a distinct transaction ID.
- The balance and ledger reflect the second legitimate operation.

### Step 7: Test concurrent duplicates

Launch multiple requests simultaneously with:
- The same idempotency key.
- The same payload.

Validate:
- At most one business operation is created.
- Exactly one debit/side effect is applied.
- All callers receive a contractually valid result: original result, same operation reference, or documented in-progress response.
- No duplicate ledger records exist.

### Step 8: Test uncertain outcomes

Simulate a timeout or connection loss after the server may have committed the operation but before the client receives the response.

Retry with the same key.

Validate:
- No second business operation occurs.
- The client can obtain the original result or operation status.
- The system can reconcile the uncertain outcome.

### Step 9: Verify persistent state

Do not rely only on HTTP status codes. Verify:
- Idempotency record and state.
- Payment/order/booking record count.
- Transaction IDs.
- Ledger entries.
- Final balance or inventory.
- Audit history.
- Event/message effects where relevant.

Use read-only database verification or supported test/operations APIs. Do not mutate production data directly from tests.

## 10. Detailed QA test scenarios

| # | Scenario | Input/action | Expected result |
|---:|---|---|---|
| 1 | First request | New key + valid payload | Operation is processed once |
| 2 | Exact retry | Same key + same payload | No duplicate side effect |
| 3 | Same key, changed amount | Same key + different amount | Reject according to contract |
| 4 | Same key, changed beneficiary | Same key + different beneficiary | Reject according to contract |
| 5 | New key, same payload | Different key + same payload | Separate operation if business rules permit |
| 6 | Concurrent duplicate | Many simultaneous requests, same key/body | At most one operation |
| 7 | Concurrent key collision | Same key, different payloads at same time | One request wins; conflicting reuse rejected |
| 8 | Response lost after commit | Drop response, retry same key | Original operation is not repeated |
| 9 | Failure before commit | Force failure before side effect commits, retry same key | Behavior follows documented failure/retry rules |
| 10 | Processing still in progress | Retry while first request is running | Documented in-progress or replay behavior |
| 11 | Service restart | Restart during processing, then retry | No duplicate side effect; operation recovers or reconciles |
| 12 | Key expiry | Retry after retention period | Behavior matches documented expiry policy |
| 13 | Cross-customer reuse | Same key in different customer scopes | Behavior follows documented key scope |
| 14 | Missing key | Omit key on an endpoint requiring it | Validation error; no unintended operation |
| 15 | Empty/malformed key | Invalid key format | Contractual validation response |
| 16 | Same key after completed failure | Retry a rejected operation | Same or documented retry behavior |
| 17 | Duplicate event delivery | Deliver same event more than once | Consumer side effect occurs once where deduplication is required |
| 18 | Multi-instance duplicate | Send same key through different app instances | At most one operation globally within the key scope |

## 11. How to test concurrent duplicate requests using Java

Use `ExecutorService` and `CountDownLatch` to coordinate a group of workers so they start the same API operation together.

Illustrative Java pattern:

```java
ExecutorService executor = Executors.newFixedThreadPool(10);

CountDownLatch ready = new CountDownLatch(10);
CountDownLatch start = new CountDownLatch(1);
CountDownLatch done = new CountDownLatch(10);

List<Future<Response>> results = new ArrayList<>();

String key = "payment-concurrent-test-001";

for (int i = 0; i < 10; i++) {
    results.add(executor.submit(() -> {
        ready.countDown();
        start.await();

        try {
            return createPayment(
                101,
                202,
                5000,
                key
            );
        } finally {
            done.countDown();
        }
    }));
}

ready.await();
start.countDown();
done.await();

for (Future<Response> result : results) {
    Response response = result.get();
    System.out.println(response.getStatusCode());
}

executor.shutdown();
```

The `createPayment` method should send the same payload and the same idempotency key for all workers.

After the requests complete, assert:
- There is at most one payment record for the logical operation.
- There is only one debit/ledger effect.
- The payer's balance changed only once.
- All responses conform to the API contract.
- Responses that indicate success refer to the same operation.

This is a synchronization pattern, not a complete test framework. Add bounded waits, exception handling, HTTP timeouts, executor cleanup in `finally`, response assertions, unique test data, and database verification. Do not share a mutable non-thread-safe request object across worker threads.

## 12. Important failure scenarios

### Scenario A: Server commits but response is lost

Timeline:
1. Client sends request with key K.
2. Server reserves K and processes payment.
3. Database commits payment.
4. Network drops the response.
5. Client retries with K.
6. Server finds completed operation and returns its result.

Expected: one payment only.

### Scenario B: Server crashes during processing

Timeline:
1. Server reserves key K as IN_PROGRESS.
2. Server starts processing.
3. Process crashes.

QA must find out whether the business transaction committed, rolled back, or is in an uncertain state.

Expected design:
- A recoverable state machine.
- No second side effect when the client retries.
- A safe way to reconcile or resume the operation.
- No permanently stuck IN_PROGRESS record without monitoring/recovery.

### Scenario C: Two requests arrive simultaneously

Both requests use key K.

Potential unsafe implementation:
1. A checks key: absent.
2. B checks key: absent.
3. A creates payment.
4. B creates payment.

Correct design:
- Atomically reserve the key, usually using a uniqueness constraint or equivalent atomic operation.
- Only the winning request performs the business operation.
- The other request reads the existing state and follows duplicate/in-progress behavior.

## 13. Idempotency and distributed systems

A request may pass through multiple components:

```text
Mobile App
    |
    v
External NGINX / Load Balancer
    |
    v
API Gateway
    |
    v
Payment Service Instance 1
    |
    v
Idempotency Store / Database
    |
    v
Payment Ledger
    |
    v
Message Broker
    |
    v
Notification Service
```

Important SDET considerations:
- The key must survive retries through the client, gateway, and service layers.
- All application instances must use shared or consistently coordinated idempotency storage.
- A JVM-local map is not sufficient in a multi-instance deployment.
- The database reservation and business side effect need reliable transaction boundaries.
- If an event is published, a transactional outbox or equivalent reliability pattern may be required to avoid a committed payment with a missing event.
- Consumers may need their own deduplication because message brokers can redeliver messages.
- A single HTTP idempotency key does not automatically make every downstream side effect idempotent.

### Important: at-most-once effect vs exactly-once delivery

Networks and distributed systems cannot generally guarantee that a request or message is delivered only once. A client or broker may deliver it more than once.

A practical design often provides an **effectively-once business effect** through durable deduplication, idempotent processing, unique constraints, and transactional state changes. Be precise: do not claim the network delivers a request exactly once.

## 14. Idempotency vs concurrency control

They solve related but different problems.

| Concept | Problem it solves | Example |
|---|---|---|
| Idempotency key | Duplicate submission of the same logical operation | Same payment retried after timeout |
| Atomic conditional update | Conflicting operations trying to modify shared state | Two different withdrawals competing for one balance |
| Optimistic locking | Stale updates | Two users edit the same record version |
| Pessimistic locking | Concurrent access to a protected resource | Transactions lock an account row before update |
| Unique constraint | Duplicate values/records | Prevent two idempotency rows for same scope/key |

A payment system may need all of these. For example, idempotency prevents one payment request from being processed twice, while an atomic balance check protects against two different payments overdrawing the same account.

## 15. What should QA verify in the database?

Example conceptual records:

**Idempotency table**

| scope | key | request fingerprint | status | operation_id |
|---|---|---|---|---|
| customer-101 | payment-test-001 | hash-A | COMPLETED | txn-9001 |

**Payments table**

| payment_id | idempotency key | amount | status |
|---|---|---:|---|
| txn-9001 | payment-test-001 | ₹5,000 | SUCCESS |

**Ledger**

| entry_id | transaction_id | account | entry type | amount |
|---|---|---|---|---:|
| led-1 | txn-9001 | 101 | DEBIT | ₹5,000 |
| led-2 | txn-9001 | 202 | CREDIT | ₹5,000 |

For a single logical transfer, assert:
- One payment operation.
- One debit entry and one corresponding credit entry, according to the ledger model.
- Correct total amount and account references.
- One idempotency record for the key in its scope.
- Repeated requests do not create additional effects.

Do not assume every system uses exactly one row per debit/credit or stores the full response in the idempotency table. Verify the actual data model and business contract.

## 16. Observability and troubleshooting

Capture:
- Idempotency key (or a safe hash/reference to it).
- Request ID for each attempt.
- Transaction/operation ID.
- Correlation/trace ID.
- Attempt number and timestamps.
- Idempotency state transitions.
- Duplicate/replay decision.
- Database uniqueness conflicts.
- Payment and ledger outcomes.

Never log authentication secrets, full payment credentials, or sensitive personal information. Apply appropriate access controls and retention to logs.

When a duplicate payment defect occurs:
1. Find all attempts using the same key.
2. Correlate their request IDs and trace IDs.
3. Check how many idempotency reservations were created.
4. Check how many payment and ledger records were committed.
5. Inspect database uniqueness constraints and transaction boundaries.
6. Review retries at client, gateway, service, and message-consumer layers.
7. Reproduce with synchronized requests across multiple service instances.

## 17. Performance testing idempotency

Test both correctness and performance.

Workloads:
- Many requests with unique keys.
- Many requests with one shared key.
- Mixed new requests and retries.
- Same key requests distributed across multiple application instances.
- High-cardinality key traffic stressing the idempotency store.

Measure:
- Throughput.
- P50/P95/P99 latency.
- Duplicate/replay rate.
- Database unique-constraint conflicts.
- Lock waits and deadlocks.
- Idempotency-store latency.
- Error rate and in-progress duration.
- Storage growth and cleanup/expiry performance.

A correct implementation can still have a bottleneck if every request contends on one hot key or the idempotency store is slow.

## 18. SDET 3 interview questions and answers

### Q1. What is idempotency?

It means repeating the same logical operation does not create additional business side effects. The final intended effect is equivalent to performing the operation once.

### Q2. What is an idempotency key?

It is a unique identifier supplied for one logical API operation. The server uses it to recognize retries and return the original result or operation state without repeating the side effect.

### Q3. Why is idempotency important in payment systems?

A payment may be committed even if the client never receives the response. The client may retry. Idempotency prevents that retry from creating a second debit or payment.

### Q4. What happens if the same key and same payload are sent twice?

The server should process the logical operation at most once and return the original result or documented in-progress response for the duplicate.

### Q5. What if the same key is sent with a different payload?

The server should reject the conflicting reuse according to its contract. It should not silently execute the changed operation under the old key.

### Q6. What if two requests with the same key arrive simultaneously?

The server must atomically claim or insert the key. A uniqueness constraint or equivalent coordination ensures only one request becomes the processor; the other follows duplicate/in-progress handling.

### Q7. How do you test idempotency?

Send the same request multiple times with the same key, then verify API responses and persistent state. Confirm there is only one business operation and one set of side effects.

### Q8. How do you test concurrent idempotency?

Use Java threads or workers synchronized with a barrier/latch. Send identical requests with the same key at the same time, then verify one operation and consistent responses.

### Q9. What is the difference between an idempotency key and a transaction ID?

The idempotency key identifies the client's logical operation, including retries. The transaction ID identifies the business transaction created by the server. Multiple HTTP attempts can map to one transaction ID.

### Q10. Should a retry use the same key?

Yes, if it is a retry of the same logical operation. A genuinely new operation should use a new key.

### Q11. What happens if the server crashes after processing but before responding?

The retry must be reconciled against durable idempotency and transaction state. If the operation committed, the server returns its result rather than executing it again.

### Q12. How long should an idempotency key be stored?

According to the business and API contract. Retention must cover the expected retry window and any relevant reconciliation requirements. After expiry, a reused key may be treated as new, so expiry behavior must be documented and tested.

### Q13. Is idempotency the same as exactly-once delivery?

No. Requests or messages can be delivered more than once. Idempotency and deduplication help ensure the business side effect occurs effectively once.

### Q14. Is idempotency enough to prevent two different payments from overdrawing an account?

No. Idempotency handles duplicate submissions of the same logical operation. Different operations still need atomic balance validation, transaction isolation, locking, or other concurrency controls.

### Q15. How do you test idempotency across multiple instances?

Send retries through the load balancer so they can reach different application instances. Verify all instances share a durable, concurrency-safe idempotency mechanism and only one business operation is created.

### Q16. What database constraint can help?

A unique constraint on the appropriate scope and idempotency key prevents duplicate reservations. The application must handle the uniqueness conflict by loading the existing record and following the API contract.

### Q17. What is an IN_PROGRESS idempotency state?

It indicates that the logical operation has been claimed but has not reached a final state. The API must define what duplicate callers receive and how abandoned operations are recovered.

### Q18. How do you test message redelivery?

Deliver the same logical event more than once to a consumer. Verify the consumer deduplicates it or applies an idempotent state transition so downstream business effects are not repeated.

## 19. Strong SDET 3 interview answer (60–90 seconds)

“Idempotency is a mechanism that prevents duplicate business operations when the same logical API request is retried. It is especially important in payments because the server may process a transaction successfully but the response can be lost due to a network timeout.

We use an idempotency key to identify the logical operation. The client sends the same key for retries, and the backend stores the key along with a request fingerprint, operation status, and result. The key must be reserved atomically, commonly with a database unique constraint, so concurrent duplicate requests cannot both process the payment.

From a QA perspective, I test the first request, an exact retry with the same key, the same key with a modified payload, and the same payload with a new key. I also send multiple concurrent requests with the same key using Java ExecutorService and CountDownLatch.

I validate not only API responses but also payment records, ledger entries, final account balance, and transaction IDs. I additionally test timeout-after-commit, service restart, in-progress requests, key expiry, and retries across multiple application instances.”

## 20. Practical SDET 3 checklist

- [ ] Explain idempotency in simple terms.
- [ ] Explain why network timeouts create uncertain outcomes.
- [ ] Explain the role of the idempotency key.
- [ ] Distinguish same key/same payload from same key/different payload.
- [ ] Distinguish same key from a new key.
- [ ] Understand atomic key reservation and unique constraints.
- [ ] Understand IN_PROGRESS and COMPLETED states.
- [ ] Test exact retries and concurrent duplicates.
- [ ] Test timeout after commit and process restart.
- [ ] Verify payment, ledger, and account state.
- [ ] Test key scope and expiry.
- [ ] Test retries across multiple service instances.
- [ ] Understand message redelivery and consumer deduplication.
- [ ] Explain why idempotency and atomic conditional updates solve different problems.

## 21. Final takeaway

| Concept | Main responsibility |
|---|---|
| Idempotency | Prevent duplicate effects from retries of one logical operation |
| Idempotency key | Identifies that logical operation |
| Request fingerprint | Detects reuse of a key with a changed request |
| Unique constraint | Helps enforce one key reservation within its scope |
| IN_PROGRESS state | Represents an operation currently being processed |
| Stored result | Enables consistent retry responses |
| Atomic conditional update | Protects shared data against competing distinct updates |
| QA concurrency testing | Proves correctness under simultaneous duplicate and distinct requests |

**SDET 3 mindset:** Do not just assert that the retry returns HTTP 200. Prove that the system created one logical payment, applied one debit/credit effect, maintained the correct balance, and returned a consistent result—even when requests arrive simultaneously, the response is lost, or the service restarts.
