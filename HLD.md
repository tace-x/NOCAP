# 🏗️ High-Level Design (HLD)
## NO CAP — Rumour Verification Platform
**Version:** 1.0 | **Date:** 2026-11-30 | **Repo:** [tace-x/NOCAP](https://github.com/tace-x/NOCAP)

---

## 1. System Overview

NO CAP is a **client-heavy SPA** deployed on Vercel/Netlify with a thin **serverless backend** that proxies AI calls. All claim data, reviews, and community interactions are stored in browser `localStorage` for the MVP. The AI backbone is NVIDIA NIM (Gemma 4 31B).

```mermaid
flowchart TD
    U["👤 User / Reviewer"] -->|HTTPS| FE["React SPA\n(Vite + TypeScript)"]
    FE -->|POST /api/ai/check| BFF["Serverless API\n(Vercel Functions)"]
    BFF -->|HTTPS + Bearer Token| NIM["NVIDIA NIM API\ngoogle/gemma-4-31b-it"]
    NIM --> BFF
    BFF -->|Structured Result| FE
    FE -->|Read/Write| LS["localStorage\n(Claims, Reviews, Votes, Ledger)"]
    FE -->|Static Assets| CDN["CDN / Vercel Edge"]
```

---

## 2. Architecture Layers

### 2.1 Frontend (Client)

| Layer | Technology | Responsibility |
|-------|-----------|---------------|
| **Routing** | React Router v7 | SPA route management |
| **UI Components** | React 19 + Tailwind CSS v4 + Lucide Icons | Rendering, theming |
| **State / Context** | React Context (`SocialProvider`) | Global session, social state |
| **Services** | TypeScript service modules | Business logic, storage, AI calls |
| **Utilities** | Pure TS functions | Risk engine, fingerprint, ranking |

### 2.2 Backend-for-Frontend (BFF)

Thin serverless layer — Vercel Serverless Functions (Node.js runtime):

| Endpoint | Purpose |
|----------|---------|
| `POST /api/ai/check` | AI rumour assessment via NVIDIA Gemma 4 |
| `POST /api/ai/enhance` | Claim text enhancement/cleanup |
| `POST /api/ai/similarity` | Semantic similarity scoring |
| `POST /api/ai/synthesize` | AI-generated claim synthesis |

> [!IMPORTANT]
> The BFF exists **only** to keep the `NVIDIA_API_KEY` secret on the server. No business logic or data storage lives here.

### 2.3 AI Layer

- **Provider:** NVIDIA NIM API
- **Model:** `google/gemma-4-31b-it`
- **Endpoint:** `https://integrate.api.nvidia.com/v1/chat/completions`
- **Timeout:** 45 seconds per request
- **Streaming:** Optional SSE (`text/event-stream`) for progress updates

### 2.4 Storage Layer (MVP)

All persistence is `localStorage`-based:

| Store | Key Prefix | Contents |
|-------|-----------|---------|
| Claims | `truthlens_claims_*` | Claim objects |
| Reviews | `truthlens_reviews_*` | Review ledger entries |
| AI Cache | `truthlens_ai_cache_*` | 15-min cached AI results |
| Community | `truthlens_social_*` | Votes, comments |
| Courtroom | `truthlens_courtroom_*` | Hearing sessions |
| Incidents | `truthlens_incidents_*` | Incident reports |
| Session | `truthlens_session_*` | User session, fingerprint |

---

## 3. High-Level Data Flow

### 3.1 Rumour Check Flow

```mermaid
flowchart TD
    A["User enters claim text"] --> B["Risk Engine\nSensational / Shouting / Unsourced"]
    B --> C{"Risk Level?"}
    C -->|Any| D["Fingerprint Check\n against existing claims"]
    D --> E{"Strong Match\n≥ threshold?"}
    E -->|Yes| F["Fingerprint Reuse\n Return existing verdict instantly"]
    E -->|No| G["Send to AI\nPOST /api/ai/check"]
    G --> H["NVIDIA Gemma 4 31B\nStructured Assessment"]
    H --> I["Parse & Validate\nAI Response"]
    I --> J["Show Result Card\nREAL / FAKE / INCONCLUSIVE"]
    J --> K["Store RumourCheck\n in localStorage"]
```

### 3.2 Verification Pipeline Flow

```mermaid
flowchart TD
    S["Claim Submitted"] --> R["Risk Analysis"]
    R --> FP["Fingerprint Check"]
    FP --> Route{"Resolution\nPath"}
    Route -->|FINGERPRINT_REUSE| VD["Instant Verdict\nfrom matched claim"]
    Route -->|FAST_SINGLE_REVIEW| Rev1["Assign to 1 Reviewer\nAny Perspective"]
    Route -->|BRIDGING_VERIFICATION| RevA["Assign Perspective A\nReviewer"]
    RevA --> RevB["Assign Perspective B\nReviewer"]
    Rev1 --> L["Append to Ledger"]
    RevB --> Consensus{"A & B\nAgree?"}
    Consensus -->|Yes| Official["Official Verdict\nVerified True / False / Misleading"]
    Consensus -->|No| Unverified["Stays Unverified\nConflict Noted in Ledger"]
    Official --> L
    Unverified --> L
    VD --> L
```

### 3.3 AI Courtroom Flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as React SPA
    participant AI as /api/ai/synthesize
    participant NIM as NVIDIA Gemma 4

    U->>FE: Open /courtroom/:claimId
    FE->>AI: POST with claim + evidence + votes + ledger
    AI->>NIM: Build prosecutor + defender + judge prompt
    NIM-->>AI: Structured JSON (arguments, ruling, leaning)
    AI-->>FE: CourtSession object
    FE->>U: Display Prosecutor / Defender / Judge panels
    U->>FE: Submit evidence (optional)
    FE->>FE: Persist as CourtEvidence (needs-human-review)
    Note over FE,U: Courtroom leaning ≠ Official verdict
```

---

## 4. Component Architecture

```mermaid
flowchart LR
    App["App.tsx\n(Router + SocialProvider)"]
    App --> Pages
    App --> Shell["AppShell\n(Nav + Layout)"]

    Pages --> CheckerHome["CheckerHomePage\n(Main rumour input)"]
    Pages --> Feed["FeedPage\n(Claim stream)"]
    Pages --> ClaimDetail["ClaimDetailPage\n(Full claim view)"]
    Pages --> Courtroom["CourtroomPage\n(AI hearing)"]
    Pages --> Review["ReviewPage\n(Human review queue)"]
    Pages --> Dashboard["DashboardPage\n(Stats + Analytics)"]
    Pages --> Moderation["ModerationPage"]
    Pages --> IncidentReport["IncidentReportPage"]

    CheckerHome --> Checker["checker/ components\n(PostComposer, ResultCard, etc.)"]
    ClaimDetail --> Social["Social components\n(Votes, Comments, Poll)"]
    Courtroom --> Court["courtroom/ components"]

    CheckerHome --> Services
    Services --> checkerSvc["checkerService"]
    Services --> riskSvc["riskService"]
    Services --> claimSvc["claimService"]
    Services --> fpSvc["fingerprintService"]
    Services --> commSvc["communityService"]
    Services --> courtroomSvc["courtroomService"]
    Services --> modSvc["moderationService"]
    Services --> incidentSvc["reportingService"]
```

---

## 5. Deployment Architecture

```mermaid
flowchart LR
    Dev["Developer\ngit push"] --> GH["GitHub\ntace-x/NOCAP"]
    GH --> CI["Vercel CI/CD\nauto-deploy on push"]
    CI --> Build["Vite Build\nReact SPA bundle"]
    CI --> Fns["Serverless Functions\napi/*.ts compiled"]
    Build --> Edge["Vercel Edge CDN\nStatic assets globally cached"]
    Fns --> VFn["Vercel Function Runtime\nNode.js + env NVIDIA_API_KEY"]
    VFn --> NIM["NVIDIA NIM API\n(external)"]
    Edge --> Browser["User Browser"]
    VFn --> Browser
```

---

## 6. Security Considerations

| Concern | Mitigation |
|---------|-----------|
| AI API key exposure | Key only in Vercel server env; never in `VITE_*` prefix |
| Fake reviewer escalation | Reviewer roles manually assigned; not self-service |
| Spam submissions | Fingerprint dedup reduces duplicate load; moderation queue |
| Data integrity | Append-only ledger; no mutation of past review records |
| Courtroom verdict confusion | Courtroom leaning explicitly marked non-binding in UI |

---

## 7. Scalability Notes (MVP → v2)

| Concern | MVP | v2 Path |
|---------|-----|---------|
| Data storage | `localStorage` | Supabase / Firebase / PostgreSQL |
| Auth | Fingerprint-based session | OAuth / JWT auth |
| Reviewer assignment | Manual | Queue-based auto-assignment |
| AI caching | Local 15-min cache | Redis / CDN cache |
| Multi-device sync | None | Server-synced state |
