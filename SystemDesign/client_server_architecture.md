# Client-Server Architecture – Complete Guide for SDET 3 / SDET Lead

## 1. What is Client-Server Architecture?

Client-Server Architecture is a software architecture in which two major components communicate over a network:

1. **Client:** Sends requests to the server to access data or perform an operation.
2. **Server:** Receives requests, processes them, and sends responses back.

In simple words:

- Client asks for something.
- Server processes the request.
- Server returns the result.
- Client displays the result to the user.

### Real-world example: Airtel Payments Bank

Suppose a user opens the Airtel Thanks application and checks their bank balance.

```text
Client – Airtel Thanks App
        |
        | HTTP GET request
        | GET /api/accounts/balance
        v
Backend Server
        |
        | 1. Authenticate user
        | 2. Validate request
        | 3. Execute business logic
        | 4. Fetch balance from database
        v
Database
        |
        | Account balance
        v
Backend Server
        |
        | HTTP 200 OK + JSON
        v
Client displays the balance
```

This complete communication is called Client-Server Architecture.

## 2. Main Components of Client-Server Architecture

### 2.1 Client

A client is an application or device that initiates a request to the server.

Examples:

- Mobile applications
- Web browsers
- Desktop applications
- Postman
- API automation scripts
- Smart devices

**Responsibilities:**

- Sends HTTP requests.
- Provides request headers and body.
- Stores or manages authentication tokens.
- Receives server responses.
- Displays data to users.
- Handles client-side errors.

**SDET perspective:** Test whether the client sends the correct request and handles the server response correctly.

Examples:

- Does the mobile application send the correct account ID?
- Does it send the authentication token?
- Does it handle a `401 Unauthorized` response?
- Does it display the correct balance?

### 2.2 Server

A server is a computer or software application that listens for incoming requests and processes them.

Examples:

- Java Spring Boot application
- Node.js application
- Python Django application
- Payment processing backend
- Authentication service

**Responsibilities:**

- Receives client requests.
- Validates input.
- Authenticates and authorizes users.
- Executes business logic.
- Communicates with databases and other services.
- Returns appropriate responses.

**SDET perspective:** Test whether the server processes the request correctly.

Examples:

- Does it reject invalid Aadhaar details?
- Does it prevent duplicate beneficiary registration?
- Does it return the correct HTTP status code?
- Does it publish the correct Kafka event?

### 2.3 Database

The database stores application data.

Examples:

- MySQL
- PostgreSQL
- MongoDB
- Oracle
- Redis (in-memory data store)

**Responsibilities:**

- Stores user information.
- Stores account information.
- Stores transaction records.
- Retrieves data when requested.
- Maintains data consistency.

**SDET perspective:** Verify that data is inserted and updated correctly, duplicate records are prevented, and database records match API responses.

### 2.4 Network

The network enables communication between clients and servers.

Common protocols and technologies:

- HTTP
- HTTPS
- TCP/IP
- WebSocket
- DNS

## 3. How Client-Server Communication Works

Suppose a user wants to fetch their bank account details.

### Request-response lifecycle

1. **User performs an action:** User clicks Account Details in the mobile application.
2. **Client creates an HTTP request:** For example, `GET /api/accounts/12345`.
3. **Request travels through the network:** DNS resolution, TCP connection and TLS handshake (for HTTPS) may take place.
4. **Server receives the request:** A web server or API gateway routes the request to the appropriate backend service.
5. **Authentication and validation:** Server checks the token, permissions and request parameters.
6. **Business logic executes:** The account service retrieves the requested information.
7. **Database interaction:** Server fetches account details from the database.
8. **Server prepares a response:** The response contains a status code, headers and JSON body.
9. **Client receives the response:** The application parses the JSON and displays account details.

### Example HTTP Request

```http
GET /api/accounts/12345 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOi...
Accept: application/json
```

### Example HTTP Response

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "accountId": "12345",
  "accountHolder": "Saurabh",
  "accountType": "Savings",
  "balance": 25000,
  "currency": "INR"
}
```

The client receives the response and displays the account information.

## 4. Types of Client-Server Architecture

There are three commonly discussed architectural models.

### 4.1 Two-Tier Architecture

In two-tier architecture, the client directly communicates with the database server.

```text
Client Application
        |
        | Database request
        v
Database Server
```

Example: A desktop application directly connecting to a MySQL database.

**Advantages:**

- Simple architecture.
- Easy to develop for small applications.
- Fewer components.

**Disadvantages:**

- Limited scalability.
- Database credentials may be exposed to clients.
- Business logic can become difficult to maintain.
- Security concerns.

**SDET testing focus:**

- Database connectivity.
- SQL queries.
- Data integrity.
- Concurrent database access.

### 4.2 Three-Tier Architecture

This architecture separates the application into three layers.

```text
Presentation Layer
(Web / Mobile UI)
        |
        v
Application Layer
(Business Logic / APIs)
        |
        v
Database Layer
(Data Storage)
```

#### Tier 1: Presentation Layer

This is the frontend or user interface.

Examples:

- React
- Angular
- Android application
- iOS application

Responsibilities:

- Display information.
- Accept user input.
- Send requests to the backend.

#### Tier 2: Application Layer

This layer contains business logic.

Examples:

- Java Spring Boot
- Node.js
- Python

Responsibilities:

- Validate requests.
- Execute business logic.
- Handle authentication.
- Communicate with databases.

#### Tier 3: Database Layer

This layer stores application information.

Examples:

- MySQL
- PostgreSQL
- MongoDB

Responsibilities:

- Store data.
- Retrieve data.
- Update records.
- Maintain data integrity.

**Real-world example: Money transfer**

A user transfers ₹1,000 from one bank account to another.

1. Presentation layer sends the transfer request.
2. Application layer validates the transaction.
3. Database layer updates the account records within a transaction.
4. Application layer returns the transaction result.
5. Presentation layer displays success or failure.

**Why is three-tier architecture better?**

- Better separation of responsibilities.
- Improved security.
- Easier maintenance.
- Better scalability.
- Business logic remains centralized.

### 4.3 N-Tier Architecture

N-tier architecture divides the application into multiple independent layers or services.

Example:

```text
Mobile Application
       |
       v
   API Gateway
       |
       v
Authentication Service
       |
       v
   Account Service
       |
       v
   Payment Service
       |
       v
     Database
       |
       v
      Kafka
```

Modern systems may include microservices, caching, messaging systems, load balancers and monitoring tools.

**SDET testing focus:**

- API testing.
- Integration testing.
- Contract testing.
- Database validation.
- Kafka event validation.
- Performance testing.
- End-to-end testing.
- Failure handling.

## 5. Important Concepts Involved in Client-Server Architecture

These concepts are important for SDET 3 and SDET Lead interviews.

### 5.1 HTTP and HTTPS

HTTP stands for Hypertext Transfer Protocol. It defines how clients and servers communicate.

HTTPS is HTTP secured using TLS encryption.

| HTTP | HTTPS |
|---|---|
| Data is not encrypted by HTTP itself | Data is encrypted using TLS |
| Less secure | More secure |
| Usually port 80 | Usually port 443 |
| Suitable for non-sensitive communication | Essential for sensitive communication |

For banking applications, HTTPS is essential for protecting sensitive information.

### 5.2 HTTP Methods

HTTP methods define what operation the client wants to perform.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Fetch account details |
| POST | Create or process data | Create beneficiary |
| PUT | Replace a resource | Update complete profile |
| PATCH | Partially update data | Update mobile number |
| DELETE | Delete a resource | Delete beneficiary |

Example:

```http
GET /api/accounts/123
POST /api/beneficiaries
PUT /api/users/123
PATCH /api/users/123
DELETE /api/beneficiaries/123
```

### 5.3 HTTP Status Codes

The server communicates the result through status codes.

| Code | Meaning | Example |
|---|---|---|
| 200 | OK | Data fetched successfully |
| 201 | Created | Beneficiary created |
| 204 | No Content | Successful deletion |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Missing or invalid token |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Account not found |
| 409 | Conflict | Duplicate beneficiary |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Service temporarily unavailable |
| 504 | Gateway Timeout | Upstream service timeout |

**Important:** A `200` response does not always mean the business operation was successful. Also validate the response body and actual system state.

### 5.4 Request and Response Structure

An HTTP request and response can contain different parts.

**HTTP Request:**

1. Request line
2. Headers
3. Blank line
4. Request body (optional)

**HTTP Response:**

1. Status line
2. Headers
3. Blank line
4. Response body (optional)

Example request:

```http
POST /api/beneficiaries HTTP/1.1
Content-Type: application/json
Authorization: Bearer token123
```

```json
{
  "name": "Rahul",
  "accountNumber": "123456789",
  "ifsc": "ABCD0001234"
}
```

## 6. What Happens When a Client Sends a Request?

This is an important interview topic.

Let's understand what happens internally when you enter `https://www.example.com`.

1. **DNS Resolution:** Converts the domain name into an IP address.
2. **TCP Connection:** Establishes a connection using the TCP three-way handshake.
3. **TLS Handshake:** For HTTPS, the client and server establish secure communication.
4. **HTTP Request:** Browser sends the HTTP request to the server.
5. **Load Balancer:** Distributes traffic across available backend servers, if configured.
6. **API Gateway / Web Server:** Routes the request to the appropriate application.
7. **Application Processing:** Executes authentication, validation and business logic.
8. **Database Communication:** Reads or writes data as required.
9. **HTTP Response:** Returns the result to the client.

**Important distinction:** DNS resolution, connection establishment and TLS negotiation are networking steps. They do not necessarily happen again for every HTTP request because connections can be reused.

## 7. Client-Server Architecture in Microservices

In modern applications, one server may not handle all business operations. Instead, multiple independent services communicate with each other.

Consider a payment application.

```text
             Mobile Application
                     |
                     v
                 API Gateway
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Auth       Account     Payment
       Service     Service    Service
          |          |          |
          +----------+----------+
                     |
                     v
               Database / Kafka
                     |
                     v
             Notification Service
```

### Example: Money Transfer

Suppose a user transfers ₹1,000.

1. Client sends a transfer request.
2. API Gateway forwards the request to the Payment Service.
3. Payment Service validates the transaction.
4. Account Service checks available balance.
5. Transaction is processed.
6. An event may be published to Kafka.
7. Notification Service sends an SMS.
8. Client receives the transaction response.

### What if Notification Service fails?

The payment might still succeed even if the notification fails.

This is an example of distributed system failure handling.

As an SDET, validate:

- Payment status remains correct.
- Notification failure does not reverse a successful payment.
- Failed notifications can be retried.
- Duplicate events do not cause duplicate notifications.
- System eventually reaches a consistent state.

## 8. Important Client-Server Failure Scenarios for SDET

You should understand where failures can occur.

| Failure scenario | Expected testing |
|---|---|
| Client sends invalid data | Validate 400 response |
| Token expired | Validate 401 response |
| Server unavailable | Validate 503 or appropriate error |
| Database unavailable | Validate graceful failure |
| Network timeout | Validate timeout handling |
| Duplicate request | Validate idempotency |
| Slow API response | Validate performance |
| Kafka consumer failure | Validate retry and recovery |
| Server returns incorrect data | Validate response and database |
| Multiple concurrent requests | Validate race conditions |

### 8.1 What is a timeout?

A timeout occurs when the client does not receive a response within the configured time.

Example:

- Client sends a payment request.
- Server processes the payment.
- Response gets delayed due to a network issue.
- Client times out.
- Client retries the request.

Potential problem: the payment may get processed twice if the server does not handle duplicate requests correctly.

This is why idempotency is important.

### 8.2 What is idempotency?

Idempotency means performing the same operation multiple times produces the same intended outcome as performing it once.

Example:

```http
POST /api/payments
Idempotency-Key: payment-12345
```

If the same request is retried with the same idempotency key, the system should not create another payment.

**SDET testing:**

1. Send a payment request.
2. Send the same request again using the same key.
3. Verify only one payment is created.
4. Verify the response follows the API's idempotency contract.

## 9. How to Test Client-Server Architecture as an SDET 3

Test the architecture at multiple levels.

| Testing type | What you validate | Tools |
|---|---|---|
| UI Testing | Client-side behavior | Selenium, Appium, Playwright |
| API Testing | Client-server communication | Rest Assured, Postman |
| Integration Testing | Communication between services | Rest Assured |
| Database Testing | Data persistence and consistency | SQL, MongoDB |
| Contract Testing | API request/response contracts | Pact, JSON Schema |
| Messaging Testing | Kafka events | Kafka tools |
| Performance Testing | Response time and throughput | JMeter |
| Security Testing | Authentication and authorization | Postman, security tools |
| E2E Testing | Complete business flow | Selenium, Appium, Playwright |

### Example: DBT Beneficiary Registration

Consider the DBT onboarding process. The client sends beneficiary registration information.

#### Test Scenario 1: Positive Flow

1. Send valid Aadhaar and bank account information.
2. Verify API response.
3. Verify beneficiary record in the database.
4. Verify NPCI verification result.
5. Verify Kafka event published.
6. Verify frontend displays successful registration.

#### Test Scenario 2: Duplicate Registration

1. Register a beneficiary.
2. Send the same registration request again.
3. Verify duplicate validation.
4. Verify no duplicate beneficiary record is created.
5. Verify the appropriate business error response.

#### Test Scenario 3: Third-Party API Failure

1. Send valid registration details.
2. Simulate NPCI API failure.
3. Verify error handling.
4. Verify retry mechanism, if configured.
5. Verify beneficiary is not incorrectly marked as verified.

This is how an SDET 3 thinks beyond just validating API status codes.

## 10. Important Interview Questions and Answers

### Q1. What is Client-Server Architecture?

**Answer:** Client-Server Architecture is a model where a client sends requests to a server over a network, and the server processes those requests and returns responses. For example, a mobile banking application sends an API request to the backend server to retrieve account information.

### Q2. What is the difference between Client and Server?

| Client | Server |
|---|---|
| Initiates requests | Receives requests |
| User-facing application commonly | Handles business logic |
| Displays responses | Processes requests |
| Can be mobile or browser | Can be Java, Node.js, etc. |

### Q3. What happens when the server is down?

**Answer:** When the server is unavailable, the client may receive a 503 response, connection error or timeout depending on where the failure occurs. From a testing perspective, I validate graceful error handling, retry behavior, timeout configuration and recovery after the server becomes available.

### Q4. What is the difference between two-tier and three-tier architecture?

**Answer:** Two-tier architecture involves direct communication between the client and database server, whereas three-tier architecture introduces an application layer between the client and database. Three-tier architecture provides better security, maintainability and separation of responsibilities.

### Q5. How do you test communication between client and server?

**Answer:** I validate the HTTP request method, endpoint, headers, authentication, query parameters and request body. Then I verify response status, headers, response schema, business logic and database state. I also cover negative scenarios, timeouts and performance.

### Q6. What happens if the client sends multiple requests simultaneously?

**Answer:** The server processes concurrent requests based on its architecture and available resources. I validate concurrency handling, thread safety, data consistency, race conditions and duplicate transaction prevention.

### Q7. What is the role of an API Gateway?

**Answer:** An API Gateway acts as an entry point between clients and backend services. It handles request routing and can also provide authentication, rate limiting, logging and other cross-cutting functionality.

### Q8. What is the difference between synchronous and asynchronous communication?

**Answer:** In synchronous communication, the client waits for the response before proceeding. In asynchronous communication, the operation can continue independently, and the result may be delivered later through callbacks, events, polling or messaging systems.

### Q9. What is a load balancer?

**Answer:** A load balancer distributes incoming requests across multiple backend servers to improve availability, performance and scalability. I validate traffic distribution, server health checks and behavior when one backend server becomes unavailable.

### Q10. How would you debug a client-server communication failure?

**Answer:** I start by checking client logs, request payload, headers and network connectivity. Then I inspect API Gateway and backend logs, correlation IDs, database operations and downstream service responses to identify where the failure occurred.

## 11. Recommended Learning Roadmap

For SDET 3 / SDET Lead interviews, client-server architecture is the foundation. Connect it with these topics:

1. **Networking Fundamentals:** DNS, IP, TCP, UDP, ports, three-way handshake, TLS, proxies.
2. **HTTP Deep Dive:** Methods, headers, cookies, sessions, status codes, caching.
3. **REST API Architecture:** REST principles, statelessness, authentication, pagination, versioning.
4. **Backend Architecture:** Monolith, three-tier, microservices, API Gateway, load balancer.
5. **Distributed Systems:** Consistency, concurrency, retries, idempotency, fault tolerance.
6. **Messaging Architecture:** Kafka, producers, consumers, partitions, consumer groups, event-driven architecture.
7. **Performance and Scalability:** Load balancing, caching, throughput, latency, bottleneck identification.
8. **Observability:** Logs, metrics, distributed tracing, Kibana, New Relic.

## 12. Check Your Understanding – Interview Quiz

Try answering these questions without looking at the answers.

### Question 1

Which component normally executes business logic in a three-tier architecture?

- A. Presentation layer
- B. Application layer
- C. Database layer
- D. Network layer

**Answer: B – Application layer.** It handles business logic, validations and interactions with the database.

### Question 2

What happens when a client sends an HTTPS request?

- A. Only DNS resolution happens
- B. TLS provides a secure communication channel
- C. Database directly receives the request
- D. HTTP encryption is automatically disabled

**Answer: B – TLS provides a secure communication channel.** HTTPS uses TLS to protect communication between client and server.

### Question 3

A payment request times out, but the payment may have succeeded. What should you validate?

- A. Only HTTP 500
- B. Idempotency and transaction state
- C. Only UI loading indicator
- D. Delete the transaction

**Answer: B – Idempotency and transaction state.** A retry must not create a duplicate payment.

### Question 4

What is the main responsibility of a load balancer?

- A. Store application data
- B. Generate authentication tokens
- C. Distribute incoming traffic
- D. Execute SQL queries

**Answer: C – Distribute incoming traffic.** A load balancer distributes traffic among available backend instances.

### Question 5

A notification service fails after a successful payment. What should happen?

- A. Payment must always be reversed
- B. Payment remains successful and notification can be retried
- C. Delete payment record
- D. Mark payment as failed automatically

**Answer: B – Payment remains successful and notification can be retried.** Payment and notification are separate operations. Failure handling should preserve payment correctness.

---

## Final Interview Takeaway

Before moving to advanced microservices and distributed systems, make sure you can explain the complete journey of one API request:

```text
Mobile Application
       |
       v
    API Gateway
       |
       v
  Backend Service
       |
       v
     Database
       |
       v
  Backend Service
       |
       v
  API Response
       |
       v
Mobile Application
```

This is a fundamental skill expected from an experienced SDET 3 / SDET Lead.
