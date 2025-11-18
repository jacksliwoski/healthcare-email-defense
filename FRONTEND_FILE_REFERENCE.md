# Frontend File Reference - Absolute Paths

## Key Frontend Files (Absolute Paths)

### Main Application Files
```
/home/user/healthcare-email-defense/index.html
├─ Primary nurse/clinical staff interface
├─ Lines: 1930
├─ Size: 63KB
└─ Contains: Login, MFA, email dashboard, reporting workflow

/home/user/healthcare-email-defense/nurse-view.html
├─ Alternate nurse view (same functionality as index.html)
├─ Lines: 1952
├─ Size: 64KB
└─ For testing different layouts

/home/user/healthcare-email-defense/it-admin-view.html
├─ IT Administrator quarantine review interface
├─ Lines: 818
├─ Size: 29KB
└─ Features: PIN + MFA auth, reported email review

/home/user/healthcare-email-defense/lead-view.html
├─ Department Lead/Manager approval dashboard
├─ Lines: 1990
├─ Size: 66KB
└─ Features: Quarantine review, release decisions, audit trail

/home/user/healthcare-email-defense/demo-combined.html
├─ Advanced analytics dashboard
├─ Lines: 1536
├─ Size: 69KB
└─ Features: Shift tracking, incident logging, AI analysis, email generator

/home/user/healthcare-email-defense/demo2-enhanced.html
├─ Enhanced IT portal variant
├─ Lines: 1841
├─ Size: 71KB
└─ Features: Similar to demo-combined.html
```

### Backend/Server Files
```
/home/user/healthcare-email-defense/server.js
├─ Express.js backend server
├─ Lines: 124
├─ Size: 3KB
├─ Port: 3000 (or process.env.PORT)
└─ Features: Static file serving, /api/config, /api/analyze, /api/health

/home/user/healthcare-email-defense/package.json
├─ Node.js dependencies configuration
├─ Key dependencies: express, dotenv, node-fetch
└─ Scripts: start, dev

/home/user/healthcare-email-defense/.env
├─ Environment configuration (TEMPLATE: .env.example)
├─ Required variables:
│  ├─ OPENROUTER_API_KEY (for LLM analysis)
│  ├─ AWS_LAMBDA_ENDPOINT (for classification)
│  └─ PORT (optional, defaults to 3000)
└─ NOTE: Not committed to git (in .gitignore)
```

### Configuration & Documentation
```
/home/user/healthcare-email-defense/.env.example
├─ Template for environment variables
└─ Copy to .env and fill in values

/home/user/healthcare-email-defense/README.md
├─ Main project documentation
└─ Setup instructions and architecture overview

/home/user/healthcare-email-defense/FRONTEND_ANALYSIS.md ← NEW
├─ Comprehensive frontend codebase analysis
├─ 10 detailed sections
└─ Everything you need to understand the frontend

/home/user/healthcare-email-defense/FRONTEND_ARCHITECTURE.md ← NEW
├─ Visual diagrams and flow charts
├─ Component architecture
├─ State management patterns
└─ Integration point reference
```

### Data & Test Files
```
/home/user/healthcare-email-defense/data/synthetic_emails.json
├─ 56 sample healthcare emails
├─ Mix of: safe, phishing, and suspicious emails
├─ Includes healthcare-specific terminology
└─ Used for testing email classification

/home/user/healthcare-email-defense/agents/email-context-analysis/lambda_function.py
├─ AWS Lambda handler for email classification
├─ Language: Python
├─ Features: Pattern detection, confidence scoring, reasoning
└─ Output: JSON with classification, intent, tone, signals

/home/user/healthcare-email-defense/agents/email-context-analysis/output-example.json
├─ Example output from lambda_function.py
├─ Shows: confidence_final, classification, reasoning, signals
└─ Reference for API response format

/home/user/healthcare-email-defense/agents/email-context-analysis/phishing-emails.json
├─ Test dataset: Phishing email examples
└─ Used for validation

/home/user/healthcare-email-defense/agents/email-context-analysis/safe-emails.json
├─ Test dataset: Safe email examples
└─ Used for validation

/home/user/healthcare-email-defense/agents/phi-scrubber/lambda_function.py
├─ AWS Lambda handler for PHI redaction
├─ Language: Python
└─ Purpose: Remove Protected Health Information from emails
```

---

## Key Data Structures in Frontend

### Email Object (Hard-coded in index.html, line ~1412)
Location: `/home/user/healthcare-email-defense/index.html:1412`
```javascript
{
  id: string,
  sender: string,
  to: string,
  subject: string,
  timestamp: string,
  labels: string[],
  confidence: number,
  rationale: string,
  status: 'suspicious' | 'safe' | 'reported' | 'released',
  read: boolean,
  requiresCosign: boolean,
  folder: string,
  patient: { name, mrn, dob },
  encounter: string,
  attachments: string[],
  actionRequired: string,
  content: string,
  reportedBy?: string,
  reportedTime?: string,
  releasedBy?: string,
  releasedTime?: string,
  domainReputation?: string
}
```

### Report Data (localStorage)
Storage location: `localStorage.emailReport_${emailId}`
```javascript
{
  status: 'reported' | 'released',
  notifiedRoles: string[],
  reportedBy: string,
  reportedTime: ISO string,
  emailId: string,
  emailSubject: string,
  emailSender: string,
  releasedBy?: string,
  releasedTime?: ISO string
}
```

---

## Directory Structure

```
/home/user/healthcare-email-defense/
│
├── Frontend Views (HTML files at root)
│   ├── index.html
│   ├── nurse-view.html
│   ├── it-admin-view.html
│   ├── lead-view.html
│   ├── demo-combined.html
│   ├── demo2-enhanced.html
│   └── test-login-reset.html
│
├── Backend
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── .env (gitignored)
│
├── Configuration
│   ├── .env.example
│   ├── .gitignore
│   ├── LICENSE
│   └── .git/ (git repository)
│
├── Documentation (ROOT)
│   ├── README.md
│   ├── DEPLOYMENT.md
│   ├── DEPLOY_CHECKLIST.md
│   ├── SERVER_COMMANDS.md
│   ├── SERVER_DEPLOYMENT.md
│   ├── FRONTEND_ANALYSIS.md (NEW)
│   └── FRONTEND_ARCHITECTURE.md (NEW)
│
├── Backend Agents
│   ├── agents/email-context-analysis/
│   │   ├── lambda_function.py (Email classification)
│   │   ├── local_batch_test.py
│   │   ├── example.json
│   │   ├── phishing-emails.json
│   │   ├── safe-emails.json
│   │   └── output-example.json
│   └── agents/phi-scrubber/
│       ├── lambda_function.py (PHI redaction)
│       ├── local_batch_test.py
│       └── example.json
│
├── Test Data
│   └── data/synthetic_emails.json (56 emails)
│
└── CI/CD
    └── .github/workflows/deploy.yml
```

---

## Key Function Locations in Frontend

### Authentication Functions
File: `/home/user/healthcare-email-defense/index.html`
- `generateMFACode()` - Line ~1146
- `showMFA(user)` - Line ~1151
- `setupCodeInputs()` - Line ~1171
- `handleMFA(event)` - Line ~1209

### Email Management Functions
File: `/home/user/healthcare-email-defense/index.html`
- `loadState()` - Line ~1552
- `saveState()` - Line ~1564
- `updateFolderCounts()` - Line ~1578
- `switchFolder(folder)` - Line ~1597
- `getFilteredEmails()` - Line ~1610
- `renderEmailList()` - Line ~1618
- `selectEmail(emailId)` - Line ~1662
- `renderDetailPanel(email)` - Line ~1681
- `renderMessageTab(email)` - Line ~1703
- `renderPatientTab(email)` - Line ~1765
- `renderAuditTab(email)` - Line ~1795
- `switchTab(tab)` - Line ~1828

### Workflow Functions
File: `/home/user/healthcare-email-defense/index.html`
- `reportEmail(emailId)` - Line ~1851
- `resetDemo()` - Line ~1893
- `signOut()` - Line ~1921

### Lead View Release Decision
File: `/home/user/healthcare-email-defense/lead-view.html`
- `loadReportedEmails()` - Line ~1515
- `showReleaseModal(emailId)` - (Release confirmation)
- `keepQuarantined(emailId)` - (Quarantine decision)

### Analysis Functions
File: `/home/user/healthcare-email-defense/demo-combined.html`
- `analyzeEmailWithAPI(emailContent, context)` - Line ~1337
- `generateEmail(type)` - (Test email generation)
- `initializeShiftDisplay()` - (Shift tracking)
- `updateShiftDisplay()` - (Shift updates)

---

## API Endpoints

### Backend API (Express.js)
Base URL: `http://localhost:3000`

```
GET /
├─ Serves: /index.html
└─ Static file serving

GET /api/config
├─ Returns: { openrouterApiKey: string }
└─ Used by: Frontend for API key retrieval

GET /api/health
├─ Returns: { status, timestamp, lambdaConfigured }
└─ Health check endpoint

POST /api/analyze
├─ Request: { emailContent: string, context?: string }
├─ Proxy: Forwards to AWS_LAMBDA_ENDPOINT
└─ Response: { success: boolean, data: object, error?: string }
```

### External Services
```
AWS Lambda (via AWS_LAMBDA_ENDPOINT env var)
├─ Function: Email classification
├─ Handler: lambda_function.py in /agents/email-context-analysis/
└─ Response: { confidence_final, classification, reasoning, signals }

OpenRouter API (via OPENROUTER_API_KEY env var)
├─ Purpose: LLM-based email analysis
├─ Models: Alibaba Tongyi, WizardLM, Llama
└─ Optional: Used by demo-combined.html
```

---

## Local Storage Keys

### Email State
```
Key: emailState
Value: JSON string
Structure: { 'email1': { status, labels, read, requiresCosign }, ... }
```

### Report Data (Per Email)
```
Key: emailReport_${emailId}
Value: JSON string
Structure: { status, reportedBy, reportedTime, releasedBy, releasedTime }
```

### Session Storage Keys
```
authenticated: 'true' | 'false'
username: string
role: 'nurse' | 'itAdmin' | 'lead'
mfaCode: string (6 digits)
pendingUser: JSON string { name, id, dept, role }
```

---

## Testing & Demo Data

### Hard-coded Emails
Location: `/home/user/healthcare-email-defense/index.html:1412`
Count: 4 sample emails
Types: Results, Billing, Team Messages, Pharmacy

### Synthetic Dataset
Location: `/home/user/healthcare-email-defense/data/synthetic_emails.json`
Count: 56 healthcare emails
Mix: Safe (30), Phishing (20), Suspicious (6)

### Test Email Patterns
Location: `/home/user/healthcare-email-defense/agents/email-context-analysis/lambda_function.py:8-46`
Detection patterns for:
- Suspicious terms
- Urgency indicators
- Manipulative tone
- Credential requests
- Financial language
- Attachment references

---

## Integration Points for Developers

### To Add Real Email Fetching
Modify: `/home/user/healthcare-email-defense/index.html:1412`
Replace: Hard-coded `const emails = [...]`
With: `fetch('/api/emails').then(r => r.json())`

### To Add Backend Persistence
Create: `/api/emails` POST endpoint in `/home/user/healthcare-email-defense/server.js`
Save to: Database or file system
Modify: `saveState()` and `loadState()` functions

### To Add Real Authentication
Replace: Login form in `/home/user/healthcare-email-defense/index.html:977`
With: API call to `/api/auth` endpoint
Update: Session handling logic

### To Add TypeScript
Setup: `npm install --save-dev typescript`
Create: `tsconfig.json` at `/home/user/healthcare-email-defense/`
Migrate: `.html` files to `.tsx` components (requires build setup)

### To Add React/Vue
Install: `npm install react` or `npm install vue`
Setup: Build tool (webpack, vite)
Convert: HTML templates to React JSX or Vue SFCs
Implement: Component-based architecture

---

## Absolute File Paths Summary

### Critical Files to Understand
1. `/home/user/healthcare-email-defense/index.html` - Main application
2. `/home/user/healthcare-email-defense/server.js` - Backend API
3. `/home/user/healthcare-email-defense/lead-view.html` - Approval workflow
4. `/home/user/healthcare-email-defense/agents/email-context-analysis/lambda_function.py` - AI classification

### Documentation Files
1. `/home/user/healthcare-email-defense/FRONTEND_ANALYSIS.md` - Comprehensive guide
2. `/home/user/healthcare-email-defense/FRONTEND_ARCHITECTURE.md` - Visual diagrams
3. `/home/user/healthcare-email-defense/README.md` - Project overview
4. `/home/user/healthcare-email-defense/FRONTEND_FILE_REFERENCE.md` - This file

### Data Files
1. `/home/user/healthcare-email-defense/data/synthetic_emails.json` - Test data
2. `/home/user/healthcare-email-defense/agents/email-context-analysis/phishing-emails.json` - Test data
3. `/home/user/healthcare-email-defense/agents/email-context-analysis/safe-emails.json` - Test data

---

## Configuration Files Location

```
/home/user/healthcare-email-defense/
├── .env.example  - Template (shows required variables)
├── .env          - Actual config (gitignored, must create)
├── package.json  - NPM dependencies
└── .gitignore    - Excludes .env and node_modules
```

Create `.env` file by copying `.env.example`:
```bash
cp /home/user/healthcare-email-defense/.env.example /home/user/healthcare-email-defense/.env
# Then edit and add your API keys
```

