# NDB Utility Bill Payment System (UBPS) — System Design & Architecture

> **Interview Prep Guide** — Senior Software Engineer
> Use this document to confidently explain the system you built, the architectural decisions, and the design patterns involved.

---

## 1. What is UBPS?

UBPS is a **centralized utility bill payment platform** built for **NDB Bank (Sri Lanka)**. It enables NDB Bank customers to pay bills for **45+ utility providers** (electricity, telecom, insurance, finance, water, etc.) through a single unified system.

The system handles:
- **Real-time bill inquiries** (validate account/reference numbers)
- **Real-time & delayed bill payments** (post transactions to providers)
- **Payment reversals**
- **Transaction status tracking**
- **Offline batch file processing** (for providers without real-time APIs)
- **Email notifications** (asynchronous via message queues)

### Scale
- **45+ utility provider integrations** (CEB, SLT, Dialog, Mobitel, LECO, etc.)
- **Mixed integration protocols**: SOAP Web Services, REST APIs, file-based batch
- **Multiple validation methods**: Real-time WS, algorithmic (Luhn/check-digit), or none
- **4 environments**: Dev → QA → UAT → Production

---

## 2. High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          EXTERNAL CLIENTS                                   │
│         (NDB Internet Banking, Mobile Banking, Core Banking/ESB)            │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │ HTTPS (REST/JSON)
                                   ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                    API GATEWAY (Zuul) — Port 8090                            │
│  ┌─────────────┐  ┌──────────────────┐  ┌─────────────────────────────────┐ │
│  │ Route 40+   │  │ OAuth2 SSO +     │  │ ClientId JWT Validation Filter │ │
│  │ Services    │  │ JWT Validation   │  │ (Custom Zuul Pre-Filter)       │ │
│  └─────────────┘  └──────────────────┘  └─────────────────────────────────┘ │
│  Ribbon Load Balancing │ Hystrix Circuit Breaker │ Retry (MaxAutoRetries:3) │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
        ▼                          ▼                          ▼
┌───────────────┐   ┌──────────────────────┐   ┌──────────────────────────┐
│  AUTH SERVICE │   │    API SERVICE        │   │    WEB ADMIN DASHBOARD   │
│  (OAuth2/JWT) │   │  (API Orchestrator)   │   │   (Spring MVC + JSP)    │
│  Port 8063    │   │  Port: dynamic        │   │   Port: dynamic         │
│               │   │                       │   │                         │
│ • JWT Signing │   │ • Dynamic Feign       │   │ • Dashboard / Monitoring│
│   (JKS)      │   │   Client Routing      │   │ • Provider Management   │
│ • User/Role  │   │ • Circuit Breaker     │   │ • Manual Re-processing  │
│   Management │   │ • Request Logging     │   │ • Reports & Logs        │
│ • BCrypt     │   │ • Scope-based Auth    │   │ • User Management (UMM) │
│ • MySQL      │   │                       │   │ • Service Start/Stop    │
└───────┬───────┘   └───────────┬───────────┘   └──────────┬───────────────┘
        │                       │                          │
        │           ┌───────────┴───────────┐              │
        │           │  DYNAMIC ROUTING      │              │
        │           │  (by provider code)   │              │
        │           └───┬───┬───┬───┬───┬───┘              │
        │               │   │   │   │   │                  │
        ▼               ▼   ▼   ▼   ▼   ▼                  │
┌────────────────────────────────────────────────────────┐  │
│         45+ UTILITY PROVIDER MICROSERVICES             │  │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐        │  │
│  │ CEB  │ │ SLT  │ │Dialog│ │Mobitel│ │ LECO │  ...   │  │
│  │ UP   │ │ UP   │ │ GSM  │ │ UP   │ │ UP   │        │  │
│  └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘        │  │
│     │        │        │        │        │             │  │
│     └────────┴────────┴────┬───┴────────┘             │  │
│                            │                          │  │
│            INHERITS FROM:  ▼                          │  │
│  ┌─────────────────────────────────────────────────┐  │  │
│  │    UTILITY PROVIDER SERVICE CORE                │  │  │
│  │    (Shared Business Logic Engine)               │  │  │
│  │                                                 │  │  │
│  │  • OnlineServiceImpl (scheduled WS calls)       │  │  │
│  │  • OfflineServiceImpl (batch file processing)   │  │  │
│  │  • UbpsWsServiceImpl (real-time API logic)      │  │  │
│  │  • SoapWsClient / RestWsClient                  │  │  │
│  │  • FreeMarker Template Engine                   │  │  │
│  │  • Validation Algorithms (Luhn, check-digit)    │  │  │
│  └─────────────────────────────────────────────────┘  │  │
└────────────────────┬───────────────────────────────────┘  │
                     │  OpenFeign                           │
                     ▼                                      ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                      DB MIDDLEWARE SERVICE — Port 8064                       │
│         (Centralized Data Access Layer — REST over HTTP)                     │
│                                                                              │
│  Controllers: TxnDataMst, TxnDataHst, ActivityLog, EmailLog,                │
│  ProcessLog, UtilityProvider, UbpsSettings, WsSecurityConfig ...             │
│                                                                              │
│  ┌──────────────────┐  ┌────────────────────┐  ┌─────────────────────────┐  │
│  │ Transaction CRUD │  │ Provider Config     │  │ Logging & Audit        │  │
│  │ (online/offline) │  │ Management          │  │ (req/res, process,     │  │
│  │                  │  │                     │  │  activity, email)      │  │
│  └────────┬─────────┘  └────────┬────────────┘  └────────┬──────────────┘  │
│           │                     │                         │                  │
│           └─────────────────────┼─────────────────────────┘                  │
│                                 ▼                                            │
│                     ┌───────────────────────┐                                │
│                     │   MySQL (ubps_uat)    │                                │
│                     │   JPA + Spring Data   │                                │
│                     └───────────────────────┘                                │
└──────────────────────────────────────────────────────────────────────────────┘

┌────────────────────┐  ┌──────────────────────┐  ┌───────────────────────────┐
│   EMAIL SERVICE    │  │  DB SYNC SERVICE     │  │   CONFIG SERVER           │
│   Port 8081        │  │  Port 8082           │  │   Port 8888               │
│                    │  │                      │  │                           │
│ • ActiveMQ JMS     │  │ • Dual Datasource    │  │ • Spring Cloud Config     │
│   Queue Consumer   │  │   (internal +        │  │ • Native (classpath)      │
│ • SMTP (Gmail)     │  │    external/archive) │  │ • 50+ YAML configs        │
│ • Async email      │  │ • Scheduled Cron     │  │                           │
│   processing       │  │ • Manual REST API    │  │                           │
└────────────────────┘  └──────────────────────┘  └───────────────────────────┘

┌────────────────────────────────────────────┐
│       DISCOVERY SERVICE (Eureka)           │
│       Port 8061                            │
│                                            │
│  All services register here for            │
│  dynamic service discovery                 │
└────────────────────────────────────────────┘
```

---

## 3. Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Java 8 |
| **Framework** | Spring Boot 2.1.12 |
| **Cloud** | Spring Cloud Greenwich.SR3 |
| **Service Discovery** | Netflix Eureka |
| **API Gateway** | Netflix Zuul |
| **Load Balancing** | Ribbon (client-side) |
| **Circuit Breaker** | Hystrix + Resilience4J |
| **Inter-service Communication** | OpenFeign (declarative HTTP clients) |
| **Authentication** | OAuth2 + JWT (JKS keystore signing) |
| **Database** | MySQL (Spring Data JPA, HikariCP) |
| **Message Queue** | Apache ActiveMQ (JMS) |
| **Templating** | FreeMarker (for SOAP/REST request generation) |
| **Web UI** | Spring MVC + JSP/Thymeleaf |
| **External Integrations** | SOAP (WebServiceTemplate) + REST (RestTemplate) |
| **Build** | Maven (multi-module) |
| **CI/CD** | GitLab CI |
| **Monitoring** | Spring Boot Admin + Custom Actuator endpoints |
| **Config Management** | Spring Cloud Config (native/classpath) |

---

## 4. Key Microservices Explained

### 4.1 API Gateway (Zuul) — The Front Door
- **Routes 40+ services** behind a single entry point
- **OAuth2 SSO** — validates JWT tokens on every request
- **Custom `ClientIdAuthorizedFilter`** — a Zuul pre-filter that extracts `client_id` from the JWT and validates it matches the request body (prevents token misuse)
- **Ribbon** for client-side load balancing with retry logic
- **Hystrix** for fault tolerance (488s timeout)

### 4.2 Auth Service — Security Core
- **OAuth2 Authorization Server** with JWT tokens signed using JKS keystore
- **RBAC model**: User → Company → SystemRole → Privilege
- Supports password (BCrypt) and token-based authentication
- Tracks active user sessions
- Client details stored in MySQL (OAuth2 client_credentials flow for service-to-service auth)

### 4.3 API Service — Smart Router
- The **brain of the routing layer**
- Uses **Dynamic Feign Client** pattern: at runtime, creates and caches Feign clients targeting different provider microservices based on `utility_provider_code`
- **Circuit breaker** (Resilience4J) wraps every provider call
- **Scope-based authorization**: each API endpoint requires a specific OAuth2 scope (`validate-reference`, `transaction-post`, etc.)

### 4.4 Utility Provider Service Core — The Engine
> **This is the most important module architecturally** — explain this well!

- A **shared library** containing all business logic
- All 45 provider services inherit from this — each provider is just a **thin Spring Boot app + YAML config + FreeMarker templates**
- **Template Method Pattern**: Core defines the processing flow; provider-specific behavior is driven by configuration

### 4.5 DB Middleware — Data Access Layer
- **Single point of database access** for all services
- Exposes 17+ REST controllers for CRUD on transactions, providers, logs, settings
- All other services use **Feign clients** to talk to this service (not direct DB access)
- **Why this pattern?** → Centralized data consistency, single connection pool, easier auditing

### 4.6 Email Service — Async Notifications
- Listens on **ActiveMQ JMS queue** (`EMailQueue`)
- Decoupled from business logic — services just push to the queue
- SMTP via Gmail

### 4.7 DB Sync Service — Data Synchronization
- **Dual datasource**: internal MySQL + external/archive DB
- **Cron-scheduled** synchronization with manual REST trigger option
- Syncs transaction data from NDB's **Core Banking ESB** into UBPS

---

## 5. Core Business Flows

### 5.1 Bill Inquiry (Validate Reference)

```mermaid
sequenceDiagram
    participant Client as NDB Channel<br/>(Internet/Mobile Banking)
    participant GW as API Gateway<br/>(Zuul + OAuth2)
    participant API as API Service<br/>(Router)
    participant UP as Provider Service<br/>(e.g., CEB)
    participant Core as UP Service Core
    participant Ext as External Provider<br/>(CEB SOAP API)

    Client->>GW: POST /validate-reference<br/>{provider_code, reference_no}
    GW->>GW: Validate JWT + ClientId
    GW->>API: Route to API Service
    API->>API: Lookup provider → Get Feign target
    API->>UP: Dynamic Feign → /validate-reference
    UP->>Core: UbpsWsServiceImpl.validationReferenceNo()

    alt Validation Method = WEB_SERVICE
        Core->>Core: Build SOAP/REST request<br/>(FreeMarker template)
        Core->>Ext: SOAP call (ValidateAccountNo)
        Ext-->>Core: Response (valid/invalid + due amount)
    else Validation Method = ALGORITHM
        Core->>Core: Luhn / Check-digit validation
    else Validation Method = NONE
        Core->>Core: Return "Not Required"
    end

    Core-->>Client: {response_code, due_amount, description}
```

### 5.2 Bill Payment (Transaction Post)

```mermaid
sequenceDiagram
    participant Client as NDB Channel
    participant GW as API Gateway
    participant API as API Service
    participant UP as Provider Service
    participant Core as UP Service Core
    participant DB as DB Middleware
    participant Ext as External Provider

    Client->>GW: POST /transaction-post<br/>{provider, ref, amount, branch}
    GW->>API: Route (after JWT validation)
    API->>UP: Dynamic Feign → /transaction-post
    UP->>Core: UbpsWsServiceImpl.postTransaction()
    Core->>DB: Create TxnDataMst record

    alt Provider Type = ONLINE + REALTIME
        Core->>Core: Optional pre-validation
        Core->>Core: Build WS request (FreeMarker)
        Core->>Ext: SOAP/REST call (SavePayment)
        Ext-->>Core: Success/Failure response
        Core->>DB: Update txn status (S/F)
        Core-->>Client: {ubps_txn_id, response_code: 0}
    else Provider Type = ONLINE + DELAYED
        Core->>DB: Save as "Pending" (status: P)
        Core-->>Client: {response_code: 2 (pending)}
        Note over Core: Scheduler picks up later
    else Provider Type = OFFLINE
        Core->>DB: Save for batch processing
        Core-->>Client: {response_code: 0 (offline success)}
        Note over Core: Batch job → files → email
    end
```

### 5.3 Offline Batch Processing Flow

```mermaid
flowchart LR
    A[Cron Scheduler] --> B[Fetch Pending<br/>Transactions from DB]
    B --> C[Generate Data Files<br/>via FreeMarker]
    C --> D{Encryption<br/>Required?}
    D -->|Yes| E[PGP/GPG<br/>Encrypt]
    D -->|No| F[Generate<br/>Control File]
    E --> F
    F --> G[Push to<br/>JMS Queue]
    G --> H[Email Service<br/>Sends via SMTP]
    H --> I[Update Txn<br/>Status in DB]
```

---

## 6. Key Design Patterns & Decisions

### 6.1 Template Method + Configuration-Driven Architecture
> **This is the most impressive architectural decision — highlight this in the interview!**

Instead of writing 45 separate services with duplicated logic, we built a **single core engine** (`ubps-utility-provider-service-core`) that contains ALL business logic. Each provider service is a thin wrapper that contributes:
- **YAML configuration** (endpoints, ports, auth, processing modes)
- **FreeMarker templates** (SOAP XML / REST JSON request/response shapes)

**Benefits:**
- Adding a new provider = **create a new Spring Boot app + write config + write templates** (no business logic code)
- Bug fixes in core automatically apply to all 45 providers
- Consistent behavior across all providers
- Dramatically reduced codebase size and maintenance

### 6.2 Database Middleware Pattern (Data Access Microservice)
Instead of each service having its own database connection, ALL services go through `ubps-db-middleware-service`.

**Why?**
- **Centralized connection pooling** — MySQL connection limits
- **Single source of truth** — no data inconsistency
- **Audit trail** — all data access flows through one point
- **Schema changes** isolated to one service

**Trade-off:** Single point of failure (mitigated by Eureka health checks + Hystrix fallbacks)

### 6.3 Dynamic Feign Client Routing
The API Service dynamically creates and caches Feign clients at runtime based on the `utility_provider_code`. This allows:
- **No code changes** when adding new providers
- Provider service ID mapping stored in the database
- Cached for performance (`HashMap<serviceId, FeignClient>`)

### 6.4 Multi-Protocol Integration Strategy
```
┌─────────────────────────────────────────────────────┐
│              FreeMarker Template Engine              │
│  (Unified abstraction over SOAP / REST / File)      │
├─────────────────┬──────────────────┬────────────────┤
│   SOAP Client   │   REST Client    │  File/Email    │
│ WebServiceTmpl  │  RestTemplate    │  Batch + JMS   │
├─────────────────┼──────────────────┼────────────────┤
│  CEB, SLT,      │ Newer providers  │ Legacy         │
│  Dialog, etc.    │                  │ providers      │
└─────────────────┴──────────────────┴────────────────┘
```

FreeMarker templates act as the **abstraction layer** — the core engine doesn't care whether it's generating SOAP XML or REST JSON. The template handles the format.

### 6.5 Three-Tier Validation Strategy
| Method | When Used | How |
|---|---|---|
| `WEB_SERVICE` | Provider has real-time validation API | SOAP/REST call to provider |
| `ALGORITHM` | Provider has predictable reference format | Luhn, check-digit, regex validation |
| `NONE` | No validation possible/needed | Skip validation, accept reference |

### 6.6 Resilience Patterns
| Pattern | Implementation | Purpose |
|---|---|---|
| **Circuit Breaker** | Hystrix + Resilience4J | Prevent cascading failures |
| **Retry** | Ribbon (MaxAutoRetries: 3) | Handle transient failures |
| **Timeout** | Hystrix (488s), Ribbon (60s) | Prevent hanging requests |
| **Service Discovery** | Eureka | Dynamic routing, health checks |
| **Async Processing** | ActiveMQ JMS | Decouple email from business logic |
| **Delayed Processing** | Cron schedulers | Handle provider downtime gracefully |

---

## 7. Database Design (Key Entities)

```mermaid
erDiagram
    TxnDataMst {
        long txnId PK
        string systemReference
        string upId FK
        decimal amount
        string reference
        string invoice
        string description
        string txnTypeId
        date postDate
        string branch
        string branchName
        string tellerId
        string recStatus "A/RT/R/RO"
        string channel
        string txnSource "API/DBSYNC"
        string processType "REALTIME/DELAYED"
        string additionalRef1_5
        datetime uploadDateTime
    }

    TxnDataOnlineDetMst {
        long txnId PK
        string requestStatus "P/AP/S/F/JP"
        string stage
        int noOfAttempts
        string wsResponseCode
        string wsResponseDescription
    }

    TxnDataOfflineDetMst {
        long txnId PK
        string downloadedStatus "Y/N"
    }

    UtilityProviderMst {
        string upId PK
        string name
        string shortcode
        string type "ONLINE/OFFLINE/BOTH"
        string serviceProtocol "SOAP/REST"
        string validationMethod "WEB_SERVICE/ALGORITHM/NONE"
        string txnPostingMethod "REALTIME/DELAYED"
        boolean reversalStatus
    }

    TxnDataMst ||--o| TxnDataOnlineDetMst : "has online detail"
    TxnDataMst ||--o| TxnDataOfflineDetMst : "has offline detail"
    TxnDataMst }o--|| UtilityProviderMst : "belongs to"
```

**Transaction Statuses:**
- `recStatus`: `A` (Active) → `RT` (Reversal) → `RO` (Reversed-Original) | `R` (Rejected)
- `requestStatus`: `P` (Pending) → `S` (Success) / `F` (Failed) | `AP` (API Pending) | `JP` (JMS Pending)

---

## 8. Security Architecture

```mermaid
flowchart TD
    A[Client Request] --> B{API Gateway}
    B --> C[OAuth2 SSO Filter]
    C --> D[JWT Token Validation]
    D --> E[ClientId Authorization<br/>Custom Zuul Filter]
    E --> F{Valid?}
    F -->|No| G[401/403 Response]
    F -->|Yes| H[Route to Backend]
    H --> I[Resource Server<br/>JWT Public Key Validation]
    I --> J[Scope-Based Access Control<br/>validate-reference, transaction-post, etc.]
    J --> K[Business Logic]

    style G fill:#ff6b6b
    style K fill:#51cf66
```

**Key Security Features:**
- JWT tokens signed with **JKS keystore** (asymmetric RS256)
- **Scope-based authorization** per API endpoint
- **Custom Zuul filter** validates `client_id` in JWT matches request body
- **BCrypt** password hashing
- **RBAC**: User → Company → SystemRole → Privilege
- **OAuth2 client_credentials** for service-to-service authentication

---

## 9. Deployment Architecture

```
┌─────────────────────────────────────────────┐
│              4 Environment Profiles          │
│         dev → qa → uat → prod               │
│                                              │
│  Maven Profiles: -Pdev, -Pqa, -Puat, -Pprod │
│  Config Server: profile-based YAML           │
└─────────────────────────────────────────────┘

CI/CD: GitLab CI (.gitlab-ci.yml)
       Maven Release Plugin (automated versioning + tagging)
       Version: 4.1.114-SNAPSHOT (114 releases!)
```

**Service Startup Order:**
1. **Config Server** (8888) — must start first (all services fetch config from here)
2. **Discovery Server** (8061) — Eureka for registration
3. **Auth Service** (8063) — OAuth2 tokens
4. **DB Middleware** (8064) — database access
5. **API Gateway** (8090) — routing
6. **Email / DB Sync / Provider Services** — business services

---

## 10. Interview Talking Points

### "Tell me about a system you designed"
> *"I designed and built UBPS, a centralized utility bill payment platform for NDB Bank in Sri Lanka. It integrates with 45+ utility providers — telcos, electricity boards, insurance companies, water boards — through a unified microservices architecture using Spring Cloud. The system handles both real-time and batch bill payments, supporting SOAP, REST, and file-based integrations."*

### "What was the biggest architectural challenge?"
> *"Integrating 45+ providers, each with different protocols (SOAP vs REST vs file), authentication methods, and data formats. We solved this with a configuration-driven core engine using the Template Method pattern. Each provider service is a thin wrapper — just config YAML and FreeMarker templates — while the core handles all business logic. Adding a new provider takes hours, not weeks."*

### "How did you handle security?"
> *"OAuth2 with JWT tokens signed using JKS keystores. The API Gateway validates tokens and runs a custom Zuul filter that checks the client_id in the JWT matches the request body — preventing token misuse across clients. Backend services are OAuth2 resource servers with scope-based access control."*

### "How did you ensure reliability?"
> *"Multiple layers: Hystrix circuit breakers prevent cascading failures, Ribbon provides client-side load balancing with automatic retries, and we have a delayed processing mode — if a provider is down, transactions are saved as 'pending' and a cron scheduler retries them. For email, we use ActiveMQ JMS queues to decouple notifications from business logic."*

### "What would you improve?"
> *"I'd upgrade from Spring Cloud Netflix (Zuul, Hystrix — now in maintenance mode) to Spring Cloud Gateway and Resilience4J. I'd also consider event-driven architecture with Kafka for transaction processing, add distributed tracing (Zipkin/Jaeger), containerize with Docker/Kubernetes, and potentially break the DB Middleware into domain-specific data services to eliminate the single point of failure."*

---

## 11. Quick Reference — Service Port Map

| Service | Port | Role |
|---|---|---|
| Config Server | 8888 | Centralized configuration |
| Discovery (Eureka) | 8061 | Service registry & discovery |
| Auth Service | 8063 | OAuth2 + JWT authentication |
| DB Middleware | 8064 | Centralized database access |
| API Gateway (Zuul) | 8090 | Routing, security, load balancing |
| Email Service | 8081 | Async email via JMS + SMTP |
| DB Sync Service | 8082 | Scheduled data synchronization |
| Provider Services | Dynamic | 45+ utility provider integrations |
