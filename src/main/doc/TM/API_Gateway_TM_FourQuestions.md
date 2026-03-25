# Threat Model — API Gateway
**Method:** Four Questions Framework (Adam Shostack)  
**Input:** [API_Gateway_Arc42.md](../arc42/API_Gateway_Arc42.md)  
**Date:** 2026-03-25

---

## Q1 — What are we building?

### Actors

| Actor | Description |
|-------|-------------|
| **API Gateway Administrator** | Internal operator; issues short-lived bootstrap API keys to Integration Partner Administrators during onboarding |
| **Integration Partner Administrator** | External representative; exchanges short-lived keys for long-lived keys, renews keys |
| **Integration Partner** | External system or user; makes authenticated business API calls using a long-lived API key |

### Entry Points

| Entry point | Protocol | Auth |
|-------------|----------|------|
| `POST /admin/keys/short-lived` | HTTPS :443 | Spring Security (admin credentials) |
| `POST /keys` | HTTPS :443 | `X-API-KEY` (SHORT_LIVED) |
| `PUT /keys/{id}/renew` | HTTPS :443 | `X-API-KEY` (any valid) |
| `GET /api/v1/**` (Business APIs) | HTTPS :443 | `X-API-KEY` (LONG_LIVED) |

### Trust Boundaries

```
[ Internet ]
      │ HTTPS :443
      ▼
[ NGINX Ingress ]          ← TB1: Internet → Cluster
      │ HTTP :8080
      ▼
[ API Gateway Pod ]        ← TB2: Ingress → Gateway
  ├─ ApiKeyAuthFilter
  ├─ JwtTokenService  ─── X.509 private key (K8s Secret)
  ├─ ApiKeyService  ────── PostgreSQL (JDBC :5432)
  └─ ProtocolAdapterService
      │ TLS + JWT Bearer
      ▼
[ Internal APIs ]          ← TB3: Gateway → Internal Network
  (REST / SOAP / MQTT / AMQP / gRPC)

[ PostgreSQL ]             ← TB4: Gateway → Persistence
[ K8s Secrets ]            ← TB5: Pod runtime → Secret store
[ Logging pipeline ]       ← TB6: Application → Log storage
[ Out-of-band channel ]    ← TB7: Admin → Partner (key delivery)
```

### Key Data Flows

1. Admin issues short-lived key → stored (hashed) in PostgreSQL → delivered out-of-band to IP Admin
2. IP Admin exchanges short-lived key → Gateway validates, creates long-lived key, stores hash
3. Integration Partner sends `X-API-KEY` → Gateway validates hash → issues per-request JWT signed with X.509 → proxies to internal API over TLS
4. Internal APIs verify JWT using the public key only (no shared secrets)

---

## Q2 — What can go wrong?

Threats are enumerated outside-in, per trust boundary. STRIDE categories are noted for completeness.

### TB1 — Internet → NGINX Ingress

| # | Threat | STRIDE |
|---|--------|--------|
| T01 | Attacker floods the ingress with traffic, denying access to legitimate partners | D |
| T02 | Attacker obtains or forges a TLS certificate for the gateway's domain, performing a MITM on a partner's connection | S / T |
| T03 | Attacker scans exposed endpoints to enumerate API structure and key management URLs | I |

### TB2 — Ingress → API Gateway (API key surface)

| # | Threat | STRIDE |
|---|--------|--------|
| T04 | Attacker replays a captured `X-API-KEY` header to impersonate a legitimate partner | S |
| T05 | Attacker brute-forces or password-sprays the key management endpoint to guess a valid API key | S |
| T06 | Attacker uses a revoked or expired key that the Gateway fails to reject (e.g. stale cache) | S / E |
| T07 | Attacker modifies the `X-API-KEY` header in transit (if TLS termination is misconfigured) | T |
| T08 | An Integration Partner denies making API calls; no tamper-evident audit trail exists | R |
| T09 | One Integration Partner's long-lived key is accepted to call APIs scoped to another partner (missing partner scoping) | E |

### TB3 — API Gateway → Internal APIs

| # | Threat | STRIDE |
|---|--------|--------|
| T10 | Attacker intercepts a JWT and replays it to an internal API before expiry | S |
| T11 | Attacker performs a MITM on internal TLS connections to read or modify proxied payloads | T / I |
| T12 | Attacker injects malicious payloads via MQTT or AMQP messages through the Gateway (message injection) | T |
| T13 | JWT is issued with an overly long lifetime, extending the replay window | E |
| T14 | JWT `aud` (audience) claim is not validated by an internal API, allowing a token issued for service A to be used against service B | E |

### TB4 — Gateway → PostgreSQL

| # | Threat | STRIDE |
|---|--------|--------|
| T15 | Attacker injects SQL via an API key or partner ID parameter, reading or modifying the database | T / I |
| T16 | API key values stored in plaintext in the database; DB breach exposes all keys immediately | I |
| T17 | Database credentials leaked via environment variables, ConfigMap, or logs | I |
| T18 | Liquibase migration drops or weakens a security constraint (e.g. removes hash NOT NULL), undetected in review | T |

### TB5 — Gateway Pod → Kubernetes Secrets

| # | Threat | STRIDE |
|---|--------|--------|
| T19 | X.509 private key extracted from a K8s Secret due to overly permissive RBAC (any pod in namespace can read it) | I / E |
| T20 | K8s Secret mounted as environment variable and exposed via Spring Boot Actuator or heap dump | I |
| T21 | Secret value appears in pod startup logs or crash reports | I |

### TB6 — Application → Log Storage

| # | Threat | STRIDE |
|---|--------|--------|
| T22 | `X-API-KEY` header value logged in plaintext by request/response logging middleware | I |
| T23 | JWT Bearer token value logged, allowing replay from log storage | I |
| T24 | Attacker injects log-forging payloads via malicious header values (log injection / log4shell class of attack) | T |

### TB7 — Out-of-Band Key Delivery (Admin → IP Admin)

| # | Threat | STRIDE |
|---|--------|--------|
| T25 | Short-lived key delivered over unencrypted email or chat and intercepted | I |
| T26 | Short-lived key delivered to the wrong recipient (human error in addressing) | I |
| T27 | Short-lived key is valid for an excessively long duration, widening the interception window | E |

---

## Q3 — What are we going to do about it?

| # | Threat | Treatment | Countermeasure |
|---|--------|-----------|----------------|
| T01 | DDoS on ingress | Mitigate | Configure NGINX rate limiting and connection throttling; use a cloud WAF / DDoS scrubbing service upstream |
| T02 | TLS certificate spoofing / MITM | Mitigate | Enable HSTS with `includeSubDomains`; pin certificate or use CAA DNS records; automate certificate rotation |
| T03 | Endpoint enumeration | Mitigate | Do not expose OpenAPI spec on production endpoints; return 404 (not 405) for unlisted paths |
| T04 | API key replay | Mitigate | Enforce HTTPS everywhere (HSTS); consider adding per-request HMAC signing for highest-value endpoints |
| T05 | Brute-force key guessing | Mitigate | Rate-limit key management endpoints per source IP; lock out after N failed attempts; use high-entropy (≥256-bit) key values |
| T06 | Revoked key accepted | Mitigate | Validate key status on every request (no TTL cache longer than a few seconds); add revocation event to invalidate caches immediately |
| T07 | Key tampered in transit | Mitigate | Enforce TLS end-to-end including between Ingress and Gateway pod (mTLS within cluster) |
| T08 | No audit trail (repudiation) | Mitigate | Log all key-management and business API requests with partner ID, timestamp, and request hash to an immutable audit log |
| T09 | Cross-partner key misuse | Mitigate | Scope each API key to its `partnerId`; enforce partner context in `ApiKeyAuthFilter` — reject requests where key's `partnerId` ≠ requested resource's owner |
| T10 | JWT replay | Mitigate | Use short JWT expiry (≤ 5 min); add `jti` claim; maintain a short-lived deny-list of used `jti` values (Redis or in-memory with TTL) |
| T11 | MITM on internal TLS | Mitigate | Enforce mTLS between Gateway and all internal APIs; rotate internal certificates on a defined schedule |
| T12 | MQTT / AMQP message injection | Mitigate | Validate and sanitize all payload fields before forwarding; enforce message size limits and schema validation at `ProtocolAdapterService` |
| T13 | Overly long JWT lifetime | Mitigate | Cap JWT `exp` at 5 minutes in `JwtTokenService`; enforce this with a unit test |
| T14 | JWT audience not validated | Mitigate | Set `aud` claim to the specific internal service URL; require internal APIs to reject tokens with mismatched `aud` |
| T15 | SQL injection | Mitigate | Use only parameterized queries via Spring Data JPA — never string-concatenated SQL; add integration tests for injection payloads |
| T16 | API keys stored in plaintext | Mitigate | Store only Argon2id hash (already required by ADR-001); add a schema constraint `NOT NULL` on the hash column; verify in CI |
| T17 | DB credentials leaked | Mitigate | Mount DB credentials exclusively from K8s Secret (not ConfigMap); never log datasource URL with password; audit Spring Boot Actuator exposure |
| T18 | Liquibase migration weakens constraint | Mitigate | Require peer review of all Liquibase changesets; add a CI check that rejects migrations removing security-relevant constraints |
| T19 | Private key readable by wrong pods | Mitigate | Bind the Gateway service account to a Role that grants `get` only on the specific `x509-certificate` Secret; review RBAC quarterly |
| T20 | Secret exposed via Actuator or heap dump | Mitigate | Disable `/actuator/env` and `/actuator/heapdump` in production; mount secret as a file (not env var) and read programmatically |
| T21 | Secret in startup logs | Mitigate | Audit Slf4J log statements at startup; add a test that asserts no Secret values appear in captured log output |
| T22 | API key logged in plaintext | Mitigate | Configure log filter to redact `X-API-KEY` header before writing; verify with automated log-scrubbing test |
| T23 | JWT logged in plaintext | Mitigate | Redact `Authorization: Bearer …` header in all log appenders; include in same filter as T22 |
| T24 | Log injection | Mitigate | Sanitize all user-controlled header values before logging (strip newlines, carriage returns, and JNDI-style patterns) |
| T25 | Key intercepted in email / chat | Mitigate | Deliver short-lived keys only via an encrypted one-time-link service (e.g. sealed secret URL with single-use token); document in onboarding runbook |
| T26 | Key delivered to wrong recipient | Mitigate | Double-entry confirmation of recipient address in the admin UI before key issuance; send delivery receipt |
| T27 | Excessively long short-lived key validity | Mitigate | Enforce a maximum duration for short-lived keys (e.g. 24 hours) in `ApiKeyService`; reject admin requests exceeding this limit |

---

## Q4 — Did we do a good job?

### Coverage check
- [ ] Every threat T01–T27 has an explicit treatment — no silent gaps

### Verification criteria

| Control | Verification |
|---------|-------------|
| API key hashed (T16) | CI test asserts `api_key.value` column stores Argon2id hash; plaintext never written |
| `X-API-KEY` not logged (T22) | Automated test captures log output during a request and asserts header is absent |
| JWT `exp` ≤ 5 min (T13) | Unit test on `JwtTokenService` asserts expiry is within configured maximum |
| JWT `aud` validated (T14) | Integration test sends a JWT with wrong `aud`; internal mock service must reject it |
| RBAC on K8s Secret (T19) | `kubectl auth can-i get secret x509-certificate --as=system:serviceaccount:api-gateway:default` returns `no` for all other service accounts |
| Actuator endpoints disabled (T20) | Smoke test: `GET /actuator/env` returns 404 or 401 in production profile |
| Rate limiting active (T05) | Load test fires >N requests/minute from one IP; asserts HTTP 429 is returned |
| Partner scoping enforced (T09) | Integration test: key for partner A cannot retrieve resources belonging to partner B |
| Short-lived key max duration enforced (T27) | Unit test: `createShortLivedKey` with duration > 24h throws a validation error |
| Liquibase review gate (T18) | CI pipeline step fails if any Liquibase changeset drops a column named `*_hash` or `*_value` without explicit approval label |

### Re-run triggers

The threat model must be re-run when any of the following change:

- A new internal protocol is added (beyond REST / SOAP / MQTT / AMQP / gRPC)
- A new actor type is introduced (e.g. machine-to-machine integration without a human administrator)
- The API key lifecycle changes (e.g. adding key scopes, introducing refresh tokens)
- The JWT signing mechanism changes (e.g. moving to a KMS or rotating to a new algorithm)
- The deployment topology changes (e.g. multi-cluster, adding a service mesh)
- A security incident or near-miss occurs involving any of the trust boundaries above
