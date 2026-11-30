# 🔩 Low-Level Design (LLD)
## NO CAP — Rumour Verification Platform
**Version:** 1.0 | **Date:** 2026-11-30 | **Repo:** [tace-x/NOCAP](https://github.com/tace-x/NOCAP)

---

## 1. Data Models

### 1.1 Core Entities

```mermaid
erDiagram
    Claim {
        string id PK
        string text
        string sourceUrl
        Platform platform
        Category category
        RiskFlag[] flags
        RiskLevel riskLevel
        number riskScore
        Verdict verdict
        ResolutionPath resolutionPath
        string submittedAt
        string submittedBy
    }
    RumourCheck {
        string id PK
        string claimId FK
        string text
        AiAssessment result
        string checkedAt
        string userId
    }
    ReviewEntry {
        string id PK
        string claimId FK
        string reviewerId
        Perspective perspective
        ReviewVerdict verdict
        string note
        string createdAt
        LedgerKind kind
    }
    CourtroomSession {
        string id PK
        string claimId FK
        number hearingNumber
        CourtArgument prosecutor
        CourtArgument defender
        JudgeRuling judge
        string[] evidenceIds
        string createdAt
        boolean demo
    }
    CourtEvidence {
        string id PK
        string claimId FK
        CourtEvidenceType type
        string title
        string reference
        string explanation
        CourtEvidenceStatus status
        string authorId
        string createdAt
    }
    CommunityVote {
        string id PK
        string claimId FK
        string userId
        VoteType vote
        string createdAt
    }
    Comment {
        string id PK
        string claimId FK
        string authorId
        CommentKind kind
        string text
        string createdAt
    }
    IncidentReport {
        string id PK
        string claimId FK
        IncidentStatus status
        IncidentSnapshot snapshot
        string createdAt
        string createdBy
        string authorizedBy
    }
    CommunityReport {
        string id PK
        string claimId FK
        string commentId FK
        string reporterId
        CommunityReportReason reason
        ModerationStatus status
        string createdAt
    }

    Claim ||--o{ ReviewEntry : "has"
    Claim ||--o{ CourtroomSession : "has"
    Claim ||--o{ CourtEvidence : "has"
    Claim ||--o{ CommunityVote : "has"
    Claim ||--o{ Comment : "has"
    Claim ||--o{ IncidentReport : "has"
    Claim ||--o{ CommunityReport : "has"
    Claim ||--o{ RumourCheck : "has"
```

### 1.2 Type Enumerations

| Type | Values |
|------|--------|
| `Platform` | `WhatsApp`, `X`, `Instagram`, `Reddit`, `Other` |
| `Category` | `Politics`, `Health`, `Finance`, `Technology`, `Campus`, `Entertainment`, `Other` |
| `RiskLevel` | `Low`, `Medium`, `High` |
| `RiskFlag` | `Sensational`, `Shouting`, `Unsourced` |
| `Verdict` | `Unverified`, `Verified True`, `Verified False`, `Misleading` |
| `AiLabel` | `REAL`, `FAKE`, `INCONCLUSIVE` |
| `ResolutionPath` | `FINGERPRINT_REUSE`, `FAST_SINGLE_REVIEW`, `BRIDGING_VERIFICATION` |
| `ConsensusState` | `none`, `awaiting`, `reached`, `conflict`, `reused`, `single` |
| `CourtroomLeaning` | `LEANING TRUE`, `LEANING FALSE`, `POTENTIALLY MISLEADING`, `INSUFFICIENT EVIDENCE` |
| `LedgerKind` | `submitted`, `risk_analysis`, `fingerprint_check`, `routed`, `fingerprint_reuse`, `reviewer_decision`, `consensus_reached`, `consensus_not_reached`, `resolved`, `reopened`, `additional_review` |
| `IncidentStatus` | `DRAFT`, `AUTHORIZED`, `READY FOR SUBMISSION` |
| `ModerationStatus` | `OPEN`, `REVIEWING`, `RESOLVED`, `DISMISSED` |
| `AccountType` | `member`, `reviewer`, `demo` |
| `Perspective` | `A`, `B` |

---

## 2. Service Layer Design

### 2.1 `riskService` / `riskEngine.ts`

**Purpose:** Deterministic linguistic triage of a claim before AI or human review.

```
analyzeClaimText(text, sourceUrl) → RiskAnalysis
  │
  ├─ detectSensational(text)
  │    └─ Iterates SENSATIONAL_TRIGGERS regex list
  │    └─ Merges overlapping spans
  │    └─ Returns: { detected, matches[], spans[] }
  │
  ├─ detectShouting(text)
  │    └─ Counts uppercase letters / total letters
  │    └─ detected = uppercasePercentage > 50
  │
  ├─ detectUnsourced(sourceUrl)
  │    └─ Validates http:// or https:// URL
  │    └─ detected = no valid URL
  │
  ├─ calculateRiskScore(flags)
  │    └─ Weighted sum: Sensational + Shouting + Unsourced
  │    └─ Clamped to [0, 100]
  │
  └─ calculateRiskLevel(flags)
       └─ 0 flags → Low
       └─ 1 flag  → Medium
       └─ 2–3 flags → High
```

### 2.2 `fingerprintService`

**Purpose:** Semantic deduplication of claims.

```
generateFingerprint(text) → string
  └─ Strips question wrappers, normalises whitespace
  └─ Produces deterministic hash

findMatch(fingerprint, claims[]) → ClaimMatch | null
  └─ Computes similarity score against stored fingerprints
  └─ Returns: { claimId, similarity, label: 'potential'|'strong' }
  └─ 'strong' match → triggers FINGERPRINT_REUSE path
```

### 2.3 `checkerService`

**Purpose:** Orchestrates the full AI check pipeline.

```
checkClaim(text, options, onProgress) → RumourCheck
  │
  ├─ 1. Normalise + enhance text (enhanceText util)
  ├─ 2. Check AI cache (localStorage, 15-min TTL)
  │       └─ Cache key: hash(normalise(text)) + userId
  │       └─ Cache HIT → return cached RumourCheck
  ├─ 3. Run riskService.analyzeClaimText()
  ├─ 4. Run fingerprintService.findMatch()
  │       └─ Strong match → build result from matched claim
  ├─ 5. POST /api/ai/check
  │       Payload: { claim, sourceUrl, platform, category, riskAnalysis, matchedClaim }
  │       └─ Streams SSE progress events (stage: understanding → signals → evidence → reasoning → assessment)
  ├─ 6. Receive StructuredVerificationResult
  ├─ 7. Write to AI cache
  ├─ 8. Persist RumourCheck to checkStorage
  └─ 9. Return RumourCheck
```

**Error types:**

| Code | Meaning |
|------|---------|
| `NOT_CONFIGURED` | `NVIDIA_API_KEY` missing server-side |
| `AUTH_ERROR` | 401/403 from NVIDIA NIM |
| `PARSE_ERROR` | AI response could not be parsed |
| `UNAVAILABLE` | Timeout, rate limit, or 5xx |

### 2.4 `claimService`

**Purpose:** CRUD for Claim objects in localStorage.

```
createClaim(draft) → Claim
getClaim(id) → Claim | null
updateClaim(id, updates) → Claim
listClaims(filters?) → Claim[]
getClaimStats() → ClaimStats
```

### 2.5 `verificationService`

**Purpose:** Manages the human reviewer pipeline.

```
routeClaim(claim) → ResolutionPath
  └─ FINGERPRINT_REUSE  → no queue entry
  └─ FAST_SINGLE_REVIEW → 1 queue slot (any perspective)
  └─ BRIDGING_VERIFICATION → 2 queue slots (Perspective A + B)

submitReview(claimId, reviewerId, perspective, verdict, note) → void
  └─ Appends LedgerEntry (kind: 'reviewer_decision')
  └─ Checks consensus:
       └─ Single review: verdict applied immediately
       └─ Bridging: compare A and B:
            └─ Same → consensus_reached → official verdict set
            └─ Different → consensus_not_reached → stays Unverified
  └─ Appends final LedgerEntry (resolved | consensus_not_reached)
  └─ Emits dataEvents.claimUpdated
```

### 2.6 `courtroomService`

**Purpose:** AI-powered advisory hearings.

```
runHearing(claimId) → CourtroomSession
  │
  ├─ Loads Claim, ReviewLedger, CommunityVotes, CourtEvidence
  ├─ Builds structured prompt for NVIDIA Gemma 4
  ├─ POST /api/ai/synthesize
  ├─ Parses: { prosecutor, defender, judge }
  │       prosecutor: { argument[], evidence[], reasoning[], limitations[] }
  │       defender:   { argument[], evidence[], reasoning[], limitations[] }
  │       judge:      { leaning, rationale, supporting[], counterpoints[], evidenceGaps[], assessmentConfidence }
  └─ Persists CourtroomSession (append-only, hearingNumber incremented)
```

### 2.7 `moderationService`

**Purpose:** Community content moderation queue.

```
reportClaim(claimId, reporterId, reason, detail) → CommunityReport
reportComment(commentId, claimId, reporterId, reason, detail) → CommunityReport
listReports(filters?) → CommunityReport[]
takeAction(reportId, actorId, action, note) → ModerationAction
  └─ action: 'reviewing' | 'dismiss' | 'send-to-review' | 'resolve'
  └─ Updates report ModerationStatus accordingly
```

### 2.8 `reportingService`

**Purpose:** Generate official incident reports for Verified False claims.

```
createIncidentReport(claimId, createdBy) → IncidentReport
  └─ Only if claim.verdict === 'Verified False'
  └─ Snapshots full claim lifecycle into IncidentSnapshot
  └─ Status: DRAFT

authorizeReport(reportId, actorId) → void
  └─ Status: AUTHORIZED

generateReport(reportId) → void
  └─ Status: READY FOR SUBMISSION
  └─ If cybercrime thresholds met → adds link to cybercrime.gov.in
```

---

## 3. API Contract (Serverless Functions)

### 3.1 `POST /api/ai/check`

**Request:**
```json
{
  "claim": "string (required)",
  "sourceUrl": "string | null",
  "platform": "string | null",
  "category": "string | null",
  "riskAnalysis": "RiskAnalysis | null",
  "matchedClaim": "{ id, text, verdict, similarity } | null"
}
```

**Response (200):**
```json
{
  "label": "REAL | FAKE | INCONCLUSIVE",
  "confidence": 0-100,
  "reasoning": "string",
  "signals": ["string"],
  "evidenceNotes": ["string"],
  "limitations": ["string"],
  "meta": {
    "modelUsed": "google/gemma-4-31b-it",
    "durationMs": 1200,
    "totalTokens": 850
  }
}
```

**Error Response:**
```json
{
  "error": "string",
  "errorType": "NOT_CONFIGURED | AUTH_ERROR | PARSE_ERROR | UNAVAILABLE | CLIENT_ERROR"
}
```

**SSE Mode** (Accept: `text/event-stream`):
```
event: progress
data: { "stage": "understanding", "message": "..." }

event: progress
data: { "stage": "reasoning", "thinkingChunk": "..." }

event: result
data: { ...StructuredVerificationResult }

event: error
data: { "error": "...", "errorType": "..." }
```

### 3.2 `POST /api/ai/enhance`
Cleans up claim text (removes question wrappers, normalises casing).

### 3.3 `POST /api/ai/similarity`
Returns similarity score between two claim texts.

### 3.4 `POST /api/ai/synthesize`
Used by Courtroom — builds full hearing (prosecutor + defender + judge) JSON.

---

## 4. Frontend Route Map

| Route | Page Component | Description |
|-------|---------------|-------------|
| `/` | `CheckerHomePage` | Rumour input + AI result |
| `/feed` | `FeedPage` | For You / Trending / Latest tabs |
| `/trending` | `HomePage` (tab=trending) | Trending claims |
| `/latest` | `HomePage` (tab=latest) | Latest submissions |
| `/uploads/user` | `HomePage` (tab=user) | User-submitted claims |
| `/uploads/ai` | `HomePage` (tab=ai) | AI-generated claims |
| `/explore` | `ExplorePage` | Category + discovery |
| `/saved` | `SavedPage` | Bookmarked claims |
| `/submit` | `SubmitPage` | Formal claim submission form |
| `/review` | `ReviewPage` | Reviewer queue |
| `/claim/:id` | `ClaimDetailPage` | Full claim details, votes, comments |
| `/courtroom/:claimId` | `CourtroomPage` | AI hearing |
| `/decisions` | `DecisionsPage` | Past verdict log |
| `/reporting` | `ReportingPage` | Incident report list |
| `/reporting/:incidentId` | `IncidentReportPage` | Individual incident report |
| `/moderation` | `ModerationPage` | Community report queue |
| `/profile/:username` | `ProfilePage` | User profile |
| `/dashboard` | `DashboardPage` | Stats + analytics |

---

## 5. Key Component Breakdown

### 5.1 `CheckerHomePage` + `PostComposer`

```
PostComposer
  ├─ Textarea (claim text)
  ├─ PlatformSelector dropdown
  ├─ CategoryBadge (auto-detected, overridable)
  ├─ SourceURL input
  └─ Submit → checkerService.checkClaim()
        └─ Shows CheckerProgressSteps (SSE stages)
        └─ On complete → ResultCard
```

### 5.2 `ResultCard`

Displays AI assessment outcome:
- `AiLabel` badge: REAL / FAKE / INCONCLUSIVE (colour-coded green/red/amber)
- Confidence bar (0–100%)
- Reasoning paragraph
- Signal list
- Evidence notes
- Model metadata (token count, duration)
- CTA: "Submit to community" → `/submit`

### 5.3 `ClaimDetailPage`

Composite view:
```
ClaimDetailPage
  ├─ StatusBadge (verdict)
  ├─ RiskBadge + RiskFlagBadge[]
  ├─ AI Assessment Card (CommunityAiCard)
  ├─ ConfidenceCounter (community votes)
  ├─ Community Poll
  ├─ Comment Thread (CommentThread)
  ├─ Review Ledger (append-only timeline)
  ├─ Courtroom CTA → /courtroom/:id
  └─ HighRiskEscalation (if High risk + Verified False)
```

### 5.4 `ReviewPage`

```
ReviewPage
  ├─ Claims queue (filtered: Unverified + assigned to this reviewer)
  ├─ Per claim: perspective indicator (A or B)
  ├─ Verdict selector: Verified True / Verified False / Misleading
  ├─ Notes textarea
  └─ Submit → verificationService.submitReview()
```

---

## 6. Local Storage Schema

```
Key pattern                                        Value type
─────────────────────────────────────────────────────────────
truthlens_claims                                   Claim[]
truthlens_reviews_<claimId>                        ReviewEntry[]
truthlens_ledger_<claimId>                         LedgerEntry[]
truthlens_ai_cache_<userId>_<hash>                 { timestamp, check: RumourCheck }
truthlens_social_votes_<claimId>                   CommunityVote[]
truthlens_social_comments_<claimId>                Comment[]
truthlens_courtroom_sessions_<claimId>             CourtroomSession[]
truthlens_courtroom_evidence_<claimId>             CourtEvidence[]
truthlens_incidents                                IncidentReport[]
truthlens_moderation_reports                       CommunityReport[]
truthlens_session                                  SessionInfo
truthlens_fingerprint                              string (device fingerprint)
truthlens_saved_<userId>                           string[] (claimIds)
```

> [!WARNING]
> `localStorage` is per-browser and per-origin. Data is not shared across devices or users. This is an MVP constraint — a server-side DB is required for multi-user collaboration in v2.

---

## 7. AI Prompt Design

### 7.1 System Prompt (`GEMMA_SYSTEM_PROMPT`)

The system prompt instructs the model to:
1. Act as a neutral fact-verification assistant
2. Return **only** structured JSON (no markdown, no prose)
3. Never fabricate confidence — return `INCONCLUSIVE` if uncertain
4. Consider: claim text, platform context, risk flags, matched claim (if any)

### 7.2 User Prompt (`buildGemmaUserPrompt`)

Built from `CheckClaimPayload`:
```
Claim: <text>
Source URL: <url or "not provided">
Platform: <platform>
Category: <category>
Risk Analysis: <JSON risk summary>
Matched Verified Claim: <if fingerprint match found>

Respond with JSON only.
```

### 7.3 Response Schema Validation (`parseAndValidateGemmaResponse`)

Expected response shape:
```ts
{
  label: 'REAL' | 'FAKE' | 'INCONCLUSIVE',
  confidence: number,       // 0–100
  reasoning: string,
  signals: string[],
  evidenceNotes: string[],
  limitations: string[]
}
```

Parsing steps:
1. Strip markdown code fences if present
2. `JSON.parse()`
3. Validate required fields (throw `AiParseError` if missing)
4. Clamp confidence to [0, 100]
5. Attach model metadata (tokens, duration, reasoning trace)

---

## 8. Session & Identity

```
sessionService.getOrCreateSession() → Session
  ├─ Reads from localStorage key: truthlens_session
  ├─ If none: creates new { id, accountType: 'member', createdAt }
  └─ Returns session

fingerprintService.getFingerprint() → string
  └─ Browser fingerprint (screen, timezone, UA hash)
  └─ Used as anonymous userId for caching + voting (one vote per device)

guestService.getGuestId() → string
  └─ Stable guest ID from fingerprint
  └─ Reviewer accounts require manual elevation (AccountType: 'reviewer')
```

---

## 9. Data Events (Reactive Updates)

`dataEvents.ts` provides a simple event bus:

```ts
emitSocialChanged(claimId)   // → updates feed/detail without reload
emitClaimUpdated(claimId)    // → triggers re-render of claim card
emitLedgerUpdated(claimId)   // → updates review ledger panel
```

React components subscribe via `useEffect` + `addEventListener` on the custom event types. This avoids a full state management library for MVP.
