# 🛡️ CyberEthic LeakCheck: Project Report

---

## 1. Problem Understanding

### The Crisis of Data Breaches

In today's hyper-connected world, **data breaches have become a global epidemic**. Within the last 12-18 months, we have seen a massive surge in both the frequency and the scale of data exposure. It is no longer a question of *if* your data will be leaked, but *when*.

#### 📊 2024 — 2025 Global Breach Statistics

| Company / Entity | Date | Records Exposed | Type of Data |
|------------------|------|-----------------|--------------|
| **MOAB (Mother of All Breaches)** | 2024 | **26 Billion** | Aggregated data (Google, LinkedIn, X, etc) |
| **National Public Data** | Aug 2024 | **2.9 Billion** | SSNs, Addresses, Full Identity |
| **Microsoft (Cloud/Service)** | 2024/25 | **38TB / ~Millions** | Source code, internal logins, cloud data |
| **Meta (Facebook/Instagram)** | Recent | **533 Million+** | Phone numbers, DOB, Location data |
| **Ticketmaster** | May 2024 | **560 Million** | Credit Cards, Names, Emails |
| **Change Healthcare** | Feb 2024 | **145 Million** | Private Medical & Health Records |
| **AT&T** | Mar 2024 | **73 Million** | Passcodes, SSNs, Call Logs |
| **Google / Aggregate Leaks** | 2025 | **16 Billion** | Credential stuffing dumps (linked accounts) |
| **Dell** | May 2024 | **49 Million** | Payment Details, Customer Info |

**Big Tech Vulnerability:**
Even giants like **Microsoft** and **Google** are not immune. Recent "Credential Stuffing" attacks leverage old leaks to compromise modern accounts. The MOAB (Mother of All Breaches) proved that trillions of data points from **LinkedIn, Twitter (X), and Adobe** are already in the hands of bad actors.

**The Growing Scale:**
- **Total Exposed Records**: Over **35 Billion+ credentials** have been aggregated in recent large-scale "Super-Breaches" (MOAB and RockYou2024).
- **Global Impact**: An estimated **1.3 billion individuals** were affected by just the National Public Data breach alone.
- **Economic Loss**: The average cost of a data breach is now **$4.88 Million**, with cloud-related exposures costing even more.

**The core problems:**

- **Users are unaware**: Most individuals have no idea that their critical identifiers (Email, Phone, Aadhaar, PAN) are already circulating on dark web marketplaces.
- **Support Gap**: Most global tools ignore Indian-specific IDs. CyberEthic fills this gap by supporting Aadhaar and PAN tracking.
- **The "Invisible" Threat**: 68% of breaches involve human error or credential stuffing—users often use the same password for years without knowing it was leaked in 2021.

### Scale of the Problem

| Metric | Value |
|--------|-------|
| Global records exposed | 2.7 Quadrillion+ |
| Known breach databases | 1,28,927+ |
| Average breaches per person | 5-7 databases |
| Indian records exposed | 500M+ (Aadhaar, telecom, fintech) |
| Cost of cybercrime (2024) | $10.5 Trillion/year |

```mermaid
pie title Global Breach Distribution by Category
    "Social Media" : 35
    "E-Commerce" : 20
    "Financial" : 15
    "Government" : 10
    "Healthcare" : 8
    "Education" : 7
    "Other" : 5
```

---

## 2. Proposed Solution

### CyberEthic LeakCheck

A **free, open-access breach intelligence platform** that allows anyone to check if their personal data has been compromised and take action to protect it.

### Key Features

1. **Universal Search**: Search by email, phone number, username, domain, Aadhaar, PAN, or any identifier
2. **Real-time Scanning**: Queries 1,28,927+ hosted breach databases in seconds
3. **One-Click Protection**: Users can "protect" their identity to block future searches on their data
4. **Breach Analytics**: Visual breakdown of exposure across databases, categories, and field types
5. **Indian ID Support**: Auto-detects Indian phone numbers (+91), supports Aadhaar/PAN/Voter ID lookups
6. **Terminal-Style UX**: Immersive hacker-aesthetic console showing real-time scan progress
7. **Admin Dashboard**: Full admin panel for monitoring searches, protections, and tracking usage

```mermaid
graph TD
    A[User enters query] --> B{Query Type Detection}
    B -->|Email| C[Search hosted breach databases]
    B -->|Phone| D[Auto-add +91 if Indian]
    B -->|Domain/Username| C
    D --> C
    C --> E{Protected?}
    E -->|Yes| F[Show Protected Message]
    E -->|No| G[Query 1,28,927+ Hosted Databases]
    G --> H{Results Found?}
    H -->|Yes| I[Display Breach Data]
    H -->|No| J[Show All Clear]
    I --> K[Show Analytics Charts]
    I --> L[Offer Protection]
    L --> M[Block Future Searches]
```

---

## 3. Target Users & Impact

### Primary Users

| User Segment | Use Case | Impact |
|---|---|---|
| **General Public** | Check if their email/phone is breached | Awareness & password changes |
| **Students** | Learn about digital privacy | Education & prevention |
| **IT Professionals** | Audit organizational exposure | Corporate security |
| **Journalists** | Investigate data leaks | Public interest reporting |
| **Cybersecurity Researchers** | Study breach patterns | Research & analysis |
| **Small Businesses** | Check employee/domain exposure | Risk mitigation |

### Impact Metrics

```mermaid
graph LR
    A[CyberEthic LeakCheck] --> B[Awareness]
    A --> C[Protection]
    A --> D[Education]
    B --> B1[Users discover breaches]
    B --> B2[Trigger password resets]
    C --> C1[One-click data protection]
    C --> C2[Block malicious lookups]
    D --> D1[Breach analytics visualization]
    D --> D2[Understand data exposure]
```

### Social Impact

- **Digital Literacy**: Educates users about the reality of data breaches in simple, visual terms
- **Democratized Access**: Free tool with no paywall or signup required
- **Indian Context**: First tool to natively support Indian identifiers (Aadhaar, PAN, +91 phones)
- **Proactive Defense**: Protection feature empowers users to take control of their digital identity

---

## 4. Technical Approach

### Architecture Overview

```mermaid
graph TB
    subgraph Frontend [Frontend - React + Vite]
        UI[Cyberpunk UI]
        Charts[Recharts Analytics]
        Terminal[Terminal Loader]
        Motion[Framer Motion Animations]
    end

    subgraph Backend [Backend - Lovable Cloud]
        EF1[leak-check Edge Function]
        EF2[admin-panel Edge Function]
        EF3[protect-query Edge Function]
    end

    subgraph BreachInfra [Breach Database Infrastructure]
        BDB[(1,28,927+ Hosted Databases)]
        MySQL[(MySQL - Logs & Protection)]
    end

    UI --> EF1
    UI --> EF2
    UI --> EF3
    EF1 --> BDB
    EF1 --> MySQL
    EF2 --> MySQL
    EF3 --> MySQL
```

### How Breach Database Querying Works

```mermaid
graph LR
    subgraph DatabaseCluster [Hosted Breach Database Cluster]
        DB1[(Social Media DBs)]
        DB2[(E-Commerce DBs)]
        DB3[(Financial DBs)]
        DB4[(Government DBs)]
        DB5[(Healthcare DBs)]
        DB6[(Education DBs)]
    end

    Q[User Query] --> API[Breach Search Engine]
    API --> DB1
    API --> DB2
    API --> DB3
    API --> DB4
    API --> DB5
    API --> DB6
    DB1 --> R[Aggregated Results]
    DB2 --> R
    DB3 --> R
    DB4 --> R
    DB5 --> R
    DB6 --> R
    R --> U[Return to User]
```

### Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React 18 + TypeScript | Component-based UI |
| **Styling** | Tailwind CSS + Custom Design System | Cyberpunk aesthetic with semantic tokens |
| **Animations** | Framer Motion | Smooth transitions & terminal effects |
| **Charts** | Recharts | Breach analytics visualization |
| **Backend** | Edge Functions (Deno) | Serverless API handlers |
| **App Database** | MySQL (External) | Search logs, protected queries, admin users |
| **Breach Data** | 1,28,927+ Hosted Databases | Aggregated breach records from worldwide sources |
| **Build Tool** | Vite | Fast HMR & optimized builds |
| **PDF Export** | jsPDF | Admin report generation |

### Data Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant EF as Edge Function
    participant DB as MySQL
    participant BDB as Hosted Breach DBs (1,28,927+)

    U->>F: Enter search query
    F->>EF: POST /leak-check {query}
    EF->>DB: Check rate limit (10/min/IP)
    EF->>DB: Check if query is protected
    alt Protected
        EF-->>F: {protected: true}
        F-->>U: Show "Protected" screen
    else Not Protected
        EF->>BDB: Search across 1,28,927+ databases
        BDB-->>EF: Matched breach records
        EF->>DB: Log search + results
        EF-->>F: {results, totalDatabases}
        F-->>U: Terminal animation → Results + Charts
    end
```

### Security Measures

- **Rate Limiting**: 10 searches per minute per IP address
- **Query Protection**: Users can permanently block searches on their identifiers
- **No Data Storage**: Search queries are logged for analytics but breach results are not permanently stored
- **CORS Headers**: Proper cross-origin resource sharing configuration
- **Admin Authentication**: Password-protected admin panel
- **Input Sanitization**: Query validation and type detection before API calls

---

## 5. Feasibility & Innovation

### Feasibility Assessment

```mermaid
graph TD
    subgraph Feasibility
        A[Technical ✅] --> A1[All tech stack is production-ready]
        A --> A2[1,28,927+ databases handle heavy lifting]
        B[Financial ✅] --> B1[Cost: ~₹0.38 per search]
        B --> B2[Serverless = pay per use]
        C[Scalability ✅] --> C1[Edge functions auto-scale]
        C --> C2[No server management needed]
        D[Legal ✅] --> D1[Public breach data only]
        D --> D2[Protection feature adds ethical layer]
    end
```

| Factor | Status | Details |
|--------|--------|---------|
| **Technical Feasibility** | ✅ High | Built with React, Edge Functions, and MySQL |
| **Database Coverage** | ✅ High | 1,28,927+ hosted breach databases worldwide |
| **Cost Efficiency** | ✅ High | Low-cost serverless execution (~₹0.38/search) |
| **Scalability** | ✅ High | Serverless edge functions with no infrastructure to manage |
| **Time to Market** | ✅ Done | Fully functional and deployed |
| **User Adoption** | ✅ High | Free, no signup required, instant results |

### Innovation Highlights

1. **Terminal-Style Loading**: Unique hacker-console animation showing real database names as they're scanned for an immersive experience.
2. **One-Click Protection**: No other free tool offers the ability to block future searches on your specific data.
3. **Indian-First Design**: Native support for +91 phone numbers, Aadhaar, PAN, and other Indian identifiers.
4. **Real-Time Analytics**: Advanced breach visualization with area charts and radar analysis.
5. **Ethical Approach**: The "CyberEthic" philosophy: making breach awareness accessible while giving users the power to protect themselves.
6. **Massive Database Coverage**: Queries 1,28,927+ hosted breach databases across all major sectors.

### Competitive Advantage

| Feature | CyberEthic LeakCheck | HaveIBeenPwned | DeHashed | IntelX |
|---------|---------------------|----------------|----------|--------|
| Free Access | ✅ | ✅ | ❌ | ❌ |
| Indian ID Support | ✅ | ❌ | ❌ | ❌ |
| Protection Feature | ✅ | ❌ | ❌ | ❌ |
| Visual Analytics | ✅ | ❌ | Partial | Partial |
| No Signup Required | ✅ | ✅ | ❌ | ❌ |
| Database Count | 1,28,927+ | ~700 | ~30,000 | ~50,000 |

---

## 6. Future Roadmap

```mermaid
gantt
    title CyberEthic LeakCheck Roadmap
    dateFormat  YYYY-MM
    section Phase 1 (Done)
    Core Search Engine        :done, 2025-01, 2025-02
    Protection System         :done, 2025-01, 2025-02
    Admin Dashboard           :done, 2025-01, 2025-02
    Analytics & Charts        :done, 2025-02, 2025-02

    section Phase 2 (Next)
    Email Breach Alerts       :2025-03, 2025-04
    PDF Report Export         :2025-03, 2025-03
    Mobile Responsive v2      :2025-03, 2025-04

    section Phase 3 (Future)
    API for Developers        :2025-05, 2025-07
    Dark Web Monitoring       :2025-06, 2025-08
    Multi-language Support    :2025-07, 2025-08
```

---

> **CyberEthic LeakCheck**: Empowering digital citizens with breach awareness and data protection.
>
> Powered by 1,28,927+ Hosted Breach Databases · Built by CyberEthic Team

---
