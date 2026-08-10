# AIA Sri Lanka — Master Communicator: System Design & Architecture

> 📌 **Interview Prep Guide** — Simple explanations of a real enterprise system

---

## 1. What Is This Project? (One-Liner)

> An **enterprise multi-channel communication platform** for AIA Insurance Sri Lanka that enables internal users to send individual, bulk, and scheduled SMS/chat messages to customers through multiple telecom providers (Dialog & Hutch) using an **event-driven microservices architecture** — with a web dashboard for campaign management, approval workflows, templates, video consultations, and reporting.

---

## 2. High-Level Architecture Diagram

```mermaid
graph TB
    subgraph "Frontend (React + TypeScript)"
        WEB["🖥️ client-messaging-web<br/>React 18 + Ant Design + Keycloak SSO<br/>Webpack 5"]
    end

    subgraph "Identity & Access Management"
        KC["🔐 auth_module4<br/>Keycloak (OAuth2 / OIDC)<br/>Docker + UBI9"]
    end

    subgraph "Core Backend API"
        API["⚙️ client-messaging-api<br/>Spring Boot 3.4.5 / Java 21<br/>Port 7100"]
    end

    subgraph "Azure Event Hubs (Message Broker)"
        EH_HIGH["🔴 High Priority Event Hub"]
        EH_MED["🟡 Medium Priority Event Hub"]
        EH_LOW["🟢 Low Priority Event Hub"]
        EH_DB["📝 DB Update Event Hub"]
    end

    subgraph "SMS Core Routing Layer"
        CORE_HIGH["🚀 sms-core-service<br/>High Priority Router<br/>Spring Cloud Stream"]
        CORE_LOW["📦 sms-core-service-low<br/>Med/Low Priority Router<br/>Spring Cloud Stream"]
    end

    subgraph "SMS Gateway Adapters (SMPP)"
        DIALOG["📱 dialog-sms-service<br/>JSMPP + Event Hubs"]
        HUTCH["📱 hutch-sms-service<br/>JSMPP + Event Hubs"]
    end

    subgraph "Data & Analytics"
        DATA["📊 sms-data-trasform-api<br/>Spring Boot 3.4.5<br/>Port 9090"]
    end

    subgraph "External Systems"
        DIALOG_GW["Dialog SMPP Gateway<br/>119.235.5.234:5019"]
        HUTCH_GW["Hutch SMPP Gateway<br/>119.235.5.234:5019"]
        TWILIO["Twilio Video API"]
        BLOB["Azure Blob Storage"]
    end

    subgraph "Database"
        DB[("🗄️ aia_sl_master_communicator<br/>Microsoft SQL Server")]
    end

    WEB -->|"Keycloak SSO (PKCE)"| KC
    WEB -->|"REST + WebSocket (STOMP)"| API
    KC --> DB

    API -->|"Publish High Priority"| EH_HIGH
    API -->|"Publish Med/Low Priority"| EH_MED
    API -->|Twilio SDK| TWILIO
    API -->|File Storage| BLOB
    API -->|OpenFeign| DATA

    EH_HIGH -->|Consume| CORE_HIGH
    EH_MED -->|Consume| CORE_LOW
    EH_LOW -->|Consume| CORE_LOW

    CORE_HIGH -->|"Publish to Dialog High"| DIALOG
    CORE_HIGH -->|"Publish to Hutch High"| HUTCH
    CORE_LOW -->|"Publish to Dialog Med/Low"| DIALOG
    CORE_LOW -->|"Publish to Hutch Med/Low"| HUTCH

    DIALOG -->|SMPP Protocol| DIALOG_GW
    HUTCH -->|SMPP Protocol| HUTCH_GW

    DIALOG -->|Status Updates| EH_DB
    HUTCH -->|Status Updates| EH_DB
    EH_DB -->|Consume| DATA

    CORE_HIGH --> DB
    CORE_LOW --> DB
    DIALOG --> DB
    HUTCH --> DB
    DATA --> DB
    API --> DB
```

---

## 3. Service Breakdown (All 8 Microservices)

| # | Service | Tech Stack | Role | Communication |
|---|---------|-----------|------|---------------|
| 1 | **client-messaging-web** | React 18, TypeScript, Ant Design, Keycloak JS | Frontend dashboard (UI) | REST, WebSocket (STOMP) |
| 2 | **auth_module4** | Keycloak 24, Docker, UBI9, Java 17 | Identity & Access Management (IAM) | OAuth2 / OIDC |
| 3 | **client-messaging-api** | Spring Boot 3.4.5, Java 21, Spring Cloud | Core API gateway & orchestrator | REST, Event Hubs, WebSocket |
| 4 | **sms-core-service** | Spring Boot 3.4.5, Spring Cloud Stream | High-priority SMS router | Azure Event Hubs |
| 5 | **sms-core-service-low** | Spring Boot 3.4.5, Spring Cloud Stream | Medium/Low-priority SMS router | Azure Event Hubs |
| 6 | **dialog-sms-service** | Spring Boot 3.4.5, JSMPP, Event Hubs | Dialog telecom gateway (SMPP) | Event Hubs → SMPP |
| 7 | **hutch-sms-service** | Spring Boot 3.4.5, JSMPP, Event Hubs | Hutch telecom gateway (SMPP) | Event Hubs → SMPP |
| 8 | **sms-data-trasform-api** | Spring Boot 3.4.5, Spring Data JPA | SMS lifecycle tracking & analytics | REST (OpenFeign), Event Hubs |

---

## 4. How Each Service Works (Simple Explanation)

### 🖥️ Frontend — `client-messaging-web`

```
Think of it as: The "control panel" that users interact with
```

- Built with **React 18 + TypeScript** and **Ant Design** UI library
- Authentication via **Keycloak SSO** (single sign-on with PKCE flow)
- Real-time updates via **WebSockets (STOMP protocol)**
- Key features:
  - 📊 Dashboard with SMS analytics charts
  - 📱 Send individual SMS with template selection
  - 📦 Bulk SMS campaign upload (Excel/CSV)
  - 💬 Live chat workspace (Dialog, LankaBell)
  - 🎥 Video consultation (Twilio Video)
  - ✅ Maker-Checker approval workflows
  - 👥 Contact & group management
  - 📋 Templates, reports, audit logs

### 🔐 Auth — `auth_module4`

```
Think of it as: The "security guard" at the entrance
```

- **Keycloak** — industry-standard Identity & Access Management (IAM) server
- Handles: login, registration, token issuance, role-based access control (RBAC)
- Supports **OAuth2 / OpenID Connect** protocols
- Issues **JWT tokens** that all services verify
- Containerized with **CIS benchmark hardening** for security compliance
- Backed by **MSSQL** for user/realm persistence

### ⚙️ Core API — `client-messaging-api`

```
Think of it as: The "brain" that coordinates everything
```

- The **central orchestrator** — all frontend requests go through this
- Built with **Spring Boot 3.4.5, Java 21**
- Key responsibilities:
  - Receives messages and publishes them to **Azure Event Hubs** (async)
  - Manages CRUD for templates, contacts, groups, blacklists
  - Handles **maker-checker approval** workflows
  - Processes **bulk file uploads** (Excel via Apache POI)
  - Manages **Twilio video calls** (token generation, recording)
  - Real-time notifications via **WebSocket/STOMP**
- Security: **Spring Security + Keycloak OAuth2 Resource Server**
- Resilience: **Resilience4j Circuit Breaker**, **Bucket4j Rate Limiting**
- File storage: **Azure Blob Storage**

### 🚀 SMS Core (High Priority) — `sms-core-service`

```
Think of it as: The "express lane" for urgent messages
```

- Consumes messages from the **high-priority Event Hub**
- Routes to the correct telecom provider based on **phone prefix**:
  - `077`, `076` → Dialog Event Hub
  - `078` → Hutch Event Hub
- Checks against **blacklist rules** before sending
- Manages **scheduled messages** and **retry logic** via `@Scheduled` jobs
- Secured with **OAuth2 JWT** validation

### 📦 SMS Core (Low Priority) — `sms-core-service-low`

```
Think of it as: The "regular lane" for bulk campaigns
```

- **Same logic** as high-priority but handles **medium and low priority** messages
- Consumes from client message Event Hub
- Routes to **medium and low priority** Dialog/Hutch Event Hubs
- Traffic isolation ensures bulk campaigns **never block urgent messages**

### 📱 Gateway Adapters — `dialog-sms-service` & `hutch-sms-service`

```
Think of them as: "Translators" between our system and telecom networks
```

- Consume SMS tasks from their respective **Azure Event Hub** channels
- Connect to telecom gateways using **SMPP protocol** (via JSMPP library)
- Handle **multi-segment messages** (long SMS split into parts)
- Report delivery receipts back via **Event Hubs** and **OpenFeign**
- Each handles **3 priority levels** (high, medium, low) on separate Event Hub channels
- No HTTP endpoints — pure **event-driven** services

### 📊 Data Transform — `sms-data-trasform-api`

```
Think of it as: The "record keeper" that tracks every message
```

- Tracks full SMS lifecycle: `PENDING → SENT → DELIVERED`
- Receives status updates via REST (OpenFeign) and Event Hubs
- Runs **batch backup jobs** for historical data aggregation
- Provides data for dashboard reports and analytics

---

## 5. Key Design Patterns & Decisions

### ✅ 1. Event-Driven Architecture (EDA)

This is the **most important pattern** in this system.

```
Instead of: Service A directly calls Service B (synchronous, tightly coupled)
We use:     Service A publishes to Event Hub → Service B consumes asynchronously
```

**Why?**
- **Decoupling**: Services don't need to know about each other
- **Scalability**: Multiple consumers can process messages in parallel
- **Resilience**: If a service is down, messages queue up and are processed when it recovers
- **Throughput**: Handles thousands of SMS per minute without blocking

### ✅ 2. Priority Queue Pattern

```
High Priority   ──→  sms-core-service     ──→  Dialog/Hutch High channels
Medium Priority ──→  sms-core-service-low  ──→  Dialog/Hutch Medium channels
Low Priority    ──→  sms-core-service-low  ──→  Dialog/Hutch Low channels
```

**Why?** An urgent password reset SMS should never wait behind a bulk marketing campaign of 50,000 messages.

### ✅ 3. Gateway Adapter Pattern (SMPP)

```
Internal Format  ──→  dialog-sms-service  ──→  SMPP Protocol  ──→  Dialog Network
Internal Format  ──→  hutch-sms-service   ──→  SMPP Protocol  ──→  Hutch Network
```

**Why?** Telecom APIs change. By wrapping each provider in an adapter, adding a new provider (e.g., Mobitel) only requires creating a new adapter service — zero changes to the core.

### ✅ 4. Maker-Checker Workflow

```
Maker (User) creates  ──→  Status: PENDING  ──→  Checker (Approver) reviews  ──→  APPROVED / REJECTED
```

Applied to: bulk SMS, contacts, templates, groups, direct messages, system parameters.
**Why?** Prevents accidental mass messaging and ensures compliance.

### ✅ 5. Circuit Breaker (Resilience4j)

```
Normal:  API  ──→  sms-data-transform-api  (calls succeed)
Failure: API  ──→  Circuit OPEN  ──→  Fallback response (no cascading failure)
Recovery: Circuit HALF-OPEN  ──→  Test calls  ──→  Circuit CLOSED
```

**Why?** If the data transform service goes down, it shouldn't crash the main API.

### ✅ 6. CQRS-like Read/Write Separation

```
Write Path: client-messaging-api → Event Hubs → core-service → gateway → DB
Read Path:  client-messaging-web → sms-data-trasform-api → DB views → Dashboard
```

**Why?** Optimized database queries for reporting don't interfere with write-heavy message processing.

### ✅ 7. OAuth2 + Keycloak (Centralized IAM)

```
Browser → Keycloak (login) → JWT Token → API (validate token per request)
```

**Why?** Single source of truth for user identity. All services validate the same JWT.

---

## 6. Data Flow — Sending a Single SMS (High Priority)

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant KC as Keycloak
    participant API as client-messaging-api
    participant EH as Azure Event Hub (High)
    participant CORE as sms-core-service
    participant EH2 as Azure Event Hub (Dialog High)
    participant GW as dialog-sms-service
    participant SMPP as Dialog SMPP Gateway
    participant DT as sms-data-trasform-api
    participant DB as SQL Server

    U->>KC: Login (OAuth2 PKCE)
    KC-->>U: JWT Access Token

    U->>API: POST /api/v1/message/free/format (+ JWT)
    API->>API: Validate JWT with Keycloak
    API->>DB: Save message (status: PENDING)
    API->>EH: Publish to High Priority Event Hub
    API-->>U: 202 Accepted

    EH->>CORE: Consume message
    CORE->>DB: Check blacklist
    CORE->>CORE: Route by phone prefix (077 → Dialog)
    CORE->>DT: Log status update (OpenFeign)
    CORE->>EH2: Publish to Dialog High Event Hub

    EH2->>GW: Consume message
    GW->>DB: Save send reference
    GW->>SMPP: Send via SMPP protocol
    SMPP-->>GW: Delivery Receipt
    GW->>DT: Update status → DELIVERED
    GW->>DB: Update final status
```

---

## 7. Data Flow — Bulk SMS Campaign

```mermaid
sequenceDiagram
    participant Maker as Maker (User)
    participant Web as Web Dashboard
    participant API as client-messaging-api
    participant DB as Database
    participant Checker as Checker (Approver)
    participant EH as Azure Event Hub
    participant Core as sms-core-service-low
    participant GW as Gateway Services

    Maker->>Web: Upload Excel file
    Web->>API: POST /api/v1/message/upload (multipart)
    API->>API: Parse Excel (Apache POI)
    API->>DB: Save all records (status: PENDING_APPROVAL)
    API-->>Web: Upload successful ✅

    Note over Maker,Checker: Approval Step (Maker-Checker)

    Checker->>Web: View pending uploads
    Web->>API: POST /api/v1/message/upload/search
    API->>DB: Fetch pending batches
    API-->>Web: Return pending list

    Checker->>Web: Click Approve ✅
    Web->>API: POST /api/v1/message/upload/authorize
    API->>DB: Update status → APPROVED
    API->>EH: Publish messages to Event Hub (Med/Low)

    EH->>Core: Consume batch messages
    Core->>Core: Route by phone prefix
    Core->>GW: Forward to Dialog/Hutch Event Hubs
    GW->>GW: Send via SMPP (each message)
```

---

## 8. Azure Event Hub Topology

```mermaid
graph LR
    subgraph "Published by client-messaging-api"
        A1["evh-clntmsg<br/>(Client Messages)"]
        A2["evh-lankabellhigh<br/>(High Priority)"]
    end

    subgraph "Consumed & Routed by Core Services"
        B1["evh-dialoghigh"]
        B2["evh-dialogmed"]
        B3["evh-dialoglow"]
        B4["evh-hutchhigh"]
        B5["evh-hutchmed"]
        B6["evh-hutchlow"]
    end

    subgraph "Status Updates"
        C1["evh-smscoredbup<br/>(DB Updates)"]
        C2["evh-clntmsgdbup<br/>(Client DB Updates)"]
    end

    A2 --> |sms-core-service| B1
    A2 --> |sms-core-service| B4
    A1 --> |sms-core-service-low| B2
    A1 --> |sms-core-service-low| B3
    A1 --> |sms-core-service-low| B5
    A1 --> |sms-core-service-low| B6

    B1 --> |dialog-sms-service| C1
    B2 --> |dialog-sms-service| C1
    B3 --> |dialog-sms-service| C1
    B4 --> |hutch-sms-service| C1
    B5 --> |hutch-sms-service| C1
    B6 --> |hutch-sms-service| C1
```

**Total Event Hub Channels: ~10** — This enables fully asynchronous, priority-based message routing.

---

## 9. Simplified Database Schema

```mermaid
erDiagram
    message_mst {
        bigint message_id PK
        varchar message_content
        varchar channel
        varchar priority
        varchar status
        varchar created_by
        datetime created_date
    }

    sms_core_send_message_detail {
        bigint send_message_id PK
        bigint message_id FK
        varchar identifier_ref
        varchar provider
        varchar phone_number
        varchar status
    }

    sms_core_sms_send_ref_no_detail {
        bigint ref_id PK
        bigint send_message_id FK
        varchar gateway_ref_no
        varchar status
    }

    sms_core_sms_delivery_receipt_detail {
        bigint delivery_id PK
        varchar gateway_ref_no FK
        varchar delivery_status
        datetime received_at
    }

    message_transaction_log {
        bigint log_id PK
        bigint message_id FK
        varchar status
        datetime timestamp
    }

    contact {
        bigint contact_id PK
        varchar name
        varchar phone_number
        bigint group_id FK
    }

    contact_group {
        bigint group_id PK
        varchar group_name
        varchar status
    }

    message_template {
        bigint template_id PK
        varchar template_name
        text template_body
        varchar status
    }

    blacklist_contact {
        bigint id PK
        varchar phone_number
        varchar reason
    }

    message_mst ||--o{ sms_core_send_message_detail : "sent as"
    sms_core_send_message_detail ||--o{ sms_core_sms_send_ref_no_detail : "has ref"
    sms_core_sms_send_ref_no_detail ||--o{ sms_core_sms_delivery_receipt_detail : "has receipt"
    message_mst ||--o{ message_transaction_log : "tracked in"
    contact_group ||--o{ contact : "contains"
```

---

## 10. Technology Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React 18, TypeScript, Ant Design 4, Webpack 5 | User interface |
| **Auth / IAM** | Keycloak 24 (OAuth2, OIDC, PKCE) | Single sign-on, RBAC |
| **Backend Framework** | Spring Boot 3.4.5, Java 21 | All backend services |
| **Message Broker** | Azure Event Hubs (Spring Cloud Stream) | Async event-driven messaging |
| **SMS Protocol** | JSMPP (SMPP 3.4) | Telecom gateway communication |
| **Database** | Microsoft SQL Server, Spring Data JPA, Hibernate | Data persistence |
| **Video Calls** | Twilio Video SDK | Video consultations |
| **File Storage** | Azure Blob Storage | Attachments, checkpoints |
| **Real-time** | WebSocket + STOMP | Live notifications, chat |
| **Resilience** | Resilience4j (Circuit Breaker) | Fault tolerance |
| **Rate Limiting** | Bucket4j | API throttling |
| **Scheduling** | ShedLock + @Scheduled | Distributed cron jobs |
| **Auditing** | Hibernate Envers + AOP (@ActivityLog) | Entity & user audit trail |
| **CI/CD** | GitLab CI, Docker, Harbor, Azure ACR | Build & deploy |
| **Security** | CIS Benchmark hardening, XSS filters | Container & app security |

---

## 11. Common Interview Questions & Answers

### Q1: Can you explain the overall architecture in 2 minutes?

> This is a **microservices-based, event-driven platform** for AIA Insurance Sri Lanka. The frontend is a **React + TypeScript** dashboard secured with **Keycloak SSO**. The main API (**Spring Boot**) receives requests and publishes messages to **Azure Event Hubs** based on priority. Two core routing services consume these events and determine which telecom provider to use (Dialog or Hutch) based on the phone number prefix. Gateway adapter services then transmit the actual SMS via the **SMPP protocol**. A separate data transform service tracks the full message lifecycle. Everything talks through Event Hubs, making the system **asynchronous and scalable**.

### Q2: Why event-driven architecture instead of REST calls?

> Three reasons: **decoupling** — services don't directly depend on each other; **resilience** — if the SMS gateway is temporarily down, messages queue in Event Hubs and process when it recovers; **scalability** — we can run multiple consumers to process messages in parallel during peak loads. For an SMS platform handling thousands of messages, synchronous REST would create bottlenecks and cascading failures.

### Q3: Why separate high-priority and low-priority SMS services?

> **Traffic isolation.** An urgent OTP or policy renewal SMS should never wait behind a marketing campaign of 50,000 messages. By separating them into different services consuming from different Event Hub channels, high-priority messages get dedicated processing resources. This is a **priority queue pattern**.

### Q4: What is SMPP and why use it instead of REST APIs?

> **SMPP (Short Message Peer-to-Peer)** is the industry-standard protocol for SMS. Telecom operators like Dialog and Hutch expose SMPP gateways for bulk messaging. Compared to REST APIs, SMPP supports: persistent connections (no repeated handshakes), delivery receipts (confirmation that SMS was delivered to the handset), multi-segment messages (long SMS), and higher throughput. We use the **JSMPP** Java library to implement this.

### Q5: How does authentication work?

> We use **Keycloak** as a centralized Identity Provider. The flow is:
> 1. User opens the React app → redirected to Keycloak login page (OAuth2 PKCE)
> 2. After login, Keycloak issues a **JWT access token**
> 3. Frontend sends this token with every API request (`Authorization: Bearer <token>`)
> 4. Backend services validate the token using Keycloak's **public key** (no call to Keycloak per request)
> 5. Role-based access is enforced via `@RolesAllowed` annotations

### Q6: What is the Maker-Checker pattern?

> It's a **dual-control authorization pattern** common in banking/insurance. One user (Maker) creates a record (e.g., bulk SMS upload), and a different user (Checker/Approver) must review and approve it before it takes effect. This prevents unauthorized actions and ensures compliance. We apply it to: bulk messages, contacts, templates, groups, and system parameters.

### Q7: How does phone number routing work?

> Sri Lankan mobile numbers have prefixes tied to telecom operators. The core service extracts the prefix and routes accordingly:
> - `077`, `076` → Dialog
> - `078` → Hutch
> - Others → Dialog (default fallback)
>
> The routing logic also considers **provider capacity and status** — if Dialog is down, traffic can be rerouted.

### Q8: What happens if the Dialog gateway goes down?

> Multiple layers of resilience:
> 1. **Event Hubs act as a buffer** — messages stay queued until the consumer recovers
> 2. **Circuit Breaker (Resilience4j)** — detects failures and stops sending requests, preventing cascading failures
> 3. **Retry jobs** — `@Scheduled` batch jobs periodically retry failed messages
> 4. **Status tracking** — the data transform service marks messages as FAILED, visible on the dashboard for manual retry

### Q9: What is the Circuit Breaker pattern and where do you use it?

> It prevents cascading failures. When `client-messaging-api` calls `sms-data-transform-api` via OpenFeign, the circuit breaker monitors failures. If too many calls fail, it "opens" the circuit (stops calling) and returns a fallback response. After a timeout, it tries again (half-open). If successful, it closes the circuit. We use **Resilience4j** for this.

### Q10: How do you handle rate limiting?

> We use **Bucket4j** on external-facing endpoints (like `/message/external/send`). It implements a **token bucket algorithm** — each client gets a fixed number of tokens per time window. Each request consumes a token. When tokens are exhausted, the API returns `429 Too Many Requests`. This protects our telecom API quotas.

### Q11: How are video consultations implemented?

> We integrate **Twilio Video SDK**:
> 1. Backend generates a Twilio access token for a specific room
> 2. Frontend connects to the Twilio video room using this token
> 3. WebSocket/STOMP handles real-time signaling (start/stop recording)
> 4. Twilio handles the actual WebRTC media streaming
> 5. Backend can trigger recording start/stop and generate video compositions

### Q12: How is the system deployed?

> - Services are **containerized with Docker** (base image: Amazon Corretto 21)
> - Container OS is **hardened per CIS benchmarks** (security compliance)
> - **GitLab CI/CD** pipeline builds, tests, and pushes images to **Harbor** and **Azure Container Registry**
> - Services run on Azure infrastructure

### Q13: What improvements would you suggest?

> 1. **API Gateway** (Spring Cloud Gateway) — centralize routing, auth, rate limiting
> 2. **Centralized logging** (ELK or Azure Monitor) — unified log aggregation across all services
> 3. **Dead Letter Queue** — for messages that repeatedly fail delivery
> 4. **Service mesh** (Istio) — for advanced traffic management and observability
> 5. **Database read replicas** — separate read traffic for reporting
> 6. **Automated scaling** — Kubernetes HPA based on Event Hub lag
> 7. **Message deduplication** — prevent duplicate SMS if Event Hub reprocesses a message

### Q14: What is ShedLock and why is it needed?

> When you run multiple instances of a service (for scaling), `@Scheduled` jobs would run on **every instance** simultaneously. **ShedLock** ensures that a scheduled task runs on **only one instance** at a time by using a shared database lock table. This prevents duplicate processing of retry jobs and batch tasks.

### Q15: How do you audit user actions?

> Two mechanisms:
> 1. **@ActivityLog annotation** (custom AOP) — automatically logs who did what, when, on which entity
> 2. **Hibernate Envers** — automatically tracks all changes to JPA entities (insert, update, delete) with full revision history. This gives us a complete audit trail for compliance.

---

## 12. Architecture at a Glance (Quick Reference)

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FRONTEND (React + TypeScript)                     │
│          client-messaging-web + Keycloak SSO + Ant Design           │
└───────┬──────────────────────────┬───────────────────────────────────┘
        │ REST + WebSocket         │ OAuth2 PKCE
  ┌─────▼────────────┐     ┌──────▼──────────┐
  │ client-msg-api   │     │  Keycloak IAM   │
  │ (Spring Boot)    │     │  (auth_module4) │
  │ Port 7100        │     └─────────────────┘
  └──────┬───────────┘
         │ Publish to Azure Event Hubs
   ┌─────┴──────────────────────────────────────┐
   │           AZURE EVENT HUBS (Broker)         │
   │  ┌──────┐  ┌──────┐  ┌──────┐  ┌───────┐  │
   │  │ HIGH │  │ MED  │  │ LOW  │  │DB UPD │  │
   │  └──┬───┘  └──┬───┘  └──┬───┘  └───────┘  │
   └─────┼─────────┼─────────┼──────────────────┘
    ┌────▼───┐ ┌───▼────────▼───┐
    │ CORE   │ │  CORE LOW      │
    │ (High) │ │  (Med + Low)   │
    └──┬──┬──┘ └──┬──┬──┬──┬───┘
       │  │       │  │  │  │     Route by phone prefix
  ┌────▼──▼───────▼──▼──▼──▼────────────────────┐
  │           AZURE EVENT HUBS (Per Provider)    │
  │  Dialog: High | Med | Low                    │
  │  Hutch:  High | Med | Low                    │
  └──────┬───────────────────┬──────────────────┘
    ┌────▼──────┐      ┌─────▼──────┐
    │ dialog-   │      │ hutch-     │
    │ sms-svc   │      │ sms-svc    │
    │ (JSMPP)   │      │ (JSMPP)    │
    └────┬──────┘      └─────┬──────┘
         │ SMPP              │ SMPP
    ┌────▼──────┐      ┌─────▼──────┐
    │ Dialog    │      │ Hutch      │
    │ Telecom   │      │ Telecom    │
    └───────────┘      └────────────┘

  ┌───────────────────────────┐
  │ sms-data-trasform-api     │  ← Tracks message lifecycle
  │ (Status: PENDING→SENT→   │
  │  DELIVERED)               │
  └───────────┬───────────────┘
              │
  ┌───────────▼───────────────┐
  │  SQL Server Database       │
  │  aia_sl_master_communicator│
  └────────────────────────────┘
```

---

## 13. Key Numbers to Remember

| Metric | Value |
|--------|-------|
| Total microservices | **8** |
| Event Hub channels | **~10** |
| Priority levels | **3** (High, Medium, Low) |
| Telecom providers | **2** (Dialog, Hutch) |
| Communication channels | **5+** (SMS, Dialog Chat, LankaBell, WhatsApp, Telegram) |
| Database | **1 shared MSSQL** instance |
| Protocol to telecoms | **SMPP** (not REST) |
| Auth mechanism | **Keycloak OAuth2 / OIDC** |
| Java version | **21** |
| Spring Boot version | **3.4.5** |

---

> [!TIP]
> **Interview Presentation Strategy**: Start with the **one-liner** (Section 1), then draw the **ASCII diagram** (Section 12) on a whiteboard. Walk through the **single SMS flow** (Section 6) to show you understand end-to-end. Then highlight **2-3 design patterns** (Event-Driven, Priority Queues, Circuit Breaker) to show system design knowledge. Finish with **improvements you'd suggest** (Q13) to show growth mindset. This covers everything in ~5-7 minutes.
