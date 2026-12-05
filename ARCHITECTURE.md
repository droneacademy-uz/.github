# DroneAcademy — Architecture

<div align="center">
  <img src="./profile/logo/wordmark-1200.png" width="420" alt="DroneAcademy.uz" />
  <br />
  <sub>Enterprise drone ecosystem · Uzbekistan · uz / en / ru</sub>
</div>

---

## Purpose

This document is the **public architecture overview** for partners, investors, and engineers.  
It explains how DroneAcademy delivers one trusted platform across learning, commerce, services, and B2B missions — without exposing internal implementation noise.

| Principle | Meaning |
| :--- | :--- |
| One product, many channels | Web, Telegram Mini App, and future mobile share one API contract |
| Clear domains | Learning, marketplace, services, billing, credentials, communications |
| Evolve without rewrite | Modular monolith today · microservices-ready tomorrow |
| Trust by design | Identity, payments, certificates, and service status are auditable |
| Local-first | Uzbekistan payments, phone auth, multilingual UX |

---

## 1. System context

Who interacts with the platform and what value they receive.

```mermaid
flowchart TB
  subgraph People["People"]
    S[Students]
    P[Pilots]
    I[Instructors / Branches]
    V[Vendors]
    T[Technicians]
    B[B2B Clients]
  end

  subgraph Channels["Channels"]
    WEB[React Web]
    TG[Telegram Mini App]
    MOB[Mobile — planned]
  end

  subgraph Platform["DroneAcademy Platform"]
    API["Unified API /api/v1"]
    CORE[Domain Platform]
  end

  subgraph External["External services"]
    PAY[Payme · Click · Uzum]
    SMS[SMS gateway]
    EDO[EDO / E-Imzo]
    OBJ[Object storage]
  end

  S --> WEB
  P --> WEB
  I --> WEB
  V --> WEB
  T --> WEB
  B --> WEB
  S --> TG
  P --> TG
  B --> TG
  WEB --> API
  TG --> API
  MOB --> API
  API --> CORE
  CORE --> PAY
  CORE --> SMS
  CORE --> EDO
  CORE --> OBJ

  classDef slate fill:#1E293B,stroke:#B48A3E,color:#F8FAFC
  classDef gold fill:#B48A3E,stroke:#1E293B,color:#0F172A
  classDef soft fill:#F8FAFC,stroke:#1E293B,color:#1E293B
  class API,CORE slate
  class WEB,TG,MOB gold
  class S,P,I,V,T,B,PAY,SMS,EDO,OBJ soft
```

---

## 2. Logical architecture

Layered view of the product — from experience to infrastructure.

```mermaid
flowchart TB
  subgraph Experience["Experience layer"]
    direction LR
    W[Web App]
    M[Telegram Mini App]
    A[Mobile App]
  end

  subgraph Edge["Edge & contract"]
    G["API Gateway · Auth · i18n · Request tracing"]
  end

  subgraph Domains["Domain layer"]
    direction LR
    L[Learning]
    MK[Marketplace]
    SV[Services]
    BL[Billing]
    CR[Credentials]
    CM[Communications]
  end

  subgraph PlatformCore["Platform core"]
    ID[Identity & roles]
    EV[Domain events]
    BR[Branches & resources]
  end

  subgraph DataPlane["Data & workers"]
    direction LR
    DB[(PostgreSQL + geospatial)]
    RD[(Redis)]
    SR[Search]
    FS[Files / media]
    JB[Background jobs]
  end

  W --> G
  M --> G
  A --> G
  G --> Domains
  Domains --> PlatformCore
  PlatformCore --> DataPlane
  Domains --> DataPlane

  classDef slate fill:#1E293B,stroke:#B48A3E,color:#F8FAFC
  classDef gold fill:#B48A3E,stroke:#1E293B,color:#0F172A
  classDef soft fill:#F1F5F9,stroke:#334155,color:#0F172A
  class G,PlatformCore slate
  class L,MK,SV,BL,CR,CM gold
  class W,M,A,DB,RD,SR,FS,JB soft
```

---

## 3. Domain map

Each domain owns a clear business responsibility.

```mermaid
mindmap
  root((DroneAcademy))
    Learning
      Online courses
      Offline polygon CRM
      Attendance & practice
    Marketplace
      Multi-vendor catalog
      Branch inventory
      Smart drone kits
    Services
      Repair tracking
      Equipment rental
      B2B aerial missions
    Billing
      Wallets & ledger
      Local payment rails
      B2B invoicing
    Credentials
      QR certificates
      Flight logbook
      Talent pool
    Communications
      Telegram
      SMS / email
      Multilingual notices
```

---

## 4. Value flows

### 4.1 Student journey

```mermaid
sequenceDiagram
  actor Student
  participant Web as Web / Mini App
  participant API as Platform API
  participant Learn as Learning
  participant Pay as Billing
  participant Cred as Credentials

  Student->>Web: Register with phone
  Web->>API: Create account + language
  Student->>Web: Enroll in course / cohort
  Web->>Pay: Checkout
  Pay-->>Learn: Payment confirmed
  Learn-->>Student: Unlock lessons / polygon schedule
  Student->>Learn: Complete modules & practice
  Learn->>Cred: Issue certificate
  Cred-->>Student: QR-verifiable credential
```

### 4.2 Payment → fulfillment

```mermaid
flowchart LR
  A[Checkout] --> B[Payment provider]
  B --> C{Success?}
  C -->|Yes| D[Ledger entry]
  D --> E[Domain fulfillment]
  E --> F[Learning access]
  E --> G[Order / stock]
  E --> H[Repair / rental / mission]
  E --> I[Notify user]
  C -->|No| J[Retry / cancel]

  classDef slate fill:#1E293B,stroke:#B48A3E,color:#F8FAFC
  classDef gold fill:#B48A3E,stroke:#1E293B,color:#0F172A
  class D,E slate
  class A,B,F,G,H,I gold
```

---

## 5. Channel strategy

| Channel | Role | Status |
| :--- | :--- | :--- |
| **React Web** | Full product experience | Primary |
| **Telegram Mini App** | Schedule, QR check-in, orders, repair status | Roadmap |
| **Mobile** | Native convenience on the same API | Planned |

All channels consume the same versioned contract: **`/api/v1`**.

```mermaid
flowchart LR
  WEB[React Web] --> API["/api/v1"]
  TG[Telegram Mini App] --> API
  MOB[Mobile] --> API
  API --> P[Platform domains]

  classDef slate fill:#1E293B,stroke:#B48A3E,color:#F8FAFC
  classDef gold fill:#B48A3E,stroke:#1E293B,color:#0F172A
  class API,P slate
  class WEB,TG,MOB gold
```

---

## 6. Trust, quality & scale

```mermaid
flowchart TB
  subgraph Trust["Trust"]
    T1[Phone-verified identity]
    T2[Auditable payments]
    T3[QR-verifiable certificates]
    T4[Traceable repair / rental status]
  end

  subgraph Quality["Quality"]
    Q1[Automated checks & CI]
    Q2[Code standards & tests]
    Q3[Release discipline]
  end

  subgraph Scale["Scale path"]
    S1[Caching & indexing]
    S2[Background processing]
    S3[Read capacity & monitoring]
    S4[Load testing before GA]
  end

  Trust --> Quality --> Scale
```

---

## 7. Technology posture

Public stack orientation (implementation details live in product repositories):

| Layer | Choice |
| :--- | :--- |
| Backend | Python · Django · typed API layer |
| Data | PostgreSQL · Redis · search engine |
| Async | Background workers · domain events |
| Media / files | Object storage · protected streaming pipeline |
| Web | React · TypeScript · Vite |
| Messaging | Telegram bot / Mini App |
| Delivery | Docker · CI on GitHub Actions |

---

## Links

| Document | Description |
| :--- | :--- |
| [`ROADMAP.md`](./ROADMAP.md) | Phased product delivery plan |
| [`profile/README.md`](./profile/README.md) | Organization profile |
| [droneacademy.uz](https://droneacademy.uz) | Product website |

---

<div align="center">
  <sub><b>DroneAcademy</b> — Learn · Build · Fly · Serve</sub>
</div>
