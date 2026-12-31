# REST vs SOAP vs GraphQL vs gRPC

## 1. Introduction

REST, SOAP, GraphQL, and gRPC are approaches for communication between applications and services. They differ in interaction model, contract, payload format, transport, performance characteristics, and testing strategy.

For an SDET 3 interview, understand:
- How requests and responses work.
- How contracts are defined and validated.
- How to test positive, negative, boundary, security, and performance scenarios.
- How to test service-to-service communication.
- How to investigate failures using logs, metrics, traces, and correlation IDs.

## 2. Quick comparison

| Feature | REST | SOAP | GraphQL | gRPC |
|---|---|---|---|---|
| Type | Architectural style | Protocol | Query language and runtime | RPC framework |
| Data format | Usually JSON; can support others | XML | Usually JSON response; query is text | Protocol Buffers commonly |
| Transport | Usually HTTP/HTTPS | HTTP, SMTP and others | Usually HTTP/HTTPS | HTTP/2 |
| Contract | OpenAPI commonly | WSDL | GraphQL schema | `.proto` files |
| Interaction | Resource-based | Operation/message-based | Client-defined query | Remote method call |
| Caching | HTTP caching can be used | Less straightforward | Requires deliberate strategy | Less straightforward |
| Streaming | Not native to basic request-response REST | Implementation-specific | Subscriptions | Unary and streaming |
| Typical use | Public APIs and web services | Enterprise and legacy integrations | Flexible client data fetching | Efficient internal service communication |

**Memory trick**
- REST: operate on resources.
- SOAP: exchange structured XML messages.
- GraphQL: request the fields you need.
- gRPC: call a remote method with strongly typed messages.

## 3. REST

### 3.1 What is REST?

REST stands for Representational State Transfer. It is an architectural style for designing networked applications. A REST API exposes resources identified by URLs and uses HTTP methods to perform operations on those resources.

Banking resource examples:
- `/accounts/101`
- `/accounts/101/transactions`
- `/payments/9001`

Example request:

```http
GET /accounts/101 HTTP/1.1
Host: api.bank.com
Authorization: Bearer <token>
Accept: application/json
```

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "accountId": 101,
  "balance": 25000,
  "currency": "INR"
}
```

### 3.2 Common HTTP methods

| Method | Purpose | Typical behavior |
|---|---|---|
| GET | Read a resource | Safe and idempotent |
| POST | Create or trigger an operation | Generally not idempotent by default |
| PUT | Create or replace resource state at a known URI | Idempotent by intended semantics |
| PATCH | Partially update a resource | Idempotency depends on operation |
| DELETE | Delete a resource | Intended to be idempotent |

**Safe** means the method is intended not to change server state. **Idempotent** means repeating the same request has the same intended effect on server state as performing it once. A repeated DELETE may return a different status while remaining idempotent in effect.

### 3.3 REST constraints

1. Client-server separation.
2. Statelessness: each request contains the information needed to process it; the server does not rely on stored conversational client state between requests.
3. Cacheability: responses indicate whether they can be cached.
4. Uniform interface: resources and standard methods provide a consistent interaction model.
5. Layered system: gateways and proxies may sit between client and server.
6. Code-on-demand: optional constraint allowing executable code to be sent to a client.

Not every HTTP JSON API is fully RESTful. Many are REST-like APIs that use HTTP resources and methods but do not satisfy every REST constraint.

### 3.4 REST status codes

| Status | Meaning | Example |
|---|---|---|
| 200 | OK | Successful read or update |
| 201 | Created | Resource created |
| 202 | Accepted | Accepted for asynchronous processing |
| 204 | No Content | Successful operation without response body |
| 400 | Bad Request | Invalid request format or input |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated but not permitted |
| 404 | Not Found | Resource does not exist or is not exposed |
| 409 | Conflict | State conflict or duplicate conflict |
| 422 | Unprocessable Content | Semantically invalid input, if API uses this convention |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |
| 502 | Bad Gateway | Gateway received an invalid upstream response |
| 503 | Service Unavailable | Service temporarily unavailable |
| 504 | Gateway Timeout | Upstream did not respond in time |

Validate status behavior against the API contract; implementations do not all use every code identically.

### 3.5 REST testing strategy

**Functional**
- Verify each HTTP method performs the intended operation.
- Validate status, headers, response body, and data types.
- Verify create, read, update, partial update, and delete flows.
- Validate persisted database state against the response.

**Negative**
- Missing mandatory fields.
- Invalid data types, formats, and enum values.
- Malformed JSON.
- Invalid path and query parameters.
- Expired, missing, or malformed token.
- Unauthorized access to another user's resource.
- Unsupported method and content type.

**Boundary**
- Minimum and maximum amount.
- Zero and negative amount.
- Maximum field length.
- Empty and large arrays.
- Pagination boundaries.
- Date/time boundaries and timezone differences.

**Idempotency and concurrency**
- Repeat a payment POST with the same idempotency key.
- Submit two withdrawals concurrently.
- Verify no duplicate transaction and no negative balance.
- Retry after timeout and verify final persisted state.

**Contract**
- Validate OpenAPI schema.
- Check required fields, types, formats, enums, and response codes.
- Detect backward-incompatible changes.

### 3.6 REST automation using Rest Assured

```java
given()
    .baseUri("https://api.bank.com")
    .header("Authorization", "Bearer " + token)
    .contentType(ContentType.JSON)
.when()
    .get("/accounts/101")
.then()
    .statusCode(200)
    .body("accountId", equalTo(101))
    .body("balance", greaterThanOrEqualTo(0));
```

Payment example:

```java
given()
    .baseUri("https://api.bank.com")
    .header("Authorization", "Bearer " + token)
    .header("Idempotency-Key", "payment-test-001")
    .contentType(ContentType.JSON)
    .body("{\"fromAccount\":101,\"toAccount\":202,\"amount\":500}")
.when()
    .post("/payments")
.then()
    .statusCode(anyOf(is(200), is(201), is(202)));
```

In a real test, assert the exact status according to the API contract, then verify payment and ledger state in the database.

## 4. SOAP

### 4.1 What is SOAP?

SOAP stands for Simple Object Access Protocol. It is a messaging protocol that defines a structured XML message format for exchanging information between systems.

SOAP messages contain an Envelope, an optional Header, and a Body. A Fault element describes errors.

Example request:

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:bank="http://example.com/bank">
  <soap:Header>
    <bank:CorrelationId>test-123</bank:CorrelationId>
  </soap:Header>
  <soap:Body>
    <bank:GetAccountBalance>
      <bank:AccountId>101</bank:AccountId>
    </bank:GetAccountBalance>
  </soap:Body>
</soap:Envelope>
```

Example response:

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <GetAccountBalanceResponse>
      <Balance>25000</Balance>
      <Currency>INR</Currency>
    </GetAccountBalanceResponse>
  </soap:Body>
</soap:Envelope>
```

### 4.2 SOAP message structure

1. **Envelope**: identifies the message as SOAP and wraps its contents.
2. **Header**: optional metadata such as authentication, routing, transaction, or correlation information.
3. **Body**: contains the request or response.
4. **Fault**: structured error information, generally inside the Body.

### 4.3 WSDL

WSDL (Web Services Description Language) is an XML-based description of a web service. It describes operations, messages, data types, bindings, and service endpoints.

SDET should use WSDL to understand:
- Available operations.
- Input and output structures.
- Required fields and data types.
- SOAP binding and endpoint.
- Fault definitions.

### 4.4 SOAP standards and security

SOAP ecosystems may use WS-* standards:
- WS-Security: message-level security such as tokens, signatures, and encryption.
- WS-ReliableMessaging: reliable message delivery capabilities.
- WS-Addressing: message addressing and routing metadata.
- WS-AtomicTransaction: coordination of distributed transactions in supported environments.

SOAP can also use TLS. TLS protects the transport connection, while message-level security can protect the SOAP message across intermediaries.

### 4.5 SOAP Fault

```xml
<soap:Fault>
  <faultcode>soap:Client</faultcode>
  <faultstring>Invalid account ID</faultstring>
</soap:Fault>
```

A client-side fault generally indicates an invalid request; a server-side fault generally indicates a processing failure. Exact fault codes and HTTP behavior depend on SOAP version and implementation.

### 4.6 SOAP testing strategy

- Validate XML request and response against XSD.
- Validate WSDL operations and message structure.
- Verify namespace correctness.
- Verify mandatory and optional XML elements.
- Validate SOAP Header authentication and security tokens.
- Test expired, invalid, and tampered tokens.
- Test XML signature and encryption behavior where configured.
- Validate SOAP Fault structure and codes.
- Test invalid XML, missing elements, invalid types, and wrong namespaces.
- Test timeout, retry, and duplicate-message behavior.
- Test large XML payloads and response time.
- Verify compatibility when optional elements are added or schema versions change.

**Important security tests**
- XXE (XML External Entity) protections.
- XML parser hardening and entity expansion limits.
- XML signature validation and signature-wrapping defenses where WS-Security is used.
- Sensitive data exposure in faults and logs.

### 4.7 SOAP automation

Common tools include SoapUI or ReadyAPI. Java automation can use an HTTP client or SOAP client library.

Test flow:
1. Load the WSDL.
2. Build the `GetAccountBalance` SOAP request.
3. Add required SOAP headers.
4. Send the XML request.
5. Assert HTTP behavior and SOAP response.
6. Validate XML using XPath or schema validation.
7. Compare returned balance with expected test data or database state.

Example XPath assertions:

```text
//*[local-name()='Balance'] = 25000
//*[local-name()='Currency'] = 'INR'
```

## 5. GraphQL

### 5.1 What is GraphQL?

GraphQL is a query language and execution model for APIs. The client specifies the fields it wants, and the server returns data matching the query shape, subject to schema and authorization rules.

REST may expose several endpoints for related resources. GraphQL commonly exposes a schema through one endpoint, often `/graphql`.

Query:

```graphql
query {
  account(id: "101") {
    accountId
    balance
    currency
  }
}
```

Response:

```json
{
  "data": {
    "account": {
      "accountId": "101",
      "balance": 25000,
      "currency": "INR"
    }
  }
}
```

### 5.2 Core concepts

**Schema** defines types and operations.

**Query** reads data:

```graphql
query {
  account(id: "101") {
    balance
  }
}
```

**Mutation** changes data:

```graphql
mutation {
  transferMoney(
    fromAccount: "101",
    toAccount: "202",
    amount: 500
  ) {
    transactionId
    status
  }
}
```

**Subscription** receives updates over time, often through WebSocket or another supported transport:

```graphql
subscription {
  paymentStatus(paymentId: "P1001") {
    status
  }
}
```

**Resolver** is a server-side function that fetches or computes a field's value.

### 5.3 GraphQL schema example

```graphql
type Account {
  accountId: ID!
  balance: Float!
  currency: String!
}

type Query {
  account(id: ID!): Account
}

type Mutation {
  transferMoney(
    fromAccount: ID!
    toAccount: ID!
    amount: Float!
  ): Payment
}

type Payment {
  transactionId: ID!
  status: String!
}
```

`!` means the field or argument is non-null in the schema.

### 5.4 Advantages and challenges

Advantages:
- Client asks for exactly the fields it needs.
- Related data can be fetched in one query.
- Strongly typed schema.
- Useful for clients with different data requirements.
- Introspection can support tooling and documentation, if enabled.

Challenges:

**N+1 query problem:** a resolver fetches a list and then issues another query for each item's related data. Batching and caching, such as DataLoader-style approaches, can help.

**Query complexity:** deeply nested or broad queries can consume excessive resources. Depth limits, complexity limits, pagination, timeouts, and rate controls may be needed.

**Caching:** one endpoint and POST requests can make traditional URL-based HTTP caching less straightforward. Persisted queries, normalized client caches, and server-side caching are common approaches.

**Partial errors:** a response can contain both `data` and `errors`. HTTP 200 does not automatically mean every requested field succeeded.

### 5.5 GraphQL testing strategy

**Schema**
- Validate types and nullability.
- Validate query and mutation definitions.
- Verify deprecated fields and schema evolution.
- Verify introspection behavior according to security policy.

**Queries**
- Valid query and unknown field.
- Unknown or missing required argument.
- Incorrect variable type.
- Null for non-null field.
- Aliases and fragments.
- Nested relationships and pagination.

**Mutations**
- Create, update, and delete.
- Duplicate mutation submission.
- Authorization for each sensitive operation and field.
- Atomicity and persisted database state.
- Idempotency where supported by the mutation contract.

**Errors**
- Syntax and validation errors.
- Resolver errors.
- Partial data plus errors.
- No sensitive internal details in error responses.

**Security and performance**
- Field-level and object-level authorization.
- Query depth and complexity limits.
- Batching abuse and alias-based amplification.
- Rate limiting.
- N+1 query detection.
- Large response and timeout tests.

### 5.6 GraphQL automation example

Send the query as JSON:

```json
{
  "query": "query GetAccount($id: ID!) { account(id: $id) { accountId balance currency } }",
  "variables": {
    "id": "101"
  }
}
```

Rest Assured example:

```java
String requestBody = 