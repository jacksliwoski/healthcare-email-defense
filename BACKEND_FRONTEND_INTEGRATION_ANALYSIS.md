# Backend-Frontend Integration Analysis
## Healthcare Email Defense System

**Generated:** 2025-11-18
**Purpose:** Integration recommendations between AWS backend and frontend dashboards

---

## Executive Summary

Your AWS backend provides a **comprehensive, multi-stage email analysis pipeline** with rich decision-making capabilities, while your frontend currently uses a **simplified email classification system** with hardcoded sample data. This document outlines integration opportunities without making any code changes.

### Key Finding
**Integration Gap**: The frontend is currently NOT connected to your full AWS backend (`sender-intel-controller`). It only connects to a simple Lambda classifier (`email-context-analysis`).

---

## 1. Current Architecture Overview

### 1.1 AWS Backend (Full Pipeline)

**Orchestrator Lambda:** `sender-intel-controller` (us-east-2)

**Input Format:**
```json
{
  "mime_raw": "Full RFC-5322 MIME email string"
}
```
OR
```json
{
  "mime_b64": "base64-encoded MIME"
}
```

**Output Format:**
```json
{
  "statusCode": 200,
  "decision": "ALLOW" | "QUARANTINE",
  "risk": 10,
  "content_classification": "safe" | "phishing" | "suspicious",
  "content_confidence": 0.79,
  "phi_entities": 4,
  "log_object": {
    "bucket": "sc-intel-decisions-455185968614-us-east-2",
    "key": "runs/2025/11/14/phi-test-1@example.com_222034.json"
  }
}
```

**Pipeline Stages:**
1. MIME parsing → compact structure
2. PHI detection & redaction (Comprehend Medical)
3. Content analysis (intent, tone, urgency, phishing signals)
4. Sender OSINT (domain age, LinkedIn, security.txt, typosquatting)
5. Decision agent (final reasoning with HITL hints)
6. S3 audit logging

**S3 Run Document** (full audit trail):
- Decision + reasons
- Compact email structure
- PHI detection results (entities, model version)
- Content analysis (classification, confidence, signals)
- Sender intel (risk score, features, OSINT data)
- HITL status (required/optional, actor, verdict)
- Decision agent reasoning

---

### 1.2 Frontend Current State

**Technology Stack:**
- Vanilla HTML/CSS/JavaScript (no frameworks)
- Express.js backend proxy (`server.js`)
- localStorage for state persistence
- Hardcoded email samples in HTML

**Current API Integration:**
```javascript
// File: server.js:23
POST /api/analyze
  → Proxies to process.env.AWS_LAMBDA_ENDPOINT
  → Simple email classifier (NOT sender-intel-controller)
  → Input: { emailContent, context }
  → Output: { success, data }
```

**Email Data Model** (frontend):
```javascript
// File: index.html:1412
{
  id: 'email1',
  sender: 'Lab Results System',
  subject: 'Lab Results: Patient #2387',
  timestamp: '2 hours ago',
  labels: ['Urgent', 'Suspicious'],
  confidence: 0.67,
  status: 'suspicious' | 'safe' | 'reported' | 'released',
  patient: { name, mrn, dob },
  content: '...',
  // NO backend fields: risk, phi_entities, sender_intel, decision_reasons, etc.
}
```

**Dashboards:**
1. **Nurse View** (`index.html`) - Reviews suspicious emails, reports to IT
2. **IT Admin View** (`it-admin-view.html`) - Investigates reported emails
3. **Lead View** (`lead-view.html`) - Approves/rejects email releases
4. **Analytics** (`demo-combined.html`) - Shift tracking, incident logs

**Workflow:**
```
Nurse → Reports suspicious email → localStorage
  ↓
IT Admin → Reviews report → Decides (quarantine/release)
  ↓
Lead → Approves release → Email marked as released
```

---

## 2. Integration Gap Analysis

### 2.1 Missing Data Flow

**Current Flow (Simplified):**
```
Frontend email (hardcoded)
  ↓
/api/analyze (simple classifier)
  ↓
{ classification, confidence }
  ↓
Display in UI
```

**Desired Flow (Full Backend):**
```
Raw MIME email source
  ↓
Frontend → /api/analyze-email
  ↓
sender-intel-controller Lambda
  ↓
MIME parse → PHI → Content → Sender Intel → Decision Agent
  ↓
{
  decision, risk, classification, confidence,
  phi_entities, sender_intel, decision_reasons,
  hitl, log_object
}
  ↓
S3 run document (audit trail)
  ↓
Frontend displays ALL data
```

### 2.2 Data Mapping Gaps

| Backend Field | Frontend Equivalent | Status |
|--------------|---------------------|--------|
| `decision` | `status` (partially) | ❌ Not mapped |
| `risk` | - | ❌ Missing |
| `content_classification` | `labels[]` (partially) | ⚠️ Simplified |
| `content_confidence` | `confidence` | ✅ Exists |
| `phi_entities` | - | ❌ Missing |
| `sender_intel.features` | - | ❌ Missing |
| `decision_reasons[]` | `rationale` (single string) | ⚠️ Simplified |
| `hitl.status` | - | ❌ Missing |
| `compact.from.addr` | `sender` (display name) | ⚠️ Different format |
| `compact.subject` | `subject` | ✅ Exists |
| `compact.message_id` | - | ❌ Missing |

### 2.3 Missing Features

**Backend Capabilities NOT in Frontend:**

1. **Sender Intelligence Display**
   - Domain age, RDAP info
   - LinkedIn presence
   - security.txt detection
   - Typosquatting analysis
   - Whitelist hits
   - Risk score breakdown

2. **PHI Detection**
   - Entity count
   - Redacted content view
   - Model version tracking

3. **Content Analysis Details**
   - Intent classification
   - Tone analysis
   - Urgency level
   - Phishing signal scores
   - Reasoning list

4. **Decision Agent Insights**
   - Multi-factor reasoning
   - HITL recommendations
   - Signal aggregation

5. **Audit Trail**
   - S3 run document links
   - Full execution history
   - Elapsed time metrics

---

## 3. Integration Recommendations

### 3.1 Backend API Endpoints (Add to `server.js`)

#### **Recommendation 1: Main Email Analysis Endpoint**

**New Endpoint:** `POST /api/email/analyze`

**Purpose:** Replace `/api/analyze` with full backend integration

**Request:**
```json
{
  "mime_raw": "From: alice@hospital.org\r\nTo: ...",
  "source": "nurse_inbox" // optional context
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "decision": "QUARANTINE",
    "risk": 10,
    "content_classification": "safe",
    "content_confidence": 0.79,
    "phi_entities": 4,
    "log_object": {
      "bucket": "sc-intel-decisions-...",
      "key": "runs/2025/11/14/..."
    },
    "sender_intel": {
      "features": { ... },
      "risk": 10,
      "ids": { ... }
    },
    "decision_reasons": [
      "Sender-intel risk score is high (10.0).",
      "4 PHI entities detected; route to HITL for careful review."
    ],
    "hitl": {
      "status": "required",
      "actor": "",
      "verdict": "",
      "notes": ""
    }
  }
}
```

**Implementation Notes:**
- Call `sender-intel-controller` Lambda via AWS SDK
- Pass MIME email directly (no transformation)
- Return full response structure
- Handle errors gracefully

---

#### **Recommendation 2: S3 Run Document Retrieval**

**New Endpoint:** `GET /api/email/run-document/:messageId`

**Purpose:** Fetch full audit trail from S3

**Response:**
```json
{
  "success": true,
  "data": {
    "version": 1,
    "timestamp": "2025-11-14T22:20:34Z",
    "decision": "QUARANTINE",
    "decision_reasons": [...],
    "compact": { ... },
    "phi": { ... },
    "content": { ... },
    "sender_intel": { ... },
    "decision_agent": { ... },
    "hitl": { ... },
    "elapsed_ms": 4244
  }
}
```

**Implementation Notes:**
- Requires AWS SDK S3 client
- Look up by message ID or S3 key
- Permissions needed: `s3:GetObject` on decisions bucket

---

#### **Recommendation 3: HITL Workflow Endpoint**

**New Endpoint:** `POST /api/email/hitl`

**Purpose:** Record human decisions on quarantined emails

**Request:**
```json
{
  "message_id": "phi-test-1@example.com",
  "actor": "IT Admin John",
  "verdict": "release" | "quarantine",
  "notes": "Confirmed legitimate after sender verification"
}
```

**Implementation:**
- Update S3 run document with HITL data
- Optionally trigger SNS/SQS notification
- Log decision in DynamoDB (if you have audit table)

---

#### **Recommendation 4: Batch Email Ingestion**

**New Endpoint:** `POST /api/email/ingest`

**Purpose:** Replace hardcoded emails with real email data

**Request:**
```json
{
  "emails": [
    { "mime_raw": "..." },
    { "mime_raw": "..." }
  ]
}
```

**Implementation:**
- Process multiple emails in parallel
- Store results in database (recommended: DynamoDB or RDS)
- Return summary: { processed: 10, quarantined: 3, allowed: 7 }

---

### 3.2 Frontend Dashboard Enhancements

#### **Enhancement 1: Sender Intelligence Panel**

**Location:** Email detail view (all dashboards)

**New UI Section:**
```html
<div class="sender-intel-panel">
  <h3>Sender Intelligence</h3>
  <div class="risk-score-badge">Risk: 10 / 100</div>

  <table class="intel-table">
    <tr><td>Domain Age</td><td>2000-12-13 (24 years)</td></tr>
    <tr><td>LinkedIn Presence</td><td>❌ No</td></tr>
    <tr><td>security.txt</td><td>❌ No</td></tr>
    <tr><td>Typosquatting</td><td>✅ No match</td></tr>
    <tr><td>Whitelist</td><td>N/A</td></tr>
  </table>

  <div class="risk-notes">
    <h4>Risk Factors:</h4>
    <ul>
      <li>No security.txt</li>
      <li>No LinkedIn org page</li>
    </ul>
  </div>
</div>
```

**Data Source:** `response.sender_intel.features`

---

#### **Enhancement 2: PHI Detection Panel**

**Location:** Email detail view (Nurse & IT Admin dashboards)

**New UI Section:**
```html
<div class="phi-panel">
  <h3>Protected Health Information (PHI)</h3>
  <div class="phi-count-badge">
    <span class="count">4</span> PHI entities detected
  </div>

  <div class="phi-warning">
    ⚠️ This email contains patient data. Handle according to HIPAA guidelines.
  </div>

  <div class="phi-details">
    <p>Model: Comprehend Medical v1.1.0</p>
    <p>Detection confidence: High</p>
  </div>

  <button class="view-redacted-btn">View Redacted Version</button>
</div>
```

**Data Source:** `response.phi_entities`, `response.log_object` (fetch run doc for redacted content)

---

#### **Enhancement 3: Content Analysis Panel**

**Location:** Email detail view (all dashboards)

**New UI Section:**
```html
<div class="content-analysis-panel">
  <h3>Content Analysis</h3>

  <div class="classification-badge">
    Classification: <span class="badge-safe">Safe</span>
    Confidence: <span class="confidence">79%</span>
  </div>

  <table class="analysis-table">
    <tr><td>Intent</td><td>Informational</td></tr>
    <tr><td>Tone</td><td>Neutral</td></tr>
    <tr><td>Urgency</td><td>Routine</td></tr>
  </table>

  <div class="phishing-signals">
    <h4>Phishing Signals:</h4>
    <ul>
      <li>Credential Language: ❌ (score: 0.35)</li>
      <li>Urgency Language: ✅ (score: 0.00)</li>
      <li>Manipulative Tone: ✅ (score: 0.00)</li>
      <li>Suspicious Link: ✅ (score: 0.00)</li>
    </ul>
  </div>

  <div class="reasoning">
    <h4>Reasoning:</h4>
    <ol>
      <li>Body contains routine informational content</li>
      <li>No urgency or threat language detected</li>
      <li>Neutral tone throughout</li>
    </ol>
  </div>
</div>
```

**Data Source:** `response.content` (from run document)

---

#### **Enhancement 4: Decision Reasoning Panel**

**Location:** IT Admin & Lead dashboards

**New UI Section:**
```html
<div class="decision-panel">
  <h3>AI Decision: <span class="decision-quarantine">QUARANTINE</span></h3>

  <div class="decision-reasons">
    <h4>Reasons:</h4>
    <ol>
      <li>Sender-intel risk score is high (10.0).</li>
      <li>4 PHI entities detected; route to HITL for careful review.</li>
    </ol>
  </div>

  <div class="hitl-recommendation">
    <h4>Human Review: <span class="hitl-required">Required</span></h4>
    <p>This email requires human verification before final decision.</p>

    <div class="hitl-action-buttons">
      <button class="btn-approve">Approve & Release</button>
      <button class="btn-reject">Confirm Quarantine</button>
    </div>

    <textarea placeholder="Add notes for audit trail..."></textarea>
  </div>
</div>
```

**Data Source:** `response.decision`, `response.decision_reasons`, `response.hitl`

---

#### **Enhancement 5: Audit Trail Panel**

**Location:** All dashboards (email detail view)

**New UI Section:**
```html
<div class="audit-trail-panel">
  <h3>Audit Trail</h3>

  <div class="audit-timeline">
    <div class="audit-item">
      <span class="timestamp">2025-11-14 22:20:34 UTC</span>
      <span class="event">Email analyzed by AI pipeline</span>
      <span class="duration">4.2s</span>
    </div>

    <div class="audit-item">
      <span class="timestamp">2025-11-14 22:21:05 UTC</span>
      <span class="event">Reported by Nurse Li</span>
    </div>

    <div class="audit-item">
      <span class="timestamp">2025-11-14 22:22:15 UTC</span>
      <span class="event">Reviewed by IT Admin John</span>
      <span class="decision">Quarantine confirmed</span>
    </div>
  </div>

  <div class="s3-document-link">
    <a href="#" onclick="viewRunDocument()">
      📄 View Full Run Document (S3)
    </a>
  </div>
</div>
```

**Data Source:** `response.log_object`, localStorage events, backend API for S3 retrieval

---

### 3.3 Email Data Model Updates

**Recommended Enhanced Model:**
```javascript
{
  // Existing fields
  id: 'email1',
  sender: 'alice@hospital.org',
  subject: 'Lab Results: Patient #2387',
  timestamp: '2025-10-30T17:00:00+00:00',
  content: '...',

  // NEW: Backend integration fields
  mime_raw: 'From: alice@hospital.org\r\n...',  // For backend submission
  message_id: 'phi-test-1@example.com',

  // AI Decision fields
  decision: 'QUARANTINE',  // ALLOW | QUARANTINE
  risk: 10,                // 0-100
  content_classification: 'safe',  // safe | phishing | suspicious
  content_confidence: 0.79,

  // PHI fields
  phi_entities: 4,
  phi_model_version: '1.1.0',

  // Sender intel
  sender_intel: {
    risk: 10,
    features: {
      'domain.registered_iso': '2000-12-13T11:32:50.762Z',
      'linkedin.presence': false,
      'securitytxt.present': false,
      'typosquatting.suspect': false,
      'whitelist.hit': null
    },
    risk_notes: [
      'no security.txt',
      'no LinkedIn org page'
    ]
  },

  // Content analysis
  content_analysis: {
    intent: 'informational',
    tone: 'neutral',
    urgency: 'routine',
    signals: {
      credential_language: false,
      urgency_language: false,
      manipulative_tone: false,
      suspicious_link: false
    },
    reasoning: [
      'Body contains routine informational content',
      'No urgency or threat language detected'
    ]
  },

  // Decision reasoning
  decision_reasons: [
    'Sender-intel risk score is high (10.0).',
    '4 PHI entities detected; route to HITL for careful review.'
  ],

  // HITL workflow
  hitl: {
    status: 'required',  // required | optional | completed
    actor: 'IT Admin John',
    verdict: 'release',  // release | quarantine
    notes: 'Confirmed legitimate after sender verification',
    timestamp: '2025-11-14T22:22:15Z'
  },

  // Audit trail
  log_object: {
    bucket: 'sc-intel-decisions-455185968614-us-east-2',
    key: 'runs/2025/11/14/phi-test-1@example.com_222034.json'
  },

  elapsed_ms: 4244,

  // Existing workflow fields
  status: 'reported',  // suspicious | safe | reported | released
  reportedBy: 'Nurse Li',
  reportedTime: '2025-11-14T22:21:05Z',
  patient: { name: 'Jane Doe', mrn: '2387', dob: '05/15/1982' }
}
```

---

### 3.4 State Management Updates

**Current:** localStorage for workflow state only

**Recommended:**
1. **Keep localStorage** for client-side workflow (reported/released status)
2. **Add backend persistence** for email data and decisions
3. **Sync on page load**: Fetch emails from backend API instead of hardcoded

**New Flow:**
```javascript
// On page load
async function loadEmails() {
  try {
    const response = await fetch('/api/emails');
    const { emails } = await response.json();

    // Merge with localStorage workflow state
    emails.forEach(email => {
      const localState = localStorage.getItem(`emailState_${email.id}`);
      if (localState) {
        email.status = JSON.parse(localState).status;
      }
    });

    renderEmails(emails);
  } catch (error) {
    console.error('Failed to load emails:', error);
    // Fallback to hardcoded emails
  }
}
```

---

### 3.5 HITL Workflow Integration

**Current Workflow (Frontend Only):**
```
Nurse reports → localStorage → IT Admin reviews → Lead approves
```

**Enhanced Workflow (Backend Integrated):**
```
Email arrives
  ↓
Backend AI Analysis
  ↓
decision = QUARANTINE
hitl.status = "required"
  ↓
Nurse Dashboard (shows AI decision + HITL flag)
  ↓
Nurse reports to IT Admin
  ↓
IT Admin reviews (sees full sender intel, PHI, content analysis)
  ↓
IT Admin makes decision (approve/reject)
  ↓
POST /api/email/hitl (records human decision)
  ↓
S3 run document updated
  ↓
Lead approves (if needed)
  ↓
Email released or quarantined
  ↓
Audit trail complete
```

**UI Changes Needed:**
1. **Nurse View:** Show AI decision badge + "HITL Required" indicator
2. **IT Admin View:** Add HITL action buttons + notes field
3. **Lead View:** Show AI vs. Human decision comparison
4. **All Views:** Display full audit trail from S3

---

## 4. Backend Enhancements (Optional)

### 4.1 Add Email Ingestion Lambda

**Purpose:** Receive emails from real email sources (SES, SMTP relay, etc.)

**New Lambda:** `email-ingestion-lambda`

**Flow:**
```
AWS SES Rule
  ↓
S3 (raw email storage)
  ↓
S3 Event → email-ingestion-lambda
  ↓
sender-intel-controller (analysis)
  ↓
DynamoDB (email metadata + decision)
  ↓
SNS notification → Frontend API
```

**Benefits:**
- Real email processing (not hardcoded)
- Automatic analysis on arrival
- Scales to handle volume
- Frontend just queries DynamoDB for email list

---

### 4.2 Add DynamoDB Table for Email Metadata

**Purpose:** Store email list and decisions (faster than S3 for frontend queries)

**Table:** `healthcare-email-decisions`

**Schema:**
```
Primary Key: message_id (String)
Sort Key: timestamp (String)

Attributes:
- sender
- subject
- decision
- risk
- phi_entities
- status (suspicious/reported/released)
- hitl_status
- s3_run_document_key
- created_at
- updated_at
```

**Frontend Benefit:**
- `GET /api/emails` queries DynamoDB (fast)
- Click email → fetch full run doc from S3 (on demand)

---

### 4.3 Add API Gateway for Direct Lambda Access

**Current:** Frontend → Express → Lambda

**Recommended:** Frontend → API Gateway → Lambda (optional, for better scaling)

**Benefits:**
- Removes Express bottleneck
- Native AWS authentication (IAM/Cognito)
- Better monitoring (CloudWatch)
- Cost-effective at scale

**Trade-off:**
- More complex setup
- Requires CORS configuration
- Frontend needs AWS SDK or signed requests

---

## 5. Integration Phases (Recommended Rollout)

### Phase 1: Connect Full Backend (Week 1)
- [ ] Add `POST /api/email/analyze` endpoint to server.js
- [ ] Call `sender-intel-controller` Lambda
- [ ] Display basic backend response in frontend
- [ ] Test with sample MIME emails

**Deliverable:** Frontend can analyze emails using full backend

---

### Phase 2: Display Rich Data (Week 2)
- [ ] Add Sender Intelligence panel to email detail view
- [ ] Add PHI Detection panel
- [ ] Add Content Analysis panel
- [ ] Add Decision Reasoning panel

**Deliverable:** All backend data visible in UI

---

### Phase 3: HITL Workflow (Week 3)
- [ ] Add `POST /api/email/hitl` endpoint
- [ ] Add HITL action buttons to IT Admin view
- [ ] Update S3 run documents with human decisions
- [ ] Add audit trail panel

**Deliverable:** Human decisions recorded and visible

---

### Phase 4: Email Ingestion (Week 4)
- [ ] Add `POST /api/email/ingest` endpoint
- [ ] Create DynamoDB table for email metadata
- [ ] Add `GET /api/emails` endpoint (fetch from DB)
- [ ] Remove hardcoded emails from HTML
- [ ] Load emails dynamically on page load

**Deliverable:** Real email data flow (not hardcoded)

---

### Phase 5: S3 Integration (Week 5)
- [ ] Add `GET /api/email/run-document/:messageId` endpoint
- [ ] Add AWS SDK S3 client to server.js
- [ ] Add "View Full Run Document" button in UI
- [ ] Display full audit trail from S3

**Deliverable:** Complete audit trail access

---

### Phase 6: Production Enhancements (Week 6+)
- [ ] Add email ingestion Lambda (SES integration)
- [ ] Set up DynamoDB for email storage
- [ ] Add API Gateway (optional)
- [ ] Add authentication (Cognito or custom)
- [ ] Add WebSocket for real-time updates
- [ ] Add metrics dashboard (CloudWatch)

**Deliverable:** Production-ready system

---

## 6. Environment Configuration Needed

### 6.1 Add to `.env` file

```bash
# AWS Configuration
AWS_REGION=us-east-2
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key

# Lambda Endpoints
SENDER_INTEL_CONTROLLER_URL=https://your-lambda-url.execute-api.us-east-2.amazonaws.com/prod
MIME_EXTRACT_LAMBDA=mime_extract_lambda
INTEL_LAMBDA=sc-intel
PHI_SCRUBBER_LAMBDA=phi_scrubber_lambda
CONTEXT_ANALYZER_LAMBDA=context_analyzer_lambda
DECISION_AGENT_LAMBDA=decision_agent_lambda

# S3 Configuration
S3_DECISIONS_BUCKET=sc-intel-decisions-455185968614-us-east-2
S3_DECISIONS_PREFIX=runs

# DynamoDB Configuration (if added)
DYNAMODB_EMAIL_TABLE=healthcare-email-decisions

# OpenRouter (existing)
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

### 6.2 IAM Permissions Needed (for Express backend)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "lambda:InvokeFunction"
      ],
      "Resource": [
        "arn:aws:lambda:us-east-2:455185968614:function:sender-intel-controller"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": [
        "arn:aws:s3:::sc-intel-decisions-455185968614-us-east-2/runs/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:Query",
        "dynamodb:Scan",
        "dynamodb:UpdateItem"
      ],
      "Resource": [
        "arn:aws:dynamodb:us-east-2:455185968614:table/healthcare-email-decisions"
      ]
    }
  ]
}
```

---

## 7. Testing Strategy

### 7.1 Unit Tests

**Test Email Sources:**
- `/home/user/healthcare-email-defense/data/synthetic_emails.json` (56 emails)
- Convert to MIME format for backend testing

**Test Cases:**
1. **Safe email** → decision: ALLOW, low risk
2. **Phishing email** → decision: QUARANTINE, high risk
3. **PHI email** → phi_entities > 0, HITL required
4. **High-risk sender** → sender_intel.risk > 50

### 7.2 Integration Tests

**Test Flow:**
1. Frontend submits MIME email → `/api/email/analyze`
2. Backend calls `sender-intel-controller`
3. Response contains all expected fields
4. S3 run document created
5. Frontend displays all panels correctly
6. HITL workflow updates S3 document

### 7.3 End-to-End Tests

**Scenario 1: Nurse Reports Phishing Email**
1. Email arrives (phishing attempt)
2. AI analysis: QUARANTINE, risk: 85, HITL: required
3. Nurse sees email in inbox with warning badge
4. Nurse reports to IT Admin
5. IT Admin reviews (sees sender intel, content analysis)
6. IT Admin confirms quarantine + adds notes
7. S3 document updated with human decision
8. Lead approves quarantine
9. Audit trail shows complete history

**Scenario 2: False Positive (Legitimate Email)**
1. Email arrives (legitimate but flagged)
2. AI analysis: QUARANTINE, risk: 60, HITL: required
3. IT Admin reviews
4. IT Admin overrides → RELEASE
5. Lead approves release
6. Email delivered to recipient
7. Audit trail shows AI vs. human decision

---

## 8. Cost Considerations

### Current Setup
- Express server: $5-10/mo (if hosted)
- Frontend: Static hosting (free on S3/CloudFront)
- Lambda (simple classifier): ~$0.01/analysis

### Full Backend Integration
- `sender-intel-controller`: ~$0.05/analysis (5 Lambda calls + Comprehend Medical)
- S3 storage: $0.023/GB/mo (~$2/mo for 10k emails)
- DynamoDB: $1.25/mo (1M requests)
- API Gateway: $3.50/M requests (if added)

**Estimated Total:** $50-100/mo for moderate volume (1000 emails/day)

---

## 9. Security Considerations

### 9.1 Authentication

**Current:** Simple session-based (sessionStorage)

**Recommended:**
- AWS Cognito user pools
- Role-based access (Nurse/IT Admin/Lead)
- MFA enforcement (already in UI, make it real)

### 9.2 Data Protection

**PHI Handling:**
- All PHI must be encrypted in transit (HTTPS)
- S3 bucket encryption enabled (check: sc-intel-decisions bucket)
- Access logs for audit compliance
- HIPAA compliance review needed

### 9.3 API Security

**Recommended:**
- API Gateway with IAM authentication
- Rate limiting (prevent abuse)
- Input validation (sanitize MIME emails)
- CORS configuration (restrict origins)

---

## 10. Monitoring & Observability

### 10.1 Add CloudWatch Dashboards

**Metrics to Track:**
- Email volume (per hour/day)
- Decision breakdown (ALLOW vs. QUARANTINE)
- Risk score distribution
- PHI detection rate
- HITL completion time
- Lambda execution time/errors

### 10.2 Add Alerting

**Alerts Needed:**
- High-risk email detected (risk > 80)
- PHI detected in unexpected email
- Lambda errors/timeouts
- S3 write failures
- HITL backlog > 100 emails

### 10.3 Add Audit Logging

**Log Events:**
- Email analyzed (with decision)
- HITL action taken (who, when, verdict)
- Email released/quarantined
- Configuration changes
- User logins (role-based)

---

## 11. Next Steps

### Immediate Actions (No Code Changes)
1. ✅ Review this document
2. ✅ Validate backend architecture details
3. ✅ Identify priority features for Phase 1
4. ✅ Confirm AWS credentials for Express backend
5. ✅ Test `sender-intel-controller` endpoint manually

### Before Implementation
1. 🔲 Create `.env` file with AWS credentials
2. 🔲 Test AWS SDK connection from Express server
3. 🔲 Verify IAM permissions
4. 🔲 Create sample MIME emails from synthetic dataset
5. 🔲 Design UI mockups for new panels

### Discussion Points
1. **Do you want to keep Express backend or migrate to API Gateway?**
2. **Should we add DynamoDB or query S3 directly?**
3. **What's the priority: HITL workflow or rich data display?**
4. **Do you have existing email ingestion (SES, SMTP)?**
5. **Any compliance requirements (HIPAA, SOC 2)?**

---

## 12. Summary

### Current State
✅ **Strengths:**
- Multi-role workflow well-designed
- Simple, maintainable frontend
- Backend pipeline very comprehensive

❌ **Gaps:**
- Frontend NOT connected to full backend
- Missing rich data display
- No HITL workflow integration
- Hardcoded email data
- No audit trail access

### Integration Opportunity
Your backend provides **10x more data** than your frontend displays. The integration will:
1. Show sender intelligence (domain age, LinkedIn, risk factors)
2. Display PHI detection results
3. Expose content analysis details
4. Enable HITL workflow with audit trail
5. Replace hardcoded emails with real data
6. Provide complete decision transparency

### Recommended Approach
**6-phase rollout** over 6 weeks:
- Phase 1-2: Connect backend + display rich data (2 weeks)
- Phase 3: HITL workflow (1 week)
- Phase 4: Email ingestion (1 week)
- Phase 5: S3 integration (1 week)
- Phase 6: Production enhancements (ongoing)

---

**Document Version:** 1.0
**Last Updated:** 2025-11-18
**Contact:** Review with development team before implementation
