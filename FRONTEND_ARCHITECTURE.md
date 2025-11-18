# Frontend Architecture Visual Guide

## Project Structure
```
healthcare-email-defense/
├── server.js                          # Express backend (API proxy)
├── package.json                       # Node dependencies
├── .env                              # Environment config (API keys)
│
├── Frontend HTML Views (Role-Based):
├── index.html                        # Nurse view (PRIMARY)
├── nurse-view.html                   # Nurse view (ALTERNATE)
├── it-admin-view.html                # IT Admin quarantine review
├── lead-view.html                    # Lead/Manager approval
├── demo-combined.html                # Advanced analytics dashboard
├── demo2-enhanced.html               # Enhanced IT portal
│
├── agents/                           # Backend AI agents
│   ├── email-context-analysis/       # Classification logic
│   │   ├── lambda_function.py        # AWS Lambda handler
│   │   ├── output-example.json       # Example analysis output
│   │   ├── phishing-emails.json      # Test data
│   │   └── safe-emails.json          # Test data
│   └── phi-scrubber/                 # PHI redaction agent
│
└── data/
    └── synthetic_emails.json         # 56 test emails dataset
```

---

## Frontend Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    HEALTHCARE EMAIL DEFENSE                  │
│                    Multi-Role Workflow                       │
└─────────────────────────────────────────────────────────────┘

STEP 1: NURSE REVIEWS EMAIL
┌─────────────────────────┐
│   Nurse (index.html)    │
│  - Sees hard-coded      │
│    email list           │
│  - Reviews details      │
│  - Clicks "Report"      │
└─────────────────────────┘
           ↓
    [localStorage]  ← email reported status + report data
           ↓
STEP 2: IT ADMIN REVIEWS
┌─────────────────────────────────┐
│  IT Admin (it-admin-view.html)   │
│  - Loads reported emails from    │
│    localStorage                  │
│  - Reviews + investigates        │
│  - Makes release recommendation  │
└─────────────────────────────────┘
           ↓
    [localStorage]  ← updated report status
           ↓
STEP 3: LEAD APPROVES/REJECTS
┌─────────────────────────────────┐
│   Lead (lead-view.html)          │
│  - Reviews quarantine queue      │
│  - Approves release OR           │
│  - Keeps quarantined             │
│  - Logs decision in audit trail  │
└─────────────────────────────────┘
           ↓
    [localStorage]  ← final decision + audit trail
           ↓
FINAL STATE: Secure Decision Logged
- Status: 'reported' → 'released'
- Audit: All actions tracked
- Patient: Context preserved
```

---

## Component Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                      FRONTEND COMPONENTS                         │
└──────────────────────────────────────────────────────────────────┘

AUTHENTICATION LAYER
├── Login Form Component
│   └─ Username/Password input
├── MFA Component
│   └─ 6-digit code input with auto-focus
├── Smart Card Component
│   ├─ Card slot animation
│   ├─ Detection message
│   └─ User info display
└── PIN Component
    └─ 6-digit code input

EMAIL DISPLAY LAYER
├── Email List Component
│   ├─ Folder panel (sidebar)
│   ├─ Email list (scrollable)
│   └─ Count badges
├── Email Detail Component
│   ├─ Tabs: Message | Patient | Audit
│   ├─ Full email content
│   ├─ Patient context (MRN, DOB, Encounter)
│   ├─ Detection rationale
│   └─ Action buttons
└── Email Card Component
    ├─ Sender + timestamp
    ├─ Subject
    ├─ Patient info (if available)
    └─ Status labels

ACTION LAYER
├── Report Button
│   └─ Redirects to IT Admin view
├── Release Button
│   └─ Shows confirmation modal
├── Keep Quarantined Button
│   └─ Updates status in localStorage
└── Reset Demo Button
    └─ Clears all localStorage data

DASHBOARD LAYER (demo-combined.html)
├── Shift Display
├── Incident Log Table
├── System Health Monitor
├── Email Generator
└── Activity History
```

---

## Data Model Relationships

```
┌─────────────────────────────────────────────────────────────┐
│                    EMAIL OBJECT                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  id: "email1"                                              │
│  sender: "Lab Results System"                              │
│  subject: "Lab Results: Patient #2387"                     │
│  status: "suspicious" | "safe" | "reported" | "released"   │
│  labels: ['Urgent', 'Suspicious', 'Reported']              │
│  read: boolean                                              │
│  confidence: 0.87                                           │
│  rationale: "Why flagged..."                                │
│                                                             │
│  ├─ PATIENT CONTEXT                                        │
│  │  ├─ patient.name: "Jane Doe"                            │
│  │  ├─ patient.mrn: "2387"                                 │
│  │  └─ patient.dob: "05/15/1982"                           │
│  │                                                         │
│  ├─ ENCOUNTER INFO                                         │
│  │  └─ encounter: "ER Visit 10/29/2025"                    │
│  │                                                         │
│  ├─ WORKFLOW METADATA                                      │
│  │  ├─ reportedBy: "Nurse Li"                              │
│  │  ├─ reportedTime: "2024-11-18T15:30:00Z"                │
│  │  ├─ releasedBy: "Dr. Chen"                              │
│  │  └─ releasedTime: "2024-11-18T15:45:00Z"                │
│  │                                                         │
│  └─ ANALYSIS DATA                                          │
│     ├─ intent: "credential_request" | "financial_action"   │
│     ├─ tone: "manipulative" | "friendly" | "professional"  │
│     └─ signals: { credential: boolean, urgency: boolean }  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## State Management Flow

```
┌───────────────────────────────────────────────────────────┐
│             MULTI-LAYER STATE ARCHITECTURE               │
└───────────────────────────────────────────────────────────┘

LAYER 1: BROWSER SESSION (sessionStorage)
┌──────────────────────────────────────────┐
│ sessionStorage                           │
├──────────────────────────────────────────┤
│ .authenticated: "true"                   │
│ .username: "Nurse Li"                    │
│ .role: "nurse" | "itAdmin" | "lead"     │
│ .mfaCode: "123456"                       │
│ .pendingUser: { name, id, dept, role }   │
└──────────────────────────────────────────┘
         ↓ (Used during login flow)
         ↓ (Cleared on logout)

LAYER 2: PERSISTENT BROWSER (localStorage)
┌──────────────────────────────────────────┐
│ localStorage                             │
├──────────────────────────────────────────┤
│ .emailState: {                           │
│   'email1': { status, labels, read },    │
│   'email2': { ... }                      │
│ }                                        │
│                                          │
│ .emailReport_email1: {                   │
│   status, reportedBy, reportedTime,      │
│   releasedBy, releasedTime               │
│ }                                        │
└──────────────────────────────────────────┘
         ↓ (Survives page reload)
         ↓ (Persists across sessions)

LAYER 3: IN-MEMORY (Page Variables)
┌──────────────────────────────────────────┐
│ Page Variables                           │
├──────────────────────────────────────────┤
│ let emails = [...]                       │
│ let currentFolder = 'All'                │
│ let selectedEmailId = null               │
│ let currentUser = null                   │
│ let analysisResults = {}                 │
└──────────────────────────────────────────┘
         ↓ (Lost on page reload)
         ↓ (Reloaded from localStorage)

LAYER 4: DOM STATE (CSS Classes)
┌──────────────────────────────────────────┐
│ DOM Rendering                            │
├──────────────────────────────────────────┤
│ .login-mode / .view-mode                │
│ .email-card.selected                    │
│ .email-card.suspicious-urgent           │
│ .label.urgent / .label.suspicious       │
│ .label.reported / .label.released       │
└──────────────────────────────────────────┘
         ↓ (Reflects current UI state)
         ↓ (Updated by JavaScript)
```

---

## API Integration Points

```
┌───────────────────────────────────────────────────────────┐
│            EXPRESS BACKEND (server.js)                    │
├───────────────────────────────────────────────────────────┤
│  PORT: 3000 (or env PORT)                                │
│  Framework: Express.js                                   │
└───────────────────────────────────────────────────────────┘

ENDPOINT: GET /
├─ Serves static HTML files
├─ Entry point: index.html
└─ Also serves: .html, .css, .js files

ENDPOINT: GET /api/config
├─ Returns: { openrouterApiKey: string }
└─ Used by: Frontend for optional API key retrieval

ENDPOINT: POST /api/analyze
├─ Request: { emailContent: string, context?: string }
├─ Proxy to: AWS Lambda (via AWS_LAMBDA_ENDPOINT)
├─ Timeout: 30 seconds
├─ Response: { success: boolean, data: object, error?: string }
└─ Used by: demo-combined.html for email analysis

ENDPOINT: GET /api/health
├─ Returns: { status, timestamp, lambdaConfigured }
└─ Used by: Health check before analysis

┌───────────────────────────────────────────────────────────┐
│          AWS LAMBDA (Backend Inference)                   │
├───────────────────────────────────────────────────────────┤
│ Environment: AWS_LAMBDA_ENDPOINT                          │
│ Function: Email Classification Agent                      │
│ Language: Python (lambda_function.py)                    │
└───────────────────────────────────────────────────────────┘

Lambda Handler receives:
├─ emailContent: Full email text
├─ context: "general" (default)
└─ Returns: Analysis with classification + reasoning

Analysis Output:
├─ confidence_final: 0-1 score
├─ classification: "safe" | "phishing" | "suspicious"
├─ intent: "credential_request" | "financial_action" | etc.
├─ tone: "manipulative" | "friendly" | "professional"
├─ reasoning: Array of explanation strings
└─ signals: Feature detection results

┌───────────────────────────────────────────────────────────┐
│        OPENROUTER API (Optional LLM)                      │
├───────────────────────────────────────────────────────────┤
│ Environment: OPENROUTER_API_KEY                           │
│ Models: Alibaba Tongyi, WizardLM, Meta Llama             │
│ Purpose: AI-based email analysis                          │
│ Used by: demo-combined.html (optional)                    │
└───────────────────────────────────────────────────────────┘
```

---

## Workflow State Diagram

```
┌─────────────────┐
│   LOGIN PAGE    │
│                 │
│ username/pwd    │
└────────┬────────┘
         ↓
┌─────────────────┐
│ GENERATE MFA    │
│                 │
│ 6-digit code    │
└────────┬────────┘
         ↓
┌─────────────────┐
│  ENTER MFA      │
│                 │
│ Verify code     │
└────────┬────────┘
         ↓
┌─────────────────────────────────────────┐
│   SET SESSION STORAGE                   │
│                                         │
│ authenticated: true                     │
│ username: "User"                        │
│ role: "nurse" | "itAdmin" | "lead"     │
└────────┬────────────────────────────────┘
         ↓
    ┌────────────────────┐
    │  ROLE CHECK        │
    └────┬───────┬───┬───┘
         │       │   │
    ┌────▼──┐ ┌─▼──┴──┐ ┌──▼──┐
    │ NURSE │ │ IT ADM│ │LEAD │
    └────┬──┘ └─┬─────┘ └──┬──┘
         │      │         │
         ↓      ↓         ↓
    ┌────────────────────────────┐
    │  EMAIL DASHBOARD          │
    │  (role-specific view)      │
    │  ├─ See hard-coded emails │
    │  ├─ Read/review            │
    │  └─ Take action            │
    └────┬────────────┬──────┬───┘
         │            │      │
    ┌────▼──┐ ┌──────▼──┐ ┌─▼────┐
    │REPORT │ │RELEASE  │ │QUARANTINE
    │  →    │ │  →      │ │  →
    │ IT    │ │ LEAD    │ │ KEEP
    └───────┘ └─────────┘ └──────┘
         ↓
    ┌────────────────────┐
    │ localStorage       │
    │ Updated Status     │
    │ + Audit Trail      │
    └────────────────────┘
         ↓
    WORKFLOW COMPLETE
```

---

## Key Integration Points for New Features

```
IF YOU WANT TO ADD:                    MODIFY:
─────────────────────────────────────────────────────────────
Real user authentication         → Replace sessionStorage with API
Database persistence             → Add /api/emails, /api/reports
Email filtering/search           → Add getFilteredEmails() logic
Real API data instead of         → Replace hard-coded emails
hard-coded emails                  array with fetch() call
Notification system              → Add WebSocket or polling
Role-based UI elements           → Add role checks in render*()
New email analysis fields        → Update emailObject schema
Bulk actions                     → Add checkbox + bulk handlers
Export/reports                   → Add /api/export endpoint
Real authentication integration  → Replace login form validation
TypeScript support               → Add tsconfig, migrate .js to .ts
Component library (React)        → Extract HTML to JSX components
State management (Redux)         → Implement store + actions
```

---

## File Sizes & Complexity

```
FILE                    SIZE    LINES   COMPONENTS
─────────────────────────────────────────────────────
index.html              63KB    1930    Complex
nurse-view.html         64KB    1952    Complex
it-admin-view.html      29KB    818     Medium
lead-view.html          66KB    1990    Complex
demo-combined.html      69KB    1536    Very Complex
demo2-enhanced.html     71KB    1841    Very Complex
test-login-reset.html   5KB     154     Simple
server.js               3KB     124     Simple
package.json            0.4KB   20      Simple
```

---

## Browser APIs Used

```
Fetch API
├─ fetch() for HTTP requests
└─ async/await for promises

Web Storage API
├─ localStorage (persistent)
│  └─ emailState, emailReport_*
├─ sessionStorage (session)
│  └─ authenticated, username, role, mfaCode
└─ Both use JSON serialization

DOM API
├─ querySelector/querySelectorAll
├─ addEventListener
├─ classList manipulation
├─ innerHTML updates (template literals)
└─ getElementById for dynamic updates

CSS API
├─ CSS Variables (--primary-gradient, etc.)
├─ Flexbox layout
├─ CSS Grid (some components)
└─ Animations & transitions

Window API
├─ window.location.href (page navigation)
├─ window.addEventListener (DOMContentLoaded)
└─ setInterval/setTimeout

Form API
├─ Form submission handlers
├─ Input validation
├─ Regular expressions
└─ Event delegation
```

