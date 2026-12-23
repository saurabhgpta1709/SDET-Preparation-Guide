# Monolithic vs Microservices Architecture – Complete Guide

## 1. Introduction

Understanding Monolithic and Microservices architecture is important for an experienced SDET because you need to understand how applications work, how components communicate, where failures occur, and how to test the complete system.

## 2. What is Monolithic Architecture?

Monolithic Architecture is a software architecture in which the entire application is developed, packaged and deployed as a **single application or unit**.

All business functionalities are part of the same codebase and generally run within the same application process.

For example, a banking application may contain:

- Authentication module
- User management module
- Account management module
- Payment module
- Transaction module
- Notification module

All these modules are part of one application.

### Architecture diagram

```text
             Banking Application
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
 Authentication   Account       Payment
    Module         Module        Module
       |             |             |
       +-------------+-------------+
                     |
                     v
                 Transaction
                    Module
                     |
                     v
                Notification
                   Module
                     |
                     v
                  Database
```

In this architecture, all modules are packaged and deployed together.

### Real-world example

Suppose a user wants to transfer ₹1,000 from one account to another.

The following operations happen inside the same application:

1. Authentication module validates the user.
2. Account module checks the account balance.
3. Payment module processes the transfer.
4. Transaction module records the transaction.
5. Notification module sends an SMS.

All these modules execute within the same application.

### Example using Java Spring Boot

A simplified project structure might look like this:

```text
banking-application/
│
├── src/main/java/
│   │
│   ├── controller/
│   │   ├── AuthController.java
│   │   ├── AccountController.java
│   │   └── PaymentController.java
│   │
│   ├── service/
│   │   ├── AuthService.java
│   │   ├── AccountService.java
│   │   └── PaymentService.java
│   │
│   ├── repository/
│   │   ├── UserRepository.java
│   │   ├── AccountRepository.java
│   │   └── PaymentRepository.java
│   │
│   └── BankingApplication.java
│
└── pom.xml
```

All these modules are generally packaged into one deployable artifact, such as a JAR or WAR.

### 2.1 How Monolithic Architecture Works

```text
Client (Mobile Application)
             |
             v
       HTTP Request
             |
             v
     Banking Application
             |
      +------+------+
      |      |      |
      v      v      v
     Auth  Account Payment
      |      |      |
      +------+------+
             |
             v
          Database
             |
             v
       HTTP Response
             |
             v
           Client
```

Step-by-step:

1. Client sends an API request.
2. Application receives the request.
3. Authentication module validates the user.
4. Business logic executes.
5. Database operations happen.
6. Application generates the response.
7. Client receives the response.

Communication between modules generally happens through internal method calls rather than network-based API calls.

### 2.2 Advantages of Monolithic Architecture

1. **Simple development:** All modules are in one codebase, making development straightforward for smaller applications.
2. **Easy deployment:** You deploy one application rather than managing multiple independent services.
3. **Easier debugging initially:** Developers can debug the complete application using one process and common logs.
4. **Easier testing setup:** Integration testing can be simpler because modules are deployed together.
5. **Less infrastructure complexity:** You may not need service discovery, inter-service networking or distributed tracing.

### 2.3 Disadvantages of Monolithic Architecture

1. **Difficult scalability:** You generally need to scale the entire application rather than just one busy module.
2. **Deployment dependency:** Even if you modify only the payment module, you generally need to rebuild and deploy the entire application.
3. **Tight coupling:** Changes in one module can affect other modules if they share dependencies or internal interfaces.
4. **Difficult maintenance as the application grows:** Understanding and maintaining the complete application can become challenging.
5. **Single deployment failure impact:** A failure in a critical shared component can affect the entire application.

A monolith does not automatically mean that every error brings down the entire application. Proper exception handling and process isolation still matter.

---

## 3. What is Microservices Architecture?

Microservices Architecture is an architectural approach in which an application is divided into multiple smaller, independent services.

Each service handles a specific business functionality and can generally be developed, deployed and scaled independently.

For example, a banking application may have:

- Authentication Service
- User Service
- Account Service
- Payment Service
- Transaction Service
- Notification Service

Each service can have its own codebase, deployment lifecycle and data ownership.

### Architecture diagram

```text
                Mobile Application
                        |
                        v
                    API Gateway
                        |
       +----------------+----------------+
       |                |                |
       v                v                v
  Auth Service    Account Service   Payment Service
       |                |                |
       v                v                v
    Auth DB          Account DB        Payment DB
                                         |
                                         v
                                  Transaction Service
                                         |
                                         v
                                   Transaction DB

                        |
                        v
                Notification Service
                        |
                        v
                 Notification DB
```

In this architecture, services are separate deployable units.

### Real-world example

Suppose a user transfers ₹1,000.

1. Client sends the request to API Gateway.
2. API Gateway routes the request to Payment Service.
3. Payment Service validates the request.
4. Account Service checks the available balance.
5. Payment Service coordinates transaction processing.
6. Transaction Service records transaction details.
7. Kafka event is published.
8. Notification Service consumes the event and sends an SMS.

Different services handle different responsibilities.

### 3.1 How Microservices Communicate

Microservices generally communicate in two major ways.

#### A. Synchronous Communication

One service directly calls another service and waits for its response.

```text
Payment Service
       |
       | REST API Request
       v
Account Service
       |
       | Checks account balance
       v
Account Service Response
       |
       v
Payment Service continues
```

Example API:

```http
GET /api/accounts/12345/balance
Authorization: Bearer token123
```

Response:

```json
{
  "accountId": "12345",
  "balance": 25000,
  "currency": "INR"
}
```

Payment Service waits for the Account Service response before continuing.

**Common technologies:**

- REST API
- gRPC
- HTTP

#### B. Asynchronous Communication

One service publishes an event or message, and another service consumes it without requiring an immediate response.

Example using Kafka:

```text
       Payment Service
              |
              | Publishes event
              v
          Kafka Topic
              |
              v
     Notification Service
              |
              v
          Send SMS
```

Example event:

```json
{
  "eventType": "PAYMENT_SUCCESS",
  "transactionId": "TXN12345",
  "amount": 1000,
  "status": "SUCCESS"
}
```

Payment Service publishes the event. Notification Service consumes it and sends an SMS.

**Common technologies:**

- Apache Kafka
- RabbitMQ
- AWS SQS

### 3.2 Advantages of Microservices Architecture

1. **Independent deployment:** You can deploy Payment Service without deploying Account Service or Notification Service, provided compatibility is maintained.
2. **Independent scalability:** If Payment Service receives more traffic, you can scale only Payment Service.
3. **Better separation of responsibilities:** Each service owns a specific business functionality.
4. **Technology flexibility:** Different services can use different programming languages and technologies when necessary.
5. **Fault isolation:** If Notification Service fails, Payment Service may continue operating independently, provided the system is designed to handle that failure.
6. **Independent development teams:** Different teams can develop and maintain different services.

### 3.3 Disadvantages of Microservices Architecture

1. **Complex infrastructure:** You need to manage multiple services, deployments, networks and configurations.
2. **Difficult debugging:** A single request may travel through five or six services. Identifying the root cause requires distributed tracing and correlation IDs.
3. **Network failures:** Services communicate over networks, so timeouts, connection failures and latency can occur.
4. **Data consistency challenges:** Each service may own its own database. Keeping data consistent across services requires careful design.
5. **Complex testing:** You need API testing, integration testing, contract testing, event testing and end-to-end testing.
6. **Operational overhead:** Monitoring, logging, security, service discovery and deployment management become more complex.

---

## 4. Monolithic vs Microservices – Detailed Comparison

| Parameter | Monolithic | Microservices |
|---|---|---|
| Architecture | Single application | Multiple independent services |
| Codebase | Usually one codebase | Separate codebases or independently managed modules |
| Deployment | Entire application | Individual services |
| Scalability | Usually scales as a whole | Individual services can scale |
| Communication | Internal method calls | REST, gRPC, messaging |
| Database | Often shared | Usually independently owned |
| Development | Centralized application development | Distributed service development |
| Technology | Usually common technology stack | Different stacks possible |
| Testing | Simpler initial setup | More complex distributed testing |
| Debugging | Generally easier initially | Requires distributed tracing |
| Failure | Shared application failures can affect multiple modules | Failures can be isolated, depending on design |
| Maintenance | Can become difficult as application grows | Services can be maintained independently |
| Infrastructure | Relatively simple | More infrastructure required |
| Performance | Internal calls generally avoid network overhead | Network calls introduce latency |
| CI/CD | Usually one application pipeline | Often separate pipelines per service |

### 4.1 Difference in Deployment

**Monolithic:**

Suppose you have five modules:

- Authentication
- Account
- Payment
- Transaction
- Notification

You modify only Payment.

You generally need to:

1. Build the complete application.
2. Run application-level tests.
3. Package the complete application.
4. Deploy the complete application.

**Microservices:**

Suppose you have five independent services.

You modify only Payment Service.

You can:

1. Build Payment Service.
2. Run Payment Service tests.
3. Run relevant contract and integration tests.
4. Deploy Payment Service independently.

This reduces unnecessary deployments, although dependent services and end-to-end flows still need validation.

### 4.2 Difference in Scalability

Consider this example:

| Service | Requests per minute |
|---|---:|
| Authentication | 2,000 |
| Account | 5,000 |
| Payment | 20,000 |
| Notification | 3,000 |

**In Monolithic Architecture:**

You generally need to increase the number of application instances, even if Payment is the main bottleneck.

**In Microservices Architecture:**

You can increase only Payment Service instances.

```text
MONOLITHIC

Scale the complete application

    +-------------------+
    |   Banking App 1   |
    | Auth / Account    |
    | Payment / Notify  |
    +-------------------+
    |   Banking App 2   |
    | Auth / Account    |
    | Payment / Notify  |
    +-------------------+


MICROSERVICES

Scale only the required service

    +----------------+
    |  Payment 1     |
    +----------------+
    |  Payment 2     |
    +----------------+
    |  Payment 3     |
    +----------------+
```

---

## 5. Database Management: Monolithic vs Microservices

This is an important concept for experienced SDETs.

### 5.1 Monolithic Database

In a monolithic application, multiple modules commonly access the same database.

```text
       Banking Application
                |
      +---------+---------+
      |         |         |
     Auth     Account   Payment
      |         |         |
      +---------+---------+
                |
                v
          Shared Database
```

For example, the Account and Payment modules may access the same database tables.

**Advantages:**

- Easier joins between related tables.
- Easier transaction management.
- Centralized data management.

**Disadvantages:**

- Modules can become tightly coupled to the database schema.
- Database can become a bottleneck.
- Schema changes can affect multiple modules.

### 5.2 Microservices Database

In microservices, each service generally owns its own data.

```text
Auth Service          ---> Auth DB

Account Service       ---> Account DB

Payment Service       ---> Payment DB

Notification Service  ---> Notification DB
```

For example:

- Auth Service owns user authentication data.
- Account Service owns account information.
- Payment Service owns payment records.
- Notification Service owns notification records.

One service should not directly access another service's database as a normal integration mechanism. It should communicate through the service's APIs or events.

### Why is this important?

Suppose Payment Service needs account balance information.

Instead of directly querying Account DB, it calls Account Service through an API or uses an appropriate event-driven design.

This maintains service ownership and reduces coupling.

---

## 6. Data Consistency in Microservices

One of the most important distributed systems concepts is data consistency.

In monolithic applications, multiple database operations can often be managed within a single database transaction.

In microservices, different services may maintain separate databases.

Therefore, maintaining consistency across services becomes more complicated.

### Example: Money Transfer

Suppose a user transfers ₹1,000.

Two accounts are involved:

- Account A: ₹5,000
- Account B: ₹2,000

Expected result:

- Account A: ₹4,000
- Account B: ₹3,000

In a distributed architecture, different services may be responsible for the two account updates.

What happens if Account A is debited successfully but Account B is not credited because of a failure?

This creates an inconsistent business state.

### How can this be handled?

One approach is the **Saga Pattern**.

Saga manages a distributed business transaction using a sequence of local transactions and compensating actions when necessary.

```text
Start Transfer
      |
      v
Debit Account A
      |
      v
Credit Account B
      |
      +------ Success ------> Complete
      |
      +------ Failure ------> Compensate
                                  |
                                  v
                           Refund Account A
```

The exact compensation depends on which operations have completed and the business rules.

**SDET testing scenarios:**

1. Verify successful debit and credit.
2. Simulate failure after debit.
3. Verify compensation or recovery.
4. Verify no money is lost.
5. Verify no duplicate credit occurs.
6. Verify final transaction status.

### Important terms to understand

| Concept | Meaning |
|---|---|
| ACID | Atomicity, Consistency, Isolation, Durability |
| Eventual consistency | Data becomes consistent over time |
| Saga Pattern | Coordinates distributed transactions |
| Compensation | Reverses or offsets a completed business action |
| Idempotency | Repeated requests do not create unintended duplicate effects |
| Two-phase commit | Coordinates a transaction across participating resources |

---

## 7. Failure Handling: Monolithic vs Microservices

Suppose Notification functionality fails.

### In Monolithic Architecture

Notification is part of the same application.

Depending on the implementation:

- An unhandled exception could affect other operations.
- A properly isolated notification failure may not affect payment.
- The entire application may still be operational.

### In Microservices Architecture

Notification Service is independent.

If Notification Service goes down:

- Payment Service may continue processing payments.
- Notification events may remain in Kafka.
- Notification Service can process pending events after recovery.

However, this requires suitable messaging, retry and failure-handling mechanisms.

### 7.1 Circuit Breaker

Circuit Breaker prevents repeated calls to a service that is failing.

It generally has three states:

1. **Closed:** Requests are allowed.
2. **Open:** Requests are blocked temporarily.
3. **Half-Open:** A limited number of requests are allowed to check recovery.

Example:

Payment Service repeatedly calls Account Service, but Account Service is unavailable.

Instead of continuously sending requests, the circuit breaker opens and temporarily stops calls.

**SDET testing:**

- Verify circuit opens after configured failures.
- Verify calls are blocked while open.
- Verify half-open recovery behavior.
- Verify successful requests resume after recovery.

### 7.2 Retry Mechanism

If a service call fails temporarily, the system may retry it.

```text
Payment Service
      |
      v
Account Service
      |
      v
   Request Failed
      |
      v
    Retry 1
      |
      v
    Retry 2
      |
      v
    Retry 3
      |
      v
Final Result
```

**SDET testing:**

- Verify configured retry count.
- Verify retry intervals.
- Verify exponential backoff, if implemented.
- Verify duplicate transactions are not created.
- Verify behavior after all retries fail.

### 7.3 Dead Letter Queue (DLQ)

A Dead Letter Queue stores messages that could not be successfully processed after the configured retry attempts or other failure conditions.

```text
Payment Service
      |
      v
   Kafka Topic
      |
      v
Notification Consumer
      |
      v
 Processing Failed
      |
      v
   Retry Attempts
      |
      v
    DLQ Topic
```

**SDET testing:**

- Verify failed messages reach the DLQ.
- Verify message payload is preserved.
- Verify successful messages are not sent to DLQ.
- Verify reprocessing behavior.

---

## 8. How to Test Monolithic Architecture as an SDET

In a monolithic application, testing usually focuses on the complete application and interactions between its internal modules.

### Important testing types

| Testing type | What to validate |
|---|---|
| Unit testing | Individual functions and methods |
| Integration testing | Communication between modules |
| API testing | Request and response validation |
| Database testing | Data storage and retrieval |
| Functional testing | Business functionality |
| Regression testing | Existing features after changes |
| Performance testing | Application response and throughput |
| E2E testing | Complete user journeys |

### Example: Monolithic Banking Application

Suppose the Payment module is modified.

As an SDET, validate:

1. Payment API works correctly.
2. Account balance is updated correctly.
3. Transaction history is created.
4. Notification is generated.
5. Existing account functionality still works.
6. Authentication is not affected.
7. Regression tests pass.

**Main concern:** A change in one module can unintentionally affect another module.

---

## 9. How to Test Microservices Architecture as an SDET 3

Microservices require a broader testing strategy because multiple independently deployed services communicate with each other.

### Important testing types

| Testing type | What to validate | Tools |
|---|---|---|
| Unit testing | Individual service logic | JUnit, TestNG |
| API testing | Individual service APIs | Rest Assured |
| Integration testing | Service-to-service communication | Rest Assured |
| Contract testing | API compatibility | Pact |
| Event testing | Kafka messages | Kafka tools |
| Database testing | Service-owned data | SQL, MongoDB |
| E2E testing | Complete business flow | Appium, Playwright |
| Performance testing | Service performance | JMeter |
| Resilience testing | Failure and recovery | Chaos engineering tools |
| Observability testing | Logs, metrics and traces | Kibana, New Relic |

### 9.1 Service-Level Testing

Test each microservice independently.

Example: Payment Service.

Test:

- Valid payment.
- Invalid amount.
- Insufficient balance.
- Missing authentication.
- Duplicate payment.
- Invalid account.
- Server error.

### 9.2 API Contract Testing

Contract testing ensures that two services agree on how they communicate.

Example:

Payment Service expects Account Service to return:

```json
{
  "accountId": "12345",
  "balance": 25000,
  "status": "ACTIVE"
}
```

But Account Service changes the response:

```json
{
  "id": "12345",
  "availableBalance": 25000,
  "status": "ACTIVE"
}
```

Payment Service may break because the expected fields have changed.

Contract testing helps identify such incompatibilities before deployment.

**Tools:**

- Pact
- Spring Cloud Contract
- JSON Schema validation

### 9.3 Integration Testing

Validate whether services communicate correctly.

```text
Payment Service
       |
       v
Account Service
       |
       v
Payment Service
```

Test:

1. Payment Service sends account validation request.
2. Account Service receives the request.
3. Account Service validates account status and balance.
4. Account Service returns the correct response.
5. Payment Service processes the result correctly.

### 9.4 Kafka Event Testing

Suppose Payment Service publishes a payment-success event.

Test:

1. Execute a successful payment.
2. Verify event is published to Kafka.
3. Verify event contains the correct transaction ID.
4. Verify amount and payment status.
5. Verify Notification Service consumes the event.
6. Verify notification is generated.
7. Verify duplicate event handling.

### 9.5 End-to-End Testing

Validate the complete business flow across multiple services.

```text
Mobile Application
       |
       v
   API Gateway
       |
       v
 Payment Service
       |
       v
 Account Service
       |
       v
 Transaction Service
       |
       v
      Kafka
       |
       v
 Notification Service
       |
       v
  SMS Notification
```

Verify the complete user journey, including the final transaction state and notification.

---

## 10. Real-World DBT Banking Example

Suppose a user registers their bank account for DBT benefits.

The application needs to perform:

1. Aadhaar validation.
2. NPCI verification.
3. Duplicate account checking.
4. Beneficiary creation.
5. Event publishing.
6. User notification.

### 10.1 How Monolithic Architecture Handles It

```text
           DBT Application
                 |
      +----------+----------+
      |          |          |
      v          v          v
   Aadhaar     NPCI       Duplicate
  Validation  Validation   Check
      |          |          |
      +----------+----------+
                 |
                 v
        Beneficiary Creation
                 |
                 v
          Event / Notification
                 |
                 v
              Database
```

All these functionalities are handled inside one application.

### 10.2 How Microservices Architecture Handles It

```text
               DBT Client
                   |
                   v
               API Gateway
                   |
                   v
             DBT Onboarding
                Service
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
    Aadhaar      NPCI       Duplicate
    Service     Service     Check Service
       |           |           |
       +-----------+-----------+
                   |
                   v
          Beneficiary Service
                   |
                   v
                Kafka
                   |
                   v
          Notification Service
                   |
                   v
              User SMS
```

Now, different services own different business responsibilities.

### 10.3 SDET Test Scenarios

| Scenario | Expected result |
|---|---|
| Valid Aadhaar | Validation successful |
| Invalid Aadhaar | Validation rejected |
| NPCI API unavailable | Proper failure handling |
| Duplicate account | Duplicate registration prevented |
| Beneficiary creation successful | Correct database record |
| Kafka event published | Correct event details |
| Notification service unavailable | Registration state remains correct; notification recovery handled |
| Duplicate Kafka event | No unintended duplicate processing |

This is an example of testing business workflows across multiple microservices.

---

## 11. Important Microservices Concepts for SDET 3 / SDET Lead

| Concept | Explanation |
|---|---|
| API Gateway | Single entry point for client requests |
| Service Discovery | Helps services find other service instances |
| Load Balancer | Distributes requests across service instances |
| Circuit Breaker | Prevents repeated calls to failing services |
| Saga Pattern | Manages distributed business transactions |
| Kafka | Supports asynchronous event communication |
| Docker | Packages applications into containers |
| Kubernetes | Manages containerized applications |
| Distributed Tracing | Tracks requests across multiple services |
| Service Mesh | Manages service-to-service communication |
| Idempotency | Prevents unintended duplicate operations |
| Eventual Consistency | Data becomes consistent over time |

### 11.1 What is Service Discovery?

In microservices, service instances can start, stop or change their network addresses.

Service Discovery helps one service locate another service dynamically.

Example:

Payment Service wants to communicate with Account Service.

Instead of hardcoding an IP address, it uses a service discovery mechanism to find an available Account Service instance.

Examples of technologies:

- Kubernetes DNS
- Consul
- Eureka

### 11.2 What is Distributed Tracing?

In microservices, one request can travel through multiple services.

```text
Client
  |
  v
API Gateway
  |
  v
Payment Service
  |
  v
Account Service
  |
  v
Transaction Service
  |
  v
Kafka
  |
  v
Notification Service
```

If a request fails, you need to identify which service caused the failure.

Distributed tracing helps track the request across services using trace IDs and spans.

**Tools:**

- OpenTelemetry
- Jaeger
- Zipkin
- New Relic

**SDET perspective:** Use correlation IDs and trace IDs to identify where failures, delays and errors occur.

---

## 12. Interview Questions and Answers

### Q1. What is the main difference between Monolithic and Microservices Architecture?

**Answer:**

Monolithic architecture contains all application functionalities within one deployable application, whereas microservices architecture divides the application into smaller independent services that can be developed, deployed and scaled independently.

### Q2. Why do companies move from Monolithic to Microservices?

**Answer:**

As applications grow, monolithic systems can become difficult to maintain and scale. Microservices provide independent deployment, service-level scalability, better separation of responsibilities and independent team ownership.

However, microservices introduce additional infrastructure and operational complexity.

### Q3. Is Microservices always better than Monolithic?

**Answer:**

No. Monolithic architecture is often suitable for small and medium-sized applications because it is simpler to develop, test and deploy. Microservices are useful when applications become large and require independent scalability, deployment and service ownership.

### Q4. How do microservices communicate with each other?

**Answer:**

Microservices generally communicate through synchronous communication such as REST APIs and gRPC, or asynchronous communication using messaging systems such as Kafka and RabbitMQ.

### Q5. How do you test a microservices application?

**Answer:**

I follow a layered testing approach covering individual service testing, API testing, contract testing, integration testing, database validation, Kafka event validation, performance testing and end-to-end testing. I also validate service failure, retry mechanisms and data consistency.

### Q6. What happens if one microservice goes down?

**Answer:**

The impact depends on service dependencies and failure-handling mechanisms. For example, if Notification Service goes down, Payment Service may continue processing transactions. Messaging, retries, circuit breakers and monitoring help manage such failures.

### Q7. What is the biggest challenge in microservices testing?

**Answer:**

One of the biggest challenges is validating communication and data consistency across multiple independent services. Failures, network latency, asynchronous events and distributed transactions make testing more complex.

### Q8. What is the difference between API testing and Contract testing?

**Answer:**

API testing validates the functionality, response and business behavior of an API. Contract testing verifies that the consumer and provider agree on the API structure and communication expectations.

### Q9. How do you handle duplicate requests in microservices?

**Answer:**

I validate idempotency mechanisms, unique transaction identifiers and duplicate event handling. For payment operations, I verify that retrying a request does not create unintended duplicate transactions.

### Q10. How do you identify which microservice is causing a failure?

**Answer:**

I use correlation IDs, distributed tracing, service logs, metrics and monitoring dashboards. I trace the request across services to identify where the failure or latency originates.

---

## 13. How to Explain This in an Interview

**Question: Explain Monolithic vs Microservices Architecture.**

**Recommended answer:**

"Monolithic architecture is an approach where the complete application, including authentication, account management, payments and notifications, is developed and deployed as a single unit.

In contrast, microservices architecture divides the application into smaller independent services, where each service handles a specific business functionality and can be developed, deployed and scaled independently.

For example, in a banking application, authentication, account management and payment processing can be separate microservices communicating through REST APIs or Kafka.

From a testing perspective, monolithic applications mainly require functional, API, integration and regression testing. Microservices additionally require contract testing, service-to-service integration testing, Kafka event validation, distributed transaction testing and failure-handling validation.

The biggest advantage of microservices is independent scalability and deployment, whereas the biggest challenge is managing distributed communication, data consistency and service failures."

---

## 14. Quick Revision Notes

| Topic | Remember |
|---|---|
| Monolithic | One application, one deployment unit |
| Microservices | Multiple independent services |
| Monolithic communication | Mostly internal method calls |
| Microservices communication | REST, gRPC, Kafka |
| Monolithic database | Commonly shared |
| Microservices database | Independently owned |
| Monolithic scaling | Usually entire application |
| Microservices scaling | Individual services |
| Microservices testing | API + Contract + Integration + E2E |
| Distributed transactions | Saga Pattern |
| Failure protection | Circuit Breaker |
| Duplicate prevention | Idempotency |
| Event communication | Kafka |
| Debugging | Distributed tracing |

---

## 15. Test Your Understanding

Try these five questions as an interview exercise.

### Question 1

In which architecture can Payment Service be deployed independently?

- A. Monolithic
- B. Microservices
- C. Both always
- D. Neither

**Answer: B – Microservices.** Microservices support independent deployment of individual services.

### Question 2

What happens if Notification Service is unavailable in a properly designed microservices application?

- A. Payment must always fail
- B. Payment can succeed and notification can be retried
- C. All databases are deleted
- D. API Gateway must shut down

**Answer: B – Payment can succeed and notification can be retried.** Notification processing can be decoupled from payment processing using asynchronous messaging.

### Question 3

Which pattern helps manage distributed transactions?

- A. Page Object Model
- B. Saga Pattern
- C. Singleton Pattern
- D. Builder Pattern

**Answer: B – Saga Pattern.** Saga coordinates local transactions and compensating actions across services.

### Question 4

Which testing technique checks whether two services follow an agreed API structure?

- A. Load testing
- B. UI testing
- C. Contract testing
- D. Smoke testing

**Answer: C – Contract testing.** Contract testing checks consumer-provider compatibility.

### Question 5

Which technology is commonly used for asynchronous event communication?

- A. Selenium
- B. Kafka
- C. Maven
- D. TestNG

**Answer: B – Kafka.** Kafka supports asynchronous event-driven communication.

---

## 16. Recommended Learning Roadmap

Learn these topics in this order:

1. API Gateway and Load Balancer.
2. Synchronous vs Asynchronous Communication.
3. Kafka Architecture and Consumer Groups.
4. Distributed Transactions and Saga Pattern.
5. Circuit Breaker and Retry Mechanism.
6. Service Discovery.
7. Docker and Kubernetes.
8. Distributed Tracing and Observability.
9. Microservices System Design.
10. Microservices Testing Framework Design.

## Final Interview Takeaway

Don't just explain what microservices are. Be prepared to explain how you would test a payment flow involving five or six services, what happens when one service fails, how you validate Kafka events, and how you prevent duplicate transactions.

These scenario-based questions demonstrate senior-level testing and architecture knowledge.
