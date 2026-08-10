# 🎤 Interview Q&A Cheat Sheet — HDFC Online Banking System

> Quick-fire answers for common interview questions. Practice saying these out loud!

---

## Q1: "Tell me about your project."

> *"I worked on an **Online Banking System for HDFC Bank** built using a **Spring Cloud Microservices Architecture**. The system has **20+ microservices** handling features like fund transfers, bill payments, OTP verification, and customer dashboards. It uses **Zuul** as an API Gateway, **Eureka** for service discovery, **OAuth2** for security, and integrates with a **legacy core banking system** via TCP socket connections. We used **MySQL**, **Oracle**, and **MongoDB** as databases — a polyglot persistence approach. The entire system is **Dockerized** and deployed via **GitLab CI/CD**."*

---

## Q2: "Why did you choose Microservices over Monolith?"

> *"Banking systems have diverse domains — authentication, fund transfers, bill payments, notifications — each with different scaling needs and release cycles. Microservices let us:*
> - *Deploy fund-transfer independently without touching bill-payment*
> - *Scale the OTP service separately during peak hours*
> - *Isolate failures — if email service crashes, transfers still work*
> - *Use different databases per service (MySQL for transactions, MongoDB for logs)*
> - *Enable different teams to work independently"*

---

## Q3: "How does service discovery work?"

> *"We use **Netflix Eureka**. When a service starts, it registers itself with Eureka (name + IP + port). When service A needs to call service B, it asks Eureka for B's address instead of hardcoding it. This is key because our business services run on **dynamic ports** (`${PORT:0}`), so their addresses change on each restart. **Ribbon** on the client side does **load balancing** — if there are 3 instances of a service, Ribbon distributes requests across them."*

---

## Q4: "Explain your API Gateway."

> *"We use **Netflix Zuul** as a single entry point on port 8881. All client requests go through it. Zuul does:*
> - ***Routing**: `/auth/**` → auth-service, `/web/**` → web-module, `/admin/**` → admin-module*
> - ***CORS handling**: allows cross-origin requests from the browser*
> - ***Security**: first line of defense before requests reach backend services*
> 
> *The client only knows one URL (the gateway). It doesn't need to know where individual services are running."*

---

## Q5: "How does authentication work?"

> *"We implemented **OAuth2** with the auth-service acting as the **Authorization Server**:*
> 1. *User sends username + password to `/oauth/token`*
> 2. *Auth-service validates credentials using **BCrypt** password encoding*
> 3. *Issues an **access token** stored in MySQL (JDBC Token Store)*
> 4. *Every subsequent API call includes this token in the `Authorization` header*
> 5. *Each microservice acts as a **Resource Server** that validates the token*
> 6. *For inter-service calls, **OAuth2FeignRequestInterceptor** automatically forwards the token*
> 
> *For high-value transactions like fund transfers, we add a second factor — **OTP via SMS or Email**."*

---

## Q6: "How do microservices communicate?"

> *"Three patterns:*
> 1. ***Synchronous REST via OpenFeign** — Most service-to-service calls. Feign is a declarative HTTP client. I just define an interface, and Spring handles the HTTP call, Eureka lookup, Ribbon load balancing, and Hystrix circuit breaking automatically.*
> 2. ***Asynchronous via ActiveMQ** — The Email Adapter enqueues email OTPs to a queue (`HDFC-Email-Queue`) for async processing. This ensures the main flow isn't blocked by email delivery.*
> 3. ***TCP Socket** — The Core Bank API translates REST requests to legacy CBS2003 XML format and sends them over TCP socket to the core banking system on port 7778."*

---

## Q7: "What happens if a service goes down?"

> *"We use **Netflix Hystrix** as a circuit breaker on every Feign client. If a downstream service fails:*
> 1. *After a threshold of failures, Hystrix **opens the circuit** — stops sending requests*
> 2. *Returns a **fallback response** instead of timing out*
> 3. *Periodically **half-opens** to test if the service is back*
> 4. *Once healthy, the circuit **closes** and normal traffic resumes*
> 
> *This prevents **cascading failures** — if the Oracle API is down, only the features needing Oracle data degrade, not the entire system."*

---

## Q8: "How did you integrate with the legacy banking system?"

> *"This was one of the most challenging parts. The core banking system uses a **proprietary TCP socket protocol** with **CBS2003 XML format**. We built the `core-bank-api` service as an **Adapter/Bridge** that:*
> 1. *Receives standard REST/JSON requests from other microservices*
> 2. *Transforms them into CBS2003 XML format*
> 3. *Opens a TCP socket connection to the CBS system on port 7778*
> 4. *Sends the XML payload and reads the response*
> 5. *Parses the XML response back to JSON and returns it*
> 
> *For CEFT (inter-bank) transfers, there's a separate TCP connection to the CEFT switch on port 7101. This adapter pattern completely hides the legacy complexity from the rest of the system."*

---

## Q9: "Why three different databases?"

> *"We used **Polyglot Persistence** — each database for what it's best at:*
> - ***MySQL**: Transactional data (fund transfers, bill payments, OTP records, user auth). It's ACID-compliant, perfect for financial operations.*
> - ***Oracle DB**: The bank's existing customer master data and account balances live here. We access it via the `oracle-api` service rather than migrating it, reducing risk.*
> - ***MongoDB**: Notification logs (email-adapter, sms-adapter). These are write-heavy, schema-flexible audit logs that don't need relational integrity."*

---

## Q10: "Explain the OTP flow."

> *"For high-value transactions:*
> 1. *The fund-transfer-api calls the **OTP API** via Feign to generate an OTP*
> 2. *OTP API generates a random code, stores it in MySQL with a **timestamp for expiry***
> 3. *OTP API calls the **SMS Adapter** (which calls Dialog SMS Gateway) or **Email Adapter** (which enqueues to ActiveMQ)*
> 4. *User receives the OTP on their phone/email*
> 5. *User submits the OTP*
> 6. *OTP API **validates** — checks the code and ensures it hasn't expired*
> 7. *Only after validation does the fund transfer proceed"*

---

## Q11: "How is your CI/CD set up?"

> *"We use **GitLab CI/CD** with a multi-stage pipeline:*
> 1. ***Build**: Maven compiles shared modules first (DTOs, security module), then all services*
> 2. ***Quality**: SonarQube analyzes code for bugs, vulnerabilities, and code smells*
> 3. ***Package**: Creates JAR files with Docker profile*
> 4. ***Docker**: Builds lightweight Alpine-based Docker images*
> 5. ***Push**: Images go to GitLab Container Registry and internal Artifactory*
> 
> *Pipeline is triggered on **Git tags** for releases. We have separate config profiles for dev, QA, UAT, and production."*

---

## Q12: "What design patterns did you use?"

> *"Key patterns:*
> - ***API Gateway** (Zuul) — single entry point*
> - ***Service Registry** (Eureka) — dynamic discovery*
> - ***Circuit Breaker** (Hystrix) — fault tolerance*
> - ***Adapter** (Core Bank API) — legacy integration*
> - ***DTO** — clean data separation between layers*
> - ***Plugin Architecture** — bill payment validators are pluggable per biller*
> - ***Externalized Configuration** — Spring Cloud Config Server*
> - ***Backend for Frontend** — separate web/admin modules"*

---

## Q13: "How do you handle configuration management?"

> *"We use **Spring Cloud Config Server**. All microservice configurations are stored centrally. When a service starts, it fetches its config from the config-service (port 8888) based on its **profile** (dev, docker, UAT, prod). Sensitive values like database passwords and API tokens are encrypted using **Jasypt** (`ENC(...)` notation). This means we never put secrets in source code."*

---

## Q14: "How do you monitor and trace requests?"

> *"We use **Spring Cloud Sleuth + Zipkin**. Sleuth automatically adds a unique **trace ID** to every request. As the request flows through multiple services (Gateway → Fund Transfer → Core Bank → Message Box), the same trace ID is propagated. Zipkin collects these traces and provides a visual UI to see the full request path, timing, and where bottlenecks or failures occur."*

---

## Q15: "What was the most challenging part?"

> *"Two main challenges:*
> 1. ***Legacy Integration**: The core banking system only speaks TCP sockets with proprietary XML. Building the adapter to reliably translate between modern REST and legacy formats, handle socket timeouts, and manage connection pooling was complex.*
> 2. ***Distributed Transaction Consistency**: In a fund transfer, we debit one account and credit another across systems. Since we can't use a traditional DB transaction across microservices + legacy system, we implemented careful status tracking and audit logging via the request-log-service to ensure every transaction is traceable."*

---

## Q16: "How would you scale this system?"

> *"The architecture is inherently scalable:*
> - *Run **multiple instances** of any service — Eureka tracks them, Ribbon load-balances*
> - *The **gateway** can be horizontally scaled behind a load balancer*
> - *The **email adapter** uses ActiveMQ, so we can add more consumers to process emails faster*
> - *Database scaling: MySQL read replicas, Oracle RAC, MongoDB sharding*
> - *Each service runs in its own **Docker container**, easily orchestrated via Docker Compose or Kubernetes"*

---

## Q17: "Email Adapter vs SMS Adapter — why are they different?"

> *"Different design decisions based on requirements:*
> - ***Email Adapter** uses **ActiveMQ** (asynchronous) — emails can be slightly delayed and processed in batches by workers. This decouples the sender from the delivery.*
> - ***SMS Adapter** uses **synchronous REST** to Dialog's SMS Gateway — OTP SMS must be delivered immediately, so we make a direct HTTP call and wait for confirmation.*
> 
> *Both log their requests to **MongoDB** for audit purposes."*

---

## Q18: "What shared modules do you have?"

> *"Three key shared modules packaged as JAR dependencies:*
> - ***`common-security-module`**: Shared Spring Security configs, exception handlers, and utilities used by all services*
> - ***`data-transfer-objects`**: Central DTO library (request/response POJOs) used in Feign clients — ensures consistent API contracts*
> - ***`plugin-base` + `bill-payment-validators`**: Plugin framework for bill payment validation — each utility provider (CEB, Dialog) has its own validator plugin"*

---

## Q19: "Walk me through a complete fund transfer request."

> *"Sure! Here's the full journey:*
> 1. *User clicks 'Transfer' in the browser*
> 2. *Request hits **Zuul Gateway** (port 8881) with OAuth2 token*
> 3. *Gateway routes to **Fund Transfer API***
> 4. *Fund Transfer calls **OTP API** via Feign → OTP generated*
> 5. *OTP API calls **SMS Adapter** → Dialog SMS Gateway sends OTP to phone*
> 6. *User enters OTP → Fund Transfer calls OTP API to **validate***
> 7. *Fund Transfer calls **Core Bank API** via Feign*
> 8. *Core Bank API converts to **CBS2003 XML** and sends via **TCP socket** to legacy system*
> 9. *Legacy system processes the transfer and responds*
> 10. *Core Bank API returns success to Fund Transfer*
> 11. *Fund Transfer calls **Message Box API** to notify user*
> 12. *Response flows back through Gateway to browser → **'Transfer Successful!'**"*

---

## Q20: "What would you improve?"

> *"If I were to enhance this system:*
> - *Migrate from **Zuul to Spring Cloud Gateway** (reactive, better performance)*
> - *Replace **Hystrix** with **Resilience4j** (Hystrix is in maintenance mode)*
> - *Upgrade from **Java 8 to 17+** for better performance and features*
> - *Add **Kubernetes** orchestration for container management*
> - *Implement **event sourcing** for transaction audit trail*
> - *Add **Redis caching** for frequently accessed data like account balances*
> - *Move from **Spring Boot 2.0 to 3.x** for native compilation support"*

---

> [!TIP]
> **Practice Tip**: Read each answer out loud 3-5 times. Focus on sounding natural, not memorized. The key is understanding the **WHY** behind each decision, not just the **WHAT**.
