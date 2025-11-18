# Integration Quick-Start Guide
## Healthcare Email Defense: Implementation Examples

**⚠️ NOTE: These are code examples for reference. NO changes have been made to your codebase.**

---

## 1. Environment Setup

### 1.1 Update `.env` File

Create `.env` in project root:

```bash
# AWS Configuration
AWS_REGION=us-east-2
AWS_ACCESS_KEY_ID=your_access_key_here
AWS_SECRET_ACCESS_KEY=your_secret_key_here

# Lambda Configuration
SENDER_INTEL_CONTROLLER_FUNCTION=sender-intel-controller
SENDER_INTEL_CONTROLLER_REGION=us-east-2

# S3 Configuration
S3_DECISIONS_BUCKET=sc-intel-decisions-455185968614-us-east-2
S3_DECISIONS_PREFIX=runs

# DynamoDB Configuration (optional, for Phase 4)
DYNAMODB_EMAIL_TABLE=healthcare-email-decisions

# OpenRouter (existing)
OPENROUTER_API_KEY=your_openrouter_api_key_here

# Server Configuration
PORT=3000
NODE_ENV=development
```

### 1.2 Install AWS SDK

Add to `package.json` dependencies:

```json
{
  "dependencies": {
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "node-fetch": "^2.7.0",
    "aws-sdk": "^2.1490.0"  // ADD THIS
  }
}
```

Then run:
```bash
npm install
```

---

## 2. Backend API Endpoints (server.js)

### 2.1 Initialize AWS SDK

Add to top of `server.js` (after existing requires):

```javascript
const express = require('express');
const path = require('path');
const fetch = require('node-fetch');
const AWS = require('aws-sdk');  // ADD THIS
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3000;

// Configure AWS SDK
AWS.config.update({
  region: process.env.AWS_REGION || 'us-east-2',
  accessKeyId: process.env.AWS_ACCESS_KEY_ID,
  secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY
});

const lambda = new AWS.Lambda();
const s3 = new AWS.S3();
// const dynamodb = new AWS.DynamoDB.DocumentClient();  // Uncomment for Phase 4

// ... existing middleware
app.use(express.static('.'));
app.use(express.json());
```

---

### 2.2 Endpoint: POST /api/email/analyze

**Purpose:** Call full backend pipeline (sender-intel-controller)

```javascript
// Full email analysis with backend pipeline
app.post('/api/email/analyze', async (req, res) => {
  try {
    console.log('📨 Received full email analysis request');

    const { mime_raw, mime_b64, source } = req.body;

    // Validate input
    if (!mime_raw && !mime_b64) {
      return res.status(400).json({
        success: false,
        error: 'Either mime_raw or mime_b64 is required'
      });
    }

    // Prepare payload for sender-intel-controller
    const payload = {};
    if (mime_raw) {
      payload.mime_raw = mime_raw;
    } else if (mime_b64) {
      payload.mime_b64 = mime_b64;
    }

    // Optional: Add source context
    if (source) {
      payload.source = source;
    }

    console.log('🚀 Invoking sender-intel-controller Lambda...');
    console.log('   Function:', process.env.SENDER_INTEL_CONTROLLER_FUNCTION);
    console.log('   Region:', process.env.AWS_REGION);

    // Invoke Lambda
    const lambdaResponse = await lambda.invoke({
      FunctionName: process.env.SENDER_INTEL_CONTROLLER_FUNCTION,
      InvocationType: 'RequestResponse',  // Synchronous
      Payload: JSON.stringify(payload)
    }).promise();

    // Parse Lambda response
    const responsePayload = JSON.parse(lambdaResponse.Payload);

    console.log('✅ Lambda response received');
    console.log('   Decision:', responsePayload.decision);
    console.log('   Risk:', responsePayload.risk);
    console.log('   PHI entities:', responsePayload.phi_entities);

    // Check for Lambda errors
    if (lambdaResponse.FunctionError) {
      console.error('❌ Lambda function error:', responsePayload);
      return res.status(500).json({
        success: false,
        error: 'Lambda function error',
        details: responsePayload
      });
    }

    // Return full response to frontend
    res.json({
      success: true,
      data: responsePayload
    });

  } catch (error) {
    console.error('❌ Email analysis failed:', error);

    res.status(500).json({
      success: false,
      error: 'Internal server error',
      details: error.message
    });
  }
});
```

---

### 2.3 Endpoint: GET /api/email/run-document/:messageId

**Purpose:** Fetch full audit trail from S3

```javascript
// Fetch full run document from S3
app.get('/api/email/run-document/:messageId', async (req, res) => {
  try {
    const { messageId } = req.params;

    console.log('📄 Fetching run document for:', messageId);

    // Option 1: If you know the exact S3 key
    const { key } = req.query;
    if (key) {
      const s3Response = await s3.getObject({
        Bucket: process.env.S3_DECISIONS_BUCKET,
        Key: key
      }).promise();

      const runDocument = JSON.parse(s3Response.Body.toString());

      return res.json({
        success: true,
        data: runDocument
      });
    }

    // Option 2: Search for messageId in S3 (slower, requires listing)
    // This is a fallback - ideally you'd store the S3 key in DynamoDB

    // List objects with prefix (assuming date-based structure)
    const today = new Date();
    const year = today.getUTCFullYear();
    const month = String(today.getUTCMonth() + 1).padStart(2, '0');
    const day = String(today.getUTCDate()).padStart(2, '0');

    const prefix = `${process.env.S3_DECISIONS_PREFIX}/${year}/${month}/${day}/`;

    const listResponse = await s3.listObjectsV2({
      Bucket: process.env.S3_DECISIONS_BUCKET,
      Prefix: prefix
    }).promise();

    // Find matching file
    const matchingObject = listResponse.Contents.find(obj =>
      obj.Key.includes(messageId)
    );

    if (!matchingObject) {
      return res.status(404).json({
        success: false,
        error: 'Run document not found',
        message: `No S3 document found for message ID: ${messageId}`
      });
    }

    // Fetch the document
    const s3Response = await s3.getObject({
      Bucket: process.env.S3_DECISIONS_BUCKET,
      Key: matchingObject.Key
    }).promise();

    const runDocument = JSON.parse(s3Response.Body.toString());

    res.json({
      success: true,
      data: runDocument,
      s3_key: matchingObject.Key
    });

  } catch (error) {
    console.error('❌ Failed to fetch run document:', error);

    res.status(500).json({
      success: false,
      error: 'Failed to fetch run document',
      details: error.message
    });
  }
});
```

---

### 2.4 Endpoint: POST /api/email/hitl

**Purpose:** Record human decision and update S3 document

```javascript
// Record human-in-the-loop decision
app.post('/api/email/hitl', async (req, res) => {
  try {
    const { message_id, s3_key, actor, verdict, notes } = req.body;

    // Validate input
    if (!message_id || !s3_key) {
      return res.status(400).json({
        success: false,
        error: 'message_id and s3_key are required'
      });
    }

    if (!['release', 'quarantine'].includes(verdict)) {
      return res.status(400).json({
        success: false,
        error: 'verdict must be "release" or "quarantine"'
      });
    }

    console.log('👤 Recording HITL decision:', { message_id, actor, verdict });

    // Fetch existing run document
    const s3Response = await s3.getObject({
      Bucket: process.env.S3_DECISIONS_BUCKET,
      Key: s3_key
    }).promise();

    const runDocument = JSON.parse(s3Response.Body.toString());

    // Update HITL section
    runDocument.hitl = {
      status: 'completed',
      actor: actor || 'Unknown',
      verdict: verdict,
      notes: notes || '',
      ts: new Date().toISOString()
    };

    // Add HITL event to audit trail (if you add this field)
    if (!runDocument.audit_trail) {
      runDocument.audit_trail = [];
    }
    runDocument.audit_trail.push({
      timestamp: new Date().toISOString(),
      event: 'hitl_decision',
      actor: actor,
      verdict: verdict,
      notes: notes
    });

    // Write updated document back to S3
    await s3.putObject({
      Bucket: process.env.S3_DECISIONS_BUCKET,
      Key: s3_key,
      Body: JSON.stringify(runDocument, null, 2),
      ContentType: 'application/json'
    }).promise();

    console.log('✅ HITL decision recorded in S3');

    // Optional: Update DynamoDB (if you have email metadata table)
    // await dynamodb.update({
    //   TableName: process.env.DYNAMODB_EMAIL_TABLE,
    //   Key: { message_id },
    //   UpdateExpression: 'SET hitl_status = :status, hitl_verdict = :verdict, updated_at = :updated',
    //   ExpressionAttributeValues: {
    //     ':status': 'completed',
    //     ':verdict': verdict,
    //     ':updated': new Date().toISOString()
    //   }
    // }).promise();

    res.json({
      success: true,
      message: 'HITL decision recorded',
      data: {
        message_id,
        hitl: runDocument.hitl
      }
    });

  } catch (error) {
    console.error('❌ Failed to record HITL decision:', error);

    res.status(500).json({
      success: false,
      error: 'Failed to record HITL decision',
      details: error.message
    });
  }
});
```

---

### 2.5 Endpoint: GET /api/emails (Phase 4 - requires DynamoDB)

**Purpose:** Fetch email list from DynamoDB

```javascript
// Fetch email list (requires DynamoDB table)
app.get('/api/emails', async (req, res) => {
  try {
    const { status, limit = 100 } = req.query;

    console.log('📧 Fetching email list...');

    // Option 1: DynamoDB scan (not recommended for production, use GSI instead)
    const params = {
      TableName: process.env.DYNAMODB_EMAIL_TABLE,
      Limit: parseInt(limit)
    };

    // Filter by status if provided
    if (status) {
      params.FilterExpression = '#status = :status';
      params.ExpressionAttributeNames = { '#status': 'status' };
      params.ExpressionAttributeValues = { ':status': status };
    }

    const result = await dynamodb.scan(params).promise();

    console.log(`✅ Found ${result.Items.length} emails`);

    res.json({
      success: true,
      count: result.Items.length,
      emails: result.Items
    });

  } catch (error) {
    console.error('❌ Failed to fetch emails:', error);

    res.status(500).json({
      success: false,
      error: 'Failed to fetch emails',
      details: error.message
    });
  }
});
```

---

### 2.6 Endpoint: POST /api/email/ingest (Phase 4)

**Purpose:** Process batch emails and store in DynamoDB

```javascript
// Ingest batch of emails
app.post('/api/email/ingest', async (req, res) => {
  try {
    const { emails } = req.body;

    if (!Array.isArray(emails) || emails.length === 0) {
      return res.status(400).json({
        success: false,
        error: 'emails array is required'
      });
    }

    console.log(`📨 Ingesting ${emails.length} emails...`);

    const results = {
      total: emails.length,
      processed: 0,
      allowed: 0,
      quarantined: 0,
      errors: []
    };

    // Process emails in parallel (with concurrency limit)
    const CONCURRENCY = 5;
    for (let i = 0; i < emails.length; i += CONCURRENCY) {
      const batch = emails.slice(i, i + CONCURRENCY);

      const batchResults = await Promise.allSettled(
        batch.map(async (email) => {
          // Analyze email
          const lambdaResponse = await lambda.invoke({
            FunctionName: process.env.SENDER_INTEL_CONTROLLER_FUNCTION,
            InvocationType: 'RequestResponse',
            Payload: JSON.stringify({ mime_raw: email.mime_raw })
          }).promise();

          const analysis = JSON.parse(lambdaResponse.Payload);

          // Store in DynamoDB
          await dynamodb.put({
            TableName: process.env.DYNAMODB_EMAIL_TABLE,
            Item: {
              message_id: analysis.log_object.key.split('/').pop().replace('.json', ''),
              timestamp: new Date().toISOString(),
              sender: email.sender || 'Unknown',
              subject: email.subject || 'No Subject',
              decision: analysis.decision,
              risk: analysis.risk,
              content_classification: analysis.content_classification,
              content_confidence: analysis.content_confidence,
              phi_entities: analysis.phi_entities,
              status: analysis.decision === 'QUARANTINE' ? 'quarantined' : 'allowed',
              hitl_status: analysis.hitl?.status || 'not_required',
              s3_key: analysis.log_object.key,
              created_at: new Date().toISOString(),
              updated_at: new Date().toISOString()
            }
          }).promise();

          return analysis;
        })
      );

      // Aggregate results
      batchResults.forEach((result, index) => {
        if (result.status === 'fulfilled') {
          results.processed++;
          if (result.value.decision === 'ALLOW') {
            results.allowed++;
          } else {
            results.quarantined++;
          }
        } else {
          results.errors.push({
            index: i + index,
            error: result.reason.message
          });
        }
      });
    }

    console.log('✅ Batch ingestion complete:', results);

    res.json({
      success: true,
      results
    });

  } catch (error) {
    console.error('❌ Batch ingestion failed:', error);

    res.status(500).json({
      success: false,
      error: 'Batch ingestion failed',
      details: error.message
    });
  }
});
```

---

## 3. Frontend Integration Examples

### 3.1 Call Full Backend Analysis

**File:** `index.html` (or separate JS file)

```javascript
// Replace existing analyzeEmail() function
async function analyzeEmailWithFullBackend(emailContent, messageId) {
  try {
    console.log('🔍 Analyzing email with full backend...');

    // Show loading indicator
    showLoadingIndicator('Analyzing email (this may take 4-5 seconds)...');

    // Call new endpoint
    const response = await fetch('/api/email/analyze', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        mime_raw: emailContent,  // Full RFC-5322 MIME email
        source: 'nurse_inbox'
      })
    });

    if (!response.ok) {
      throw new Error(`Analysis failed: ${response.statusText}`);
    }

    const { success, data, error } = await response.json();

    if (!success) {
      throw new Error(error);
    }

    console.log('✅ Analysis complete:', data);

    hideLoadingIndicator();

    // Update email object with backend data
    return {
      decision: data.decision,
      risk: data.risk,
      content_classification: data.content_classification,
      content_confidence: data.content_confidence,
      phi_entities: data.phi_entities,
      sender_intel: data.sender_intel,  // NEW
      decision_reasons: data.decision_reasons,  // NEW
      hitl: data.hitl,  // NEW
      log_object: data.log_object,  // NEW
      message_id: messageId
    };

  } catch (error) {
    console.error('❌ Analysis failed:', error);
    hideLoadingIndicator();
    showError('Failed to analyze email: ' + error.message);
    return null;
  }
}
```

---

### 3.2 Display Sender Intelligence Panel

**Add to email detail view:**

```javascript
function renderSenderIntelPanel(senderIntel) {
  if (!senderIntel || !senderIntel.features) {
    return '<p>No sender intelligence data available.</p>';
  }

  const features = senderIntel.features;
  const risk = senderIntel.risk || 0;

  // Risk badge color
  let riskClass = 'risk-low';
  if (risk > 70) riskClass = 'risk-high';
  else if (risk > 40) riskClass = 'risk-medium';

  return `
    <div class="sender-intel-panel">
      <h3>Sender Intelligence</h3>

      <div class="risk-score-badge ${riskClass}">
        Risk: ${risk} / 100
      </div>

      <table class="intel-table">
        <tr>
          <td>Domain Age</td>
          <td>${formatDomainAge(features['domain.registered_iso'])}</td>
        </tr>
        <tr>
          <td>LinkedIn Presence</td>
          <td>${features['linkedin.presence'] ? '✅ Yes' : '❌ No'}</td>
        </tr>
        <tr>
          <td>security.txt</td>
          <td>${features['securitytxt.present'] ? '✅ Present' : '❌ Not found'}</td>
        </tr>
        <tr>
          <td>Typosquatting</td>
          <td>${features['typosquatting.suspect'] ? '⚠️ Suspected' : '✅ No match'}</td>
        </tr>
        <tr>
          <td>Whitelist</td>
          <td>${features['whitelist.hit'] ? '✅ Whitelisted' : 'N/A'}</td>
        </tr>
      </table>

      ${renderRiskNotes(senderIntel.risk_notes)}
    </div>
  `;
}

function formatDomainAge(isoDate) {
  if (!isoDate) return 'Unknown';

  const regDate = new Date(isoDate);
  const now = new Date();
  const years = Math.floor((now - regDate) / (1000 * 60 * 60 * 24 * 365));

  return `${isoDate.split('T')[0]} (${years} years old)`;
}

function renderRiskNotes(notes) {
  if (!notes || notes.length === 0) {
    return '';
  }

  return `
    <div class="risk-notes">
      <h4>Risk Factors:</h4>
      <ul>
        ${notes.map(note => `<li>${note}</li>`).join('')}
      </ul>
    </div>
  `;
}
```

**Add CSS:**

```css
.sender-intel-panel {
  background: #f8f9fa;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  padding: 15px;
  margin: 15px 0;
}

.risk-score-badge {
  display: inline-block;
  padding: 8px 16px;
  border-radius: 4px;
  font-weight: 600;
  margin: 10px 0;
}

.risk-low {
  background: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.risk-medium {
  background: #fff3cd;
  color: #856404;
  border: 1px solid #ffeeba;
}

.risk-high {
  background: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}

.intel-table {
  width: 100%;
  margin: 10px 0;
  border-collapse: collapse;
}

.intel-table td {
  padding: 8px;
  border-bottom: 1px solid #dee2e6;
}

.intel-table td:first-child {
  font-weight: 600;
  width: 40%;
}

.risk-notes {
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid #dee2e6;
}

.risk-notes h4 {
  margin-bottom: 8px;
  font-size: 14px;
}

.risk-notes ul {
  margin: 0;
  padding-left: 20px;
}

.risk-notes li {
  margin: 4px 0;
  color: #721c24;
}
```

---

### 3.3 Display PHI Detection Panel

```javascript
function renderPHIPanel(phiData, logObject) {
  if (!phiData) {
    return '<p>No PHI data available.</p>';
  }

  const count = phiData.entities_detected || 0;
  const modelVersion = phiData.model_version || 'Unknown';

  return `
    <div class="phi-panel ${count > 0 ? 'phi-detected' : ''}">
      <h3>Protected Health Information (PHI)</h3>

      <div class="phi-count-badge">
        <span class="count">${count}</span> PHI ${count === 1 ? 'entity' : 'entities'} detected
      </div>

      ${count > 0 ? `
        <div class="phi-warning">
          ⚠️ This email contains patient data. Handle according to HIPAA guidelines.
        </div>

        <div class="phi-details">
          <p><strong>Model:</strong> Comprehend Medical ${modelVersion}</p>
          <p><strong>Detection confidence:</strong> High</p>
        </div>

        <button class="view-redacted-btn" onclick="viewRedactedContent('${logObject.key}')">
          View Redacted Version
        </button>
      ` : `
        <p class="no-phi">✅ No PHI detected in this email.</p>
      `}
    </div>
  `;
}

async function viewRedactedContent(s3Key) {
  try {
    // Fetch full run document
    const response = await fetch(`/api/email/run-document/${s3Key.split('/').pop().replace('.json', '')}?key=${s3Key}`);
    const { success, data } = await response.json();

    if (!success || !data.phi || !data.phi.redacted_email) {
      alert('Redacted content not available');
      return;
    }

    // Show redacted content in modal
    showModal('Redacted Email Content', `
      <div class="redacted-content">
        <p><strong>Original PHI has been replaced with [REDACTED]</strong></p>
        <pre>${escapeHtml(data.phi.redacted_email)}</pre>
      </div>
    `);

  } catch (error) {
    console.error('Failed to fetch redacted content:', error);
    alert('Failed to load redacted content');
  }
}
```

**Add CSS:**

```css
.phi-panel {
  background: #fff3cd;
  border: 1px solid #ffc107;
  border-radius: 4px;
  padding: 15px;
  margin: 15px 0;
}

.phi-panel.phi-detected {
  background: #f8d7da;
  border-color: #dc3545;
}

.phi-count-badge {
  font-size: 18px;
  font-weight: 600;
  margin: 10px 0;
}

.phi-count-badge .count {
  font-size: 28px;
  color: #dc3545;
}

.phi-warning {
  background: #fff;
  border: 2px solid #dc3545;
  border-radius: 4px;
  padding: 10px;
  margin: 10px 0;
  font-weight: 600;
}

.phi-details {
  margin: 15px 0;
  font-size: 13px;
}

.view-redacted-btn {
  background: #0072CE;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.view-redacted-btn:hover {
  background: #005a9e;
}

.no-phi {
  color: #155724;
  font-weight: 600;
}
```

---

### 3.4 HITL Action Buttons (IT Admin View)

```javascript
function renderHITLPanel(email) {
  if (!email.hitl || email.hitl.status !== 'required') {
    return '';  // Don't show panel if HITL not required
  }

  return `
    <div class="hitl-panel">
      <h3>Human Review Required</h3>

      <div class="hitl-status">
        <span class="badge badge-warning">⚠️ HITL Required</span>
        <p>This email requires human verification before final decision.</p>
      </div>

      <div class="ai-decision">
        <h4>AI Recommendation: <span class="decision-${email.decision.toLowerCase()}">${email.decision}</span></h4>
        <p><strong>Reasons:</strong></p>
        <ol>
          ${email.decision_reasons.map(reason => `<li>${reason}</li>`).join('')}
        </ol>
      </div>

      <div class="hitl-actions">
        <h4>Your Decision:</h4>

        <div class="action-buttons">
          <button class="btn-approve" onclick="recordHITLDecision('${email.message_id}', '${email.log_object.key}', 'release')">
            ✅ Approve & Release
          </button>
          <button class="btn-reject" onclick="recordHITLDecision('${email.message_id}', '${email.log_object.key}', 'quarantine')">
            ❌ Confirm Quarantine
          </button>
        </div>

        <textarea id="hitl-notes-${email.message_id}" placeholder="Add notes for audit trail (optional)..." rows="3"></textarea>
      </div>
    </div>
  `;
}

async function recordHITLDecision(messageId, s3Key, verdict) {
  try {
    const actor = sessionStorage.getItem('username') || 'IT Admin';
    const notesField = document.getElementById(`hitl-notes-${messageId}`);
    const notes = notesField ? notesField.value : '';

    if (!confirm(`Are you sure you want to ${verdict === 'release' ? 'RELEASE' : 'QUARANTINE'} this email?`)) {
      return;
    }

    console.log('Recording HITL decision:', { messageId, verdict, actor });

    // Call backend API
    const response = await fetch('/api/email/hitl', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        message_id: messageId,
        s3_key: s3Key,
        actor: actor,
        verdict: verdict,
        notes: notes
      })
    });

    const { success, error } = await response.json();

    if (!success) {
      throw new Error(error);
    }

    console.log('✅ HITL decision recorded');

    // Update UI
    alert(`Decision recorded: ${verdict.toUpperCase()}`);

    // Refresh email list or update status
    location.reload();  // Simple approach, or update DOM directly

  } catch (error) {
    console.error('Failed to record HITL decision:', error);
    alert('Failed to record decision: ' + error.message);
  }
}
```

---

### 3.5 Load Emails Dynamically (Phase 4)

**Replace hardcoded email array:**

```javascript
// OLD: const emails = [ ... hardcoded data ... ];

// NEW: Load from backend
let emails = [];

async function loadEmails() {
  try {
    console.log('📧 Loading emails from backend...');

    const response = await fetch('/api/emails');
    const { success, emails: backendEmails, error } = await response.json();

    if (!success) {
      throw new Error(error);
    }

    console.log(`✅ Loaded ${backendEmails.length} emails`);

    // Merge with localStorage workflow state
    emails = backendEmails.map(email => {
      const localKey = `emailState_${email.message_id}`;
      const localState = localStorage.getItem(localKey);

      if (localState) {
        const state = JSON.parse(localState);
        email.status = state.status || email.status;
        email.reportedBy = state.reportedBy;
        email.reportedTime = state.reportedTime;
      }

      return email;
    });

    // Render emails
    renderEmails(emails);

  } catch (error) {
    console.error('❌ Failed to load emails:', error);

    // Fallback to hardcoded emails
    console.log('Falling back to hardcoded email samples');
    loadHardcodedEmails();
  }
}

// Call on page load
window.addEventListener('DOMContentLoaded', () => {
  loadEmails();
});
```

---

## 4. Testing Examples

### 4.1 Test with Sample MIME Email

Create test file: `test-email.txt`

```
From: alice@hospital.org
To: billing@hospital.org
Subject: Lab result for John Doe
Date: Thu, 30 Oct 2025 17:00:00 +0000
Message-ID: phi-test-1@example.com
Content-Type: text/plain; charset=utf-8

Dear Healthcare Provider,

We have received lab results for Patient #2387 (Jane Doe, DOB: 05/15/1982).

URGENT: Abnormal test results detected.

Please review the attached report.

Critical values:
- Hemoglobin: 8.2 g/dL (Low - Normal: 12.0-15.5)
- Platelet count: 95,000/μL (Low - Normal: 150,000-450,000)

Best regards,
Medical Lab Services
lab-report@medlab-info.com
```

**Test with curl:**

```bash
# Read MIME email
MIME_CONTENT=$(cat test-email.txt)

# Call API
curl -X POST http://localhost:3000/api/email/analyze \
  -H "Content-Type: application/json" \
  -d "{\"mime_raw\": \"$MIME_CONTENT\"}"
```

---

### 4.2 Convert Synthetic Emails to MIME

```javascript
// Utility function to convert synthetic email to MIME format
function convertToMIME(syntheticEmail) {
  return `From: ${syntheticEmail.from}
To: ${syntheticEmail.to}
Subject: ${syntheticEmail.subject}
Date: ${new Date().toUTCString()}
Message-ID: <${Date.now()}@hospital-org.com>
Content-Type: text/plain; charset=utf-8

${syntheticEmail.body}`;
}

// Load synthetic emails and test
async function testWithSyntheticEmails() {
  const response = await fetch('/data/synthetic_emails.json');
  const syntheticEmails = await response.json();

  // Test first email
  const mimeEmail = convertToMIME(syntheticEmails[0]);

  const analysisResponse = await fetch('/api/email/analyze', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ mime_raw: mimeEmail })
  });

  const result = await analysisResponse.json();
  console.log('Analysis result:', result);
}
```

---

## 5. DynamoDB Table Schema (Phase 4)

### 5.1 Create Table (AWS CLI)

```bash
aws dynamodb create-table \
  --table-name healthcare-email-decisions \
  --attribute-definitions \
    AttributeName=message_id,AttributeType=S \
    AttributeName=timestamp,AttributeType=S \
  --key-schema \
    AttributeName=message_id,KeyType=HASH \
    AttributeName=timestamp,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-2
```

### 5.2 Add Global Secondary Index (for status queries)

```bash
aws dynamodb update-table \
  --table-name healthcare-email-decisions \
  --attribute-definitions \
    AttributeName=status,AttributeType=S \
    AttributeName=created_at,AttributeType=S \
  --global-secondary-index-updates \
    "[{\"Create\":{\"IndexName\":\"status-created_at-index\",\"KeySchema\":[{\"AttributeName\":\"status\",\"KeyType\":\"HASH\"},{\"AttributeName\":\"created_at\",\"KeyType\":\"RANGE\"}],\"Projection\":{\"ProjectionType\":\"ALL\"}}}]" \
  --region us-east-2
```

### 5.3 Example Item

```json
{
  "message_id": "phi-test-1@example.com",
  "timestamp": "2025-11-14T22:20:34Z",
  "sender": "alice@hospital.org",
  "subject": "Lab result for John Doe",
  "decision": "QUARANTINE",
  "risk": 10,
  "content_classification": "safe",
  "content_confidence": 0.79,
  "phi_entities": 4,
  "status": "quarantined",
  "hitl_status": "required",
  "s3_key": "runs/2025/11/14/phi-test-1@example.com_222034.json",
  "created_at": "2025-11-14T22:20:34Z",
  "updated_at": "2025-11-14T22:20:34Z"
}
```

---

## 6. IAM Policy for Express Backend

Create IAM user or role with this policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LambdaInvoke",
      "Effect": "Allow",
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:us-east-2:455185968614:function:sender-intel-controller"
    },
    {
      "Sid": "S3Access",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::sc-intel-decisions-455185968614-us-east-2",
        "arn:aws:s3:::sc-intel-decisions-455185968614-us-east-2/*"
      ]
    },
    {
      "Sid": "DynamoDBAccess",
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:Query",
        "dynamodb:Scan"
      ],
      "Resource": [
        "arn:aws:dynamodb:us-east-2:455185968614:table/healthcare-email-decisions",
        "arn:aws:dynamodb:us-east-2:455185968614:table/healthcare-email-decisions/index/*"
      ]
    }
  ]
}
```

---

## 7. Next Steps

### Before Implementation
1. ✅ Review all code examples
2. ✅ Set up AWS credentials in `.env`
3. ✅ Test Lambda connection: `aws lambda invoke --function-name sender-intel-controller --payload '{"mime_raw":"test"}' output.json`
4. ✅ Verify S3 bucket access: `aws s3 ls s3://sc-intel-decisions-455185968614-us-east-2/runs/`

### Phase 1: Basic Connection (Week 1)
- [ ] Install AWS SDK (`npm install aws-sdk`)
- [ ] Add endpoint: `POST /api/email/analyze`
- [ ] Test with sample MIME email
- [ ] Display basic response in frontend

### Phase 2: Rich Data Display (Week 2)
- [ ] Add Sender Intel panel
- [ ] Add PHI panel
- [ ] Add Content Analysis panel
- [ ] Add Decision Reasoning panel

### Phase 3: HITL Workflow (Week 3)
- [ ] Add endpoint: `POST /api/email/hitl`
- [ ] Add HITL action buttons
- [ ] Test full workflow

### Phase 4: Email Ingestion (Week 4)
- [ ] Create DynamoDB table
- [ ] Add endpoints: `GET /api/emails`, `POST /api/email/ingest`
- [ ] Replace hardcoded emails

---

**Document Version:** 1.0
**Last Updated:** 2025-11-18
**⚠️ Remember: These are examples only. Review before implementing!**
