# Apache Kafka 

## 1. What is Apache Kafka?

Apache Kafka is a distributed event-streaming platform. Applications use it to publish events, retain them, and allow other applications to read and process them.

In simple terms:

1. A producer creates an event.
2. The producer publishes the event to a Kafka topic.
3. Kafka stores the event in a partition.
4. One or more consumer applications read the event.
5. Consumers process the event independently and track their progress using offsets.

### Banking example

Suppose a customer transfers ₹5,000 from one account to another. After the payment service successfully processes the transfer, it publishes an event:

```json
{
  "eventId": "EVT9001",
  "transactionId": "TXN101",
  "accountId": "ACC101",
  "amount": 5000,
  "currency": "INR",
  "status": "SUCCESS",
  "eventType": "PAYMENT_COMPLETED"
}
```

The event is written to a topic named `payment-events`.

Different applications can consume the same event:

- Notification service sends an SMS.
- Email service sends a confirmation email.
- Analytics service updates reporting data.
- Audit service records the transaction event.
- Fraud detection service evaluates transaction patterns.

```mermaid
flowchart LR
    P[Payment Service] -->|publishes event| K[Kafka: payment-events]
    K --> N[Notification Service]
    K --> E[Email Service]
    K --> A[Analytics Service]
    K --> U[Audit Service]
    K --> F[Fraud Detection Service]
```

**Key benefit:** The payment service does not need to call every downstream service directly. It publishes an event, and consumers process it independently.

Kafka stores events for a configured retention period. Consumers can read at their own pace and, subject to retention and configuration, replay events.

## 2. Why do we need Kafka?

### Without Kafka: synchronous communication

A payment service may call notification, email, analytics, and audit services directly.

```mermaid
flowchart TD
    P[Payment Service] --> N[Notification Service]
    P --> E[Email Service]
    P --> A[Analytics Service]
    P --> U[Audit Service]
```

Potential problems:

- The payment service is tightly coupled to downstream services.
- A slow dependency can increase the payment API response time.
- A downstream outage can complicate payment processing.
- Traffic spikes can overload dependent services.
- Each integration needs its own timeout, retry, and failure-handling logic.

### With Kafka: asynchronous communication

```mermaid
flowchart TD
    P[Payment Service] --> K[Kafka]
    K --> N[Notification Service]
    K --> E[Email Service]
    K --> A[Analytics Service]
    K --> U[Audit Service]
```

Advantages:

- **Loose coupling:** Producers do not need to know the implementation details of consumers.
- **Asynchronous processing:** A producer can publish an event without waiting for every consumer to finish.
- **Buffering:** Kafka retains records while consumers catch up, subject to configured retention and storage.
- **Independent scaling:** Different consumer groups can scale separately.
- **Replay:** Consumers can re-read retained records by changing offsets or using a new group.
- **Throughput:** Partitions enable parallel reads and writes.
- **Fan-out:** Multiple consumer groups can independently process the same topic.

Kafka does not automatically make a complete business workflow reliable. Applications still need appropriate timeouts, retries, idempotency, monitoring, and reconciliation.

## 3. Kafka architecture and terminology

A Kafka deployment is commonly called a **Kafka cluster**. It consists of multiple brokers.

### 3.1 Producer

A producer is an application that publishes records to Kafka.

Example: Payment service publishes a payment-success event.

Producer responsibilities include:

- Choosing a topic.
- Serializing the key and value.
- Selecting a partition, directly or through a partitioner.
- Sending records to brokers.
- Handling acknowledgements, retries, and errors.

### 3.2 Consumer

A consumer is an application that reads records from Kafka.

Example: Notification service consumes payment events and sends notifications.

A consumer controls its read position and, in a consumer group, commits offsets to record progress.

### 3.3 Topic

A topic is a named stream or logical category of records.

Examples:

- `payment-events`
- `account-events`
- `customer-events`
- `beneficiary-events`
- `notification-events`

A topic is split into partitions.

### 3.4 Broker

A broker is a Kafka server that stores partition replicas and handles client requests.

A cluster commonly has multiple brokers. Partitions and their replicas are distributed across brokers for scale and fault tolerance.

### 3.5 Partition

A partition is an ordered, append-oriented log of records within a topic.

Example:

```text
Topic: payment-events

Partition 0: Event A -> Event D -> Event G
Partition 1: Event B -> Event E -> Event H
Partition 2: Event C -> Event F -> Event I
```

Each partition has its own order. Kafka does not provide a global ordering guarantee across all partitions of a topic.

Partitions enable parallel processing and distribution across brokers.

### 3.6 Offset

An offset is a record's position within a partition.

```text
Partition 0
Offset 0 -> Payment A
Offset 1 -> Payment B
Offset 2 -> Payment C
Offset 3 -> Payment D
```

Offsets are partition-specific. Offset 5 in partition 0 is not the same position as offset 5 in partition 1.

Consumers use offsets to track their progress.

### 3.7 Consumer group

A consumer group is a set of consumers that coordinate to consume a topic.

Within a consumer group, a partition is assigned to at most one consumer at a time. Different consumer groups can independently read the same topic.

Example:

```text
Topic: payment-events
Partitions: P0, P1, P2, P3, P4, P5

Consumer group: notification-group
Consumer 1 -> P0, P1
Consumer 2 -> P2, P3
Consumer 3 -> P4, P5
```

A separate `analytics-group` can read all six partitions independently.

### 3.8 Cluster metadata and KRaft

Kafka needs cluster metadata to understand brokers, topics, partitions, and leadership. Modern Kafka releases use KRaft mode for metadata management. Older deployments may use ZooKeeper; ZooKeeper mode is a legacy architecture and should not be assumed for a new deployment.

## 4. Topics, partitions, keys, and ordering

Partitioning is one of the most important Kafka concepts for SDET interviews.

### How does Kafka select a partition?

Common approaches include:

1. **Key-based partitioning:** Records with the same key are generally routed to the same partition by the default partitioning strategy.
2. **No key:** The producer's partitioning strategy distributes records, often using sticky batching behaviour.
3. **Explicit partition:** The producer specifies the partition.
4. **Custom partitioner:** Application-defined logic chooses the partition.

Example record:

```json
{
  "key": "ACC101",
  "value": {
    "transactionId": "TXN101",
    "amount": 5000
  }
}
```

If `accountId` is used as the key, events for `ACC101` will generally go to the same partition, preserving their partition order.

### Why does the key matter?

Suppose an account produces these events:

```text
ACCOUNT_CREATED
ACCOUNT_UPDATED
PAYMENT_INITIATED
PAYMENT_COMPLETED
ACCOUNT_CLOSED
```

If all events use the same account ID as the key and are routed consistently to one partition, a consumer can read them in partition order.

Important limitations:

- Ordering is guaranteed within a partition, not across a topic.
- Consumers must still process records in a way that preserves required business ordering.
- Increasing the partition count can change key-to-partition mapping for future records.
- A very active key can create a hot partition and limit throughput.

### Partitioning test ideas

- Publish multiple records with the same key and verify partition assignment.
- Publish records with different keys and verify distribution behaviour without assuming a specific distribution unless configured.
- Verify required ordering for the same business entity.
- Verify the application handles a partition-count change safely.
- Check for hot partitions and uneven traffic.

## 5. Producers and producer reliability

The producer sends records to a topic partition. Producer configuration influences durability, latency, throughput, and duplicate risk.

### Important producer settings

| Setting | Purpose |
|---|---|
| `bootstrap.servers` | Initial broker addresses used to connect to the cluster |
| `key.serializer` | Converts record keys into bytes |
| `value.serializer` | Converts record values into bytes |
| `acks` | Controls the acknowledgement condition |
| `retries` | Controls retry attempts for eligible failures |
| `enable.idempotence` | Helps prevent duplicate writes caused by producer retries |
| `linger.ms` | Allows a short wait to build batches |
| `batch.size` | Controls the target batch size |
| `compression.type` | Selects record-batch compression |

### Producer acknowledgements (`acks`)

| Setting | Meaning |
|---|---|
| `acks=0` | Producer does not wait for a broker acknowledgement |
| `acks=1` | Leader acknowledges the write |
| `acks=all` | Waits for the required in-sync replica acknowledgements |

For critical events, durability should be designed using replication, `min.insync.replicas`, producer acknowledgements, retries, and idempotence together.

`acks=all` does not mean every configured replica must acknowledge. It applies to the current in-sync replica set (ISR), subject to the minimum ISR requirement.

### Idempotent producer

A producer may retry a request if an acknowledgement is lost. Without suitable safeguards, a retry can create duplicate records.

Kafka's idempotent producer feature uses producer identity and sequence information to prevent duplicate writes caused by producer retries within its supported scope.

This does not make downstream database updates or external API calls automatically idempotent.

## 6. Consumers, consumer groups, and offsets

### Consumer group assignment

Suppose a topic has six partitions.

| Consumers in one group | Typical assignment |
|---:|---|
| 2 | Each consumer receives three partitions |
| 3 | Each consumer receives two partitions |
| 6 | Each consumer receives one partition |
| 8 | Six can be assigned; two remain idle |

The exact assignment depends on the configured partition assignment strategy and group membership, but one partition is assigned to at most one consumer in a group at a time.

**Rule:** Maximum active consumer parallelism for one topic within a consumer group is limited by the number of partitions.

Adding more consumers than partitions does not increase active partition-level parallelism.

### Offset concepts

- **Current position:** The consumer's current read position in a partition.
- **Committed offset:** The recovery position recorded for the consumer group.
- **Auto commit:** The client commits offsets automatically according to configuration.
- **Manual commit:** Application code controls when offsets are committed.

Example:

```text
Partition 0
Offset 100 -> Event A
Offset 101 -> Event B
Offset 102 -> Event C
```

If the consumer processes A and B and then safely commits its progress, it can resume from the committed position after restart.

If it crashes after processing a record but before committing the corresponding offset, that record may be delivered again.

For reliable processing, commit only after processing has safely completed, or use an appropriate transactional pattern.

### Rebalancing

A rebalance occurs when Kafka changes partition assignments in a consumer group. This can happen when:

- A consumer joins or leaves the group.
- A consumer crashes or is considered unavailable.
- Topic partitions change.
- Group membership or subscription changes.

During rebalancing, consumption may pause or be disrupted depending on the assignment strategy and client behaviour.

Test group stability, processing during rebalances, offset correctness, and duplicate handling.

## 7. Consumer lag and scaling

Consumer lag measures how far a consumer group is behind the latest available records. It is usually monitored per partition.

Example:

| Metric | Offset |
|---|---:|
| Latest available position (illustrative) | 10,000 |
| Consumer committed position (illustrative) | 8,000 |
| Approximate lag | 2,000 |

Exact lag calculations depend on offset conventions and monitoring tools, but the operational meaning is the number of records or offset positions the group is behind.

### Why can lag increase?

- Producer publishes faster than consumers process.
- Consumer processing is slow.
- Database writes are slow.
- External APIs are slow or unavailable.
- There are too few partitions for required parallelism.
- Consumers restart frequently or rebalance repeatedly.
- A poison record repeatedly fails.
- Consumer instances have CPU, memory, or I/O bottlenecks.

### How to reduce lag

1. Identify whether consumers are CPU-, memory-, or I/O-bound.
2. Measure processing time and downstream dependency latency.
3. Optimize database writes and external calls.
4. Increase consumer instances up to useful partition parallelism.
5. Increase partitions only after considering ordering, key distribution, and operational impact.
6. Tune polling and batch processing carefully.
7. Handle poison records without blocking progress indefinitely.
8. Monitor lag per partition, not only the aggregate.

Example: If producers publish 10,000 events/second and consumers process 5,000 events/second, backlog will generally grow by approximately 5,000 events/second while those rates persist.

## 8. Replication, leaders, followers, and ISR

Kafka replicates partitions to improve availability and durability.

Example:

```text
Topic: payment-events
Replication factor: 3

Broker 1: Partition 0 — Leader
Broker 2: Partition 0 — Follower
Broker 3: Partition 0 — Follower
```

- **Leader:** Handles normal reads and writes for the partition.
- **Follower:** Replicates records from the leader.
- **Replication factor:** Number of copies of a partition, including its leader.
- **ISR (In-Sync Replicas):** Replicas sufficiently caught up with the leader under Kafka's replication rules.

If a leader broker fails, Kafka may elect an eligible replica as the new leader, depending on the election and replication configuration.

### Important settings

- `replication.factor`
- `min.insync.replicas`
- Producer `acks`

For example, with replication factor 3 and `min.insync.replicas=2`, a producer using `acks=all` requires the configured minimum in-sync replica condition for a write to succeed.

### Failure testing

- Stop a broker hosting a partition leader.
- Verify leader election and partition availability.
- Verify producer behaviour during the outage.
- Verify consumer recovery and offset continuity.
- Verify under-replicated and offline partition metrics.
- Restore the broker and verify replica catch-up.

Do not assume that every broker failure is harmless. The result depends on replication, ISR membership, acknowledgement settings, and availability of eligible replicas.

## 9. Delivery semantics and idempotency

This is a very common Kafka interview topic.

### At-most-once

A record is processed zero or one time.

If an offset is committed before processing completes and the consumer then fails, the record may be skipped after recovery.

### At-least-once

A record is processed one or more times.

If processing succeeds but the offset is not committed before a crash, the record can be read and processed again.

This approach avoids losing progress in many common designs but requires duplicate-safe processing.

### Exactly-once

Kafka supports transactional and exactly-once processing patterns within supported Kafka workflows, such as consuming records, producing results, and committing offsets as part of a Kafka transaction.

Exactly-once effects across an external database, payment gateway, or other independent system require additional design. Common techniques include idempotency keys, transactional outbox/inbox patterns, database constraints, and reconciliation.

| Delivery model | Possible behaviour |
|---|---|
| At-most-once | Records can be lost from the application's processing perspective |
| At-least-once | Records can be processed more than once |
| Exactly-once | Duplicate effects are controlled within the supported transactional boundary |

### Banking example: duplicate payment event

Suppose the same event is delivered twice.

Without idempotency:

```text
TXN101 -> Debit ₹5,000
TXN101 -> Debit ₹5,000 again
```

With durable idempotency:

```text
TXN101 -> Process debit
TXN101 -> Already processed; do not repeat business effect
```

Use a stable transaction or event ID and enforce duplicate detection in the authoritative business system. A consumer-side in-memory check is not sufficient for financial correctness.

## 10. Retries, error handling, and dead-letter topics

A consumer can fail while processing a record.

```mermaid
flowchart TD
    K[Kafka record] --> C[Consumer]
    C --> D[Database update]
    D -->|success| O[Commit offset]
    D -->|transient failure| R[Retry with backoff]
    R -->|success| O
    R -->|retry policy exhausted| DLQ[Dead-letter topic]
```

A **dead-letter queue (DLQ)** or dead-letter topic stores records that cannot be processed successfully after the configured error-handling policy.

### Types of failures

- **Transient:** Temporary database outage, network timeout, rate limit.
- **Permanent:** Invalid payload, unsupported event type, schema violation.
- **Poison record:** A record that repeatedly causes processing to fail.

### Testing retries and DLQ

- Verify retry count and backoff.
- Verify a transient failure eventually succeeds.
- Verify a permanent failure reaches the DLQ according to policy.
- Verify original key, payload, headers, and useful error metadata are preserved.
- Verify failed records do not block unrelated work unnecessarily.
- Verify DLQ replay is safe and observable.
- Verify offsets are committed only according to the intended processing policy.

Retry topics, blocking retries, non-blocking retries, and DLQ routing are application/framework design choices; Kafka does not impose one universal retry strategy.

## 11. Retention, replay, and compaction

Kafka is not simply a traditional queue in which a record disappears as soon as one consumer reads it.

### Retention

Kafka retains records according to topic and broker configuration. Common retention controls include time-based and size-based limits.

A consumer can replay records while they remain available by resetting its offsets or using a new consumer group.

### Log compaction

A compacted topic retains the latest value for each key over time, subject to compaction and tombstone behaviour. It is useful for representing the latest state of an entity.

Example:

```text
Key ACC101 -> balance 1000
Key ACC101 -> balance 1500
Key ACC101 -> balance 1800
```

After compaction, Kafka can retain the latest value for `ACC101` rather than every historical value, although compaction is asynchronous and does not immediately remove all older records.

A tombstone is a record with a key and null value, used to indicate deletion in a compacted topic.

### Testing retention and replay

- Verify records remain available for the configured retention period.
- Verify consumers can replay retained records.
- Verify a new group reads according to its offset reset configuration.
- Verify compacted-topic consumers handle latest values and tombstones correctly.

## 12. Kafka transactions and exactly-once processing

Kafka transactions allow a producer to write records to multiple partitions atomically and support Kafka-to-Kafka processing workflows.

A common consume-transform-produce pattern is:

1. Consume input records.
2. Transform or validate them.
3. Produce output records.
4. Commit consumed offsets as part of the same Kafka transaction.

If the transaction aborts, transactional output records are not visible to `read_committed` consumers.

Important concepts:

- `transactional.id`
- `initTransactions()`
- `beginTransaction()`
- `sendOffsetsToTransaction()`
- `commitTransaction()`
- `abortTransaction()`
- Consumer `isolation.level=read_committed`

Transactions do not automatically include arbitrary external database operations. For database-plus-Kafka consistency, consider the transactional outbox pattern or another architecture that coordinates durable state changes.

## 13. Kafka architecture in a banking workflow

Consider a DBT beneficiary onboarding workflow.

```mermaid
flowchart TD
    APP[Airtel Thanks App] --> API[DBT Backend Service]
    API --> V[Validate Aadhaar / NPCI]
    V --> B[Create Beneficiary]
    B --> P[Publish Kafka event]
    P --> K[beneficiary-events topic]
    K --> N[Notification Service]
    K --> A[Audit Service]
    K --> R[Reporting Service]
```

The backend publishes an event when beneficiary onboarding reaches the relevant business state.

### SDET validations

- Correct event is published after successful onboarding.
- Event contains the correct beneficiary and correlation identifiers.
- Failed onboarding does not publish a false success event.
- Duplicate events do not create duplicate downstream effects.
- Consumers process events correctly.
- Failed processing follows retry or dead-letter handling.
- Event ordering meets the business requirement.
- Consumer lag stays within agreed limits.
- Events are not lost during broker or consumer restarts.
- Sensitive data is not unnecessarily exposed in event payloads or logs.

### Payment event end-to-end example

1. Call the payment API.
2. Verify the API response and business transaction state.
3. Verify the expected event is published to `payment-events`.
4. Validate transaction ID, account ID, amount, currency, and status.
5. Verify the notification consumer receives the event.
6. Verify the notification is processed once from the business perspective.
7. Publish or simulate a duplicate and verify idempotency.
8. Simulate a consumer failure and verify retry behaviour.
9. Verify DLQ behaviour for a permanently invalid event.
10. Verify lag and processing time remain within agreed targets.

## 14. Kafka vs RabbitMQ vs Redis Streams

| Feature | Kafka | RabbitMQ | Redis Streams |
|---|---|---|---|
| Main purpose | Distributed event streaming | Message broker and routing | Stream data structure |
| Data model | Partitioned append log | Exchanges, queues, bindings | Ordered stream entries |
| Retention | Configurable topic retention | Queue lifecycle and acknowledgement behaviour | Configurable trimming/retention |
| Replay | Strong support through offsets | Not typical in standard queue workflows | Supported using stream IDs |
| Parallelism | Partitions and consumer groups | Competing consumers and queue topology | Consumer groups |
| Common use | High-volume event pipelines | Task queues and flexible routing | Lightweight stream processing |

Choose based on throughput, retention, replay, routing, delivery semantics, operational requirements, and system architecture.

## 15. Java producer and consumer examples

The following examples use the Kafka Java client. Add a compatible `kafka-clients` dependency to the project and use a Kafka broker that is reachable at the configured address.

### 15.1 Producer example

```java
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.common.serialization.StringSerializer;

import java.util.Properties;

public class PaymentProducer {
    public static void main(String[] args) {
        Properties properties = new Properties();

        properties.put(
            ProducerConfig.BOOTSTRAP_SERVERS_CONFIG,
            "localhost:9092"
        );
        properties.put(
            ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG,
            StringSerializer.class.getName()
        );
        properties.put(
            ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
            StringSerializer.class.getName()
        );
        properties.put(ProducerConfig.ACKS_CONFIG, "all");
        properties.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, "true");

        try (KafkaProducer<String, String> producer =
                 new KafkaProducer<>(properties)) {

            String payload =
                "{\"transactionId\":\"TXN101\",\"status\":\"SUCCESS\"}";

            ProducerRecord<String, String> record =
                new ProducerRecord<>(
                    "payment-events",
                    "ACC101",
                    payload
                );

            producer.send(record, (metadata, exception) -> {
                if (exception != null) {
                    exception.printStackTrace();
                } else {
                    System.out.printf(
                        "Topic=%s Partition=%d Offset=%d%n",
                        metadata.topic(),
                        metadata.partition(),
                        metadata.offset()
                    );
                }
            });
        }
    }
}
```

The key `ACC101` helps route events for the same account consistently to a partition when using the default key-based partitioning behaviour.

### 15.2 Consumer example

```java
import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.common.serialization.StringDeserializer;

import java.time.Duration;
import java.util.Collections;
import java.util.Properties;

public class PaymentConsumer {
    public static void main(String[] args) {
        Properties properties = new Properties();

        properties.put(
            ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG,
            "localhost:9092"
        );
        properties.put(
            ConsumerConfig.GROUP_ID_CONFIG,
            "payment-test-group"
        );
        properties.put(
            ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG,
            StringDeserializer.class.getName()
        );
        properties.put(
            ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
            StringDeserializer.class.getName()
        );
        properties.put(
            ConsumerConfig.AUTO_OFFSET_RESET_CONFIG,
            "earliest"
        );
        properties.put(
            ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG,
            "false"
        );

        try (KafkaConsumer<String, String> consumer =
                 new KafkaConsumer<>(properties)) {

            consumer.subscribe(Collections.singletonList("payment-events"));

            while (true) {
                ConsumerRecords<String, String> records =
                    consumer.poll(Duration.ofMillis(1000));

                for (ConsumerRecord<String, String> record : records) {
                    System.out.printf(
                        "key=%s value=%s partition=%d offset=%d%n",
                        record.key(),
                        record.value(),
                        record.partition(),
                        record.offset()
                    );

                    // Perform and verify the business processing here.
                }

                // In production, commit only after processing succeeds.
                consumer.commitSync();
            }
        }
    }
}
```

**Important:** This is an educational skeleton. Production code must handle processing exceptions, shutdown, retries, duplicate delivery, and offset commit boundaries carefully. If a batch contains a failed record, blindly committing after the loop can skip work depending on the application's processing design.

## 16. Kafka testing strategy for SDET 3

Kafka testing is not limited to checking whether a message was published. Validate the complete producer-to-consumer workflow.

| Test area | Test scenario | Expected result |
|---|---|---|
| Producer | Publish a valid event | Event is published successfully |
| Payload | Validate event structure | Correct schema and fields |
| Key | Publish records with the same key | Consistent partition routing |
| Partition | Publish records with different keys | Distribution follows configured strategy |
| Consumer | Consume a published event | Correct event is processed |
| Ordering | Publish sequential account events | Required ordering is maintained |
| Duplicate | Deliver the same event twice | No duplicate business operation |
| Offset | Restart the consumer | Processing resumes according to committed offset |
| Retry | Simulate temporary failure | Retry works according to policy |
| DLQ | Simulate permanent failure | Event reaches the DLQ as configured |
| Lag | Increase producer throughput | Lag is measured and controlled |
| Replication | Stop a broker | Availability matches configured guarantees |
| Schema | Publish an incompatible payload | Validation or compatibility policy works |
| Performance | Publish high-volume events | Throughput and latency meet targets |
| Security | Use unauthorized credentials | Access is denied as expected |

### Essential negative scenarios

- Missing required field.
- Invalid JSON or schema.
- Unsupported event type.
- Incorrect event version.
- Null or malformed key.
- Duplicate event ID.
- Out-of-order business event.
- Consumer crash before processing.
- Consumer crash after processing but before offset commit.
- Broker unavailable during produce.
- Database unavailable during consume.
- DLQ unavailable or full.
- Expired or invalid authentication credentials.

### Test data and correlation

Use a unique `eventId` and `transactionId` for each test. Correlate:

- API request and response.
- Producer log.
- Kafka topic, partition, and offset.
- Consumer log.
- Database state.
- Downstream notification or audit record.

Avoid relying only on fixed sleeps. Prefer bounded polling with a timeout and clear diagnostics.

## 17. Failure and troubleshooting scenarios

### Scenario 1: Producer is faster than consumer

Producer publishes 10,000 events/second. Consumer processes 5,000.

**Expected analysis:**

- Lag generally increases by about 5,000 records/second while rates persist.
- Measure consumer processing time.
- Check database and downstream API latency.
- Increase consumers if partition parallelism permits.
- Consider more partitions if justified.
- Monitor lag by partition and throughput.

### Scenario 2: Six partitions and two consumers

Each consumer can receive three partitions, depending on the assignment strategy.

### Scenario 3: Six partitions and eight consumers

At most six consumers can actively own these partitions in the group at a time. Two remain idle.

### Scenario 4: Consumer crashes after processing but before committing offset

The record may be delivered again after restart. The consumer must support idempotent business processing.

### Scenario 5: Payment event is published twice

Use a unique transaction or event ID and durable idempotency checks to ensure the same business operation is not performed twice.

### Scenario 6: Kafka broker goes down

Check replication factor, ISR, leader election, producer acknowledgements, and consumer recovery. Verify whether the application meets its availability and durability requirements.

### Scenario 7: Consumer lag suddenly increases

Investigate:

1. Whether producer throughput increased.
2. Whether consumer instances are healthy.
3. Whether a downstream dependency became slow.
4. Whether rebalances are frequent.
5. Whether one partition is much busier than others.
6. Whether repeated failures or poison records are blocking progress.

### Scenario 8: Events appear out of order

Check whether related events use the same key and partition, whether multiple partitions are involved, and whether application processing is concurrent. Kafka's partition order does not guarantee completion order in a consumer application that processes records asynchronously.

## 18. Performance and monitoring

Important operational metrics include:

| Metric | Why it matters |
|---|---|
| Consumer lag | Measures consumer backlog |
| Messages in/out per second | Measures throughput |
| Produce/fetch request latency | Measures broker response time |
| Under-replicated partitions | Indicates replication health issues |
| Offline partitions | Indicates unavailable partitions |
| ISR shrink/expand | Indicates replica synchronization changes |
| Failed produce requests | Indicates producer or broker problems |
| Consumer processing time | Identifies slow consumers |
| Rebalance count and duration | Detects unstable consumer groups |
| Disk usage and retention | Helps prevent storage exhaustion |
| Request errors and throttling | Identifies capacity or configuration problems |

SDET teams should correlate metrics with application logs, distributed traces, event IDs, and business transaction IDs.

### Performance test dimensions

- Events per second.
- Average and percentile end-to-end latency.
- Payload size.
- Number of partitions.
- Number of brokers.
- Number of consumer instances.
- Replication factor and acknowledgement policy.
- Compression.
- Consumer batch size and processing time.
- Behaviour during traffic spikes and broker failures.

Define service-level targets before testing. Do not label performance as acceptable without agreed throughput, latency, and recovery thresholds.

## 19. SDET Lead test strategy and automation approach

An SDET Lead should define a layered strategy rather than relying on a single end-to-end test.

### Test layers

1. **Unit tests:** Validate event creation, serialization, key selection, and business rules.
2. **Component tests:** Validate producer and consumer integration with a test broker.
3. **Contract tests:** Validate event schema, required fields, compatibility, and versioning.
4. **Integration tests:** Validate producer-to-topic and topic-to-consumer behaviour.
5. **End-to-end tests:** Validate API action through downstream business outcomes.
6. **Resilience tests:** Validate retries, restarts, broker failures, rebalances, and DLQ handling.
7. **Performance tests:** Validate throughput, latency, lag, and recovery under load.

### Automation design recommendations

- Build reusable producer and consumer test utilities.
- Use unique event IDs and isolated test data.
- Avoid sharing consumer groups across unrelated tests.
- Use bounded polling instead of arbitrary sleeps.
- Capture topic, partition, offset, key, headers, and payload in failure reports.
- Clean up test data and topics according to environment policy.
- Keep schema validation separate from business assertion logic.
- Make tests safe to rerun.
- Do not assert a specific partition unless the test config explicitly requires it.
- Ensure CI environments can start and clean up brokers reliably.

### Example automation flow

```text
1. Generate unique transaction ID
2. Call payment API
3. Assert API response
4. Poll payment-events for matching transaction ID
5. Assert event schema and business fields
6. Assert expected key and partition behaviour
7. Verify consumer-side business effect
8. Inject duplicate and verify idempotency
9. Inject transient failure and verify retry
10. Verify permanent failure and DLQ behaviour
11. Capture lag and processing-time metrics
```

### What should an SDET Lead ask the development team?

- What is the event contract and who owns it?
- Which field is used as the partition key, and why?
- What ordering guarantees does the business require?
- What is the expected delivery semantic?
- Where is idempotency enforced?
- When are offsets committed?
- What is the retry policy and backoff?
- What is the DLQ replay procedure?
- What are retention and compaction requirements?
- What are the availability, latency, and throughput targets?
- How are schema changes made safely?
- How are events traced across services?

## 20. Kafka interview questions and answers

### Q1. What is Kafka?

Kafka is a distributed event-streaming platform used to publish, retain, and consume high-volume event streams.

### Q2. What is a topic?

A topic is a named logical stream in which Kafka stores records.

### Q3. What is a partition?

A partition is an ordered log of records within a topic. Partitions enable parallel processing and distribution.

### Q4. What is an offset?

An offset is a record's position within a specific partition.

### Q5. What is a consumer group?

A consumer group is a set of consumers that coordinate to consume topic partitions. Different groups can independently read the same topic.

### Q6. What happens when consumers are fewer than partitions?

Consumers can be assigned multiple partitions.

### Q7. What happens when consumers are more than partitions?

Some consumers remain idle because a partition can be assigned to at most one consumer in a group at a time.

### Q8. What is consumer lag?

It is the distance between the latest available position and the consumer group's progress.

### Q9. What is replication factor?

It defines the number of copies of each partition, including its leader.

### Q10. What is ISR?

ISR stands for In-Sync Replicas. These are replicas sufficiently caught up with the leader according to Kafka's replication rules.

### Q11. What happens when a Kafka broker goes down?

An eligible replica may become the new leader, depending on replication state and election configuration.

### Q12. What is the difference between at-most-once and at-least-once?

At-most-once can lose records from the application's processing perspective. At-least-once can deliver duplicates.

### Q13. How do you handle duplicate messages?

Use stable event or transaction IDs and durable idempotency checks in the business workflow.

### Q14. How do you reduce consumer lag?

Optimize processing, investigate bottlenecks, increase consumers within partition limits, and increase partitions where appropriate.

### Q15. What is a DLQ?

A dead-letter topic stores records that could not be processed successfully after the configured retry and error-handling policy.

### Q16. Does Kafka guarantee ordering?

Kafka guarantees ordering within a partition, not across all partitions in a topic.

### Q17. What is the difference between a topic and a partition?

A topic is a logical stream. A partition is one ordered log within that topic.

### Q18. What is the difference between a producer and a consumer?

A producer publishes records. A consumer reads records.

### Q19. What is `acks=all`?

It means the producer waits for the required acknowledgements from the current in-sync replica set, subject to the minimum ISR condition.

### Q20. Does Kafka delete a message after a consumer reads it?

No. Kafka retains records according to retention and compaction configuration. Consumer progress is tracked using offsets.

### Q21. What is rebalancing?

Rebalancing is the process of redistributing partition assignments among consumers in a group when membership or subscription changes.

### Q22. What is an idempotent producer?

It is a producer configured to prevent duplicate writes caused by retries within Kafka's supported idempotent-producer scope.

### Q23. Does Kafka exactly-once guarantee a payment is never debited twice?

No. Kafka transactions support exactly-once patterns within defined Kafka processing boundaries. External business effects still need idempotency and appropriate transactional design.

### Q24. What is log compaction?

It is a retention policy that keeps the latest value for each key over time, subject to asynchronous compaction and tombstone handling.

### Q25. What is the difference between a committed offset and current position?

Current position is where the consumer is currently reading. Committed offset is the recorded recovery position for the consumer group.

## 21. One-minute interview explanation

> "Apache Kafka is a distributed event-streaming platform used for asynchronous communication between microservices. In a banking application, when a payment is completed, the payment service publishes an event to a Kafka topic. Multiple consumers, such as notification, audit, and analytics services, independently process that event.
>
> Kafka uses producers, topics, partitions, brokers, offsets, and consumer groups to support scalable event processing. Partitions provide parallelism and ordering within each partition, while replication improves fault tolerance.
>
> From an SDET perspective, I validate event publishing, payload correctness, partitioning, ordering, consumer processing, offset management, duplicate handling, retries, DLQ, and consumer lag. I also test broker failures, consumer restarts, schema compatibility, and high-volume event processing."

## 22. Quick revision sheet

| Concept | Remember |
|---|---|
| Producer | Publishes events |
| Consumer | Reads events |
| Topic | Logical event stream |
| Broker | Kafka server |
| Cluster | Group of Kafka brokers |
| Partition | Ordered sequence of records |
| Offset | Record position within a partition |
| Consumer group | Group of cooperating consumers |
| Replication | Copies partition data |
| Leader | Handles normal partition reads and writes |
| Follower | Replicates leader data |
| ISR | In-sync replicas |
| Lag | Consumer backlog |
| DLQ | Stores records that failed configured processing |
| `acks` | Producer acknowledgement setting |
| Retention | How long records are retained |
| Compaction | Retains latest values by key over time |
| Rebalancing | Reassignment of partitions |
| Idempotency | Safe handling of repeated operations |
| Transaction | Atomic Kafka writes and supported offset operations |

---

## Final advice for an SDET 3 / SDET Lead

Do not prepare Kafka only as a list of definitions. Be ready to explain what happens when a producer retries, a consumer crashes, a broker goes down, offsets are committed incorrectly, duplicate payment events arrive, or consumer lag grows.

The strongest interview answers connect Kafka internals to business correctness: **no lost critical events, no duplicate business effects, correct ordering where required, observable failures, and predictable recovery.**
