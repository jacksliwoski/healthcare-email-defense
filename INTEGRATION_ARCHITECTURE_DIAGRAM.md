# Integration Architecture Diagram
## Healthcare Email Defense: Backend ↔ Frontend Integration

---

## 1. Current Architecture (Disconnected)

```
┌─────────────────────────────────────────────────────────────────┐
│                         FRONTEND                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Nurse View   │  │ IT Admin View│  │  Lead View   │          │
│  │ (index.html) │  │ (it-admin-   │  │ (lead-view.  │          │
│  │              │  │  view.html)  │  │  html)       │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                 │                 │                   │
│         └─────────────────┼─────────────────┘                   │
│                           │                                     │
│                  ┌────────▼─────────┐                           │
│                  │ localStorage     │                           │
│                  │ (workflow state) │                           │
│                  └──────────────────┘                           │
│                           │                                     │
│                  ┌────────▼─────────┐                           │
│                  │ Hardcoded Emails │                           │
│                  │ (index.html:1412)│                           │
│                  └──────────────────┘                           │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                   ┌────────▼─────────┐
                   │   Express.js     │
                   │   (server.js)    │
                   │                  │
                   │ POST /api/analyze│
                   └────────┬─────────┘
                            │
                            │ (Simple email classifier)
                            │
                   ┌────────▼─────────────────────────┐
                   │ AWS Lambda                       │
                   │ email-context-analysis           │
                   │ (NOT sender-intel-controller)    │
                   └──────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    AWS BACKEND (Not Connected!)                 │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │         sender-intel-controller (Orchestrator)             │ │
│  │                                                            │ │
│  │  Input: { "mime_raw": "RFC-5322 email..." }               │ │
│  │                                                            │ │
│  │  Pipeline:                                                 │ │
│  │    1. mime_extract_lambda                                  │ │
│  │    2. phi_scrubber_lambda (Comprehend Medical)             │ │
│  │    3. context_analyzer_lambda                              │ │
│  │    4. sc-intel (OSINT/sender intelligence)                 │ │
│  │    5. decision_agent_lambda                                │ │
│  │                                                            │ │
│  │  Output: {                                                 │ │
│  │    decision, risk, classification, confidence,             │ │
│  │    phi_entities, sender_intel, decision_reasons,           │ │
│  │    hitl, log_object                                        │ │
│  │  }                                                         │ │
│  └──────────────────────┬─────────────────────────────────────┘ │
│                         │                                        │
│                         ▼                                        │
│              ┌──────────────────────┐                           │
│              │ S3 Bucket            │                           │
│              │ sc-intel-decisions-  │                           │
│              │ 455185968614-us-     │                           │
│              │ east-2               │                           │
│              │                      │                           │
│              │ runs/YYYY/MM/DD/     │                           │
│              │ <msg-id>_HHMMSS.json │                           │
│              │                      │                           │
│              │ (Full audit trail)   │                           │
│              └──────────────────────┘                           │
└─────────────────────────────────────────────────────────────────┘
```

**Problem:** Frontend and backend are completely disconnected. Frontend uses simple classifier, ignores full backend.

---

## 2. Target Architecture (Fully Integrated)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              FRONTEND (Enhanced)                                │
│                                                                                  │
│  ┌────────────────────┐  ┌────────────────────┐  ┌────────────────────┐        │
│  │ Nurse View         │  │ IT Admin View      │  │ Lead View          │        │
│  │                    │  │                    │  │                    │        │
│  │ NEW PANELS:        │  │ NEW PANELS:        │  │ NEW PANELS:        │        │
│  │ • Sender Intel     │  │ • Sender Intel     │  │ • AI vs Human      │        │
│  │ • PHI Detection    │  │ • PHI Detection    │  │   Decision Compare │        │
│  │ • Content Analysis │  │ • Content Analysis │  │ • Full Audit Trail │        │
│  │ • AI Decision      │  │ • Decision Reasons │  │ • S3 Document Link │        │
│  │                    │  │ • HITL Actions     │  │                    │        │
│  └──────────┬─────────┘  └──────────┬─────────┘  └──────────┬─────────┘        │
│             │                       │                       │                   │
│             └───────────────────────┼───────────────────────┘                   │
│                                     │                                           │
│                            ┌────────▼─────────┐                                 │
│                            │ localStorage     │                                 │
│                            │ + Backend Sync   │                                 │
│                            └──────────────────┘                                 │
└────────────────────────────────────┬────────────────────────────────────────────┘
                                     │
                                     │ API Calls
                                     │
                            ┌────────▼──────────────────────────────────┐
                            │   Express.js Backend (Enhanced)           │
                            │                                           │
                            │  NEW ENDPOINTS:                           │
                            │  ┌─────────────────────────────────────┐  │
                            │  │ POST /api/email/analyze             │  │
                            │  │   → Call sender-intel-controller    │  │
                            │  │   → Return full backend response    │  │
                            │  └─────────────────────────────────────┘  │
                            │                                           │
                            │  ┌─────────────────────────────────────┐  │
                            │  │ GET /api/emails                     │  │
                            │  │   → Fetch email list from DynamoDB  │  │
                            │  └─────────────────────────────────────┘  │
                            │                                           │
                            │  ┌─────────────────────────────────────┐  │
                            │  │ GET /api/email/run-document/:id     │  │
                            │  │   → Fetch full audit from S3        │  │
                            │  └─────────────────────────────────────┘  │
                            │                                           │
                            │  ┌─────────────────────────────────────┐  │
                            │  │ POST /api/email/hitl                │  │
                            │  │   → Record human decision           │  │
                            │  │   → Update S3 run document          │  │
                            │  └─────────────────────────────────────┘  │
                            │                                           │
                            │  ┌─────────────────────────────────────┐  │
                            │  │ POST /api/email/ingest              │  │
                            │  │   → Batch email processing          │  │
                            │  └─────────────────────────────────────┘  │
                            └───────────┬───────────────────────────────┘
                                        │
                                        │ AWS SDK Calls
                                        │
┌───────────────────────────────────────┼───────────────────────────────────────┐
│                     AWS BACKEND       │                                       │
│                                       │                                       │
│  ┌────────────────────────────────────▼────────────────────────────────────┐ │
│  │              Lambda: sender-intel-controller                            │ │
│  │                                                                         │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐  │ │
│  │  │ Stage 1: MIME Parsing                                            │  │ │
│  │  │  Lambda: mime_extract_lambda                                     │  │ │
│  │  │  Output: compact, sender_meta, auth                              │  │ │
│  │  └──────────────────────────────────────────────────────────────────┘  │ │
│  │                              ▼                                          │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐  │ │
│  │  │ Stage 2: PHI Detection & Redaction                               │  │ │
│  │  │  Lambda: phi_scrubber_lambda                                     │  │ │
│  │  │  Service: Amazon Comprehend Medical                              │  │ │
│  │  │  Output: redacted_email, entities_detected, model_version        │  │ │
│  │  └──────────────────────────────────────────────────────────────────┘  │ │
│  │                              ▼                                          │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐  │ │
│  │  │ Stage 3: Content Analysis                                        │  │ │
│  │  │  Lambda: context_analyzer_lambda                                 │  │ │
│  │  │  Input: PHI-scrubbed content                                     │  │ │
│  │  │  Output: intent, tone, urgency, classification, signals, scores  │  │ │
│  │  └──────────────────────────────────────────────────────────────────┘  │ │
│  │                              ▼                                          │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐  │ │
│  │  │ Stage 4: Sender Intelligence (OSINT)                             │  │ │
│  │  │  Lambda: sc-intel                                                │  │ │
│  │  │  Checks:                                                         │  │ │
│  │  │    • Domain age (RDAP)                                           │  │ │
│  │  │    • LinkedIn presence                                           │  │ │
│  │  │    • security.txt                                                │  │ │
│  │  │    • Typosquatting analysis                                      │  │ │
│  │  │    • Whitelist matching                                          │  │ │
│  │  │  Output: risk score (0-100), features, ids, notes                │  │ │
│  │  └──────────────────────────────────────────────────────────────────┘  │ │
│  │                              ▼                                          │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐  │ │
│  │  │ Stage 5: Decision Agent (Final Reasoning)                        │  │ │
│  │  │  Lambda: decision_agent_lambda                                   │  │ │
│  │  │  Input: Full run document (all stages)                           │  │ │
│  │  │  Reasoning:                                                      │  │ │
│  │  │    • Sender risk score                                           │  │ │
│  │  │    • Content classification + confidence                         │  │ │
│  │  │    • PHI entity count                                            │  │ │
│  │  │    • Baseline decision                                           │  │ │
│  │  │  Output: ALLOW/QUARANTINE, reasons, hitl recommendation          │  │ │
│  │  └──────────────────────────────────────────────────────────────────┘  │ │
│  └─────────────────────────────────┬───────────────────────────────────────┘ │
│                                    │                                         │
│                                    ▼                                         │
│                         ┌──────────────────────┐                            │
│                         │ S3 Bucket            │                            │
│                         │ sc-intel-decisions-  │                            │
│                         │ 455185968614-us-     │                            │
│                         │ east-2               │                            │
│                         │                      │                            │
│                         │ Full Run Document:   │                            │
│                         │ {                    │                            │
│                         │   version,           │◄───────────────┐           │
│                         │   timestamp,         │                │           │
│                         │   decision,          │                │           │
│                         │   decision_reasons,  │                │           │
│                         │   compact,           │          HITL Update       │
│                         │   phi,               │          (from frontend)   │
│                         │   content,           │                │           │
│                         │   sender_intel,      │                │           │
│                         │   hitl,              │                │           │
│                         │   decision_agent,    │                │           │
│                         │   elapsed_ms         │                │           │
│                         │ }                    │                │           │
│                         └──────────────────────┘                │           │
│                                    │                            │           │
│                                    │ Fetch full document        │           │
│                                    │ (on demand)                │           │
│                                    └────────────────────────────┘           │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ DynamoDB Table (Optional/Recommended)                                  │ │
│  │ healthcare-email-decisions                                             │ │
│  │                                                                        │ │
│  │ PK: message_id                                                         │ │
│  │ SK: timestamp                                                          │ │
│  │                                                                        │ │
│  │ Attributes:                                                            │ │
│  │   sender, subject, decision, risk, phi_entities,                       │ │
│  │   status, hitl_status, s3_key, created_at, updated_at                  │ │
│  │                                                                        │ │
│  │ Purpose: Fast email list queries for frontend                          │ │
│  │          (S3 for full audit details on demand)                         │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Email Analysis Flow (Detailed)

```
┌──────────────────┐
│ Email Arrives    │
│ (MIME format)    │
└────────┬─────────┘
         │
         ▼
┌────────────────────────────────────────────────────────────────┐
│ Frontend: POST /api/email/analyze                              │
│                                                                │
│ Request:                                                       │
│ {                                                              │
│   "mime_raw": "From: alice@hospital.org\r\n..."               │
│ }                                                              │
└────────┬───────────────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────────────┐
│ Express.js: Call AWS Lambda                                    │
│                                                                │
│ const lambda = new AWS.Lambda();                               │
│ const response = await lambda.invoke({                         │
│   FunctionName: 'sender-intel-controller',                     │
│   Payload: JSON.stringify({                                    │
│     mime_raw: req.body.mime_raw                                │
│   })                                                           │
│ }).promise();                                                  │
└────────┬───────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────────┐
│ AWS Lambda Pipeline                                                 │
│                                                                     │
│ ┌────────────────────────────────────────────────────────────────┐ │
│ │ 1. MIME Parse (200ms)                                          │ │
│ │    • Extract: from, to, subject, body, headers, message_id     │ │
│ │    • Detect: calendar invites, attachments                     │ │
│ └────────────────────────────────────────────────────────────────┘ │
│                               │                                     │
│                               ▼                                     │
│ ┌────────────────────────────────────────────────────────────────┐ │
│ │ 2. PHI Detection (800ms)                                       │ │
│ │    • Scan body for PHI (names, MRNs, DOBs, SSNs, etc.)         │ │
│ │    • Redact detected entities                                  │ │
│ │    • Count: 4 entities detected                                │ │
│ │    • Model: Comprehend Medical v1.1.0                          │ │
│ └────────────────────────────────────────────────────────────────┘ │
│                               │                                     │
│                               ▼                                     │
│ ┌────────────────────────────────────────────────────────────────┐ │
│ │ 3. Content Analysis (1200ms)                                   │ │
│ │    • Analyze redacted content (LLM)                            │ │
│ │    • Classify: intent = "informational"                        │ │
│ │    •          tone = "neutral"                                 │ │
│ │    •          urgency = "routine"                              │ │
│ │    •          classification = "safe"                          │ │
│ │    • Detect phishing signals (credential_language, etc.)       │ │
│ │    • Confidence: 79%                                           │ │
│ └────────────────────────────────────────────────────────────────┘ │
│                               │                                     │
│                               ▼                                     │
│ ┌────────────────────────────────────────────────────────────────┐ │
│ │ 4. Sender Intelligence (1500ms)                                │ │
│ │    • RDAP lookup: Domain registered 2000-12-13 (24 years old)  │ │
│ │    • LinkedIn check: No company page found                     │ │
│ │    • security.txt: Not present                                 │ │
│ │    • Typosquatting: No match                                   │ │
│ │    • Whitelist: Not found                                      │ │
│ │    • Risk score: 10/100 (low, but has notes)                   │ │
│ │    • Notes: ["no security.txt", "no LinkedIn org page"]        │ │
│ └────────────────────────────────────────────────────────────────┘ │
│                               │                                     │
│                               ▼                                     │
│ ┌────────────────────────────────────────────────────────────────┐ │
│ │ 5. Decision Agent (544ms)                                      │ │
│ │    • Input: All above data + baseline decision                 │ │
│ │    • Reasoning:                                                │ │
│ │      - Sender risk score: 10 (low)                             │ │
│ │      - Content classification: safe (79% confidence)           │ │
│ │      - PHI entities: 4 (TRIGGER!)                              │ │
│ │    • Decision: QUARANTINE                                      │ │
│ │    • Reasons:                                                  │ │
│ │      1. "Sender-intel risk score is high (10.0)."              │ │
│ │      2. "4 PHI entities detected; route to HITL for careful    │ │
│ │         review."                                               │ │
│ │    • HITL: status = "required"                                 │ │
│ └────────────────────────────────────────────────────────────────┘ │
│                               │                                     │
│ Total elapsed: 4244ms                                               │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
                     ┌──────────────────────┐
                     │ S3 Write             │
                     │ runs/2025/11/14/     │
                     │ phi-test-1@example.  │
                     │ com_222034.json      │
                     └──────────────────────┘
                                │
                                ▼
                     ┌──────────────────────┐
                     │ Response to Frontend │
                     │                      │
                     │ {                    │
                     │   statusCode: 200,   │
                     │   decision:          │
                     │     "QUARANTINE",    │
                     │   risk: 10,          │
                     │   content_           │
                     │     classification:  │
                     │     "safe",          │
                     │   content_           │
                     │     confidence: 0.79,│
                     │   phi_entities: 4,   │
                     │   log_object: {...}  │
                     │ }                    │
                     └──────────┬───────────┘
                                │
                                ▼
┌────────────────────────────────────────────────────────────────────┐
│ Frontend: Display Results                                          │
│                                                                    │
│ ┌────────────────────────────────────────────────────────────────┐│
│ │ Email Detail View                                              ││
│ │                                                                ││
│ │ ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓││
│ │ ┃ 🚨 AI Decision: QUARANTINE                               ┃││
│ │ ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛││
│ │                                                                ││
│ │ Reasons:                                                       ││
│ │ 1. Sender-intel risk score is high (10.0).                     ││
│ │ 2. 4 PHI entities detected; route to HITL for careful review.  ││
│ │                                                                ││
│ │ ┌────────────────────────┐  ┌────────────────────────┐        ││
│ │ │ Sender Intelligence    │  │ PHI Detection          │        ││
│ │ │ Risk: 10/100           │  │ Entities: 4            │        ││
│ │ │ • Domain age: 24 years │  │ Model: v1.1.0          │        ││
│ │ │ • LinkedIn: ❌         │  │ ⚠️ HIPAA data present  │        ││
│ │ │ • security.txt: ❌     │  │                        │        ││
│ │ └────────────────────────┘  └────────────────────────┘        ││
│ │                                                                ││
│ │ ┌────────────────────────┐  ┌────────────────────────┐        ││
│ │ │ Content Analysis       │  │ HITL Required          │        ││
│ │ │ Classification: Safe   │  │ Status: Required       │        ││
│ │ │ Confidence: 79%        │  │                        │        ││
│ │ │ Intent: Informational  │  │ [Approve] [Reject]     │        ││
│ │ │ Tone: Neutral          │  │ Add notes...           │        ││
│ │ └────────────────────────┘  └────────────────────────┘        ││
│ └────────────────────────────────────────────────────────────────┘│
└────────────────────────────────────────────────────────────────────┘
```

---

## 4. HITL Workflow (Human-in-the-Loop)

```
┌────────────────────────────────────────────────────────────────┐
│ Step 1: Email Analyzed                                         │
│                                                                │
│ Backend AI Decision: QUARANTINE                                │
│ HITL Status: required                                          │
│ S3 Document Created                                            │
└────────────┬───────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────────┐
│ Step 2: Nurse Dashboard                                        │
│                                                                │
│ Email appears with:                                            │
│ • 🚨 QUARANTINE badge                                          │
│ • ⚠️ HITL Required indicator                                   │
│ • Risk score: 10                                               │
│ • PHI detected: 4 entities                                     │
│                                                                │
│ Nurse clicks "Report to IT Admin"                              │
│ → localStorage updated: status = "reported"                    │
└────────────┬───────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────────┐
│ Step 3: IT Admin Dashboard                                     │
│                                                                │
│ Email appears in "Reported" queue                              │
│                                                                │
│ IT Admin reviews:                                              │
│ • Full sender intelligence (domain age, LinkedIn, etc.)        │
│ • PHI detection details                                        │
│ • Content analysis (intent, tone, urgency)                     │
│ • AI decision + reasons                                        │
│                                                                │
│ IT Admin makes decision:                                       │
│ [x] Approve & Release  [ ] Confirm Quarantine                  │
│                                                                │
│ Notes: "Confirmed legitimate sender via phone call to          │
│         hospital IT. Email is safe despite PHI content."       │
│                                                                │
│ Click "Submit Decision"                                        │
└────────────┬───────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────────┐
│ Step 4: POST /api/email/hitl                                   │
│                                                                │
│ Request:                                                       │
│ {                                                              │
│   "message_id": "phi-test-1@example.com",                      │
│   "actor": "IT Admin John",                                    │
│   "verdict": "release",                                        │
│   "notes": "Confirmed legitimate...",                          │
│   "timestamp": "2025-11-14T22:22:15Z"                          │
│ }                                                              │
│                                                                │
│ Backend:                                                       │
│ 1. Fetch S3 run document                                       │
│ 2. Update hitl object:                                         │
│    {                                                           │
│      "status": "completed",                                    │
│      "actor": "IT Admin John",                                 │
│      "verdict": "release",                                     │
│      "notes": "Confirmed legitimate...",                       │
│      "ts": "2025-11-14T22:22:15Z"                              │
│    }                                                           │
│ 3. Write updated document to S3                                │
│ 4. (Optional) Update DynamoDB status                           │
└────────────┬───────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────────┐
│ Step 5: Lead Dashboard (if approval needed)                    │
│                                                                │
│ Email appears in "Pending Approval" queue                      │
│                                                                │
│ Lead reviews:                                                  │
│ • AI Decision: QUARANTINE                                      │
│ • IT Admin Decision: RELEASE                                   │
│ • IT Admin Notes: "Confirmed legitimate..."                    │
│ • Full audit trail                                             │
│                                                                │
│ Lead approves release                                          │
└────────────┬───────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────────┐
│ Step 6: Email Released                                         │
│                                                                │
│ Status updated: "released"                                     │
│ Email delivered to recipient inbox                             │
│ Full audit trail preserved in S3                               │
│                                                                │
│ Audit Trail:                                                   │
│ 1. 2025-11-14 22:20:34 - AI analyzed (4.2s)                    │
│ 2. 2025-11-14 22:20:34 - Decision: QUARANTINE (HITL required)  │
│ 3. 2025-11-14 22:21:05 - Reported by Nurse Li                  │
│ 4. 2025-11-14 22:22:15 - IT Admin John: RELEASE                │
│ 5. 2025-11-14 22:23:00 - Lead approved                         │
│ 6. 2025-11-14 22:23:05 - Email released                        │
└────────────────────────────────────────────────────────────────┘
```

---

## 5. Data Flow Map

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│   Raw MIME   │──1──▶│   Express.js │──2──▶│  sender-     │
│   Email      │      │   Backend    │      │  intel-      │
└──────────────┘      └──────────────┘      │  controller  │
                                             └──────┬───────┘
                                                    │
                                                    │ 3. Pipeline
                                                    │    Execution
                                                    │
                      ┌─────────────────────────────┘
                      │
                      ▼
      ┌───────────────────────────────────────────────────────┐
      │         Lambda Pipeline (4.2 seconds)                 │
      │                                                       │
      │  MIME ──▶ PHI ──▶ Content ──▶ Sender ──▶ Decision    │
      │  Parse    Det.    Analysis    Intel      Agent       │
      │  200ms    800ms   1200ms      1500ms     544ms       │
      └───────────────────┬───────────────────────────────────┘
                          │
                          │ 4. Results
                          │
              ┌───────────┴────────────┐
              │                        │
              ▼                        ▼
    ┌─────────────────┐      ┌─────────────────┐
    │  S3 Run         │      │  Response to    │
    │  Document       │      │  Frontend       │
    │  (Full Audit)   │      │  (Compact)      │
    └─────────────────┘      └────────┬────────┘
                                      │
                                      │ 5. Display
                                      │
                             ┌────────▼────────┐
                             │  Frontend UI    │
                             │  • Sender Intel │
                             │  • PHI Panel    │
                             │  • Content      │
                             │  • Decision     │
                             │  • HITL Actions │
                             └────────┬────────┘
                                      │
                                      │ 6. Human Decision
                                      │
                             ┌────────▼────────┐
                             │ POST /api/email │
                             │      /hitl      │
                             └────────┬────────┘
                                      │
                                      │ 7. Update
                                      │
                             ┌────────▼────────┐
                             │  S3 Document    │
                             │  + HITL Data    │
                             └─────────────────┘
```

---

## 6. Component Interaction Matrix

| Component | Reads From | Writes To | Purpose |
|-----------|-----------|-----------|---------|
| **Frontend Dashboards** | localStorage, Express API | localStorage, Express API | Display emails, workflow management |
| **Express Backend** | Frontend requests | AWS Lambda, S3, DynamoDB | API gateway, authentication |
| **sender-intel-controller** | Express API | mime_extract, phi_scrubber, context_analyzer, sc-intel, decision_agent, S3 | Orchestrate analysis pipeline |
| **mime_extract_lambda** | Raw MIME | sender-intel-controller | Parse email structure |
| **phi_scrubber_lambda** | Email body | sender-intel-controller | Detect & redact PHI |
| **context_analyzer_lambda** | Redacted content | sender-intel-controller | Classify intent/tone/phishing |
| **sc-intel** | Sender metadata | DynamoDB (cache), External APIs (RDAP, LinkedIn), sender-intel-controller | Sender OSINT/risk scoring |
| **decision_agent_lambda** | Full run document | sender-intel-controller | Final reasoning, HITL recommendation |
| **S3 Bucket** | All Lambdas | Frontend (via Express API) | Audit trail storage |
| **DynamoDB** (optional) | Express API | Express API | Email metadata, fast queries |

---

## 7. Integration Checklist

### Phase 1: Basic Connection ✓
- [ ] Add AWS SDK to Express backend
- [ ] Create `POST /api/email/analyze` endpoint
- [ ] Call `sender-intel-controller` Lambda
- [ ] Display compact response in frontend
- [ ] Test with sample MIME email

### Phase 2: Rich Data Display ✓
- [ ] Add Sender Intelligence panel to frontend
- [ ] Add PHI Detection panel
- [ ] Add Content Analysis panel
- [ ] Add Decision Reasoning panel
- [ ] Update email data model
- [ ] Test all panels with backend data

### Phase 3: HITL Workflow ✓
- [ ] Create `POST /api/email/hitl` endpoint
- [ ] Add S3 document update logic
- [ ] Add HITL action buttons to IT Admin view
- [ ] Add audit trail panel
- [ ] Test full workflow (Nurse → IT Admin → Lead)

### Phase 4: Email Ingestion ✓
- [ ] Create `GET /api/emails` endpoint
- [ ] Set up DynamoDB table
- [ ] Create `POST /api/email/ingest` endpoint
- [ ] Remove hardcoded emails from HTML
- [ ] Load emails dynamically on page load

### Phase 5: S3 Integration ✓
- [ ] Create `GET /api/email/run-document/:id` endpoint
- [ ] Add "View Full Run Document" button
- [ ] Display full audit trail from S3
- [ ] Add download functionality

### Phase 6: Production Ready ✓
- [ ] Add authentication (Cognito or custom)
- [ ] Add error handling and retry logic
- [ ] Add monitoring (CloudWatch dashboards)
- [ ] Add alerting (high-risk emails, errors)
- [ ] Performance optimization
- [ ] Security audit

---

**Document Version:** 1.0
**Last Updated:** 2025-11-18
