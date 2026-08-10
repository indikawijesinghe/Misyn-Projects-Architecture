# 🏦 HDFC Online Banking System — System Design & Architecture

> **Interview Preparation Guide** — Simple, clear explanations of the entire system

---

## 1. 🎯 What is This Project?

This is a **full-stack Online Banking System** built for HDFC Bank. It allows customers to:

- ✅ Log in securely with OTP verification
- ✅ View account dashboard (savings, fixed deposits)
- ✅ Transfer funds (within bank & to other banks via CEFT)
- ✅ Pay bills (electricity, telecom — CEB, Dialog, Mobitel, SLT)
- ✅ Receive SMS & Email OTP notifications
- ✅ View transaction history & statements
- ✅ Receive in-app messages/alerts

An **Admin Portal** is also provided for bank staff to manage users, configurations, and audit logs.

---

## 2. 🏗️ High-Level Architecture (The Big Picture)

```
                        ┌──────────────────────────────────────────┐
                        │           INTERNET / BROWSER              │
                        └──────────────┬───────────────────────────┘
                                       │
                                       ▼
                        ┌──────────────────────────────┐
                        │      🚪 API GATEWAY (Zuul)    │  ← Single Entry Point
                        │         Port: 8881            │     (Routing + CORS)
                        └──────────┬────────┬──────────┘
                                   │        │
                    ┌──────────────┘        └──────────────┐
                    ▼                                      ▼
        ┌───────────────────┐                  ┌───────────────────┐
        │  🌐 Web Module     │                  │  🔧 Admin Module   │
        │  (Customer Portal) │                  │  (Bank Staff)      │
        │  Port: 8080        │                  │  Port: 8090        │
        └───────┬───────────┘                  └───────┬───────────┘
                │                                      │
                └──────────────┬───────────────────────┘
                               │  (OAuth2 Bearer Tokens)
                               ▼
        ┌──────────────────────────────────────────────────────────┐
        │                  BACKEND MICROSERVICES                    │
        │                                                          │
        │  ┌────────────┐ ┌────────────┐ ┌─────────────────────┐  │
        │  │ Fund       │ │ Bill       │ │ Dashboard           │  │
        │  │ Transfer   │ │ Payment    │ │ API                 │  │
        │  │ API        │ │ API        │ │                     │  │
        │  └─────┬──────┘ └─────┬──────┘ └──────┬──────────────┘  │
        │        │              │                │                  │
        │        ▼              ▼                ▼                  │
        │  ┌────────────┐ ┌────────────┐ ┌────────────────────┐   │
        │  │ Savings    │ │ Fixed      │ │ Message Box        │   │
        │  │ API        │ │ Deposit    │ │ API                │   │
        │  │            │ │ API        │ │                    │   │
        │  └─────┬──────┘ └─────┬──────┘ └────────────────────┘   │
        │        │              │                                   │
        │        └──────┬───────┘                                   │
        │               ▼                                           │
        │  ┌──────────────────────┐     ┌──────────────────────┐   │
        │  │ 🏛️ Core Bank API     │     │ 📦 Oracle API         │   │
        │  │ (Legacy Adapter)     │     │ (Oracle DB Access)    │   │
        │  │ TCP Socket → CBS XML │     │                      │   │
        │  └──────────────────────┘     └──────────────────────┘   │
        └──────────────────────────────────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────────┐
        │     INFRASTRUCTURE   │   SERVICES                │
        │                      │                            │
        │  ┌───────────┐  ┌───┴───────┐  ┌─────────────┐  │
        │  │ 🔐 Auth    │  │ 📋 Config  │  │ 🔍 Discovery │  │
        │  │ Service    │  │ Service   │  │ Service     │  │
        │  │ (OAuth2)   │  │ (Configs) │  │ (Eureka)    │  │
        │  └───────────┘  └───────────┘  └─────────────┘  │
        └─────────────────────────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────────┐
        │   NOTIFICATION       │   SERVICES                │
        │                      │                            │
        │  ┌───────────┐  ┌───┴───────┐  ┌─────────────┐  │
        │  │ 🔑 OTP     │  │ 📧 Email   │  │ 📱 SMS      │  │
        │  │ API        │  │ Adapter   │  │ Adapter     │  │
        │  │            │  │ (ActiveMQ)│  │ (HTTP REST) │  │
        │  └───────────┘  └───────────┘  └─────────────┘  │
        └─────────────────────────────────────────────────┘
```

---

## 3. 🧱 Architecture Style — Microservices

> **Interview Answer:** *"We used a **Spring Cloud Microservices Architecture**. Each domain capability is an independent, deployable service that communicates via REST APIs. Services discover each other through Eureka and are accessed through a Zuul API Gateway."*

### Why Microservices?

| Benefit | How We Achieve It |
|---|---|
| **Independent Deployment** | Each service is a separate Docker container |
| **Scalability** | Scale individual services (e.g., fund-transfer) independently |
| **Fault Isolation** | If bill-payment crashes, fund-transfer still works (Hystrix) |
| **Team Autonomy** | Different teams can own different services |
| **Technology Flexibility** | MySQL for transactions, Oracle for legacy data, MongoDB for logs |

---

## 4. 🛠️ Technology Stack

```mermaid
graph LR
    subgraph "Frontend"
        A["Web Module<br/>Spring MVC + Thymeleaf"]
        B["Admin Module<br/>Spring MVC"]
    end

    subgraph "Backend Framework"
        C["Java 8"]
        D["Spring Boot 2.0.2"]
        E["Spring Cloud Finchley.SR2"]
    end

    subgraph "Databases"
        F["MySQL<br/>Primary DB"]
        G["Oracle 12c/19c<br/>Legacy Bank Data"]
        H["MongoDB<br/>Notification Logs"]
    end

    subgraph "Messaging"
        I["Apache ActiveMQ<br/>Async Email Queue"]
    end

    subgraph "Infrastructure"
        J["Docker<br/>Containerization"]
        K["GitLab CI/CD<br/>Pipeline"]
        L["Artifactory<br/>Package Registry"]
    end
```

| Category | Technology | Version |
|---|---|---|
| **Language** | Java | 8 (1.8) |
| **Framework** | Spring Boot | 2.0.2.RELEASE |
| **Cloud Framework** | Spring Cloud | Finchley.SR2 |
| **API Gateway** | Netflix Zuul | (via Spring Cloud) |
| **Service Discovery** | Netflix Eureka | (via Spring Cloud) |
| **Circuit Breaker** | Netflix Hystrix | (via Spring Cloud) |
| **Inter-Service Calls** | OpenFeign + Ribbon | (Client-side LB) |
| **Security** | Spring Security + OAuth2 | (JDBC Token Store) |
| **Primary DB** | MySQL | HikariCP Pool |
| **Legacy DB** | Oracle 12c/19c | PDB |
| **Log DB** | MongoDB | (for adapters) |
| **Messaging** | Apache ActiveMQ | (TCP) |
| **Tracing** | Spring Cloud Sleuth + Zipkin | |
| **Config Encryption** | Jasypt | 2.1.1 |
| **Build** | Maven | 3.5.2 |
| **CI/CD** | GitLab CI/CD | Docker-in-Docker |
| **Containers** | Docker | openjdk:8-jre-alpine |

---

## 5. 📦 Microservice Breakdown (Simple Explanation)

### 🔵 Infrastructure Services (The Backbone)

```mermaid
graph TB
    subgraph "Infrastructure Layer"
        CS["📋 Config Service<br/>Port 8888<br/>Centralized configs for ALL services"]
        DS["🔍 Discovery Service<br/>Port 8062<br/>Eureka — Service Registry"]
        GS["🚪 Gateway Service<br/>Port 8881<br/>Zuul — Single entry point"]
        AS["🔐 Auth Service<br/>Dynamic Port<br/>OAuth2 tokens & login"]
    end

    CS -->|"serves config"| DS
    CS -->|"serves config"| GS
    CS -->|"serves config"| AS
    DS ---|"registers"| GS
    DS ---|"registers"| AS
    GS -->|"routes /auth/**"| AS
```

| Service | What It Does (Simple) | Interview Explanation |
|---|---|---|
| **Config Service** | Stores settings for ALL services in one place | *"Instead of each service having its own config file, we centralize them. Change once, applies everywhere."* |
| **Discovery Service** | Phone book for services — knows where every service is running | *"Services register themselves on startup. When service A needs service B, it looks up Eureka instead of hardcoding IPs."* |
| **Gateway Service** | The front door — all requests come through here | *"One URL for clients. Zuul routes `/auth` to auth-service, `/web` to web-module, etc. Also handles CORS."* |
| **Auth Service** | Issues login tokens (like a security badge) | *"OAuth2 server. Users log in, get a token. Every API call carries this token for authentication."* |

---

### 🟢 Business Domain Services (The Core Features)

| Service | What It Does | Key APIs |
|---|---|---|
| **Fund Transfer API** | Handles money transfers | Own account transfer, Internal bank transfer, CEFT (other bank) transfer |
| **Bill Payment API** | Pays utility bills | CEB (electricity), Dialog, Mobitel, SLT (telecom) payments |
| **Savings API** | Manages savings accounts | Account details, transaction history, statements |
| **Fixed Deposit API** | Manages fixed deposits | FD creation, inquiry, maturity calculations |
| **Dashboard API** | Customer home page data | Aggregates savings + FD + recent transactions |
| **Message Box API** | In-app notifications | Customer alerts, transaction confirmations |
| **OTP API** | One-time passwords | Generate OTP → send via SMS/Email → validate on submit |
| **Admin Service** | Backend admin operations | User management, system configs, audit logs |
| **Request Log Service** | Audit trail | Logs every API request for compliance |

---

### 🟠 Integration & Adapter Services

| Service | What It Does | How It Works |
|---|---|---|
| **Core Bank API** | Talks to the legacy banking system | Converts REST → TCP Socket XML (CBS2003 format) on port 7778. Also handles CEFT switch on port 7101 |
| **Oracle API** | Reads legacy customer data | Connects directly to Oracle DB for customer records |
| **Email Adapter** | Sends email OTPs | Receives REST → Enqueues to ActiveMQ `HDFC-Email-Queue` → Email worker processes |
| **SMS Adapter** | Sends SMS OTPs | Receives REST → Direct HTTP call to Dialog SMS Gateway |

---

## 6. 🔄 Key Flow Diagrams

### Flow 1: User Login

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Gateway as 🚪 Gateway (Zuul)
    participant Web as 🌐 Web Module
    participant Auth as 🔐 Auth Service
    participant DB as 💾 MySQL

    User->>Browser: Enter username & password
    Browser->>Gateway: POST /auth/oauth/token
    Gateway->>Auth: Route to Auth Service
    Auth->>DB: Validate credentials (BCrypt)
    DB-->>Auth: User found ✅
    Auth-->>Gateway: OAuth2 Access Token
    Gateway-->>Browser: Token returned
    Browser->>Gateway: GET /web/dashboard (with token)
    Gateway->>Web: Route to Web Module
    Web-->>Browser: Dashboard page
```

### Flow 2: Fund Transfer (with OTP)

```mermaid
sequenceDiagram
    actor User
    participant Gateway as 🚪 Gateway
    participant FT as 💸 Fund Transfer API
    participant OTP as 🔑 OTP API
    participant SMS as 📱 SMS Adapter
    participant CB as 🏛️ Core Bank API
    participant Legacy as 🖥️ Legacy CBS (TCP)
    participant MsgBox as 📬 Message Box

    User->>Gateway: Initiate Transfer
    Gateway->>FT: POST /transfer
    FT->>OTP: Generate OTP (Feign)
    OTP->>SMS: Send OTP to phone (REST)
    SMS->>SMS: Call Dialog SMS Gateway
    SMS-->>OTP: SMS Sent ✅
    OTP-->>FT: OTP Generated
    FT-->>User: Enter OTP

    User->>Gateway: Submit OTP
    Gateway->>FT: POST /transfer/confirm
    FT->>OTP: Validate OTP (Feign)
    OTP-->>FT: OTP Valid ✅
    FT->>CB: Execute Transfer (Feign)
    CB->>Legacy: TCP Socket + CBS2003 XML
    Legacy-->>CB: Transfer Success
    CB-->>FT: Done ✅
    FT->>MsgBox: Send notification (Feign)
    FT-->>User: Transfer Successful 🎉
```

### Flow 3: Bill Payment

```mermaid
sequenceDiagram
    actor User
    participant Gateway as 🚪 Gateway
    participant BP as 📄 Bill Payment API
    participant Validator as ✅ Bill Validator Plugin
    participant CB as 🏛️ Core Bank API
    participant Legacy as 🖥️ Legacy CBS

    User->>Gateway: Pay CEB Bill (acc: 12345, amount: 5000)
    Gateway->>BP: POST /billpayment
    BP->>Validator: Validate bill details (CEB plugin)
    Validator-->>BP: Valid ✅
    BP->>CB: Debit customer account (Feign)
    CB->>Legacy: CBS2003 XML over TCP
    Legacy-->>CB: Debit successful
    CB-->>BP: Done ✅
    BP-->>User: Bill Paid Successfully 🎉
```

---

## 7. 🔒 Security Architecture

```
┌─────────────────────────────────────────────────────┐
│                  SECURITY LAYERS                     │
│                                                      │
│  Layer 1: API Gateway (Zuul)                         │
│  ├── CORS filtering                                  │
│  ├── Route-based access control                      │
│  └── Location rewrite filter                         │
│                                                      │
│  Layer 2: OAuth2 Authentication                      │
│  ├── Auth Service issues access tokens               │
│  ├── JDBC Token Store (MySQL)                        │
│  ├── BCrypt password encoding                        │
│  └── Token propagation via Feign interceptors        │
│                                                      │
│  Layer 3: Per-Service Security                       │
│  ├── common-security-module (shared config)          │
│  ├── @PreAuthorize on controller methods             │
│  └── Resource Server validates tokens                │
│                                                      │
│  Layer 4: OTP Verification                           │
│  ├── SMS OTP for high-value transactions             │
│  ├── Email OTP for authorization                     │
│  └── Time-based expiry                               │
│                                                      │
│  Layer 5: Config Encryption                          │
│  └── Jasypt encrypts sensitive properties (ENC(...)) │
└─────────────────────────────────────────────────────┘
```

> **Interview Answer:** *"We implemented a multi-layered security approach. The API Gateway handles CORS and routing. OAuth2 handles authentication — the auth-service issues tokens stored in MySQL. Each microservice acts as an OAuth2 Resource Server validating tokens. For sensitive operations like fund transfers, we add an extra OTP verification layer via SMS/Email."*

---

## 8. 💾 Database Design

```mermaid
graph LR
    subgraph "MySQL — hdfc database"
        A["Users & Auth<br/>(OAuth tokens, credentials)"]
        B["Fund Transfers<br/>(transaction records)"]
        C["Bill Payments<br/>(payment history)"]
        D["OTP Records<br/>(generated OTPs)"]
        E["Message Box<br/>(notifications)"]
        F["Admin Data<br/>(configs, audit logs)"]
        G["Request Logs<br/>(API audit trail)"]
    end

    subgraph "Oracle DB — EBANK_PROD"
        H["Customer Master<br/>(CIF, KYC data)"]
        I["Account Balances<br/>(savings, FD)"]
        J["Legacy Transactions<br/>(Core Bank records)"]
    end

    subgraph "MongoDB"
        K["email-adapter DB<br/>(email send logs)"]
        L["sms-adapter DB<br/>(SMS send logs)"]
    end
```

> **Interview Answer:** *"We used **Polyglot Persistence** — MySQL for operational/transactional data, Oracle for legacy core banking records accessed via the oracle-api service, and MongoDB for notification audit logs in the adapter services. This lets each service use the best database for its needs."*

---

## 9. 🔗 Inter-Service Communication

```
┌─────────────────────────────────────────────────────┐
│              COMMUNICATION PATTERNS                   │
│                                                       │
│  📞 Synchronous (REST)                                │
│  ├── OpenFeign Clients (declarative HTTP)             │
│  ├── Ribbon (client-side load balancing)              │
│  ├── Hystrix (circuit breaker for fault tolerance)    │
│  └── OAuth2FeignRequestInterceptor (token forwarding) │
│                                                       │
│  📨 Asynchronous (Messaging)                          │
│  ├── ActiveMQ for email notifications                 │
│  └── Queue: HDFC-Email-Queue                          │
│                                                       │
│  🔌 Legacy Integration (TCP Socket)                   │
│  ├── Core Bank API → CBS System (Port 7778)           │
│  ├── Core Bank API → CEFT Switch (Port 7101)          │
│  └── Payload: CBS2003 XML format                      │
└─────────────────────────────────────────────────────┘
```

### How Feign Works (Simple Example)

```java
// In fund-transfer-api, to call core-bank-api:
@FeignClient(name = "core-bank-api-service")  // service name in Eureka
public interface CoreApiProxy {
    
    @PostMapping("/internalbanktransfer")
    ResponseEntity<?> internalTransfer(@RequestBody TransferDto dto);
}

// Spring automatically:
// 1. Looks up "core-bank-api-service" in Eureka
// 2. Picks an instance using Ribbon (load balancing)
// 3. Adds OAuth2 token to the request header
// 4. Wraps the call with Hystrix (circuit breaker)
// 5. Makes the HTTP call
```

---

## 10. 🏛️ Design Patterns Used

| Pattern | Where Used | Simple Explanation |
|---|---|---|
| **Microservices** | Entire system | Each feature is a separate deployable service |
| **API Gateway** | Zuul Gateway | Single entry point for all client requests |
| **Service Registry** | Eureka Discovery | Services register & find each other dynamically |
| **Externalized Config** | Config Service | All configs stored centrally, not in code |
| **Circuit Breaker** | Hystrix on Feign | If a service is down, fail fast instead of hanging |
| **Adapter/Bridge** | Core Bank API | Translates modern REST → legacy TCP/XML |
| **DTO (Data Transfer Object)** | `data-transfer-objects` module | Clean separation between API contracts and DB entities |
| **Plugin Architecture** | Bill Payment Validators | Each biller (CEB, Dialog, SLT) is a pluggable validator |
| **OAuth2 / Token-based Auth** | Auth Service | Stateless authentication across all services |
| **BFF (Backend for Frontend)** | Web Module / Admin Module | Dedicated backend for each frontend |

---

## 11. 🚀 CI/CD Pipeline

```mermaid
graph LR
    A["👨‍💻 Developer<br/>Git Push / Tag"] --> B["🔄 GitLab CI<br/>Triggered"]
    B --> C["📦 Build Stage<br/>mvn package<br/>(Maven 3.5.2 + JDK 8)"]
    C --> D["🔍 SonarQube<br/>Code Quality Check"]
    D --> E["🐳 Docker Stage<br/>Build Docker Image<br/>(openjdk:8-jre-alpine)"]
    E --> F["📤 Push to Registry<br/>GitLab Container Registry<br/>+ Artifactory"]
    F --> G["🚀 Deploy<br/>Docker Containers"]
```

| Stage | What Happens |
|---|---|
| **Build** | `mvn package -P docker -DskipTests=true` — Compiles shared modules first, then all services |
| **Quality** | SonarQube scans code for bugs, vulnerabilities, code smells |
| **Docker** | Builds lightweight Alpine-based Docker images for each service |
| **Push** | Pushes images to GitLab Container Registry & Artifactory |
| **Deploy** | Docker containers deployed (per environment: dev, QA, UAT, prod) |

---

## 12. 🗺️ Complete Service Map

```mermaid
graph TB
    subgraph "Client Layer"
        CL["🌐 Browser / Mobile"]
    end

    subgraph "Edge Layer"
        GW["🚪 Zuul API Gateway :8881"]
    end

    subgraph "Presentation Layer"
        WEB["🌐 Web Module :8080"]
        ADM["🔧 Admin Module :8090"]
    end

    subgraph "Security Layer"
        AUTH["🔐 Auth Service (OAuth2)"]
        OTP["🔑 OTP API"]
    end

    subgraph "Business Layer"
        FT["💸 Fund Transfer API"]
        BP["📄 Bill Payment API"]
        SAV["💰 Savings API"]
        FD["🏦 Fixed Deposit API"]
        DASH["📊 Dashboard API"]
        MSG["📬 Message Box API"]
        ADMAPI["⚙️ Admin Service"]
        LOG["📝 Request Log Service"]
    end

    subgraph "Validator Plugins"
        BPV["✅ Bill Payment Validators<br/>(CEB, Dialog, Mobitel, SLT)"]
    end

    subgraph "Integration Layer"
        CBA["🏛️ Core Bank API<br/>(REST ↔ TCP/XML Adapter)"]
        ORA["📦 Oracle API"]
    end

    subgraph "Notification Layer"
        EMAIL["📧 Email Adapter<br/>(ActiveMQ Queue)"]
        SMS["📱 SMS Adapter<br/>(Dialog Gateway)"]
    end

    subgraph "Infrastructure Layer"
        CFG["📋 Config Service :8888"]
        EUR["🔍 Eureka Discovery :8062"]
        ZIP["🔬 Zipkin Tracing :9411"]
    end

    subgraph "Data Layer"
        MYSQL["💾 MySQL (hdfc)"]
        ORACLE["💾 Oracle DB (EBANK_PROD)"]
        MONGO["💾 MongoDB"]
        AMQ["📨 ActiveMQ Broker"]
    end

    CL --> GW
    GW --> WEB
    GW --> ADM
    GW --> AUTH
    WEB --> FT
    WEB --> BP
    WEB --> DASH
    FT --> OTP
    FT --> CBA
    FT --> MSG
    BP --> BPV
    BP --> CBA
    DASH --> SAV
    DASH --> FD
    SAV --> CBA
    FD --> CBA
    OTP --> SMS
    OTP --> EMAIL
    CBA --> MYSQL
    ORA --> ORACLE
    EMAIL --> AMQ
    EMAIL --> MONGO
    SMS --> MONGO
    AUTH --> MYSQL
    FT --> MYSQL
    BP --> MYSQL
