# Global API Security Standard (OWASP Inspired)

> Every API endpoint is a potential gateway to our system. We design and build with the assumption of a hostile environment and operate under a Zero-Trust security model. Security is a prerequisite for functionality.

---

## 1. The Three Pillars of API Security
1.  **Authenticate Everything**: Every single endpoint (except for public login/signup) MUST be protected by a robust authentication mechanism.
2.  **Authorize Everywhere**: Authentication is not enough. After authenticating, every request MUST be checked to ensure the user is authorized to perform the requested action on the specific resource.
3.  **Validate Always**: Never trust incoming data. Every piece of data from the request body, query parameters, and headers MUST be validated against a strict schema.

---

## 2. Mandatory Security Controls

#### **Authentication (A01 - Broken Object Level Authorization)**
- **Standard**: All APIs MUST use a centralized authentication service that issues short-lived stateless tokens (e.g., JWTs via an OIDC flow).
- **Rule**: The token's signature and expiration MUST be verified on every request.

#### **Authorization (A05 - Broken Function Level Authorization)**
- **Standard**: Implement Role-Based Access Control (RBAC).
- **Rule**: After authenticating, check the user's role against an explicit list of roles allowed for that endpoint and specific resource.
  `// Example: Check if the user is an owner of the document`
  `if (request.user.id !== document.ownerId) { throw new UnauthorizedError(); }`

#### **Input Validation (A03 - Injection)**
- **Standard**: Use a schema-based validation library (e.g., Zod, Joi, Pydantic).
- **Rule**: Define a strict schema for the request body of every `POST` and `PUT` endpoint. If validation fails, the API MUST immediately return a `400 Bad Request` response with a clear error message. Do not proceed with any business logic.

#### **Output and Error Handling (A07 - Security Misconfiguration)**
- **Standard**: Sanitize all data before sending it to the client.
- **Rule**: Error messages MUST NOT leak internal system details, stack traces, or sensitive information. Return generic, logged error messages.
  `// GOOD: { "error": "An internal server error occurred." }`
  `// BAD: { "error": "Failed to connect to database at mysql://user@..." }`

---

## 3. Other Critical Rules
- **Rate Limiting**: All public-facing endpoints MUST have rate limiting and brute-force protection to prevent Denial of Service (DoS) attacks.
- **HTTPS Only**: All API communication MUST be over HTTPS. HSTS headers should be enabled.
- **Logging & Monitoring**: Log all failed authentication and authorization attempts. Monitor for unusual request patterns.