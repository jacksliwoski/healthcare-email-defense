# Frontend Codebase Analysis - Healthcare Email Defense

## Executive Summary
The frontend is a **Vanilla HTML/CSS/JavaScript** single-page application (not a modern framework like React/Vue). It consists of multiple role-specific HTML files that simulate an EPIC-like email defense system for healthcare workers with multi-factor authentication and multi-role workflow support.

---

## 1. Frontend Framework & Technology Stack

### Framework
- **Type**: Vanilla HTML/CSS/JavaScript (No React, Vue, Angular, or other framework)
- **Architecture**: Multi-page SPA using hash-based routing via `window.location.href`
- **Build Tool**: None (static files served directly)
- **Package Manager**: npm (minimal dependencies)

### Dependencies
```json
{
  "express": "^4.18.2",
  "dotenv": "^16.3.1",
  "node-fetch": "^2.7.0"
}
```
- Only used for server-side (`server.js`)
- Frontend has **zero dependencies** - all JavaScript is inline in HTML files

### Technology Details
- **CSS**: Vanilla CSS with CSS variables (--primary-gradient, --shadow, etc.)
- **JavaScript**: ES6+ features (async/await, arrow functions, template literals)
- **API Client**: Native `fetch()` API
- **State Management**: Browser localStorage + sessionStorage (no Redux/Context)
- **Styling Approach**: Inline styles + embedded `<style>` tags in HTML

---

## 2. Dashboards & Views

The system implements **role-based views** for different healthcare personas:

### 1. **Nurse View** (`index.html`, `nurse-view.html`)
- **Entry Point**: Primary dashboard for clinical staff
- **Purpose**: Review flagged/suspicious emails before reporting
- **Key Features**:
  - Folder-based organization (All, Results, Patient Calls, Refill Requests, Team Messages, Billing)
  - Email list with quick preview
  - Detailed email inspection with tabs
  - Report to IT functionality
  - Authentication with MFA and smart card simulation

### 2. **IT Admin View** (`it-admin-view.html`)
- **Purpose**: Review reported emails and investigate security incidents
- **Key Features**:
  - Receives notifications of reported emails
  - PIN + MFA authentication flow
  - Smart card simulation (visual animation)
  - PIN code input (6-digit)
  - Email review interface
  
### 3. **Lead/Manager View** (`lead-view.html`)
- **Purpose**: Final approval authority for releasing suspicious emails
- **Key Features**:
  - Views emails reported by IT Admin
  - Quarantine management
  - Release decision with confirmation modal
  - Audit trail tracking
  - Role: Department Lead/Physician (e.g., Dr. Chen)

### 4. **Demo/Advanced Views**
- **demo-combined.html**: Advanced dashboard with:
  - Email analysis with AI
  - Shift management
  - Incident logging
  - System health monitoring
  - Email generator for testing
  
- **demo2-enhanced.html**: Enhanced IT portal with additional analytics

---

## 3. Available Components

### Authentication Components
- Login form with username/password
- MFA verification (6-digit code input)
- Smart card reader simulation with visual animation
- PIN verification (6-digit code)
- Session management

### Email Display Components
- **Email List Card**: Shows sender, subject, timestamp, labels, patient info
- **Email Detail Panel**: Multi-tab view
  - Message tab (full email content with headers)
  - Patient Info tab (MRN, DOB, encounter details)
  - Audit Trail tab (history of actions taken)
- **Email Header Display**: From, To, Subject, Received, Patient, Encounter, Attachments
- **Status Indicators**: Read/unread markers, label badges (Urgent, Suspicious, Reported, Needs Cosign)

### UI Elements
- **Folder Panel**: Sidebar with email folders and count badges
- **Detection Rationale Box**: Explains why email was flagged
- **Action Buttons**: Report, Release, Keep Quarantined, etc.
- **Toast Notifications**: Success/error messages
- **Modal Dialogs**: Release confirmation with notes

### Health/System Components
- System status indicators (Email Gateway, AI Engine, Processing Time)
- Shift display (Day/Evening/Night)
- Incident log table
- Queue status tracking

---

## 4. Data Models & Type Definitions

### Email Data Structure
```javascript
const emailObject = {
  id: 'email1',
  sender: 'Lab Results System',
  to: 'Nurse Li',
  subject: 'Lab Results: Patient #2387',
  timestamp: '2 hours ago',
  labels: ['Urgent', 'Suspicious'],  // Array of status labels
  confidence: 0.67,                   // AI confidence (0-1)
  rationale: 'New domain detected; unverified link...',
  status: 'suspicious' | 'safe' | 'reported' | 'released',
  read: false,
  requiresCosign: false,
  folder: 'Results',                  // Email folder/category
  
  // Patient context
  patient: {
    name: 'Jane Doe',
    mrn: '2387',
    dob: '05/15/1982'
  },
  
  encounter: 'ER Visit 10/29/2025',
  attachments: ['LabReport_2387.pdf'],
  actionRequired: 'Review' | 'Acknowledge' | null,
  content: 'Full email body text...',
  
  // Added by IT/Lead
  reportedBy?: 'User Name',
  reportedTime?: '2024-11-18T15:30:00Z',
  releasedBy?: 'Dr. Chen',
  releasedTime?: '2024-11-18T15:45:00Z',
  domainReputation?: 'Medium Risk'
};
```

### Report Data Structure
```javascript
const reportData = {
  status: 'reported' | 'released',
  notifiedRoles: ['itDirector'],
  reportedBy: 'Nurse Li',
  reportedTime: '2024-11-18T15:30:00Z',
  emailId: 'email1',
  emailSubject: 'Lab Results: Patient #2387',
  emailSender: 'Lab Results System',
  releasedBy?: 'Dr. Chen',
  releasedTime?: '2024-11-18T15:45:00Z'
};
```

### User/Authentication Data
```javascript
const userObject = {
  name: 'Nurse Li' | 'IT Admin' | 'Dr. Chen',
  id: 'EMP-2024-001',
  dept: 'ER Department' | 'IT Department',
  role: 'nurse' | 'itAdmin' | 'lead'
};
```

### Analysis Output (from Lambda/AI)
```javascript
const analysisResult = {
  confidence_final: 0.87,
  notes: [{
    intent: 'financial_action' | 'credential_request' | 'informational',
    tone: 'manipulative' | 'friendly' | 'professional' | 'neutral',
    urgency: 'urgent' | 'routine',
    classification: 'phishing' | 'suspicious' | 'safe',
    reasoning: ['array', 'of', 'reason', 'strings'],
    signals: {
      credential_language: boolean,
      urgency_language: boolean,
      manipulative_tone: boolean,
      suspicious_link: boolean,
      attachment_reference: boolean
    }
  }]
};
```

---

## 5. Data Fetching Patterns

### Frontend Data Sources

#### 1. **Backend API Calls** (Using native `fetch()`)
```javascript
// Get API configuration
const response = await fetch('/api/config');
const config = await response.json();

// Analyze email with AWS Lambda
const response = await fetch('http://localhost:3000/api/analyze', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    emailContent: emailText,
    context: 'general'
  })
});

// Health check
const response = await fetch('http://localhost:3000/api/health');
const health = await response.json();
```

#### 2. **Local Storage** (Persistent client-side storage)
```javascript
// Save email state
localStorage.setItem('emailState', JSON.stringify(state));

// Load email state
const saved = localStorage.getItem('emailState');

// Store report data
localStorage.setItem(`emailReport_${emailId}`, JSON.stringify(reportData));
```

#### 3. **Session Storage** (Per-session data)
```javascript
// Authentication
sessionStorage.setItem('authenticated', 'true');
sessionStorage.setItem('username', 'Nurse Li');
sessionStorage.setItem('role', 'nurse');
sessionStorage.setItem('mfaCode', generatedCode);
sessionStorage.setItem('pendingUser', JSON.stringify(user));
```

#### 4. **Hard-coded Data** (In-memory)
- Email list initialized as const array in JavaScript
- Test emails defined inline
- User data created on login

---

## 6. Backend Integration

### Server Architecture (`server.js`)
- **Type**: Express.js Node.js server
- **Port**: 3000 (or env variable PORT)
- **Framework**: Minimal Express setup

### API Endpoints

#### 1. **GET /api/config**
```javascript
Response: {
  openrouterApiKey: string
}
```
- Returns OpenRouter API key for frontend
- Used for AI email analysis

#### 2. **POST /api/analyze**
```javascript
Request: {
  emailContent: string,
  context?: string  // 'general' by default
}

Response: {
  success: boolean,
  data: object,      // Lambda response
  error?: string
}
```
- Proxies email analysis to AWS Lambda
- Validates input
- Forwards request to `AWS_LAMBDA_ENDPOINT`
- Handles errors and timeouts (30s)

#### 3. **GET /api/health**
```javascript
Response: {
  status: 'ok',
  timestamp: string (ISO),
  lambdaConfigured: boolean
}
```
- Health check endpoint
- Returns Lambda configuration status

#### 4. **GET /**
- Serves static files (HTML, CSS, JS)
- Entry point for main dashboard

### AWS Integration
- **Lambda Endpoint**: Configured via `AWS_LAMBDA_ENDPOINT` environment variable
- **Function**: Email classification and analysis
- **Response**: Classification (safe/phishing/suspicious), confidence, reasoning

### OpenRouter API Integration
- **Purpose**: LLM-based email analysis
- **Key**: Stored in backend environment variable
- **Usage**: Classify emails and generate analysis
- **Models**: Alibaba Tongyi, Microsoft WizardLM, Meta Llama

### Environment Configuration
```
OPENROUTER_API_KEY=...
AWS_LAMBDA_ENDPOINT=https://...
PORT=3000 (optional)
```

---

## 7. State Management Approach

### 1. **localStorage** - Persistent Application State
Used for data that survives page reloads:
```javascript
// Email state (read status, labels, cosign flags)
localStorage.emailState = JSON.stringify({
  'email1': { status, labels, read, requiresCosign },
  'email2': { ... }
});

// Report data for each flagged email
localStorage.emailReport_email1 = JSON.stringify({
  status, reportedBy, reportedTime, releasedBy, releasedTime
});
```

### 2. **sessionStorage** - Session-Level State
Used for temporary login and authentication state:
```javascript
sessionStorage.authenticated = 'true';
sessionStorage.username = 'Nurse Li';
sessionStorage.role = 'nurse';
sessionStorage.mfaCode = '123456';
sessionStorage.pendingUser = JSON.stringify(user);
```

### 3. **In-Memory State** - Page/Script Variables
Used within JavaScript execution:
```javascript
// Email list (changes per page)
let emails = [{ id, sender, status, ... }];

// Current UI state
let currentFolder = 'All';
let selectedEmailId = null;
let pendingReleaseEmailId = null;

// Analysis results
let analysisResults = {};
let incidentLog = [];
let emailHistory = [];
```

### 4. **DOM State** - Visual/UI State
```javascript
// CSS classes for styling
document.body.className = 'login-mode' | 'view-mode';
emailCard.classList.add('selected', 'unread', 'suspicious-urgent');
```

### No Global State Management
- **No Redux**: No centralized action/reducer pattern
- **No Context API**: No React Context
- **No Vuex/Pinia**: Not Vue.js application
- **Manual Updates**: Direct DOM manipulation with `innerHTML`, `classList`

---

## 8. Integration with Backend Services

### Email Analysis Pipeline
```
Frontend Email → Express Server → AWS Lambda → LLM (OpenRouter)
                      ↓
         Classification + Confidence + Reasoning
                      ↓
              Frontend Display & Storage
```

### Workflow Integration
```
Nurse (reports) → localStorage → 
IT Admin (reviews) → releases decision → 
Lead (approves) → releases email
```

### Data Flow
1. **Initial Load**: 
   - Hard-coded emails initialized in JavaScript
   - User authentication via sessionStorage
   
2. **Report Submission**:
   - Nurse reports email → stored in localStorage
   - Navigation to IT Admin view
   - IT Admin loads reported emails from localStorage
   
3. **Release Decision**:
   - Lead reviews quarantined emails
   - Makes release/keep decision
   - Updates localStorage with decision metadata

### No Real Backend Persistence
- **Email data**: Not persisted to server
- **Reports**: Stored only in localStorage (browser)
- **Analysis**: Results can be fetched from Lambda, but not persisted
- **Audit trail**: Reconstructed from localStorage records

---

## 9. Routing Structure

### Page-Based Routing
No URL routing library - uses simple page navigation:

```
index.html (or /) → Nurse View
  ├─ Login mode (initial)
  ├─ MFA mode (after username/password)
  ├─ Smart card mode (optional auth method)
  └─ Dashboard view (authenticated)

nurse-view.html → Alternate Nurse Interface
  └─ Same functionality as index.html

it-admin-view.html → IT Admin Quarantine Review
  ├─ Smart card + PIN authentication
  ├─ MFA verification
  └─ Reported emails dashboard

lead-view.html → Lead/Manager Release Decisions
  ├─ Smart card + PIN authentication
  ├─ MFA verification
  └─ Quarantine approval dashboard

demo-combined.html → Advanced Analytics Dashboard
  ├─ Shift management
  ├─ Email analysis
  ├─ Incident logging
  ├─ System monitoring
  └─ Email generator

demo2-enhanced.html → Enhanced IT Portal
  └─ Similar to demo-combined
```

### Navigation Mechanism
```javascript
// Direct page navigation (not SPA routing)
window.location.href = 'it-admin-view.html';
window.location.href = 'lead-view.html';

// Session-based role checking
if (sessionStorage.getItem('authenticated') === 'true' && 
    sessionStorage.getItem('role') === 'nurse') {
  showDashboard();
} else {
  showLogin();
}
```

### Authentication Flow
```
Login Page
  ↓
Enter Username/Password
  ↓
Generate MFA Code (6-digit)
  ↓
Enter MFA Code (or scan smart card)
  ↓
Set sessionStorage (authenticated, username, role)
  ↓
Show Dashboard (based on role)
```

### Post-Login Navigation
- After Nurse reports → redirects to `it-admin-view.html`
- IT Admin reviews and makes decision → stays or navigates to `lead-view.html`
- Lead approves/rejects → can return to dashboard

---

## 10. Key Features & Patterns

### Authentication Features
- Username/password login
- 6-digit MFA code verification
- Smart card reader simulation (visual animation)
- PIN code entry (for admin)
- Role-based access control (nurse, itAdmin, lead)

### Email Management Features
- Folder organization with counts
- Multi-tab email viewing (message, patient, audit)
- Email filtering and search (basic)
- Mark as read/unread
- Label management (Urgent, Suspicious, Reported, Needs Cosign)
- Attachment display

### Decision Workflow Features
- Nurse reports suspicious emails
- IT Admin reviews and investigates
- Lead/Manager makes final release decision
- Audit trail tracking all actions
- Status labels (Reported, Released)
- Confirmation modals for critical actions

### Demo/Testing Features
- Email test data generator
- Synthetic email dataset (56 emails)
- Shift-based display logic
- Incident logging system
- Performance metrics dashboard
- Quarantine queue management

### AI/Analysis Features
- API integration with AWS Lambda
- OpenRouter API for LLM-based analysis
- Confidence scoring
- Reasoning explanation display
- Email classification (Safe/Phishing/Suspicious)
- Intent detection (credential_request, financial_action, etc.)

---

## Summary

### Architecture Characteristics
| Aspect | Details |
|--------|---------|
| **Framework** | Vanilla HTML/CSS/JavaScript |
| **Styling** | CSS variables + inline styles |
| **State Management** | localStorage + sessionStorage |
| **Data Fetching** | Native fetch() API |
| **Routing** | Page-based navigation (no SPA router) |
| **Build Tools** | None (static files) |
| **Package Dependencies** | Express.js only (server) |
| **Browser APIs** | fetch, localStorage, sessionStorage, DOM |

### Frontend Strengths
- Zero framework overhead
- Minimal dependencies
- Easy to understand for healthcare staff (EPIC-like UI)
- Works in any modern browser
- Fast initial load (no bundling needed)

### Frontend Limitations
- Limited scalability for large email lists
- No component reusability (HTML copy-paste)
- Manual state synchronization
- Limited testing capabilities
- No type safety (no TypeScript)
- All data lost on page refresh (unless in localStorage)

---

## Files Location Reference
- **Main application**: `/index.html`, `/nurse-view.html`
- **Backend server**: `/server.js`
- **Configuration**: `/package.json`, `/.env`
- **Backend agents**: `/agents/email-context-analysis/`, `/agents/phi-scrubber/`
- **Test data**: `/data/synthetic_emails.json`
- **Demo dashboards**: `/demo-combined.html`, `/demo2-enhanced.html`
