# API Concepts: Questions and Answers

## 1. What is an API?

An **API (Application Programming Interface)** is a defined set of rules that allows two software applications to communicate. It specifies which operations can be requested, what data can be sent, and what response will be returned.

For example:

```text
GET https://api.example.com/users/123
```

This request can return details for user `123` without requiring the client to know how the server stores or retrieves the data.

Common API styles include REST, GraphQL, SOAP, gRPC, WebSocket, and webhook APIs.

## 2. What is an API Gateway?

An **API Gateway** is a central entry point for API requests. It forwards requests to backend services and can provide authentication, authorization, routing, rate limiting, caching, logging, monitoring, request validation, and load balancing.

```text
Client -> API Gateway -> Backend service
                         -> Database
                         -> External API
```

An API Gateway is useful because it centralizes security and operational policies that might otherwise be implemented separately in many services.

## 3. What are the API Gateway service providers?

Common API Gateway providers include:

| Provider | Product |
|---|---|
| Amazon Web Services | Amazon API Gateway |
| Microsoft Azure | Azure API Management |
| Google Cloud | Apigee and Google Cloud API Gateway |
| Cloudflare | Cloudflare API Gateway |
| Kong | Kong Gateway |
| MuleSoft | Anypoint API Manager |
| IBM | IBM API Connect |
| Tyk | Tyk API Gateway |
| NGINX | NGINX API Gateway |
| Traefik | Traefik Hub |
| Red Hat | 3scale |
| Oracle | Oracle API Gateway |
| Gravitee | Gravitee API Management |

## 4. Why are APIs used?

APIs are used to:

- Share data and functionality between applications.
- Integrate third-party services.
- Separate frontend and backend systems.
- Build reusable and microservice-based systems.
- Enable mobile, web, desktop, and IoT applications.
- Automate workflows.
- Allow third-party developers to extend a platform.
- Provide controlled access to payment, identity, maps, weather, cloud, AI, and media services.

## 5. What are the advantages and disadvantages of APIs?

### Advantages

- Reusability and faster development
- Easy integration
- Separation of concerns
- Support for many platforms
- Scalability
- Automation
- Controlled access to data and features
- Independent deployment of systems
- Third-party innovation

### Disadvantages

- Network latency
- Security risks
- Dependence on external providers
- Maintenance and documentation costs
- Version compatibility problems
- Rate limits and usage fees
- Monitoring and troubleshooting complexity
- Availability and performance dependencies
- Increased attack surface

## 6. Which programming languages are used to create APIs?

APIs can be created in almost any language that supports networking or HTTP. Common choices include:

| Language | Common frameworks |
|---|---|
| JavaScript/TypeScript | Express, NestJS, Fastify, Node.js |
| Python | FastAPI, Django REST Framework, Flask |
| Java | Spring Boot, Quarkus, Micronaut |
| C# | ASP.NET Core |
| Go | Gin, Echo, Fiber |
| PHP | Laravel, Symfony |
| Ruby | Rails, Sinatra |
| Kotlin | Ktor, Spring Boot |
| Rust | Actix, Axum, Rocket |
| Swift | Vapor |
| Elixir | Phoenix |

## 7. How do we test APIs?

API testing is done by sending requests and verifying status codes, headers, response bodies, security, performance, and database effects.

The general process is:

1. Read the API documentation.
2. Configure authentication and test data.
3. Send valid requests.
4. Send invalid and missing-parameter requests.
5. Check status codes and response data.
6. Verify authorization and access restrictions.
7. Test pagination, filtering, and error handling.
8. Measure response time and throughput.
9. Automate tests in a CI/CD pipeline.

API tests include unit tests, integration tests, contract tests, security tests, load tests, stress tests, and soak tests.

## 8. What tools, services, or software are used to test APIs?

Common API testing tools include:

| Tool | Typical use |
|---|---|
| Postman | Manual testing and collections |
| Insomnia | REST and GraphQL testing |
| Hoppscotch | Browser-based testing |
| curl | Command-line HTTP testing |
| HTTPie | Readable command-line testing |
| SoapUI | SOAP and REST testing |
| Swagger/OpenAPI tools | Documentation and validation |
| REST Assured | Java test automation |
| pytest | Python test automation |
| Jest/Vitest | JavaScript test automation |
| JMeter | Load and performance testing |
| k6 | Developer-oriented load testing |
| Gatling | Concurrent load testing |
| Locust | Python load testing |
| Pact | Contract testing |
| WireMock | Mock services |
| OWASP ZAP | Security scanning |
| Burp Suite | Security testing |
| GitHub Actions/GitLab CI/Jenkins | CI/CD automation |

Example `curl` request:

```bash
curl -X POST "https://api.example.com/v1/orders" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"productId":"P-123","quantity":2}'
```

## 9. What is API versioning, and what are its advantages and disadvantages?

**API versioning** identifies and manages changes to an API contract. It allows old and new clients to use compatible versions.

Common approaches include:

- **URL versioning:** `/api/v1/users`
- **Header versioning:** `Accept: application/vnd.example.v2+json`
- **Query versioning:** `/api/users?version=2`
- **Content negotiation:** A client requests a media type or representation

### Advantages

- Existing applications continue to work.
- Breaking changes can be managed.
- Clients can migrate on a controlled schedule.
- Old and new behavior can run simultaneously.
- Deprecation plans become clearer.

### Disadvantages

- Multiple versions require extra code and infrastructure.
- Documentation becomes more complex.
- Old versions require security patches and maintenance.
- Too many versions confuse consumers.
- Testing and monitoring costs increase.

Backward-compatible changes should be preferred. A new major version should be introduced only when a breaking change is necessary.

## 10. How do roles and permissions or RBAC play an important role in API development?

**RBAC (Role-Based Access Control)** grants permissions according to the roles assigned to a user.

Example:

| Role | Permissions |
|---|---|
| Reader | Read data |
| Editor | Create and update data |
| Approver | Approve submitted records |
| Administrator | Manage users and settings |
| Auditor | Read logs and reports |

RBAC is important because it:

- Prevents unauthorized actions.
- Implements the principle of least privilege.
- Simplifies permission management.
- Separates administrative, operational, and auditing duties.
- Protects multi-user and multi-tenant applications.
- Supports compliance and audit logging.

Authorization must always be checked on the server. Hiding a button or menu in a frontend does not prevent direct API calls.

Authentication identifies **who** is calling. Authorization determines **what** they are allowed to do.

## 11. What is API security?

**API security** protects APIs and their data from unauthorized access, misuse, and attack.

Important measures include:

- HTTPS/TLS encryption
- OAuth 2.0 or OpenID Connect
- API keys or signed requests where appropriate
- JWT validation
- RBAC and fine-grained authorization
- Resource ownership checks
- Input validation
- Output filtering
- Rate limiting
- Request-size limits
- CORS configuration
- Protection against SQL injection, SSRF, and script injection
- CSRF protection when browser cookies are used
- Secret management
- Security logging and monitoring
- Regular dependency updates
- Schema validation
- Penetration testing

OWASP API Security risks include broken authorization, broken authentication, excessive data exposure, unrestricted resource consumption, security misconfiguration, unsafe third-party API use, and server-side request forgery.

## 12. What is API performance?

**API performance** measures how quickly and reliably an API serves requests.

Important metrics include:

| Metric | Meaning |
|---|---|
| Latency | Time required to process a request |
| Response time | Time observed by the client |
| Throughput | Requests handled per unit of time |
| P95/P99 latency | Latency experienced by the slowest 95% or 99% |
| Error rate | Percentage of failed requests |
| Availability | Percentage of time the API operates |
| CPU and memory usage | Server resource consumption |
| Capacity | Maximum supported workload |

Performance can be improved through caching, database indexing, query optimization, pagination, compression, connection pooling, asynchronous processing, load balancing, CDNs, message queues, and horizontal scaling.

Example targets could be:

```text
P95 response time: below 500 ms
Availability: 99.9%
Error rate: below 1%
```

## 13. What are request headers, API URLs, status codes, request parameters, request bodies, and responses in APIs?

### Request headers

Headers contain request metadata:

```http
Authorization: Bearer eyJ...
Accept: application/json
Content-Type: application/json
User-Agent: My-Mobile-App/1.0
X-Request-ID: abc-123
```

### API URL

An API URL identifies a resource or operation:

```text
https://api.example.com/v1/users/123/orders?page=2&limit=20
```

- `https` is the protocol.
- `api.example.com` is the host.
- `/v1/users/123/orders` is the resource path.
- `page=2&limit=20` is the query string.

### Status codes

Status codes summarize the result:

| Code | Meaning |
|---|---|
| 200 | Request succeeded |
| 201 | Resource created |
| 202 | Request accepted |
| 204 | Success with no body |
| 400 | Invalid request |
| 401 | Authentication required or failed |
| 403 | Caller is forbidden |
| 404 | Resource not found |
| 409 | Conflict |
| 422 | Request data is invalid |
| 429 | Too many requests |
| 500 | Internal server error |
| 502 | Bad gateway |
| 503 | Service unavailable |
| 504 | Gateway timeout |

### Request parameters

Parameters carry request values:

```text
GET /users/123
GET /users?page=2&limit=20&sort=name
```

- `123` is a path parameter.
- `page`, `limit`, and `sort` are query parameters.
- Headers and cookies can also contain parameters.

### Request body

A request body sends data, usually as JSON:

```http
POST /api/v1/orders
Content-Type: application/json

{
  "productId": "P-123",
  "quantity": 2
}
```

Body formats may include JSON, XML, form data, multipart data, plain text, or binary data.

### Response

A response contains a status code, headers, and an optional body:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/v1/orders/987

{
  "id": 987,
  "status": "pending",
  "total": 299.00
}
```

Error responses should include an accurate status code and a safe, useful error message.

## 14. List 10 APIs from different domains or business sectors that support different environments, multiple operating systems, and multimedia devices.

| Domain | API | Supported environments |
|---|---|---|
| Maps and transportation | Google Maps Platform | Websites, Android, iOS, vehicles, navigation devices |
| Payments | Stripe API | Websites, mobile apps, POS systems, servers |
| Social media | X (Twitter) API | Web, Android, iOS, desktop, bots |
| Communications | Twilio API | Web, mobile, PBX, call-center, messaging systems |
| Cloud storage | Google Drive API | Windows, macOS, Linux, Android, iOS, browsers |
| Weather | OpenWeather API | Websites, phones, TVs, dashboards, IoT devices |
| Music streaming | Spotify Web API | Web, Android, iOS, TVs, speakers |
| E-Commerce | Amazon Marketplace SP-API | Online stores, desktop applications, servers |
| Healthcare | FHIR APIs | Hospitals, browsers, mobile apps, medical devices |
| Artificial intelligence | OpenAI API | Web, mobile, desktop, server, IoT applications |

Before production use, verify current authentication methods, pricing, terms, service regions, supported platforms, and API limits for each provider.