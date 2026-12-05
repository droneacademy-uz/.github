# DroneAcademy — Product Roadmap

<div align="center">
  <img src="./profile/logo/wordmark-1200.png" width="420" alt="DroneAcademy.uz" />
  <br />
  <sub>Public delivery plan · Hybrid EdTech · Marketplace · Service Hub · FinTech</sub>
</div>

---

## North star

Build Uzbekistan’s **national drone operating system** — from first lesson to commercial mission — on one multilingual platform (`uz` · `en` · `ru`).

| Pillar | Outcome |
| :--- | :--- |
| **Learn** | Online + offline training that produces real skills |
| **Build** | Parts, kits, and smart compatibility commerce |
| **Fly** | Certified pilots with verified hours and reputation |
| **Serve** | Repair, rental, and B2B aerial missions with clear status |

---

## Roadmap at a glance

```mermaid
timeline
  title DroneAcademy delivery timeline
  section Foundation
    Phase 0 : Identity & platform shell
             : Multilingual product base
             : Delivery pipeline
  section Learning
    Phase 1 : Online LMS
             : Offline polygon CRM
             : QR attendance
  section Trust & Money
    Phase 2 : Unified payments
             : Certificates
             : Talent pool
  section Commerce
    Phase 3 : Multi-vendor marketplace
             : Smart drone kits
  section Services
    Phase 4 : Repair hub
             : Rental engine
             : B2B missions
  section Scale
    Phase 5 : Telegram Mini App
             : Automation & hardening
             : Production GA
```

---

## Phase flow

```mermaid
flowchart LR
  P0[0 Foundation] --> P1[1 Hybrid Learning]
  P1 --> P2[2 Payments & Credentials]
  P2 --> P3[3 Marketplace]
  P3 --> P4[4 Service Hub]
  P4 --> P5[5 Omnichannel & Scale]

  classDef slate fill:#1E293B,stroke:#B48A3E,color:#F8FAFC
  classDef gold fill:#B48A3E,stroke:#1E293B,color:#0F172A
  class P0,P2,P4 slate
  class P1,P3,P5 gold
```

---

## Phases in detail

### Phase 0 — Foundation

**Goal:** A trustworthy product shell that every later domain can extend.

| Deliverable | Why it matters |
| :--- | :--- |
| Secure phone-based accounts | Local market default for Uzbekistan |
| Multilingual UI & messages | `uz` / `en` / `ru` from day one |
| Branch / classroom skeleton | Offline operations need real locations |
| CI + containerized stack | Reliable delivery for a growing team |

```mermaid
flowchart TB
  A[Phone auth] --> B[User profile & language]
  B --> C[Roles & branches]
  C --> D[Web login / register]
  D --> E[Ready for Learning]
```

---

### Phase 1 — Hybrid Learning

**Goal:** One student journey across online study and offline polygon practice.

| Online | Offline |
| :--- | :--- |
| Courses, modules, lessons | Cohorts & schedules |
| Protected video learning | Conflict-free resource booking |
| Quizzes & simulator tasks | QR attendance + training drone checkout |

```mermaid
flowchart LR
  subgraph Online
    C[Course] --> M[Module] --> L[Lesson]
  end
  subgraph Offline
    H[Cohort] --> S[Schedule] --> Q[QR check-in]
  end
  L --> H
  Q --> P[Practice completed]
  L --> P
```

---

### Phase 2 — Payments & Credentials

**Goal:** Money and proof of skill become platform primitives.

```mermaid
flowchart TB
  PAY[Local payment rails] --> LED[Unified ledger & wallets]
  LED --> ACC[Course / service access]
  LEARN[Learning completion] --> CERT[QR certificate]
  CERT --> POOL[B2B talent pool]
  LOG[Flight logbook] --> POOL
```

| Capability | Outcome |
| :--- | :--- |
| Payme / Click / Uzum | Familiar checkout for local users |
| Wallets & ledger | One financial source of truth |
| QR certificates | Verifiable graduation proof |
| Talent pool | Businesses find trusted pilots |

---

### Phase 3 — Marketplace

**Goal:** Students and professionals buy parts and kits with confidence.

```mermaid
flowchart LR
  V[Vendors] --> CAT[Catalog & variants]
  CAT --> WH[Branch warehouses]
  WH --> CART[Cart & checkout]
  COMP[Smart Compatibility Engine] --> CART
  CART --> BILL[Billing]
  BILL --> SHIP[Fulfillment]
```

**Highlight:** Smart Compatibility Engine helps users assemble a valid drone kit (frame, motors, ESC, props, battery) before purchase.

---

### Phase 4 — Service Hub

**Goal:** Move from academy + shop to a full service ecosystem.

```mermaid
flowchart TB
  subgraph Repair
    R1[Receive drone] --> R2[Diagnostics]
    R2 --> R3[Price agreement]
    R3 --> R4[Parts + repair]
    R4 --> R5[Test flight]
    R5 --> R6[Ready]
  end

  subgraph Rental
    N1[Book calendar] --> N2[Deposit hold]
    N2 --> N3[Handover act]
    N3 --> N4[Return act]
  end

  subgraph Missions
    M1[B2B request] --> M2[Match certified pilot]
    M2 --> M3[Execute mission]
    M3 --> M4[Settlement]
  end
```

---

### Phase 5 — Omnichannel & Scale

**Goal:** Meet users where they are — and harden for production load.

| Workstream | Result |
| :--- | :--- |
| Telegram Mini App | Schedule, QR, orders, repair status in-chat |
| Notifications | Event-driven SMS / Telegram / email in 3 languages |
| Hardening | Monitoring, backups, capacity tests, GA readiness |

```mermaid
flowchart LR
  EV[Domain events] --> TG[Telegram]
  EV --> SMS[SMS]
  EV --> EM[Email]
  WEB[Web] --> API[Same API]
  MINI[Mini App] --> API
  API --> SCALE[Cache · jobs · observability]
```

---

## Capability matrix

What becomes available as phases land.

```mermaid
flowchart TB
  subgraph NowPath["Value unlock order"]
    direction TB
    A[Accounts & i18n] --> B[Learning]
    B --> C[Payments & certificates]
    C --> D[Marketplace]
    D --> E[Repair / rental / missions]
    E --> F[Telegram + scale]
  end
```

| Capability | 0 | 1 | 2 | 3 | 4 | 5 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Auth & multilingual shell | ● | ● | ● | ● | ● | ● |
| Online + offline learning | | ● | ● | ● | ● | ● |
| Payments & certificates | | | ● | ● | ● | ● |
| Marketplace & kits | | | | ● | ● | ● |
| Service hub | | | | | ● | ● |
| Mini App & hardening | | | | | | ● |

---

## Delivery principles

1. **Ship value in slices** — each phase must be usable, not only “technically ready”.
2. **One API contract** — avoid channel-specific business logic.
3. **Trust before growth** — payments, certificates, and status flows stay auditable.
4. **Language parity** — `uz` / `en` / `ru` stay first-class.
5. **Public honesty** — this roadmap is directional; dates move with validated scope.

---

## Links

| Document | Description |
| :--- | :--- |
| [`ARCHITECTURE.md`](./ARCHITECTURE.md) | System & domain architecture |
| [`profile/README.md`](./profile/README.md) | Organization profile |
| [droneacademy.uz](https://droneacademy.uz) | Product website |

---

<div align="center">
  <sub><b>DroneAcademy</b> — Learn · Build · Fly · Serve</sub>
</div>
