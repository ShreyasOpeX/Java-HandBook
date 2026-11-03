# Module 13 — REST, Security & Testing
**Topics 56–59 | API contracts, identity and confidence**

## 56. REST principles, HTTP methods and status codes
REST is an architectural style based on resources, representations and a uniform interface. A REST API commonly identifies resources through URIs and uses HTTP semantics.

Methods:
- GET: retrieve representation; safe and idempotent.
- HEAD: GET-like metadata without response body; safe and idempotent.
- POST: process submitted data; commonly create or trigger processing; not inherently idempotent.
- PUT: create/replace resource at target URI; idempotent by intended semantics.
- PATCH: partial modification; idempotency depends on patch operation.
- DELETE: request removal; idempotent in intended effect.
- OPTIONS: discover communication options.

Idempotent means repeating the same request has the same intended server effect, not necessarily the same response.

Common status codes:
- 200 OK, 201 Created, 202 Accepted, 204 No Content.
- 301/302 redirects; 304 Not Modified.
- 400 Bad Request, 401 Unauthorized (authentication required/failed), 403 Forbidden (authenticated but not allowed), 404 Not Found, 409 Conflict, 422 Unprocessable Content.
- 429 Too Many Requests.
- 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout.

Use consistent error response bodies, validation, pagination, filtering and versioning strategy. Do not expose stack traces or internal implementation details to clients.

## 57. Spring Security, authentication and authorization
**Authentication** answers “who are you?” **Authorization** answers “what are you allowed to do?”

Spring Security commonly uses a filter chain:
1. Request enters servlet filter chain.
2. Security filters extract credentials and perform authentication.
3. AuthenticationManager delegates to AuthenticationProvider(s).
4. Successful authentication produces an Authentication object.
5. SecurityContext holds the current identity/authorities.
6. Authorization checks whether the request/method is permitted.

Use least privilege and deny by default. Apply URL-level and method-level authorization where appropriate. Roles are commonly represented as authorities with a ROLE_ prefix convention.

CSRF protection matters when browsers automatically attach credentials such as session cookies. Disabling CSRF may be appropriate for a genuinely stateless non-cookie API, but do not disable it blindly. CORS is a browser cross-origin policy, not authentication or authorization.

## 58. JWT, OAuth 2.0 and stateless authentication
**JWT** is a token format. A signed JWT commonly contains header, claims and signature. A signed JWT is not necessarily encrypted; do not put secrets or sensitive data in readable claims.

Validation should check:
- Signature using an allowed algorithm/key.
- Issuer and audience.
- Expiration and not-before.
- Token type/use and required claims.
- Key rotation and trusted key source.

Access tokens should be short-lived and protected in transit/storage. Refresh tokens need rotation/revocation strategy and secure storage. A JWT is not automatically safer than a server-side session.

**OAuth 2.0** is an authorization framework for delegated access. Common flows:
- Authorization Code with PKCE: recommended for public clients and modern user-facing apps.
- Client Credentials: machine-to-machine access.
- Refresh Token: obtain new access tokens subject to policy.

**OpenID Connect (OIDC)** adds an identity layer on OAuth 2.0, including ID tokens and user authentication. Do not confuse OAuth access tokens with OIDC ID tokens.

Stateless API authentication means the server need not store per-session state for each request, but revocation, logout, key rotation and authorization changes still need design.

## 59. Unit testing, Mockito and integration testing
Testing levels:
- **Unit test:** verifies a small unit in isolation; fast feedback.
- **Integration test:** verifies interaction between components such as repository/database or HTTP layer.
- **End-to-end test:** validates a complete user/system flow.

JUnit 5 basics: `@Test`, `@BeforeEach`, `@AfterEach`, `@ParameterizedTest`, assertions and lifecycle methods.

Mockito:
- `@Mock`: create test double.
- `@InjectMocks`: create subject and inject mocks where possible.
- `when(...).thenReturn(...)`: stub behaviour.
- `verify(...)`: verify interaction.
- `ArgumentCaptor`: inspect passed argument.

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock PaymentGateway gateway;
    @InjectMocks OrderService service;

    @Test
    void chargesGateway() {
        // Arrange, Act, Assert
    }
}
```

Use the Arrange–Act–Assert pattern. Test behaviour and outcomes, not private implementation details. Avoid excessive mocking of simple value objects. Integration tests can use Spring Boot test support and Testcontainers for realistic infrastructure dependencies. Keep tests deterministic and isolate external services.

## Interview checklist
- Safe vs idempotent HTTP methods.
- 401 vs 403; PUT vs PATCH; POST vs PUT.
- Authentication vs authorization; CSRF vs CORS.
- JWT structure and validation; JWT vs OAuth vs OIDC.
- Unit vs integration vs end-to-end tests.
- Mockito stubbing vs verification; when to use Testcontainers.

## Rapid revision
- HTTP semantics are part of the API contract.
- Authentication identifies; authorization permits/denies.
- Signed JWT payloads are readable unless encrypted.
- OAuth 2.0 is authorization; OIDC adds authentication.
- Test observable behaviour at the right level.
