# Forte — System Design & Architecture (Interview Guide)

> **What is Forte?** A cloud-native **medical insurance quotation management platform** built with a **microservices architecture**, deployed on **AWS EKS** using **GitOps (ArgoCD)**. It handles the full lifecycle of medical insurance quotations — from creation through underwriting review, plan selection, premium calculation, document generation, and customer communication.

---

## 1. High-Level Architecture Diagram

```mermaid
graph TB
    subgraph Client Layer
        Browser["Browser (End Users)"]
    end

    subgraph AWS Cloud - ALB
        ALB["AWS ALB<br/>(SSL Termination)"]
    end

    subgraph EKS Cluster - Kubernetes
        subgraph Ingress Routes
            R1["/ → Medical Webapp"]
            R2["/gateway → Cloud Gateway"]
            R3["/auth → Keycloak"]
        end

        subgraph Frontend
            MW["Medical Webapp<br/>(Next.js 16 + React 19)<br/>Port 3000"]
        end

        subgraph API Gateway
            GW["Cloud Gateway<br/>(Spring Cloud Gateway)<br/>Port 8080"]
        end

        subgraph Backend Microservices
            MS["Medical Service<br/>(Core Business Logic)"]
            DS["Document Service<br/>(File Mgmt & PDF Gen)"]
            NS["Notification Service<br/>(Email, SMS, OTP, SSE)"]
            BPM["BPM Rule Engine<br/>(CibSeven/Camunda)"]
            CDP["Core Data Pull Service<br/>(Read from Core System)"]
            CDPS["Core Data Push Service<br/>(Write to Core System)"]
            UMM["UMM Service<br/>(User Management)"]
        end

        subgraph Identity & Access
            KC["Keycloak 26.6.3<br/>+ UMM SPI Plugin"]
        end
    end

    subgraph Data Layer
        PG["Amazon Aurora PostgreSQL<br/>(Multiple DBs on 1 Cluster)"]
        RD["Amazon ElastiCache Redis<br/>(Shared Instance)"]
    end

    subgraph AWS Services
        SM["AWS Secrets Manager"]
        ECR["AWS ECR<br/>(Container Registry)"]
        S3["AWS S3<br/>(Document Storage)"]
    end

    Browser --> ALB
    ALB --> R1 & R2 & R3
    R1 --> MW
    R2 --> GW
    R3 --> KC

    MW -->|"API Calls via /gateway"| GW
    MW -->|"SSE Streams"| GW

    GW -->|"CircuitBreaker"| MS
    GW -->|"CircuitBreaker"| DS
    GW -->|"CircuitBreaker"| NS
    GW -->|"CircuitBreaker"| BPM

    MS --> PG & RD
    MS -->|"HTTP"| BPM
    MS -->|"HTTP"| CDP
    MS -->|"HTTP"| DS
    MS -->|"JWT Validation"| KC
    DS --> PG & RD
    NS --> PG & RD
    BPM --> RD
    CDP --> PG
    CDPS --> PG & RD
    UMM --> PG & RD
    KC --> PG
    KC -->|"SPI Plugin → HTTP"| UMM

    style Browser fill:#4A90D9,color:#fff
    style ALB fill:#FF9900,color:#fff
    style GW fill:#6DB33F,color:#fff
    style MW fill:#000000,color:#fff
    style MS fill:#6DB33F,color:#fff
    style DS fill:#6DB33F,color:#fff
    style NS fill:#6DB33F,color:#fff
    style BPM fill:#6DB33F,color:#fff
    style CDP fill:#6DB33F,color:#fff
    style CDPS fill:#6DB33F,color:#fff
    style UMM fill:#6DB33F,color:#fff
    style KC fill:#4A90D9,color:#fff
    style PG fill:#336791,color:#fff
    style RD fill:#DC382D,color:#fff
```

---

## 2. Technology Stack Summary

| Layer | Technology | Key Details |
|-------|-----------|-------------|
| **Frontend** | Next.js 16.2 + React 19 + TypeScript | App Router, Ant Design v6, Zustand state management |
| **API Gateway** | Spring Cloud Gateway (Reactive/Netty) | Route-based proxying, CircuitBreaker per route, CORS, JWT validation |
| **Backend Services** | Java 21 + Spring Boot 4.0 | 7 microservices, REST APIs, OAuth2 Resource Server |
| **BPM Engine** | CibSeven (Camunda fork) | BPMN process orchestration, External Task pattern, DMN rules |
| **Identity** | Keycloak 26.6.3 | OIDC/OAuth2, custom SPI plugin for user federation |
| **Database** | Amazon Aurora PostgreSQL | Single cluster, multiple databases, Flyway migrations |
| **Caching** | Amazon ElastiCache Redis | Shared instance, per-cache TTL, Lettuce connection pool |
| **Container Orchestration** | AWS EKS (Kubernetes) | Helm charts, 10 pods per environment |
| **CI/CD** | AWS CodePipeline + CodeBuild + ArgoCD | GitOps, automated dev deploys, manual staging promotes |
| **Cloud** | AWS (ap-southeast-1) | ALB, ECR, Secrets Manager, IAM IRSA, S3 |

---

## 3. Microservices Breakdown

### 3.1 Cloud Gateway (Spring Cloud Gateway)
> **Single entry point** for all backend API traffic

- Built on **Spring WebFlux** (non-blocking, Netty-based)
- Routes requests to downstream services by path prefix:
  - `/medical-service/**` → Medical Service
  - `/document-service/**` → Document Service
  - `/notification-service/**` → Notification Service
  - `/bpm-workflow/**` → BPM Rule Engine
- **Resilience4j CircuitBreaker** on every route (count-based sliding window, 50% failure threshold, 10s open→half-open wait)
- **JWT validation** via Keycloak (OAuth2 Resource Server)
- **Redis caching** for user role lookups (avoids repeated Keycloak calls)
- **CORS** handling + deduplication of downstream CORS headers
- Global filters: `StripPrefix=1`, `RequestSize` limits (5MB–50MB per route)

---

### 3.2 Medical Service API ⭐ (Core Business Service)
> **The heart of the system** — manages quotations, products, plans, premiums, and customers

**Scale:** 41 Controllers · 54 Entities · 97 Flyway Migrations · 20+ Redis Caches

**Key Responsibilities:**
- **Insurance Product & Plan Management** — products, plan types, benefits, attributes, geographic coverage
- **Quotation Lifecycle** — create → assign → submit → underwriter review → approval/rejection → PDF generation
- **Premium Calculation** (Strategy Pattern):
  - `PremiumCalculateStrategy` — base premium
  - `DeductibleTaxStrategy` — deductible taxes
  - `FamilySizeDiscountStrategy` — family size discounts
  - `GeoWisePremiumTaxStrategy` — geographic premium taxes
- **Customer Management** — individual + corporate customers, addresses, contacts
- **BPM Integration** — starts/completes workflow tasks via CibSeven external task client
- **Role-based Access** — menu visibility and data access controlled by Keycloak roles

**Database:** Aurora PostgreSQL (`medicaldb`), 54 entities with Flyway-managed schema
**Cache:** Redis with 20+ named caches (10–30 min TTL)
**Inter-service Calls:** BPM Engine, Core Data Pull, Document Service, Keycloak (all with CircuitBreaker)

---

### 3.3 BPM Rule Engine (CibSeven / Camunda)
> **Orchestrates the quotation workflow** using BPMN process definitions

- Embeds **CibSeven** (Camunda 7 fork) process engine
- Manages **process instances** for each quotation workflow
- Provides **decision engine** (DMN) for business rule evaluation
- Publishes **real-time task events via Redis Pub/Sub → SSE** to the frontend
- Services: `BpmService`, `TaskService`, `DecisionEngineService`, `CamundaDeploymentService`
- **SSE + Redis**: `SseEmitterRegistry` + `RedisPublisherService` + `SseRedisSubscriberService` for real-time task status push

---

### 3.4 Document Service
> **Manages document uploads, downloads, and PDF generation**

- **5 Controllers**: Documents, Document Categories, Document Types, PDF Templates, Generated Documents
- Handles file upload/download (ID cards, medical history, payment slips, insurance policies)
- **PDF generation** from templates for quotation documents
- Integrates with S3 or local file storage
- Has its own PostgreSQL database for document metadata

---

### 3.5 Notification Service
> **Multi-channel notification delivery** — Email, SMS, OTP, and In-App

- **4 Controllers**: Email, SMS, OTP, In-App Notifications
- **Real-time SSE** (Server-Sent Events) via `SseEmitterRegistry` for live in-app notifications
- Event-driven architecture internally: `messaging/event` → `messaging/publisher` → `messaging/listener`
- Notification state tracking (read/unread counts)
- Keycloak integration for user-targeted notifications

---

### 3.6 UMM Service (User Management Module)
> **Centralized user management** — CRUD operations for users, roles, groups

- **Controllers**: `UserController` — user CRUD, search, group/role management
- Connected to Keycloak via the **UMM SPI Plugin** (custom User Storage Provider)
- Keycloak delegates user authentication & lookups to this service
- Has its own PostgreSQL database for user data

---

### 3.7 Core Data Pull Service
> **Reads data from the external core insurance system**

- **Controllers**: `DropdownController` (fetch master data), `CustomerController` (validate customers), `UserController`
- Provides dropdown/reference data to the Medical Service
- Customer validation against the core system

### 3.8 Core Data Push Service
> **Writes/syncs data back to the core insurance system**

- Pushes finalized quotation data back to the legacy/core system
- Has its own PostgreSQL database + Redis cache

---

## 4. Frontend Architecture (Medical Webapp)

```mermaid
graph LR
    subgraph "Next.js 16 App (App Router)"
        subgraph Pages
            QL["Quotation List"]
            QN["New Quotation"]
            QE["Edit Quotation"]
            UWR["UW Reviews"]
            TPA["TPA Feedback"]
            BPMV["BPM Viewer"]
        end

        subgraph State["Zustand Stores (14)"]
            US["userStore"]
            QS["quotationStore"]
            QDS["quotationDetailsStore"]
            PHS["policyHolderStore"]
            DS["dependantStore"]
            BCS["benefitCompareStore"]
            DSS["documentServiceStore"]
            NTS["notificationStore"]
        end

        subgraph "API Layer"
            AC["apiClient<br/>(Axios → /gateway)"]
            NC["notificationClient<br/>(Axios → /gateway)"]
            SSE1["SSE: Notifications"]
            SSE2["SSE: BPM Task Events"]
        end

        subgraph Auth
            NA["NextAuth v4<br/>(Keycloak OIDC)"]
        end
    end

    Pages --> State
    State --> AC & NC
    Pages --> SSE1 & SSE2
    NA -->|"JWT Token"| AC & NC
```

**4 User Roles with Different Dashboards:**

| Role | Home Page | Key Actions |
|------|-----------|-------------|
| **Producer** | Quotation List | Create quotations, manage dependants, upload payment slips, send docs to customers |
| **Underwriter (UW)** | UW Reviews | Review quotations, extend expirations, approve/reject |
| **TPA** | TPA Feedback | Provide standard & customized feedback on quotations |
| **Admin** | BPM Viewer | View/manage BPMN process diagrams |

---

## 5. Authentication & Authorization Flow

```mermaid
sequenceDiagram
    participant U as User Browser
    participant MW as Medical Webapp
    participant KC as Keycloak
    participant SPI as UMM SPI Plugin
    participant UMM as UMM Service
    participant GW as API Gateway
    participant MS as Medical Service

    U->>MW: Login Request
    MW->>KC: OIDC Auth (Authorization Code Flow)
    KC->>SPI: Validate Credentials
    SPI->>UMM: POST /users/{id}/credentials/verify
    UMM-->>SPI: Valid ✓
    SPI-->>KC: Authenticated
    KC-->>MW: JWT (Access + Refresh Token)
    MW-->>U: Logged In

    U->>MW: API Request
    MW->>GW: Request + Bearer JWT
    GW->>GW: Validate JWT (Keycloak Public Key)
    GW->>MS: Forward Request
    MS-->>GW: Response
    GW-->>MW: Response
    MW-->>U: Display Data
```

**Key Design Decisions:**
- **User Federation via SPI Plugin** — Users stored in UMM Service, not Keycloak's internal DB. Keycloak acts as the OIDC provider but delegates storage to our service.
- **JWT Validation at Gateway** — Gateway validates tokens centrally, reducing load on Keycloak
- **Role Caching in Redis** — Gateway caches user roles from JWT to avoid repeated parsing
- **Silent Token Refresh** — Frontend auto-refreshes tokens using refresh_token grant (30-min session)

---

## 6. Quotation Workflow (BPM-Driven)

```mermaid
stateDiagram-v2
    [*] --> PolicyholderDetails: Producer Creates Quotation
    PolicyholderDetails --> RiskDetails: Tab: Risk Assessment
    RiskDetails --> PlanSelection: Tab: Choose Plan
    PlanSelection --> PremiumCalculation: Calculate Premium
    PremiumCalculation --> QuotationReview: Review & Submit

    QuotationReview --> UWReview: Sent to Underwriter
    UWReview --> TPAFeedback: UW Requests TPA Input
    UWReview --> Approved: UW Approves
    UWReview --> Rejected: UW Rejects

    TPAFeedback --> UWReview: TPA Submits Feedback
    Approved --> DocumentGeneration: Generate Quotation PDF
    DocumentGeneration --> SendToCustomer: Producer Sends to Customer
    SendToCustomer --> CustomerResponse: Awaiting Response
    CustomerResponse --> PaymentUpload: Customer Accepts
    CustomerResponse --> Rejected: Customer Declines
    PaymentUpload --> [*]: Complete
    Rejected --> [*]
```

**How BPM Works in This System:**
1. Producer creates a quotation → Medical Service calls BPM Engine to **start a process instance**
2. BPM Engine assigns tasks to users based on BPMN flow definition
3. Each task completion triggers a **Redis Pub/Sub event**
4. BPM Engine pushes event via **SSE** to connected browsers
5. Frontend **Zustand sseStore** receives task events and updates the UI in real-time
6. Medical Service acts as a **Camunda External Task Worker** for automated steps

---

## 7. Data Architecture

```mermaid
erDiagram
    AURORA_CLUSTER ||--o{ MEDICAL_DB : contains
    AURORA_CLUSTER ||--o{ DOCUMENT_DB : contains
    AURORA_CLUSTER ||--o{ NOTIFICATION_DB : contains
    AURORA_CLUSTER ||--o{ UMM_DB : contains
    AURORA_CLUSTER ||--o{ PUSH_DB : contains
    AURORA_CLUSTER ||--o{ KEYCLOAK_DB : contains

    MEDICAL_DB {
        table quotations "54 entities total"
        table products
        table plans
        table benefits
        table customers
        table applicants
        int flyway_migrations "97 versions"
    }

    REDIS_CLUSTER {
        cache quotationForm "30min TTL"
        cache plans "10min TTL"
        cache benefitGroups "10min TTL"
        cache keycloakRoles "5min TTL"
        cache compareBenefits "10min TTL"
        pubsub bpm_task_events "Real-time"
    }
```

**Key Design Decisions:**
- **Single Aurora Cluster, Multiple Databases** — cost-effective, services have separate DBs for isolation but share infrastructure
- **Redis for Both Caching & Pub/Sub** — no separate message broker needed, Redis handles both
- **JSONB Columns** — PostgreSQL JSONB for flexible/dynamic data (benefit data, question data, family discount configs)
- **Flyway Migrations** — 97 versioned migrations for safe schema evolution

---

## 8. Deployment Architecture

```mermaid
graph TB
    subgraph "CI/CD Pipeline"
        PR["PR to Dev Branch"] -->|"EventBridge"| CB["AWS CodeBuild"]
        CB -->|"Build & Push"| ECR["AWS ECR"]
        CB -->|"Update image tag"| HC["forte-helm-charts<br/>(Git Repo)"]
        HC -->|"ArgoCD Auto-Sync"| DEV["Dev Cluster"]

        MAIN["Merge to Main"] -->|"Manual Trigger"| CP["AWS CodePipeline"]
        CP -->|"Build rc-N tag"| ECR
        CP -->|"Update image tag"| HC
        HC -->|"ArgoCD Auto-Sync"| STG["Staging Cluster"]
    end

    subgraph "EKS Cluster (per environment)"
        NS["Namespace: forte-dev / forte-staging"]
        NS --> P1["cloud-gateway :8080"]
        NS --> P2["medical-service :8080"]
        NS --> P3["umm-service :8080"]
        NS --> P4["notification-service :8080"]
        NS --> P5["document-service :8080"]
        NS --> P6["core-data-pull-service :8080"]
        NS --> P7["core-data-push-service :8080"]
        NS --> P8["bpm-rule-engine :8080"]
        NS --> P9["medical-webapp :3000"]
        NS --> P10["keycloak :8080"]
    end

    subgraph "Kubernetes Resources (per service)"
        DEP["Deployment"]
        SVC["ClusterIP Service"]
        CM["ConfigMap<br/>(application.yml)"]
        SPC["SecretProviderClass<br/>(AWS Secrets Manager)"]
        SA["ServiceAccount<br/>(IRSA)"]
    end
```

**Key Points to Mention:**
- **10 pods** per environment (9 microservices + Keycloak)
- **GitOps** — `forte-helm-charts` is the single source of truth
- **ArgoCD** auto-syncs with prune + selfHeal enabled
- **IRSA** (IAM Roles for Service Accounts) — each pod has least-privilege AWS access
- **CSI Secrets Store Driver** — secrets pulled from AWS Secrets Manager at pod startup, never in config files
- **Two environments**: Dev (auto-deploy on PR) and Staging (manual promotion from `main`)

---

## 9. Key Design Patterns Used

| Pattern | Where Used | Why |
|---------|-----------|-----|
| **API Gateway** | Cloud Gateway | Single entry point, cross-cutting concerns (auth, CORS, rate limiting) |
| **Circuit Breaker** | Gateway + Medical Service | Resilience against downstream failures, prevents cascade |
| **Strategy Pattern** | Premium Calculation | Different calculation strategies (base, tax, discount) composed flexibly |
| **Event-Driven (Pub/Sub)** | BPM → Redis → SSE | Real-time task status without polling |
| **External Task Pattern** | BPM + Medical Service | Decouples BPM engine from business logic execution |
| **User Federation (SPI)** | Keycloak + UMM Plugin | Single auth provider with external user storage |
| **Database-per-Service** | All services | Each service owns its data, loose coupling |
| **GitOps** | ArgoCD + Helm | Declarative deployments, audit trail, easy rollback |
| **Backend-for-Frontend** | Next.js API routes (SSE proxies) | Server-side SSE proxying protects credentials |
| **Repository Pattern** | All Spring services | Clean separation of data access from business logic |

---

## 10. How to Explain This in the Interview

### 🎯 The 2-Minute Elevator Pitch

> *"Forte is a cloud-native medical insurance quotation platform I built using a microservices architecture on AWS. The system has 9 microservices — a Next.js frontend, Spring Cloud Gateway as the API gateway, and 7 backend Spring Boot services including the core Medical Service, a BPM engine for workflow orchestration, Document Service for PDF generation, and a Notification Service for multi-channel alerts.*
>
> *All services are containerized and deployed on AWS EKS via Helm charts with ArgoCD for GitOps. We use Aurora PostgreSQL as the database with per-service database isolation, Redis for caching and real-time event pub/sub, and Keycloak for identity management with a custom SPI plugin that federates users from our own user management service.*
>
> *The key technical challenge was the quotation workflow — it involves multiple roles (producer, underwriter, TPA) and BPM-driven state transitions. We solved this using CibSeven (a Camunda fork) with the external task pattern, and push real-time updates to the browser via Redis Pub/Sub → SSE, so users see task assignments instantly without page refresh."*

---

### 🔥 Anticipated Interview Questions & Answers

**Q: Why microservices instead of a monolith?**
> This is a multi-domain system (quotation management, document management, user management, notifications, workflow orchestration) with different scaling needs and different teams. The Document Service handles large file uploads (50MB), while the Medical Service handles many small API calls. Microservices let us scale and deploy them independently.

**Q: How do services communicate?**
> Synchronous HTTP/REST between services (e.g., Medical Service → BPM Engine), with Resilience4j circuit breakers for fault tolerance. For real-time events, we use Redis Pub/Sub — the BPM Engine publishes task events to Redis, and services that need them subscribe and push via SSE to clients.

**Q: How do you handle failures?**
> Three layers: (1) **Circuit Breakers** at both the Gateway and individual services — if a downstream service fails 50% of requests in a 10-call window, the circuit opens for 10 seconds. (2) **Fallback responses** — the gateway returns graceful 503 responses. (3) **ArgoCD self-heal** — if a pod crashes, Kubernetes restarts it, and ArgoCD ensures the desired state is maintained.

**Q: How is authentication implemented?**
> Keycloak as the OIDC provider with a custom SPI plugin. The plugin delegates user storage to our UMM Service via REST API, so Keycloak handles the authentication protocol while we manage user data. JWT tokens are validated at the API Gateway level, so individual services don't need to call Keycloak. Roles are cached in Redis to reduce latency.

**Q: How do you manage secrets?**
> AWS Secrets Manager with the CSI Secrets Store Driver. Each service has a `SecretProviderClass` that pulls its specific secrets at pod startup and mounts them as environment variables. No secrets in Git, no secrets in ConfigMaps.

**Q: What's the database strategy?**
> Single Aurora PostgreSQL cluster with multiple logical databases — each service owns its database. This gives us data isolation at the application level while keeping infrastructure costs manageable. Schema is managed by Flyway with versioned migrations (97 migrations in the Medical Service alone).

**Q: How does the BPM workflow work?**
> We use CibSeven (Camunda fork) to define the quotation workflow as a BPMN process. When a producer creates a quotation, the Medical Service starts a process instance. The BPM engine manages task assignments and state transitions. For automated steps, the Medical Service acts as an external task worker. For human tasks, the BPM Engine pushes events via Redis Pub/Sub → SSE to notify the right user in real-time.

**Q: How would you scale this system?**
> Currently each service runs 1 replica. To scale: (1) Increase replicas for hot services (Medical Service, Gateway) via Helm values. (2) Enable Kubernetes HPA for auto-scaling. (3) Aurora supports read replicas for query-heavy loads. (4) Redis cluster mode for cache scaling. (5) The Gateway's non-blocking Netty stack can handle high concurrency with minimal resources.

---

## 11. Numbers to Remember

| Metric | Value |
|--------|-------|
| Total Microservices | 9 + Keycloak = **10 pods** |
| Backend Services | **7** (Java 21 / Spring Boot 4.0) |
| API Controllers (Medical Service) | **41** |
| Database Entities (Medical Service) | **54** |
| Database Migrations | **97** Flyway scripts |
| Redis Caches | **20+** named caches |
| Frontend Routes | **25+** protected routes |
| Zustand Stores | **14** |
| Environments | **2** (Dev + Staging) |
| AWS Region | **ap-southeast-1** (Singapore) |
| CI/CD Pipelines | **10** (one per service) |

---

> [!TIP]
> **For the interview**: Focus on the **trade-offs** you made and **why** — not just what you built. Interviewers at senior level want to hear your reasoning (e.g., "We chose Redis Pub/Sub over Kafka because our event volume was low and we already had Redis for caching — adding Kafka would have been overengineering for our scale").
