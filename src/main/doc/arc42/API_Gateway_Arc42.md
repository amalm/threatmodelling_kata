# Introduction & Goals

The `API Gateway` should provide a number of APIs for external `Integration Partners`.

## Quality Goals

### Security
* External `Integration Partners` should be authenticated using API keys.
** A short lived API key should be issued by an  `APi Gateways Administrator` and provided to the `Integration Partner Administrator`.
** The  `Integration Partner Administrator` should use the short lived API key to obtain a one year valid API key.
** The  `Integration Partner Administrator` should use the API key to renew it.
** Internal APIs to which the external APIs are matched are authenticated with JWT Bearer tokens.
** The short lived JWT bearer token is created using a provided X.509 certificate.

### Testability
* External `Integration Partners` should be able to use Postman to test APIs.
* External `Integration Partners` should be able to use Postman create (with the short time API key) and renew an API key (with any valid API key).

### Usability
* The external APIs are defined using OpenAPI.
* The external APIs are packages as nuget packages including README describing the use cases covered by the API.

# Constraints

## Protocols
The internal APIs are implemented using different protocols. These include but are not limited to:

* REST
* SOAP
* MQTT
* RabbitMQ
* gRPC

The internal protocols all have in common that they are secured using TLS and support authentication using X.509.

# Context & Scope

## Business Context

The `API Gateway` acts as the sole entry point for external `Integration Partners` to access internal backend services. It manages the full API key lifecycle and translates external API key authentication into short-lived JWT Bearer token authentication consumed by internal services.

```plantuml
@startuml Business Context
skinparam componentStyle rectangle
left to right direction

actor "API Gateway\nAdministrator" as GWAdmin
actor "Integration Partner\nAdministrator" as IPAdmin
actor "Integration Partner" as IP

rectangle "API Gateway System" {
  [API Gateway\n<<Spring Boot / Kubernetes>>] as AG
}

rectangle "Internal Systems" {
  [Internal APIs] as IA
}

database "PostgreSQL\n<<Liquibase>>" as DB

GWAdmin -down-> AG : issues short-lived API key
IPAdmin -down-> AG : creates / renews API key
IP -down-> AG : API calls\n(X-API-KEY)
AG -right-> IA : proxied requests\nTLS + JWT\n(HTTPS · SOAP · MQTT · AMQP · gRPC)
AG -down-> DB : persistence

note bottom of AG
  APIs defined in OpenAPI
  Distributed as NuGet packages
  Tested via Postman
end note
@enduml
```

## Technical Context

```plantuml
@startuml Technical Context
skinparam componentStyle rectangle

node "Integration Partner Environment" {
  [Postman / Client Application] as Client
}

node "API Gateway (Kubernetes)" {
  [API Gateway\n<<Spring Boot :8080>>] as AG
  database "PostgreSQL\n<<Liquibase :5432>>" as DB
}

node "Internal Network" {
  [REST / SOAP Services\n<<HTTPS :443>>] as ISRest
  [MQTT Broker\n<<TLS :8883>>] as ISMqtt
  [RabbitMQ\n<<AMQP TLS :5671>>] as ISAmqp
  [gRPC Services\n<<TLS :443>>] as ISGrpc
}

Client -right-> AG : HTTPS :443\n(X-API-KEY header)
AG --> ISRest : HTTPS + JWT Bearer
AG --> ISMqtt : MQTT/TLS + JWT
AG --> ISAmqp : AMQP/TLS + JWT
AG --> ISGrpc : gRPC/TLS + JWT
AG -down-> DB : JDBC :5432

note top of Client
  Consumes OpenAPI specs
  Uses NuGet client packages
end note
@enduml
```

# Solution Strategy

| Quality Goal | Solution Approach |
|---|---|
| **Security** | - Two-tier API key lifecycle: short-lived bootstrap keys exchanged for long-lived (1-year) operational keys<br>- Internal APIs authenticated via per-request JWTs signed with an X.509 certificate (asymmetric) |
| **Testability** | - All external APIs described with OpenAPI specifications<br>- Postman can import the spec for exploration<br>- Short-lived keys enable safe onboarding without exposing permanent credentials |
| **Usability** | - External APIs packaged as NuGet packages with embedded README documenting use cases<br>- OpenAPI enables automated client SDK generation |
| **Scalability** | - Kubernetes deployment enables horizontal scaling of API Gateway pods<br>- Stateless per-request JWT issuance supports multiple replicas without shared session state |
| **Maintainability** | - Standard Spring Boot DI, auto-configuration and Spring Security<br>- Liquibase for versioned, auditable DB schema migrations<br>- Slf4J for structured logging |

### Key Architectural Decisions

1. **Two-Tier API Key Lifecycle** — Short-lived keys (issued by the GW Admin) limit exposure during onboarding. Integration Partner Administrators exchange these for operational 1-year keys, reducing the risk window.
2. **JWT for Internal Auth** — Decouples external authentication (API key) from internal service authentication (JWT), allowing internal services to evolve their security contracts independently.
3. **X.509 Asymmetric JWT Signing** — Internal APIs only need the public key to verify tokens; no shared secrets are distributed to backend services.
4. **OpenAPI + NuGet Distribution** — Strongly-typed, versioned client packages reduce integration friction and errors for Integration Partners.
5. **PostgreSQL + Liquibase** — Relational persistence for API key metadata with versioned, peer-reviewed schema migrations.

# Building Block View

## Level 1 – System Black Box

The API Gateway exposes two interface groups: a **Key Management API** used by administrators and a set of **Business APIs** consumed by Integration Partners.

```plantuml
@startuml Building Block Level 1
skinparam componentStyle rectangle
left to right direction

actor "API Gateway\nAdministrator" as GWAdmin
actor "Integration Partner\nAdministrator" as IPAdmin
actor "Integration Partner" as IP

package "API Gateway System" {
  interface "Key Management API\nPOST /admin/keys/short-lived\nPOST /keys\nPUT  /keys/{id}/renew" as KMI
  interface "Business APIs\n/api/v1/**" as BAI

  [API Gateway\n<<Spring Boot>>] as AG

  KMI -- AG
  BAI -- AG
}

database "PostgreSQL\n<<Liquibase>>" as DB
component "Internal APIs" as IA

GWAdmin --> KMI : issue short-lived key
IPAdmin --> KMI : create / renew API key
IP --> BAI : API calls (X-API-KEY)
AG --> IA : TLS + JWT\n(HTTPS | SOAP | MQTT | AMQP | gRPC)
AG --> DB : JDBC
@enduml
```

## Level 2 – API Gateway White Box

```plantuml
@startuml Building Block Level 2
skinparam componentStyle rectangle

package "API Gateway  <<Spring Boot>>" {

  package "Web Layer" {
    [ApiKeyController] as AKC
    [BusinessApiController] as BAC
  }

  package "Security Layer" {
    [ApiKeyAuthFilter\n<<OncePerRequestFilter>>] as AAF
    [JwtTokenService] as JTS
    [CertificateService] as CS
  }

  package "Service Layer" {
    [ApiKeyService] as AKS
    [ApiProxyService] as APS
    [ProtocolAdapterService] as PAS
  }

  package "Persistence Layer" {
    [ApiKeyRepository\n<<Spring Data JPA>>] as AKR
    [CertificateRepository\n<<Spring Data JPA>>] as CR
  }

  AKC --> AKS : create / renew key
  BAC --> AAF : all requests filtered
  BAC --> APS : proxy to internal API
  AAF --> AKS : validate API key
  AAF --> JTS : issue JWT
  JTS --> CS : sign with X.509
  AKS --> AKR : CRUD
  CS --> CR : load certificate
  APS --> JTS : attach JWT to request
  APS --> PAS : dispatch by protocol
}

database "PostgreSQL" as DB
component "Internal APIs" as IA

AKR --> DB : JPA / JDBC
CR --> DB : JPA / JDBC
PAS --> IA : TLS + JWT\n(HTTPS | SOAP | MQTT | AMQP | gRPC)
@enduml
```

# Runtime View

## Scenario 1 – Short-Lived API Key Issuance

The API Gateway Administrator creates a short-lived key and communicates it out-of-band to the Integration Partner Administrator.

```plantuml
@startuml Scenario 1: Short-Lived Key Issuance
actor "API Gateway\nAdministrator" as GWAdmin
participant "API Gateway" as AG
participant "ApiKeyService" as AKS
database "PostgreSQL" as DB

GWAdmin -> AG : POST /api/v1/admin/keys/short-lived\n{partnerId, duration}
AG -> AKS : createShortLivedKey(partnerId, duration)
AKS -> DB : INSERT api_key\n(type=SHORT_LIVED, expiresAt=now+duration)
DB --> AKS : saved ApiKey
AKS --> AG : ApiKeyDTO
AG --> GWAdmin : 201 Created {apiKey, expiresAt}

note right of GWAdmin
  Key communicated out-of-band
  (e.g. secure email) to the
  Integration Partner Administrator
end note
@enduml
```

## Scenario 2 – Long-Lived API Key Creation

The Integration Partner Administrator exchanges the short-lived bootstrap key for a one-year operational key.

```plantuml
@startuml Scenario 2: Long-Lived Key Creation
actor "Integration Partner\nAdministrator" as IPAdmin
participant "API Gateway" as AG
participant "ApiKeyAuthFilter" as AAF
participant "ApiKeyService" as AKS
database "PostgreSQL" as DB

IPAdmin -> AG : POST /api/v1/keys\nX-API-KEY: <short-lived-key>
AG -> AAF : filter(request)
AAF -> AKS : validateKey(key)
AKS -> DB : SELECT api_key WHERE value=key
DB --> AKS : ApiKey (SHORT_LIVED, valid)
AKS --> AAF : authenticated
AAF --> AG : SecurityContext set
AG -> AKS : createLongLivedKey(partnerId)
AKS -> DB : INSERT api_key\n(type=LONG_LIVED, expiresAt=now+1year)
DB --> AKS : saved ApiKey
AKS --> AG : ApiKeyDTO
AG --> IPAdmin : 201 Created {apiKey, expiresAt}
@enduml
```

## Scenario 3 – API Key Renewal

The Integration Partner Administrator renews an existing key using any currently valid key.

```plantuml
@startuml Scenario 3: API Key Renewal
actor "Integration Partner\nAdministrator" as IPAdmin
participant "API Gateway" as AG
participant "ApiKeyAuthFilter" as AAF
participant "ApiKeyService" as AKS
database "PostgreSQL" as DB

IPAdmin -> AG : PUT /api/v1/keys/{id}/renew\nX-API-KEY: <valid-key>
AG -> AAF : filter(request)
AAF -> AKS : validateKey(key)
AKS -> DB : SELECT api_key WHERE value=key
DB --> AKS : ApiKey (valid)
AKS --> AAF : authenticated
AAF --> AG : SecurityContext set
AG -> AKS : renewKey(keyId)
AKS -> DB : UPDATE api_key\nSET expiresAt=now+1year
DB --> AKS : updated ApiKey
AKS --> AG : ApiKeyDTO
AG --> IPAdmin : 200 OK {apiKey, expiresAt}
@enduml
```

## Scenario 4 – Business API Request

An Integration Partner makes an authenticated API call. The Gateway validates the API key, issues a short-lived JWT, and proxies the request to the internal API.

```plantuml
@startuml Scenario 4: Business API Request
actor "Integration Partner" as IP
participant "API Gateway" as AG
participant "ApiKeyAuthFilter" as AAF
participant "ApiKeyService" as AKS
participant "JwtTokenService" as JTS
participant "CertificateService" as CS
participant "ApiProxyService" as APS
participant "Internal API" as IA

IP -> AG : GET /api/v1/resource\nX-API-KEY: <long-lived-key>
AG -> AAF : filter(request)
AAF -> AKS : validateKey(key)
AKS --> AAF : ApiKey (LONG_LIVED, valid, partnerId)
AAF --> AG : SecurityContext set
AG -> JTS : issueToken(partnerId, audience)
JTS -> CS : loadCertificate()
CS --> JTS : X.509 Certificate
JTS --> AG : signed JWT Bearer Token
AG -> APS : proxy(request, jwtToken)
APS -> IA : protocol-adapted request + JWT\n<<HTTPS | SOAP | MQTT | AMQP | gRPC>> over TLS
IA --> APS : response
APS --> AG : ResponseEntity
AG --> IP : 200 OK {data}
@enduml
```

# Deployment View

The API Gateway is deployed on a Kubernetes cluster:
- External traffic enters via an NGINX Ingress Controller
- Multiple API Gateway pod replicas support horizontal scaling (stateless, JWT-based)
- PostgreSQL runs as a StatefulSet for stable persistent storage
- X.509 certificates and database credentials are mounted from Kubernetes Secrets
- Application settings are provided via a ConfigMap

```plantuml
@startuml Deployment View
skinparam componentStyle rectangle

node "Kubernetes Cluster" {

  node "Ingress Controller" {
    [NGINX Ingress] as Ingress
  }

  node "api-gateway Namespace" {

    node "API Gateway Deployment\n(replicas: N)" {
      [api-gateway Pod 1\n<<Spring Boot :8080>>] as Pod1
      [api-gateway Pod N\n<<Spring Boot :8080>>] as PodN
    }

    node "postgresql StatefulSet" {
      database "PostgreSQL Pod\n<<:5432>>" as PG
    }

    node "Secrets" {
      artifact "db-credentials\n<<Secret>>" as DBSecret
      artifact "x509-certificate\n<<Secret>>" as CertSecret
    }

    node "Configuration" {
      artifact "app-config\n<<ConfigMap>>" as CM
    }
  }
}

actor "Integration Partner" as IP
actor "Administrator" as Admin

IP --> Ingress : HTTPS :443
Admin --> Ingress : HTTPS :443
Ingress --> Pod1 : HTTP :8080
Ingress --> PodN : HTTP :8080
Pod1 --> PG : JDBC :5432
PodN --> PG : JDBC :5432
Pod1 ..> DBSecret : mounts
Pod1 ..> CertSecret : mounts
Pod1 ..> CM : reads
PodN ..> DBSecret : mounts
PodN ..> CertSecret : mounts
PodN ..> CM : reads

node "Internal Network" {
  [REST / SOAP Services\n<<HTTPS :443>>] as ISRest
  [MQTT Broker\n<<TLS :8883>>] as ISMqtt
  [RabbitMQ\n<<AMQP TLS :5671>>] as ISAmqp
  [gRPC Services\n<<TLS :443>>] as ISGrpc
}

Pod1 --> ISRest : HTTPS + JWT Bearer
Pod1 --> ISMqtt : MQTT/TLS + JWT
Pod1 --> ISAmqp : AMQP/TLS + JWT
Pod1 --> ISGrpc : gRPC/TLS + JWT

note right of ISGrpc
  All gateway replicas
  connect identically
end note
@enduml
```

# Crosscutting Concepts
## Dependency Injection
Standard Spring Boot concepts for DI.

## Logging
DI Logging using Slf4J.

## Persistence
Postgres database including Liquibase for updates.

## UI
None, Postman is to be used for configuration.

# Domain Model

```plantuml
@startuml Domain Model
skinparam classAttributeIconSize 0

class IntegrationPartner {
  + id: UUID
  + name: String
  + status: PartnerStatus
}

class ApiKey {
  + id: UUID
  + value: String
  + type: ApiKeyType
  + issuedAt: Instant
  + expiresAt: Instant
  + status: KeyStatus
}

enum ApiKeyType {
  SHORT_LIVED
  LONG_LIVED
}

enum KeyStatus {
  ACTIVE
  REVOKED
  EXPIRED
}

class Certificate {
  + id: UUID
  + alias: String
  + subject: String
  + thumbprint: String
  + validFrom: Instant
  + validTo: Instant
  + pemEncoded: String
}

class ExternalApi {
  + id: UUID
  + path: String
  + method: HttpMethod
  + version: String
  + openApiSpecRef: String
}

class InternalApi {
  + id: UUID
  + protocol: InternalProtocol
  + baseUrl: String
}

enum InternalProtocol {
  REST
  SOAP
  MQTT
  AMQP
  GRPC
}

IntegrationPartner "1" --> "0..*" ApiKey : owns >
ApiKey --> ApiKeyType : typed as >
ApiKey --> KeyStatus : has status >
ExternalApi "1" --> "1" InternalApi : maps to >
InternalApi --> InternalProtocol : uses >
@enduml
```

| Entity | Key Attributes | Description |
|--------|----------------|-------------|
| `IntegrationPartner` | id, name, status | External organization authorized to consume APIs |
| `ApiKey` | id, value, type, issuedAt,<br>expiresAt, status, partnerId | - Authentication credential<br>- `SHORT_LIVED` keys bootstrap onboarding<br>- `LONG_LIVED` keys (1-year validity) are used for regular API calls |
| `ApiGatewayAdministrator` | id, username | - System operator who issues short-lived keys during partner onboarding<br>- Managed externally via Spring Security user store |
| `IntegrationPartnerAdministrator` | id, username, partnerId | - Representative of an Integration Partner<br>- Exchanges short-lived keys for long-lived keys and renews them |
| `Certificate` | id, alias, subject, thumbprint,<br>validFrom, validTo, pemEncoded | - X.509 certificate stored in DB / K8s Secret<br>- Used by `JwtTokenService` to sign JWT Bearer tokens |
| `JwtToken` _(not persisted)_ | sub (partnerId), aud (internalApi),<br>iat, exp | - Short-lived bearer token generated per business API request<br>- Verified by internal APIs using the certificate's public key |
| `ExternalApi` | id, path, method, version,<br>openApiSpecRef | - API endpoint exposed to Integration Partners<br>- Documented in OpenAPI and distributed as NuGet packages |
| `InternalApi` | id, protocol, baseUrl,<br>mappedExternalApiId | - Backend service endpoint<br>- Protocol: REST, SOAP, MQTT, AMQP, or gRPC (all over TLS)<br>- Gateway proxies requests here after JWT injection, adapting the protocol |
| `InternalProtocol` | _(enum)_ | Enumeration of supported backend protocols: `REST`, `SOAP`, `MQTT`, `AMQP`, `GRPC` |

# Architectural Decisions

## ADR-001: API Keys over HTTP Basic Authentication

**Status:** Accepted

**Context:** External Integration Partners must be authenticated before accessing any API. HTTP Basic Authentication (username + password over HTTPS) is a well-known alternative requiring minimal implementation effort.

**Decision:** Use opaque API keys (`X-API-KEY` header) instead of HTTP Basic Authentication.

**Reasons:**
- API keys can be scoped, rotated, and revoked per partner without coordinating a credential change across all systems
- The two-tier lifecycle (short-lived bootstrap key → long-lived operational key) limits the exposure window during onboarding; Basic Auth has no equivalent lifecycle concept
- API keys are opaque and carry no embedded identity, reducing information leakage; Basic Auth encodes the username in every request
- Rotating Basic Auth credentials across all Integration Partner systems is operationally costly; API key renewal is a single API call
- API keys integrate as a stateless custom `OncePerRequestFilter` in Spring Security with no session or user-directory dependency

**Consequences:**
- API key values **must** be stored as strong hashes (e.g. Argon2 / BCrypt) in PostgreSQL — never in plaintext
- A key management API and full lifecycle (issue, renew, revoke) must be implemented and maintained
- Integration Partners bear the same hygiene responsibility as with passwords: secure storage, no sharing, prompt rotation on suspected exposure

# Glossary

| Term | Definition |
|------|------------|
| **API Gateway** | - Central reverse proxy exposing external APIs to Integration Partners<br>- Manages authentication and routes requests to internal backend services |
| **API Key** | - Shared-secret credential used to authenticate Integration Partners<br>- Two types: `SHORT_LIVED` (temporary bootstrap) and `LONG_LIVED` (1-year operational) |
| **SHORT_LIVED Key** | - Temporary API key issued by the API Gateway Administrator<br>- Sole purpose is to bootstrap the creation of a LONG_LIVED key |
| **LONG_LIVED Key** | - Operational API key with 1-year validity<br>- Created and renewed by the Integration Partner Administrator |
| **Integration Partner** | External organization authorized to consume APIs exposed by the API Gateway |
| **Integration Partner Administrator** | - Representative of an Integration Partner<br>- Exchanges short-lived keys for long-lived keys and manages key renewal |
| **API Gateway Administrator** | Internal operator who issues short-lived API keys to Integration Partner Administrators during onboarding |
| **JWT (JSON Web Token)** | - Compact, URL-safe token containing signed claims (RFC 7519)<br>- Used to authenticate per-request calls to internal APIs |
| **Bearer Token** | - HTTP authentication scheme where possession of the token grants access<br>- Used with JWTs for internal API calls |
| **X.509 Certificate** | - Standard-format digital certificate holding a public/private key pair<br>- Used to asymmetrically sign and verify JWT Bearer tokens |
| **OpenAPI** | Language-agnostic specification standard (formerly Swagger) for describing RESTful APIs |
| **NuGet** | - Package manager for the .NET ecosystem<br>- Used to distribute versioned, strongly-typed API client packages to Integration Partners |
| **Postman** | API platform used by Integration Partners to explore, test, and prototype API calls |
| **Spring Boot** | Java framework for building production-ready microservices with embedded servers and auto-configuration |
| **Spring Security** | - Spring framework module providing authentication and authorization<br>- Used to implement API key validation and route protection |
| **Kubernetes (K8s)** | Open-source container orchestration platform used to deploy, scale, and manage the API Gateway |
| **Liquibase** | Database-independent library for tracking and applying versioned database schema migrations |
| **Slf4J** | - Simple Logging Facade for Java<br>- Decouples application code from the underlying logging implementation |
| **PostgreSQL** | Open-source relational database used to persist API key metadata and certificate references |
| **MQTT** | - Lightweight publish-subscribe messaging protocol (ISO/IEC 20922)<br>- Used here over TLS (port 8883) for Gateway ↔ internal broker communication |
| **AMQP / RabbitMQ** | - Advanced Message Queuing Protocol; RabbitMQ is the broker implementation<br>- Used here over TLS (port 5671) for event-driven internal service communication |
| **gRPC** | - High-performance RPC framework using HTTP/2 and Protocol Buffers<br>- Used for internal service communication over TLS |
| **InternalProtocol** | Enumeration of backend protocols supported by the Gateway's `ProtocolAdapterService`: `REST`, `SOAP`, `MQTT`, `AMQP`, `GRPC` |
| **ProtocolAdapterService** | Spring Boot component responsible for translating a proxied request + JWT into the appropriate wire protocol when calling an internal service |


