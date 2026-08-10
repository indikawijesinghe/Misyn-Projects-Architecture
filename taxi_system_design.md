# 🚕 Misyn Taxi App — System Design & Architecture (Interview Guide)

> A full-stack ride-hailing platform with **microservices backend**, mobile apps for riders & drivers, admin web panel, and an EV charging companion app.

---

## 1. High-Level Architecture (The Big Picture)

```mermaid
graph TB
    subgraph "Client Applications"
        RA["📱 Rider App<br/>(React Native / Expo)"]
        DA["📱 Driver App<br/>(React Native / Expo)"]
        WA["🖥️ Admin Panel<br/>(Next.js 14)"]
        EA["🔋 E-Drive App<br/>(React Native / Expo)"]
    end

    subgraph "API Gateway"
        BFF["🚪 BFF Gateway<br/>(NestJS - Port 3001)<br/>REST + WebSocket Entry Point"]
    end

    subgraph "Backend Microservices (NestJS)"
        AUTH["🔐 Auth Service<br/>(Port 4200)"]
        DRIVER["👨‍✈️ Driver Profile<br/>(Port 4201)"]
        RIDER["🧑 Rider Profile<br/>(Port 4204)"]
        MAP["🗺️ Map Service<br/>(Port 4202)"]
        TRIP["🛣️ Trip Service<br/>(Port 4205)"]
        FINDER["📍 Driver Finder<br/>(Port 4206)"]
        PAY["💳 Payment Service<br/>(Port 4207)"]
        ADMIN_S["⚙️ Admin Service<br/>(Port 4203)"]
    end

    subgraph "Infrastructure"
        DB[("🗄️ MongoDB")]
        REDIS[("⚡ Redis<br/>Cache + Socket Sessions")]
        KAFKA["📨 Apache Kafka<br/>(Event Streaming)"]
        ZEEBE["⚙️ Camunda/Zeebe<br/>(Workflow Engine)"]
    end

    subgraph "Third-Party Services"
        GM["🗺️ Google Maps API"]
        KC["🔑 Keycloak IAM"]
        FCM["🔔 Firebase FCM"]
    end

    RA <-->|REST + WebSocket| BFF
    DA <-->|REST + WebSocket| BFF
    WA <-->|REST| BFF
    EA <-->|REST + WebSocket| BFF

    BFF <-->|TCP Transport| AUTH
    BFF <-->|TCP Transport| DRIVER
    BFF <-->|TCP Transport| RIDER
    BFF <-->|TCP Transport| MAP
    BFF <-->|TCP Transport| TRIP
    BFF <-->|TCP Transport| FINDER
    BFF <-->|TCP Transport| PAY
    BFF <-->|TCP Transport| ADMIN_S

    BFF <--> KAFKA
    BFF <--> ZEEBE
    BFF <--> REDIS

    AUTH --> KC
    MAP --> GM
    FINDER <--> KAFKA
    TRIP <--> KAFKA

    AUTH --> DB
    DRIVER --> DB
    RIDER --> DB
    TRIP --> DB
    PAY --> DB
    ADMIN_S --> DB
    FINDER --> REDIS
```

> **In simple words:** All client apps talk to **one BFF (Backend-For-Frontend) Gateway**. The BFF routes requests to **8 specialized microservices** via TCP. Services communicate asynchronously through **Kafka** events. **Camunda/Zeebe** orchestrates complex ride booking workflows. **Redis** handles caching and Socket.IO session management across instances.

---

## 2. What Does Each Component Do?

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Rider App** | React Native (Expo 51), TypeScript | Passengers book rides, track drivers live, pay fares, chat |
| **Driver App** | React Native (Expo 51), TypeScript | Drivers go online/offline, accept rides, navigate, earn money, roadside pickups |
| **Admin Panel** | Next.js 14, Ant Design, TypeScript | Fleet management, driver verification, analytics, fare settings, live tracking |
| **E-Drive App** | React Native (Expo 48), JavaScript | EV charging station finder, charging session management (separate Firebase backend) |
| **BFF Gateway** | NestJS (Port 3001) | Single entry point for all clients — handles REST, WebSockets, routes to microservices |
| **Auth Service** | NestJS (Port 4200) | OTP generation/verification, Keycloak user sync |
| **Driver Profile** | NestJS (Port 4201) | Driver registration, documents, vehicles |
| **Rider Profile** | NestJS (Port 4204) | Rider profile management |
| **Map Service** | NestJS (Port 4202) | Google Maps proxy — autocomplete, geocoding, directions, distance |
| **Trip Service** | NestJS (Port 4205) | Ride lifecycle — create, track, complete, cancel, fare calculation |
| **Driver Finder** | NestJS (Port 4206) | Live driver location tracking, proximity matching |
| **Payment Service** | NestJS (Port 4207) | Trip metering, fare calculation, payment processing |
| **Admin Service** | NestJS (Port 4203) | System settings, cancellation reasons, wallet config |

---

## 3. Tech Stack at a Glance

### Backend
| Layer | Technology |
|-------|-----------|
| Framework | **NestJS 10** (TypeScript) |
| HTTP Layer | Express.js (via `@nestjs/platform-express`) |
| Database | **MongoDB** (Mongoose 8) |
| Cache / Sessions | **Redis** (cache-manager + Socket.IO Redis Adapter) |
| Message Broker | **Apache Kafka** (KafkaJS) |
| Workflow Engine | **Camunda 8 / Zeebe** (gRPC) |
| Auth / IAM | **Keycloak** (OAuth2 / OpenID Connect) |
| WebSockets | **Socket.IO** (with Redis Adapter for horizontal scaling) |
| Maps | **Google Maps API** (server-side proxy) |
| Image Processing | **Sharp** |
| Inter-service Communication | **NestJS TCP Transport** |

### Frontend (Mobile)
| Layer | Technology |
|-------|-----------|
| Framework | **React Native 0.74** + **Expo SDK 51** |
| Language | **TypeScript** |
| Routing | **Expo Router 3.5** (file-based) |
| State Management | **Redux Toolkit** + **React Context API** |
| Maps | **react-native-maps** + Google Maps |
| HTTP Client | **Axios** (with Keycloak token interceptors) |
| Real-time | **Socket.IO Client** |
| Background Location | **expo-task-manager** + **expo-location** |

### Frontend (Web Admin)
| Layer | Technology |
|-------|-----------|
| Framework | **Next.js 14** (App Router) |
| UI Library | **Ant Design 5** |
| State Management | **Redux Toolkit** |
| Auth | **NextAuth.js** (Keycloak provider) |
| Charts | **ApexCharts** |
| Maps | **Google Maps React** (`@vis.gl/react-google-maps`) |

---

## 4. Core Ride Lifecycle — How a Ride Works

> [!TIP]
> **Interview tip:** This is the #1 flow you'll be asked to explain. Master this diagram.

```mermaid
sequenceDiagram
    participant R as 📱 Rider App
    participant BFF as 🚪 BFF Gateway
    participant MAP as 🗺️ Map Service
    participant TRIP as 🛣️ Trip Service
    participant ZEEBE as ⚙️ Zeebe BPM
    participant KAFKA as 📨 Kafka
    participant FINDER as 📍 Driver Finder
    participant SK as 🔌 Socket.IO
    participant D as 📱 Driver App
    participant PAY as 💳 Payment Service
    participant DB as 🗄️ MongoDB

    Note over R,D: STEP 1 — Rider Searches & Gets Fare Estimate
    R->>BFF: Search location (autocomplete)
    BFF->>MAP: TCP → Get place suggestions
    MAP-->>BFF: Location results
    BFF-->>R: Location options

    R->>BFF: POST /estimate (pickup, dropoff, vehicle type)
    BFF->>MAP: TCP → Distance & duration
    BFF->>TRIP: TCP → Calculate fare
    BFF-->>R: Fare estimate (₹ amount)

    Note over R,D: STEP 2 — Rider Confirms Booking
    R->>BFF: POST /book (confirm ride)
    BFF->>ZEEBE: Start trip-booking-bpm workflow
    ZEEBE->>TRIP: Create trip record
    TRIP->>DB: Save ride (status: SEARCHING)

    Note over R,D: STEP 3 — Find Nearby Drivers
    ZEEBE->>KAFKA: Publish DRIVER-FINDER-DETAILS-CREATE-UPDATE
    KAFKA->>FINDER: Find online drivers near pickup
    FINDER->>SK: Emit NEW_TRIP_RECEIVED to nearest driver
    SK->>D: 🔔 Ride request with countdown timer

    Note over R,D: STEP 4 — Driver Accepts
    D->>BFF: DRIVER_ACCEPT_TRIP (via Socket)
    BFF->>TRIP: Update trip (status: ACCEPTED)
    TRIP->>DB: Save driverId + status
    BFF->>SK: Emit DRIVER_ACCEPT_TRIP to rider
    SK->>R: Driver details + ETA shown

    Note over R,D: STEP 5 — Driver Navigates to Pickup
    loop Every 3-5 seconds
        D->>BFF: send_location_update_message (lat, lng, bearing)
        BFF->>FINDER: Update driver coordinates
        BFF->>SK: Forward location to rider
        SK->>R: 📍 Live driver marker moves on map
    end

    D->>BFF: DRIVER_ARRIVED_TRIP
    BFF->>SK: Notify rider → "Driver has arrived"
    SK->>R: Driver arrived notification

    Note over R,D: STEP 6 — Ride In Progress
    D->>BFF: DRIVER_STARTED_TRIP
    BFF->>TRIP: Update status: IN_PROGRESS
    BFF->>PAY: Start trip meter
    loop During ride
        PAY->>SK: DRIVER_TRIP_METER (live fare updates)
        SK->>R: Live fare counter on screen
        SK->>D: Live fare counter on screen
    end

    Note over R,D: STEP 7 — Ride Completed
    D->>BFF: DRIVER_REACHED_TRIP (reached destination)
    BFF->>PAY: Calculate final fare
    PAY->>DB: Save fare, commission split
    BFF->>SK: Emit ride_completed
    SK->>R: Final fare + payment screen
    R->>BFF: DRIVER_PAID_TRIP (cash/card/wallet)
    BFF->>PAY: Process payment
```

### Explain It Simply:
1. Rider searches location → gets **fare estimate** via Map + Trip services
2. Booking triggers a **Camunda/Zeebe workflow** that orchestrates the entire ride lifecycle
3. **Kafka** event finds nearby online drivers → **Socket.IO** pushes request to driver
4. Driver accepts → rider sees driver on map with **live GPS updates every 3-5 seconds**
5. Trip meter runs via **Payment Service** with live fare updates
6. Ride completes → fare finalized → payment processed

---

## 5. Microservices Architecture Pattern

```mermaid
graph TD
    subgraph "BFF Pattern (Backend-For-Frontend)"
        CLIENT["📱 Mobile / 🖥️ Web Clients"]
        BFF["🚪 BFF Gateway (Port 3001)<br/>• REST API endpoints<br/>• WebSocket Gateway<br/>• Kafka Producer/Consumer<br/>• Zeebe Workflow Client"]
    end
    
    subgraph "Service Layer (TCP Transport)"
        AUTH["🔐 Auth<br/>4200"]
        DPROF["👨‍✈️ Driver<br/>4201"]
        MAP["🗺️ Map<br/>4202"]
        ADMIN["⚙️ Admin<br/>4203"]
        RPROF["🧑 Rider<br/>4204"]
        TRIP["🛣️ Trip<br/>4205"]
        DFIND["📍 Finder<br/>4206"]
        PAY["💳 Payment<br/>4207"]
    end
    
    subgraph "Data & Messaging"
        MONGO[("MongoDB")]
        REDIS[("Redis")]
        KF["Kafka"]
    end

    CLIENT -->|HTTPS + WSS| BFF
    BFF -->|NestJS TCP| AUTH
    BFF -->|NestJS TCP| DPROF
    BFF -->|NestJS TCP| MAP
    BFF -->|NestJS TCP| ADMIN
    BFF -->|NestJS TCP| RPROF
    BFF -->|NestJS TCP| TRIP
    BFF -->|NestJS TCP| DFIND
    BFF -->|NestJS TCP| PAY
    
    AUTH --> MONGO
    DPROF --> MONGO
    RPROF --> MONGO
    TRIP --> MONGO
    PAY --> MONGO
    DFIND --> REDIS
    BFF --> KF
    DFIND --> KF
    TRIP --> KF
```

> **Why BFF Pattern?** The BFF acts as a single entry point. Clients don't need to know about internal service ports or communication protocols. The BFF translates HTTP/WebSocket requests into internal TCP calls and Kafka events.

---

## 6. Database Design (Key Collections in MongoDB)

```mermaid
erDiagram
    USER ||--o{ TRIP : "books (as rider)"
    USER ||--o{ TRIP : "drives (as driver)"
    USER ||--o{ VEHICLE : "owns"
    USER ||--o{ DOCUMENT : "uploads"
    USER ||--o{ WALLET_TXN : "has transactions"
    USER ||--o{ DIRECT_MESSAGE : "sends"
    
    TRIP ||--|| VEHICLE_TYPE : "uses"
    TRIP ||--o{ TRIP_METER : "has meter readings"
    TRIP ||--o| CANCEL_REASON : "may have"
    
    USER {
        ObjectId _id
        string mobile "unique phone number"
        string firstName
        string lastName
        string email
        string role "RIDER | DRIVER | ADMIN"
        string profileImage
        string keycloakUserId "synced with Keycloak"
        string fcmToken
        string driverStatus "ONLINE | OFFLINE | IN_TRIP"
        object currentLocation "lat, lng, bearing"
    }
    
    TRIP {
        ObjectId _id
        ref riderId
        ref driverId
        object pickup "lat, lng, address"
        object dropoff "lat, lng, address"
        string status "SEARCHING | ACCEPTED | ARRIVED | IN_PROGRESS | COMPLETED | CANCELLED"
        number estimatedFare
        number actualFare
        number distance_km
        number duration_min
        ref vehicleTypeId
        string paymentMethod "CASH | CARD | WALLET"
        number driverCommission
        number companyCommission
        boolean isRoadsidePickup
        timestamp startTime
        timestamp endTime
    }
    
    VEHICLE {
        ObjectId _id
        ref driverId
        string make
        string model
        string plateNumber
        ref vehicleTypeId
        string status "PENDING | APPROVED | REJECTED"
    }
    
    VEHICLE_TYPE {
        ObjectId _id
        string name "Economy, Premium, SUV"
        number baseFare
        number perKmRate
        number perMinRate
        number minFare
        string icon
    }
    
    DOCUMENT {
        ObjectId _id
        ref driverId
        string type "DRIVING_LICENSE | NIC | INSURANCE | REVENUE_LICENSE"
        string imageUrl
        string status "PENDING | APPROVED | REJECTED"
    }
```

> **Key Point:** Driver location data is stored in **Redis** (not MongoDB) for fast proximity lookups. MongoDB handles persistent data. Kafka handles event streaming between services.

---

## 7. Authentication Flow (OTP + Keycloak)

```mermaid
sequenceDiagram
    participant U as 📱 User (Rider/Driver)
    participant BFF as 🚪 BFF Gateway
    participant AUTH as 🔐 Auth Service
    participant KC as 🔑 Keycloak IAM
    participant DB as 🗄️ MongoDB

    U->>BFF: POST /auth/otp/generate (mobile number)
    BFF->>AUTH: TCP → Generate OTP
    AUTH->>DB: Save OTP (4-digit, 1-min expiry)
    AUTH-->>BFF: OTP sent (via SMS)
    BFF-->>U: "Enter OTP"

    U->>BFF: POST /auth/otp/verify (mobile, otp)
    BFF->>AUTH: TCP → Verify OTP
    AUTH->>DB: Check OTP match + expiry
    
    alt New User
        AUTH->>KC: Create user in Keycloak realm
    else Existing User
        AUTH->>KC: Enable user account
    end
    
    KC-->>AUTH: User created/enabled
    AUTH->>KC: Get OAuth2 token (password grant)
    KC-->>AUTH: Access Token + Refresh Token
    AUTH-->>BFF: JWT tokens + user data
    BFF-->>U: Tokens stored on device

    Note over U,KC: All subsequent requests
    U->>BFF: API call (Authorization: Bearer <token>)
    BFF->>KC: Validate JWT (nest-keycloak-connect)
    KC-->>BFF: Token valid ✓
    BFF->>BFF: Process request
```

> **Key Points:**
> - **No passwords** — phone + OTP only
> - **Keycloak** manages identity, token issuance, and token validation
> - Mobile apps use **Axios interceptors** to auto-refresh expired tokens
> - Admin web uses **NextAuth.js** with Keycloak as the OAuth provider

---

## 8. Real-Time Communication Architecture

```mermaid
graph TD
    subgraph "Client Layer"
        RA["📱 Rider App<br/>(socket.io-client)"]
        DA["📱 Driver App<br/>(socket.io-client)"]
        WA["🖥️ Admin Panel<br/>(socket.io-client)"]
    end
    
    subgraph "BFF Gateway"
        WS1["Socket.IO Server<br/>(Instance 1)"]
        WS2["Socket.IO Server<br/>(Instance 2)"]
    end
    
    subgraph "Session Management"
        REDIS_ADAPTER["Redis Adapter<br/>(userId ↔ socketId mapping)"]
    end
    
    subgraph "Event Streaming"
        KAFKA_T["Kafka Topics<br/>• DRIVER-FINDER-DETAILS<br/>• TRIP-STATUS-UPDATE<br/>• LOCATION-UPDATE"]
    end

    RA <-->|WSS| WS1
    DA <-->|WSS| WS2
    WA <-->|WSS| WS1
    
    WS1 <--> REDIS_ADAPTER
    WS2 <--> REDIS_ADAPTER
    
    WS1 <--> KAFKA_T
    WS2 <--> KAFKA_T
```

### Key Socket Events:

| Event | Direction | Purpose |
|-------|-----------|---------|
| `send_location_update_message` | Driver → Server | GPS coordinates every 3-5s |
| `NEW_TRIP_RECEIVED` | Server → Driver | Incoming ride request |
| `DRIVER_ACCEPT_TRIP` | Driver → Server → Rider | Driver accepted the ride |
| `DRIVER_ARRIVED_TRIP` | Driver → Server → Rider | Driver at pickup point |
| `DRIVER_STARTED_TRIP` | Driver → Server → Rider | Ride started |
| `DRIVER_TRIP_METER` | Server → Both | Live fare meter updates |
| `DRIVER_REACHED_TRIP` | Driver → Server → Rider | Reached destination |
| `DRIVER_PAID_TRIP` | Rider → Server → Driver | Payment confirmed |
| `DRIVER_CANCELLED_TRIP` | Driver → Server → Rider | Driver cancelled |
| `RIDER_CANCELLED_TRIP` | Rider → Server → Driver | Rider cancelled |
| `DIRECT_MESSAGE` | Both ↔ Both | In-ride chat |

> **Why Redis Adapter?** When you have multiple BFF server instances (for scaling), a rider might be connected to Instance 1 and their driver to Instance 2. The Redis Adapter ensures messages reach the right client regardless of which server instance they're connected to.

---

## 9. Mobile App Architecture (Rider & Driver)

```mermaid
graph TD
    subgraph "React Native App (Expo SDK 51)"
        subgraph "Navigation (Expo Router)"
            PUB["(public)/<br/>Login, OTP, Register"]
            TABS["(tabs)/<br/>Home, Bookings, Wallet, Settings"]
            SET["(settings)/<br/>Profile, Documents, Vehicles"]
        end
        
        subgraph "UI Layer"
            SCREENS["Screens<br/>(20+ per app)"]
            SHEETS["Bottom Sheets<br/>(Trip lifecycle modals)"]
            COMPS["Reusable Components"]
        end
        
        subgraph "State Layer"
            REDUX["Redux Toolkit Store"]
            CTX["React Contexts<br/>(Auth, Socket, Location, Theme, i18n)"]
            ASYNC["AsyncStorage<br/>(Persistent tokens)"]
        end
        
        subgraph "Service Layer"
            HTTP["Axios + Keycloak<br/>(Auto token refresh)"]
            SOCK["Socket.IO Client<br/>(Real-time events)"]
            LOC["expo-location<br/>(GPS + Background tracking)"]
        end
    end
    
    SCREENS --> REDUX
    SCREENS --> CTX
    REDUX --> HTTP
    CTX --> SOCK
    CTX --> LOC
    
    HTTP -->|REST| BFF_EXT["BFF Gateway"]
    SOCK -->|WebSocket| BFF_EXT
```

### Driver App — Unique Features:
- **Online/Offline toggle** — controls driver availability
- **Background location tracking** — uses `expo-task-manager` for continuous GPS even when app is minimized
- **Ride request popup** — countdown timer with Accept/Ignore buttons
- **Roadside pickup meter** — taxi meter for street pickups (no app booking needed)
- **Document upload** — driving license, NIC, insurance, revenue license
- **Earnings dashboard** — daily/weekly income with withdrawal to bank

### Rider App — Unique Features:
- **Interactive bottom sheets** — search → vehicle select → waiting → ride tracking → payment → rating
- **Wallet system** — cash, card, wallet payments with top-up
- **Saved locations** — home, work, favorites
- **Dark/Light theme** — with custom map styling for each mode

---

## 10. Admin Panel Architecture (Next.js 14)

```mermaid
graph TD
    subgraph "Next.js 14 App Router"
        subgraph "Public Routes"
            HOME["🏠 Landing Page"]
            ABOUT["ℹ️ About Us"]
            CONTACT["📞 Contact Us"]
            LOGIN["🔐 Admin Login<br/>(NextAuth + Keycloak)"]
        end
        
        subgraph "Protected Admin Routes (NextAuth Middleware)"
            DASH["📊 Dashboard<br/>• KPIs & Revenue Charts<br/>• Live Vehicle Map"]
            USERS["👥 User Management<br/>• Drivers (verify docs)<br/>• Riders<br/>• Fleet Admins"]
            VEHICLES["🚗 Vehicles & Types<br/>• Fleet registry<br/>• Fare configuration"]
            BOOKINGS["📋 Booking History<br/>• All rides + filters<br/>• Roadside history"]
            FINANCE["💰 Finance<br/>• Reports & Earnings<br/>• Withdrawals<br/>• Wallet top-ups"]
            CONFIG["⚙️ Configuration<br/>• Settings & SMTP<br/>• Cancel reasons<br/>• Promo codes<br/>• Push notifications<br/>• Language settings"]
        end
    end
    
    subgraph "Tech Stack"
        ANT["Ant Design 5<br/>(UI Components)"]
        APEX["ApexCharts<br/>(Analytics)"]
        GMAP["Google Maps React<br/>(Live tracking)"]
        NAUTH["NextAuth.js<br/>(Keycloak OAuth2)"]
        REDUX_W["Redux Toolkit<br/>(State)"]
    end
    
    DASH --> APEX
    DASH --> GMAP
    LOGIN --> NAUTH
    USERS --> ANT
```

---

## 11. E-Drive App (EV Charging — Separate System)

> [!NOTE]
> E-Drive is a **separate product** with its own **Firebase backend** (not shared NestJS microservices). It uses a **monorepo architecture** with shared code between mobile and web.

```mermaid
graph TD
    subgraph "E-Drive Monorepo (Yarn Workspaces)"
        MOB["📱 Mobile App<br/>(React Native + Expo 48)"]
        WEB["🖥️ Web Admin<br/>(React 18 + Material UI 5)"]
        COMMON["🔄 Shared Package<br/>(Redux + Firebase SDK<br/>+ FareCalculator)"]
        FUNC["⚡ Cloud Functions<br/>(Firebase Functions + Node.js)"]
    end
    
    subgraph "Firebase Infrastructure"
        RTDB["Firebase Realtime DB"]
        FAUTH["Firebase Auth"]
        FSTOR["Firebase Storage"]
        FFCM["Firebase FCM"]
    end
    
    subgraph "Payment Gateways (16!)"
        PG["Stripe, Razorpay, PayPal,<br/>Braintree, Flutterwave,<br/>MercadoPago, PayU,<br/>Paytm, Square, etc."]
    end
    
    MOB --> COMMON
    WEB --> COMMON
    COMMON --> RTDB
    COMMON --> FAUTH
    FUNC --> RTDB
    FUNC --> PG
    FUNC --> FFCM
    MOB --> FSTOR
```

> **Key difference from taxi app:** E-Drive uses **Firebase** (serverless) while the taxi app uses **NestJS microservices**. They share user accounts but have separate backends.

---

## 12. Key Interview Questions & Answers

### ❓ "Explain the architecture of your taxi app"

> "We use a **microservices architecture** with **NestJS**. All client apps (2 mobile + 1 web) connect to a single **BFF (Backend-For-Frontend) Gateway**. The BFF routes requests to **8 specialized microservices** via **NestJS TCP Transport**. Services communicate asynchronously through **Apache Kafka**. We use **Camunda/Zeebe** to orchestrate complex ride booking workflows as state machines."

### ❓ "Why microservices instead of monolith?"

> "Each service has a clear bounded context — Auth handles identity, Trip handles ride lifecycle, Driver Finder handles location tracking, Payment handles metering. This gives us **independent scaling** (Driver Finder needs more resources during peak hours), **independent deployment** (we can update payment logic without touching auth), and **fault isolation** (if Map Service goes down, auth still works)."

### ❓ "Why BFF pattern?"

> "Mobile clients shouldn't call 8 different service endpoints directly. The BFF provides a **single API surface**, handles authentication, aggregates responses from multiple services, and manages WebSocket connections. It simplifies client code significantly."

### ❓ "Why Kafka?"

> "For **event-driven communication** between services. When a rider books a ride, the Trip Service publishes an event to Kafka. The Driver Finder Service consumes it asynchronously, finds nearby drivers, and pushes ride requests via Socket.IO. Kafka gives us **message durability** (events aren't lost if a service is temporarily down), **decoupling** (services don't need to know about each other), and **scalability** (multiple consumers can process events in parallel)."

### ❓ "Why Camunda/Zeebe for ride workflows?"

> "A ride booking has many states: SEARCHING → ACCEPTED → ARRIVED → IN_PROGRESS → COMPLETED (or CANCELLED at any point). Managing these transitions with if/else in code becomes messy. Zeebe provides a **visual BPMN workflow** that orchestrates the entire lifecycle, handles timeouts (e.g., no driver found in 60s), retries, and error compensation — making the logic reliable and auditable."

### ❓ "How does live location tracking work?"

> "The Driver App sends GPS coordinates every 3-5 seconds via **Socket.IO** to the BFF Gateway. The BFF stores the latest location in **Redis** (for fast reads) and forwards it to the paired rider's socket connection. We use the **Socket.IO Redis Adapter** so that even if the rider and driver are connected to different server instances, the location update reaches the right client."

### ❓ "Why Keycloak?"

> "Keycloak is an enterprise-grade **Identity and Access Management** server. It handles user registration, token issuance (OAuth2 JWT), token validation, refresh token rotation, and role-based access control — all without us writing this security-critical code ourselves. Mobile apps authenticate via OTP → Keycloak issues tokens. The admin panel uses NextAuth.js configured with Keycloak as the OAuth provider."

### ❓ "How does the Driver Finder work?"

> "When a ride is requested, the Driver Finder Service receives a Kafka event with the pickup coordinates. It queries **Redis** for all online drivers and calculates proximity. The nearest available drivers receive a ride request via Socket.IO with a **countdown timer**. If a driver ignores it, the next nearest driver gets the request. First to accept wins."

### ❓ "How do you handle payments?"

> "We support **Cash, Card, and Wallet** payments. During the ride, the Payment Service runs a **trip meter** that calculates fare based on distance, duration, base fare, and per-km/per-min rates (configured in the admin panel). At trip completion, the fare is finalized and split between **driver earnings** and **platform commission** (configurable percentage)."

---

## 13. Scalability Considerations

| Challenge | Current Solution | How It Scales |
|-----------|-----------------|---------------|
| Many concurrent WebSocket connections | Socket.IO + **Redis Adapter** | Horizontal scaling — add more BFF instances, Redis syncs sessions |
| Finding nearby drivers fast | **Redis** geospatial data | Redis handles millions of reads/writes per second |
| High API traffic | BFF Gateway pattern | Add more BFF and microservice instances behind load balancer |
| Event-driven workflows | **Apache Kafka** | Kafka partitions allow parallel consumer processing |
| Complex ride state management | **Camunda/Zeebe** | Distributed workflow engine designed for high throughput |
| Database load | **MongoDB** | Replica sets for read scaling, sharding for write scaling |
| Background location tracking | `expo-task-manager` | Runs as Android foreground service, minimal battery impact |

---

## 14. Security Measures

| Aspect | Implementation |
|--------|----------------|
| **Authentication** | Keycloak OAuth2 with JWT tokens + auto-refresh |
| **Authorization** | Role-based access (Rider/Driver/Admin) via Keycloak roles |
| **API Security** | All endpoints protected by `nest-keycloak-connect` |
| **Admin Panel** | NextAuth.js middleware blocks unauthenticated access to `/settings/*` |
| **OTP Expiry** | 4-digit OTP with 1-minute expiration |
| **Token Storage** | `expo-secure-store` for sensitive data on mobile |
| **Image Processing** | Server-side processing via Sharp (prevents malicious uploads) |
| **Maps API Keys** | Proxied through Map Service (keys never exposed to clients) |
| **CORS** | Configured on BFF Gateway |
| **Environment Secrets** | `.env` files (never committed to git) |

---

## 15. Quick One-Liner for the Interview

> *"Misyn Taxi is a ride-hailing platform built with a **NestJS microservices** backend (8 services + BFF gateway), **React Native** mobile apps with **Expo Router** and **Redux Toolkit**, and a **Next.js 14** admin panel. It uses **Keycloak** for auth, **Socket.IO** (with Redis Adapter) for real-time tracking, **Apache Kafka** for event-driven communication, and **Camunda/Zeebe** for workflow orchestration — all backed by **MongoDB** and **Redis**."*

---

> [!IMPORTANT]
> **Interview Strategy:**
> 1. Start with the **high-level architecture diagram** (Section 1) — show you understand the big picture
> 2. Walk through the **ride lifecycle** (Section 4) — this proves you understand the core business logic
> 3. Explain **why microservices + BFF + Kafka + Zeebe** (Section 12) — this shows system design thinking
> 4. Discuss **scalability** (Section 13) — this shows you think about production-grade systems
