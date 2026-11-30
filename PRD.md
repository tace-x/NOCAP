# 📋 Product Requirements Document (PRD)
## NO CAP — Rumour Verification Platform
**Version:** 1.0 | **Date:** 2026-11-30 | **Repo:** [tace-x/NOCAP](https://github.com/tace-x/NOCAP)

---

## 1. Product Overview

**NO CAP** (internally codenamed *TruthLens*) is a social rumour verification platform where users submit claims they've heard — from WhatsApp forwards, Twitter/X posts, Instagram stories, Reddit threads — and the platform determines whether that claim is **True, False, Misleading, or Unverified**.

> [!IMPORTANT]
> Core tagline: *"Check the information. Not the ideology."*
> Community opinion is **never** the official NO CAP verdict. Only the structured review pipeline produces an official verdict.

---

## 2. Problem Statement

Misinformation spreads faster than corrections. Users encounter rumours daily across social platforms but have no quick, trustworthy tool to fact-check them in real-time. Existing fact-checkers are:
- Slow (days to weeks for a verdict)
- Not crowd-participatory
- Lacking AI-augmented speed
- Not tailored to Indian/campus/social media contexts

**NO CAP** solves this by combining **AI-first triage**, **community polling**, and an **independent human reviewer pipeline** in one unified interface.

---

## 3. Target Users

| User Role | Description |
|-----------|-------------|
| **Guest / Member** | Submits rumours, votes, comments, browses feed |
| **Reviewer** | Reviews claims using Perspective A or B; issues official verdicts |
| **Demo** | Explores platform with limited access |
| **Moderator** | Manages community reports, moderation queue |
| **Admin / Reporter** | Authorises and generates official Incident Reports |

---

## 4. Core Features

### 4.1 Rumour Checker (Home)
- Text box to paste any rumour/claim
- Platform selector (WhatsApp, X, Instagram, Reddit, Other)
- Category auto-detection + manual override (Politics, Health, Finance, Technology, Campus, Entertainment)
- Source URL field for provenance
- Instant AI verdict with confidence score (powered by NVIDIA Gemma 4 31B)
- Shows: label (REAL / FAKE / INCONCLUSIVE), reasoning, evidence signals

### 4.2 AI Risk Triage (Pre-check)
- **Sensational language detector** — flags trigger phrases ("SHOCKING", "YOU WON'T BELIEVE", etc.)
- **Shouting detector** — >50% uppercase characters = High Risk flag
- **Unsourced detector** — no valid `http(s)://` source URL = flagged
- Risk score 0–100, bucketed into Low / Medium / High

### 4.3 Fingerprint Deduplication
- Semantic fingerprint generated for every submitted claim
- Cross-referenced against existing verified claims
- If similarity ≥ threshold → **Fingerprint Reuse** (instant verdict re-use)
- Prevents duplicate effort on the same rumour

### 4.4 Verification Pipeline (Human Review)
Three routing paths based on risk:

| Path | Trigger | Required |
|------|---------|----------|
| **Fingerprint Reuse** | Strong match to verified claim | Instant — no human review |
| **Fast Single Review** | Low/Medium risk, novel claim | 1 reviewer (any perspective) |
| **Bridging Verification** | High-risk novel claim | Reviewer A + Reviewer B must agree |

Verdicts: `Verified True`, `Verified False`, `Misleading`, `Unverified`
The review ledger is **append-only** — decisions cannot be deleted.

### 4.5 Community Engagement
- **Vote**: Agree / Disagree / Unsure on any claim
- **Community Poll**: Structured poll (Likely True / Likely False / Misleading / Not Enough Info)
- **Comments**: Tagged as General, Question, Evidence, Correction, Counterpoint
- **Save / Share / Follow** functionality
- **Feed tabs**: For You, Trending, Latest, User Uploads, AI Uploads

### 4.6 AI Courtroom (Advisory)
- `/courtroom/:claimId` — simulated judicial hearing
- AI acts as **Prosecutor**, **Defender**, and **Judge**
- Judge issues a leaning: `LEANING TRUE`, `LEANING FALSE`, `POTENTIALLY MISLEADING`, `INSUFFICIENT EVIDENCE`
- Courtroom verdict is **explicitly non-binding** — it does not override official review verdict
- Users can submit evidence (marked `needs-human-review`)
- Hearings are append-only

### 4.7 Incident Reporting
- Available only for **Verified False** claims
- Snapshots entire claim lifecycle (risk analysis, reviews, courtroom, community votes)
- Statuses: `DRAFT` → `AUTHORIZED` → `READY FOR SUBMISSION`
- When cybercrime thresholds are met → deterministic link to `cybercrime.gov.in` portal provided

### 4.8 Moderation
- Community can report claims/comments with reasons (Spam, Harassment, Manipulated Content, etc.)
- Moderation queue with statuses: `OPEN`, `REVIEWING`, `RESOLVED`, `DISMISSED`
- Moderation actions: reviewing, dismiss, send-to-review, resolve

### 4.9 Explore & Discovery
- Explore page with category filters and trending topics
- Discover related/similar claims via `discoveryService`
- Cluster-based grouping of related rumours

### 4.10 User Profiles & Honor System
- Profile pages with submission history, verdicts contributed
- Honor/reputation scoring via `honorService`
- Session management (fingerprint-based guest identity)

---

## 5. Non-Functional Requirements

| Area | Requirement |
|------|------------|
| **AI Integrity** | Never returns synthetic/canned AI confidence — if AI unavailable, returns honest error state |
| **Security** | `NVIDIA_API_KEY` server-side only; never exposed to browser |
| **Performance** | AI check with 45s timeout; local 15-min cache for repeated identical queries |
| **Storage** | `localStorage`-based for MVP (no backend DB); append-only ledger for review history |
| **Deployment** | Vercel (primary) + Netlify compatible; serverless API functions |
| **Browser Support** | Modern evergreen browsers (React 19 + Vite) |

---

## 6. Out of Scope (MVP)

- Native mobile app
- Real-time collaborative editing of claims
- Paid tiers / monetisation
- Multi-language support
- External API for 3rd party fact-checkers

---

## 7. Success Metrics

| Metric | Target |
|--------|--------|
| Rumours checked per day | 500+ (Month 1) |
| AI assessment accuracy (user satisfaction) | ≥ 80% helpful rating |
| Fingerprint dedup hit rate | ≥ 30% (reduces reviewer load) |
| Bridging consensus rate | ≥ 70% (Reviewer A & B agree) |
| Incident reports generated | ≥ 10/week |

---

## 8. Assumptions & Constraints

- Users are assumed to act in good faith when submitting claims
- NVIDIA NIM API availability is a hard dependency for live AI checks
- MVP storage is client-side (`localStorage`); scale to server DB in v2
- Reviewer roles are manually assigned; no self-signup for reviewer access
