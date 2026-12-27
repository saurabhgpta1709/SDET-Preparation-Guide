# Atomic Conditional Update & Concurrency Testing 

## 1. What is concurrency?

Concurrency means multiple requests or operations execute during overlapping time periods and compete for shared resources.

Example: a bank account has ₹10,000. Two withdrawal requests arrive almost simultaneously:

- Request A wants to withdraw ₹7,000.
- Request B wants to withdraw ₹6,000.

The combined withdrawal is ₹13,000, which is greater than the available balance. The expected result is that only one withdrawal succeeds and the other is rejected for insufficient funds.

If both requests read the same old balance before either writes, both may independently decide that the withdrawal is allowed. This is a **race condition**.

### 1.1 Race-condition timeline

| Step | Request A | Request B |
|---|---|---|
| 1 | Reads balance ₹10,000 | |
| 2 | | Reads balance ₹10,000 |
| 3 | Checks ₹10,000 >= ₹7,000 | |
| 4 | | Checks ₹10,000 >= ₹6,000 |
| 5 | Writes result ₹3,000 | |
| 6 | | Writes result ₹4,000 |

Depending on the implementation, the system could approve both requests, lose one update, or produce an incorrect balance. The key defect is that both decisions were based on stale state.

## 2. What is an Atomic Conditional Update?

An **Atomic Conditional Update** checks a condition and changes a database record as one indivisible database operation.

Instead of:
1. Read the balance.
2. Check whether the balance is sufficient in application code.
3. Update the balance in a separate operation.

Use one conditional statement:

```sql
UPDATE accounts
SET balance = balance - 7000
WHERE account_id = 101
  AND balance >= 7000;
```

The database evaluates the predicate and applies the update under its concurrency-control rules. Conflicting updates to the same row are coordinated by the database.

### 2.1 How the two withdrawals behave

Initial balance: ₹10,000.

Request A:

```sql
UPDATE accounts
SET balance = balance - 7000
WHERE account_id = 101
  AND balance >= 7000;
```

If it is applied first:
- Predicate is true: ₹10,000 >= ₹7,000.
- New balance is ₹3,000.
- One row is updated.

Request B:

```sql
UPDATE accounts
SET balance = balance - 6000
WHERE account_id = 101
  AND balance >= 6000;
```

After the first update commits:
- Predicate is false: ₹3,000 >= ₹6,000.
- No row is updated.
- The application reports insufficient funds.

Final result: one successful withdrawal, one rejected withdrawal, balance ₹3,000.

**Important:** A conditional update makes this single row update atomic. A multi-step business workflow may still require a database transaction, idempotency, an outbox, a saga, or other coordination.

### 2.2 How should the application interpret the result?

For a single-row update:

- `rows_updated = 1`: The condition matched and the update was applied.
- `rows_updated = 0`: No row matched. This may mean insufficient balance, unknown account, or another predicate was false.
- SQL error / transaction failure: The operation failed; it should not be reported as successful.

The application may need a follow-up read or a carefully designed result model to distinguish “account not found” from “insufficient funds.” Do not assume zero updated rows always means insufficient funds.

## 3. Unsafe read-then-write vs safe conditional update

### 3.1 Unsafe pattern

```java
Account account = repository.findById(accountId);

if (account.getBalance() >= amount) {
    account.setBalance(account.getBalance() - amount);
    repository.save(account);
}
```

Why this can fail:
- Two requests can read the same balance.
- Both checks can pass.
- Each request can write a value derived from stale state.
- One update may overwrite the other (lost update), or both business operations may be accepted incorrectly.

### 3.2 Safer pattern

```sql
UPDATE accounts
SET balance = balance - :amount
WHERE account_id = :accountId
  AND balance >= :amount;
```

Application logic:

```java
int updatedRows = repository.withdraw(accountId, amount);

if (updatedRows == 1) {
    return WithdrawalResult.success();
}

return WithdrawalResult.rejected();
```

Validate inputs too:
- Amount must be positive.
- Account must be eligible for withdrawal.
- Currency and precision must be valid.
- Account status and applicable limits must be checked.
- The operation must be auditable.

For a real banking system, balance changes and the corresponding ledger entry should be committed consistently. Updating only a displayed balance without a reliable ledger is not sufficient.

## 4. Related concurrency-control techniques

Atomic conditional update is one technique. Know how it differs from the following.

### 4.1 Pessimistic locking

The database locks a row so another transaction cannot modify it in a conflicting way until the lock is released.

Example:

```sql
BEGIN;

SELECT balance
FROM accounts
WHERE account_id = 101
FOR UPDATE;

-- Validate balance and perform the update.

UPDATE accounts
SET balance = balance - 7000
WHERE account_id = 101;

COMMIT;
```

The row lock serializes competing transactions. The application must handle transaction duration, deadlocks, lock timeouts, and rollback correctly.

Use when:
- Contention is expected.
- The business operation requires reading and then making a decision while protecting the row.
- The transaction can be kept short.

Risks:
- Blocking and reduced throughput.
- Deadlocks if locks are acquired in inconsistent order.
- Long-running transactions holding locks.

### 4.2 Optimistic locking

Optimistic locking uses a version column. The update succeeds only if the version has not changed since the record was read.

Example table fields:

```text
account_id | balance | version
101        | 10000   | 5
```

Update:

```sql
UPDATE accounts
SET balance = 3000,
    version = version + 1
WHERE account_id = 101
  AND version = 5;
```

If another request already updated version 5 to version 6, this update affects zero rows. The application detects a conflict and may reload, revalidate, and retry according to business rules.

Use when:
- Conflicts are relatively uncommon.
- You want to avoid holding locks for long periods.
- The application can safely handle a conflict response.

### 4.3 Compare the approaches

| Technique | How it works | Typical conflict behavior |
|---|---|---|
| Atomic conditional update | Predicate and update in one SQL statement | Database serializes conflicting row updates; later predicate is evaluated against the applicable row state |
| Pessimistic lock | Lock row before read/decision/write | Other conflicting transactions wait or time out |
| Optimistic lock | Update only if version is unchanged | One writer succeeds; stale writer detects conflict |
| Serializable transaction | Database enforces serializable behavior for the transaction | Transaction may wait or abort and require retry |

Exact behavior depends on database engine and isolation level. Know the database used by your system before making claims about its locking and retry semantics.

## 5. Database transaction and ACID concepts

A transaction groups related database operations into one logical unit.

**ACID:**
- **Atomicity:** All operations in the transaction commit, or the transaction rolls back.
- **Consistency:** Constraints and business invariants remain valid.
- **Isolation:** Concurrent transactions do not observe invalid intermediate states according to the selected isolation level.
- **Durability:** Committed changes survive failures according to the database's durability guarantees.

Example: a transfer between two accounts should debit one account and credit the other within a consistent transaction when both accounts are in the same database.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 2000
WHERE account_id = 101
  AND balance >= 2000;

-- Application must verify exactly one row was updated.
-- If not, ROLLBACK and reject the transfer.

UPDATE accounts
SET balance = balance + 2000
WHERE account_id = 202;

COMMIT;
```

The application must check the debit result before committing. If the debit did not update exactly one row, it must roll back the transaction. Also validate the destination account and any business constraints.

For transfers across separate services or databases, a single local SQL transaction cannot provide atomicity across the whole system. Patterns such as sagas, transactional outbox, and compensating actions may be needed.

## 6. Isolation levels and anomalies

Understand the common isolation levels:

| Isolation level | General idea | Possible anomalies (database-dependent details) |
|---|---|---|
| Read Uncommitted | May permit reading uncommitted changes | Dirty reads and other anomalies |
| Read Committed | Reads only committed data | Non-repeatable reads and, depending on engine, phantoms |
| Repeatable Read | Protects repeated reads of rows in a transaction | Phantom behavior and write-skew details depend on implementation |
| Serializable | Results should be equivalent to some serial execution | Transactions may abort and need retry |

Important anomaly definitions:

- **Dirty read:** A transaction reads another transaction's uncommitted change.
- **Non-repeatable read:** A row read twice in one transaction has different committed values.
- **Phantom read:** Repeating a predicate query returns a different set of rows because another transaction inserted or deleted matching rows.
- **Lost update:** One write overwrites another update based on stale data.
- **Write skew:** Concurrent transactions each make a decision based on a consistent snapshot, and their combined writes violate a business invariant.

Do not assume every database implements each isolation level identically. For example, PostgreSQL's Repeatable Read uses snapshot isolation and prevents some anomalies that the SQL standard permits, but write skew can still be relevant. Serializable transactions can fail with serialization errors that applications must handle.

## 7. What is concurrency testing?

Concurrency testing verifies that an application behaves correctly when multiple users, threads, requests, or services access and modify shared data at the same time.

The goal is not just to send many requests. The goal is to verify **business invariants under contention**.

Examples:
- Account balance never becomes negative.
- A withdrawal is not approved beyond available funds.
- A payment is not processed twice for the same idempotency key.
- Inventory never drops below zero.
- A coupon or one-time benefit is not redeemed more times than allowed.
- A booking cannot allocate the same seat to two customers.
- Updates do not disappear due to lost updates.

## 8. How QA should test concurrency — step by step

### Step 1: Identify shared resources

Find the data that concurrent operations can change:
- Account balance.
- Wallet balance.
- Inventory quantity.
- Booking seat or slot.
- Payment status.
- Coupon redemption count.
- User profile or order version.

### Step 2: Define business invariants

An invariant is a rule that must always remain true.

Examples:

```text
Account balance >= 0
Successful withdrawals <= available funds
One payment idempotency key -> at most one business transaction
Inventory quantity >= 0
One seat -> at most one confirmed booking
Debits = credits for a completed internal transfer
```

These are stronger assertions than checking only HTTP 200 responses.

### Step 3: Establish known initial data

Use isolated test data:
- Create a dedicated account or inventory item.
- Set a known starting balance or quantity.
- Record the initial database state.
- Ensure no unrelated test is modifying the same data.
- Use unique test identifiers and clean up safely.

### Step 4: Generate requests simultaneously

Use parallel workers or threads and coordinate them with a barrier/latch so requests begin together.

For example:
- Initial balance: ₹10,000.
- 10 concurrent requests.
- Each requests withdrawal of ₹2,000.

Expected:
- At most 5 successful withdrawals.
- Total successful debit = ₹10,000.
- Final balance = ₹0.
- No negative balance.
- All other requests receive a documented business rejection.

Do not rely on starting threads in a loop as proof that requests overlapped. Use a synchronization barrier and measure actual request start times.

### Step 5: Verify API responses

For every request, capture:
- Request ID.
- Idempotency key, if applicable.
- HTTP status.
- Business response code.
- Start and end timestamps.
- Response body.
- Correlation or trace ID.

Validate both successful and rejected responses.

### Step 6: Verify database state

After all operations have completed:
- Read the final balance or inventory.
- Count successful business transactions.
- Sum ledger debits and credits.
- Check for duplicate transaction records.
- Check that rejected requests did not mutate data.
- Verify status transitions and audit history.

Do not validate only the API response. A service can return an error after committing a database change, or return success while a downstream update has failed.

### Step 7: Repeat and vary the workload

Run the same test repeatedly with:
- Different concurrency levels.
- Different amounts.
- Different request ordering.
- Different account or resource identifiers.
- Backend latency.
- Database contention.
- Instance restarts and transient network failures.

Intermittent race conditions may not reproduce on every run.

## 9. Banking example: detailed concurrency test

Initial account balance = ₹10,000.

Five simultaneous withdrawal requests each request ₹3,000.

Total requested = ₹15,000.

Expected:
- Three withdrawals succeed.
- Two withdrawals fail for insufficient funds.
- Final balance = ₹1,000.
- Successful debit total = ₹9,000.
- No duplicate ledger entries.
- No negative balance.

| Scenario | Concurrent requests | Expected successful requests | Expected final balance |
|---|---:|---:|---:|
| 5 x ₹3,000; initial ₹10,000 | 5 | 3 | ₹1,000 |
| 10 x ₹2,000; initial ₹10,000 | 10 | 5 | ₹0 |
| 20 x ₹1,000; initial ₹10,000 | 20 | 10 | ₹0 |
| 10 x ₹1,500; initial ₹10,000 | 10 | 6 | ₹1,000 |

The last row is important: six withdrawals total ₹9,000, leaving ₹1,000; a seventh would exceed the starting balance.

## 10. Concurrency test scenarios QA should cover

| Test scenario | Test action | Expected result |
|---|---|---|
| Simultaneous withdrawals | Multiple withdrawals against one account | Successful total never exceeds available funds |
| Simultaneous deposits | Many deposits to one account | All valid deposits reflected exactly once |
| Deposit and withdrawal together | Run both against the same account | Final balance matches all successful operations |
| Duplicate payment request | Submit same request/key concurrently | At most one business payment is created |
| Inventory race | Two buyers try to buy the final item | Only one reservation/order succeeds |
| Seat booking race | Two users book the same seat | Only one confirmed booking |
| Coupon redemption | Concurrently redeem a one-use coupon | Coupon is consumed only once |
| Concurrent profile update | Two updates modify same version | Conflict or defined merge behavior; no silent lost update |
| Account closure vs withdrawal | Run both operations together | State transition rules are enforced |
| Timeout and retry | Client times out and retries | No duplicate side effect when idempotency is required |
| Service restart | Restart service during concurrent workload | No partial or corrupt committed state |
| Database contention | Increase requests against a hot row | Correctness maintained; latency and errors measured |

## 11. How to implement concurrent API tests in Java

A basic Java example using `ExecutorService` and `CountDownLatch`:

```java
ExecutorService executor = Executors.newFixedThreadPool(10);

CountDownLatch ready = new CountDownLatch(10);
CountDownLatch start = new CountDownLatch(1);
CountDownLatch done = new CountDownLatch(10);

List<Future<Response>> results = new ArrayList<>();

for (int i = 0; i < 10; i++) {
    results.add(executor.submit(() -> {
        ready.countDown();
        start.await();

        try {
            return withdraw(2000);
        } finally {
            done.countDown();
        }
    }));
}

// Wait until all workers are ready.
ready.await();

// Release all workers together.
start.countDown();

// Wait for all requests to finish.
done.await();

for (Future<Response> result : results) {
    Response response = result.get();
    System.out.println(response.getStatusCode());
}

executor.shutdown();
```

This is a synchronization pattern, not a complete production test. Add:
- Connection and read timeouts.
- Exception handling and test failure reporting.
- Response/body assertions.
- A unique request ID per request.
- Controlled test data setup and cleanup.
- A final database/ledger invariant check.
- A bounded wait and executor shutdown in a `finally` block.

The `withdraw()` method should call the real API using the test framework's HTTP client. Avoid sharing a mutable, non-thread-safe request object across workers.

## 12. Example API concurrency test design

Assume endpoint:

```http
POST /api/accounts/101/withdraw
Content-Type: application/json
```

Request body:

```json
{
  "amount": 2000,
  "currency": "INR",
  "idempotencyKey": "withdraw-test-001"
}
```

For a test of distinct withdrawals, each independent business operation should use a distinct idempotency key. Reusing the same key tests idempotency, not ordinary competing withdrawals.

Example test structure:

```java
@Test
void concurrentWithdrawalsShouldNotOverdrawAccount() throws Exception {
    createAccount(101, 10000);

    List<WithdrawalResponse> responses =
            executeConcurrently(10, () -> withdraw(101, 2000, uniqueKey()));

    long successCount = responses.stream()
            .filter(WithdrawalResponse::isSuccessful)
            .count();

    BigDecimal finalBalance = getBalanceFromDatabase(101);

    assertEquals(5, successCount);
    assertEquals(new BigDecimal("0.00"), finalBalance);
    assertTrue(finalBalance.compareTo(BigDecimal.ZERO) >= 0);
    assertEquals(5, countSuccessfulLedgerEntries(101));
}
```

This is illustrative pseudocode: adapt response parsing, transaction status, currency precision, and repository/database access to the actual framework. In an API automation suite, prefer a supported test-only verification interface or read-only database assertion rather than letting test code alter production state.

## 13. Idempotency vs atomic conditional update

These solve different problems.

### Atomic conditional update

Protects a shared data update from conflicting concurrent operations.

Example: two different withdrawal requests compete for the same balance. The conditional update ensures the balance cannot be overdrawn.

### Idempotency

Prevents the same logical operation from being applied more than once when a client retries or submits duplicates.

Example: a client sends a payment request, the server processes it, but the response is lost. The client retries with the same idempotency key. The server should return the original result or equivalent outcome without creating another payment.

### Test both

1. Send two different withdrawal requests concurrently, with different idempotency keys. Verify the balance invariant.
2. Send the same payment request concurrently with the same idempotency key. Verify at most one payment is created and all duplicate callers receive a consistent result.
3. Reuse the same key with a different payload. Verify the API rejects the conflicting reuse according to the contract.

Idempotency-key storage itself must be concurrency-safe. A common implementation uses a unique database constraint on the key within the correct scope.

## 14. Distributed systems: concurrency across multiple service instances

Concurrency issues become more challenging when requests reach different application instances.

Example:

```text
                  Load Balancer
                  /           \
                 v             v
           App Instance 1  App Instance 2
                 \             /
                  \           /
                   v         v
                    Database
```

A Java `synchronized` block or in-memory lock in Instance 1 does not protect data being modified by Instance 2.

Therefore:
- Do not rely only on in-process synchronization for shared distributed data.
- Use database constraints, atomic updates, transactions, or an appropriate distributed coordination mechanism.
- Validate behavior with requests distributed across multiple application instances.
- Test service restarts and lock-owner failures if distributed locks are used.

### Distributed lock considerations

A distributed lock can coordinate access across instances, but it introduces its own failure cases:
- Lock expiration while work is still running.
- Process pauses or network partitions.
- Two owners believing they hold a lock.
- Lock release by a process that no longer owns it.

Where appropriate, use lease ownership tokens and fencing tokens, and keep the critical section short. A database invariant or conditional update is often simpler and safer than introducing a distributed lock.

## 15. Performance vs correctness

Concurrency testing has two separate goals:

**Correctness**
- No lost updates.
- No duplicate business operations.
- No negative balances.
- No oversold inventory.
- No invalid state transitions.

**Performance**
- Throughput under concurrent load.
- P95/P99 latency.
- Database lock wait time.
- Deadlock and transaction retry rate.
- Connection pool utilization.
- CPU and memory usage.
- Error rate under saturation.

A system that returns correct results but takes 30 seconds under modest contention may have a performance defect. A system that responds quickly but corrupts balances has a correctness defect. Both matter.

## 16. Common concurrency bugs

### Race condition
Outcome depends on the timing/interleaving of concurrent operations.

### Lost update
One write overwrites another because it was based on stale data.

### Dirty read
A transaction reads another transaction's uncommitted change.

### Deadlock
Two or more transactions wait on locks held by each other, so none can proceed. The database typically aborts one transaction.

### Duplicate processing
The same logical request is processed more than once, often due to retries or missing idempotency.

### Write skew
Two transactions read overlapping state and update different rows, but their combined changes violate a shared business rule.

## 17. How to test deadlocks

Example:
- Transaction A locks Account 1, then requests Account 2.
- Transaction B locks Account 2, then requests Account 1.

Each transaction waits for the lock held by the other.

QA should:
1. Create two transactions with controlled synchronization.
2. Make them acquire resources in opposite order.
3. Trigger the conflicting operations.
4. Verify the database detects and resolves the deadlock by aborting one transaction.
5. Verify the application handles the deadlock/rollback safely.
6. Verify the aborted operation can be retried when appropriate.
7. Verify no partial business update remains.

A common mitigation is to acquire locks in a consistent order and keep transactions short.

## 18. How to investigate a concurrency defect

When a defect is reported:

1. Capture all request IDs, idempotency keys, timestamps, and correlation IDs.
2. Reproduce with a controlled concurrency level.
3. Compare API responses with database rows and ledger entries.
4. Inspect transaction boundaries and isolation level.
5. Look for read-then-write logic, missing conditions, missing constraints, or stale versions.
6. Check database lock waits, deadlocks, and transaction retries.
7. Determine whether the request was retried by the client, gateway, proxy, or service.
8. Verify the fix under repeated concurrent runs and across multiple app instances.

Do not conclude that a race condition exists solely because two requests had close timestamps. Prove the conflicting interleaving or demonstrate an invariant violation.

## 19. SDET 3 interview questions and answers

### Q1. What is an Atomic Conditional Update?

It checks a condition and updates a database row as one atomic statement. For example, debit an account only when the current balance is greater than or equal to the withdrawal amount.

### Q2. How does it prevent a race condition?

Competing updates to the same row are coordinated by the database. The condition is evaluated as part of the update, so a later withdrawal sees the applicable updated row state rather than relying on an earlier application-side read.

### Q3. What is the difference between atomic update and optimistic locking?

An atomic conditional update uses a business predicate such as `balance >= amount`. Optimistic locking uses a version value to detect whether the row changed since it was read. Both can prevent stale writes, but they express different conflict rules.

### Q4. How would you test two simultaneous withdrawals?

Set a known balance, send synchronized requests with distinct operation identifiers, assert the number and amount of successful withdrawals, and verify the final balance and ledger entries directly.

### Q5. How do you know your concurrency test actually ran concurrently?

Use a barrier or latch to release workers together, record request start/end times, and verify overlapping execution in application or trace data. A loop that submits tasks does not by itself guarantee simultaneous execution.

### Q6. What is a lost update?

It occurs when concurrent operations read the same old value and one write overwrites another, causing a valid update to disappear.

### Q7. What is optimistic locking?

The update includes a version predicate. If another transaction has changed the version, the stale update affects zero rows and the application handles the conflict.

### Q8. What is pessimistic locking?

A transaction obtains a database lock before reading or changing the protected row. Other conflicting transactions wait or fail according to timeout and database behavior.

### Q9. What is idempotency?

Repeating the same logical request produces no additional side effect. It is essential for safely handling retries in payments and other critical APIs.

### Q10. How do you test duplicate payment requests?

Send concurrent requests with the same idempotency key and payload. Verify that at most one payment and one corresponding ledger effect are created, and duplicate callers receive a consistent result.

### Q11. Why is Java synchronized insufficient in microservices?

It coordinates threads only within the relevant JVM/process. It cannot protect shared state across multiple application instances. Use database-level or distributed coordination.

### Q12. What is a deadlock?

Two or more transactions wait on resources held by each other. The database typically detects the cycle and aborts one transaction.

### Q13. What is write skew?

Two transactions read a consistent snapshot and update different rows, but their combined changes violate a shared business invariant. A suitable constraint, locking strategy, or serializable isolation may be needed.

### Q14. What metrics do you monitor during concurrency testing?

Throughput, P95/P99 latency, error rate, lock wait time, deadlocks, transaction retries, connection pool saturation, CPU, memory, and database utilization.

### Q15. How would you test concurrency across multiple application instances?

Distribute concurrent requests through the load balancer so they reach different instances. Verify that correctness is maintained using shared database state, and do not rely on in-memory synchronization.

### Q16. What should happen if the API times out but the database transaction commits?

A retry must not create a second business operation. Use idempotency and query/reconcile the operation's status using its stable identifier.

### Q17. Is HTTP 200 enough to prove a concurrency test passed?

No. Verify business outcomes and persistent state, including final balances, transaction counts, ledger totals, uniqueness, and invariants.

### Q18. What is the difference between concurrency and parallelism?

Concurrency means multiple operations make progress during overlapping periods. Parallelism means operations execute at the same instant on multiple execution resources. A concurrency test may involve parallel execution, but the terms are not identical.

## 20. Strong SDET 3 interview answer (60–90 seconds)

“Concurrency testing is important when multiple requests access or update the same shared resource. For example, if an account has ₹10,000 and two simultaneous withdrawals request ₹7,000 and ₹6,000, the system must not approve both.

I would first identify the business invariant, such as the account balance must never become negative. At the implementation level, one safe approach is an atomic conditional update: deduct the amount only when the current balance is sufficient. The database evaluates the condition and update together.

From QA's perspective, I would create controlled test data, synchronize multiple API requests using Java ExecutorService and CountDownLatch, and execute them through the actual application path. I would validate each response and then verify the final database balance, successful transaction count, and ledger entries.

I would also test duplicate requests with idempotency keys, optimistic or pessimistic locking behavior where used, deadlocks, timeouts, retries, and requests distributed across multiple service instances. Finally, I would measure latency, throughput, lock waits, and error rates under contention.”

## 21. Practical SDET 3 checklist

- [ ] Explain concurrency, race conditions, and parallelism.
- [ ] Explain atomic conditional update with SQL.
- [ ] Identify the unsafe read-check-write pattern.
- [ ] Explain rows-affected handling.
- [ ] Explain ACID and transaction boundaries.
- [ ] Compare optimistic and pessimistic locking.
- [ ] Understand isolation levels and common anomalies.
- [ ] Define business invariants before writing tests.
- [ ] Build synchronized concurrent API tests in Java.
- [ ] Validate persistent state, not only API responses.
- [ ] Test idempotency and duplicate requests.
- [ ] Test multi-instance behavior.
- [ ] Test deadlocks, timeouts, retries, and recovery.
- [ ] Measure throughput, latency, lock waits, and error rates.

## 22. Final takeaway

| Concept | What it protects |
|---|---|
| Atomic conditional update | A condition and row update performed together |
| Database transaction | A group of related database operations |
| Optimistic locking | Stale writes using version checks |
| Pessimistic locking | Conflicting access using database locks |
| Idempotency | Duplicate execution of the same logical request |
| Concurrency testing | Correctness of business invariants under overlapping operations |
| Distributed coordination | Shared-state correctness across multiple service instances |

**The SDET 3 mindset:** Do not stop at “I sent 100 parallel requests and got responses.” Prove that the system preserved its business invariants, persistent data, and transaction history under concurrency.
