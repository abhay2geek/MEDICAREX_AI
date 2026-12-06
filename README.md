# 🏥 MediCareX AI
### AI-Powered Hospital Operations Intelligence & Smart Care Discovery

<p align="center">
  <b>Smarter Hospital Operations. Intelligent Insights. Better Healthcare Coordination.</b>
</p>

<p align="center">
  An AI-enhanced hospital management platform combining operational intelligence, medicine stock-risk analysis, intelligent alert management, and patient-side hospital discovery.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Hackathon-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/AI-Gemini%20%7C%20Rule--Based-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Backend-Node.js%20%7C%20Express-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Prototype-orange?style=for-the-badge" />
</p>

---

## 🌟 Overview

**MediCareX AI** is an intelligent upgrade to the existing MediCareX Hospital Operations Console.

It transforms a traditional hospital operations dashboard into an AI-assisted healthcare coordination platform by introducing a Node.js/Express backend, AI-powered operational insights, and an intelligent patient-side Smart Care Finder.

The platform helps hospital staff understand operational conditions, identify potential medicine shortages, analyse alerts, and generate daily reports. Patients can discover suitable hospitals based on predefined resource requirements and location.

> ⚠️ **Important:** MediCareX AI is a demonstration prototype, not a medical diagnosis or treatment system. All directory and operational data are synthetic demo data. It is not connected to real hospital infrastructure.

## ✨ Key Features

### 🤖 1. AI Operations Copilot

An AI-assisted conversational interface that answers hospital operational questions using predefined, authorised, read-only tools.

- Natural-language operational queries
- 10 predefined operational tools
- Context-aware responses using hospital data
- Suggested prompts and chat history
- Data-source references and freshness indicators
- Gemini-powered responses when configured
- Deterministic rule-based fallback when AI is unavailable
- Response validation to prevent unsupported numbers and clinical claims

### 💊 2. Medicine Stock-Risk Intelligence

Helps hospital staff identify medicines that may require attention.

- Stock versus minimum-stock comparison
- Average daily dispensing analysis
- Estimated days of stock remaining
- Transparent run-rate calculations
- Risk classification and suggested reorder quantities
- Explanation of the calculation basis

When sufficient dispensing history is unavailable, the system clearly displays a rule-based risk indicator rather than claiming to make a prediction.

### 🚨 3. Intelligent Alert Analysis

Converts operational alerts into more actionable information.

- Alert grouping and duplicate detection
- Priority classification with explanations
- Suggested next operational steps
- Group-level acknowledgement
- Explicit staff confirmation before acknowledgement
- Audit logging of accepted actions

Suggestions are never automatically applied.

### 📊 4. AI Daily Operations Report

Generates structured daily hospital operations reports.

- Operational KPI summaries
- Critical issue identification
- Medicine stock-risk overview
- Alert analysis
- JSON report preview
- PDF report generation using PDFKit
- Gemini-generated executive summaries when configured
- Deterministic fallback summaries

### 🏥 5. AI Smart Care Finder

A patient-side hospital discovery feature designed to help users identify hospitals based on predefined resource requirements.

**How it works:**

1. Select one of the 10 predefined condition categories or enter a short description.
2. The system maps the input to a predefined category using Gemini or keyword-based rules.
3. Share your location through browser geolocation or enter a city/state manually.
4. The backend evaluates hospitals using available specialists, facilities, beds, ambulance availability, distance, and data freshness.
5. View ranked hospital results with suitability information.
6. Select a hospital and submit a bed request or use available contact options.

**Additional capabilities:**

- Hospital suitability ranking
- Emergency, ICU, General and Maternity bed request options
- Ambulance contact when a number is listed
- Hospital contact through telephone links
- Staff-side bed request management
- Accept/reject request workflow
- Request expiry after 30 minutes
- Explicit indication that acceptance is not a confirmed admission

**Data transparency:**

- Unverified resources are labelled clearly.
- Missing resources are displayed as Not Listed.
- Hospitals missing required resources are excluded.
- No bed is automatically reserved or allocated.

### 🏥 6. Hospital Operations Console

The original MediCareX functionality remains intact.

- Bed management
- Doctor management
- Medicine inventory
- Ambulance management
- Operational alerts
- Activity logs
- Role-based demo access
- English/Hindi interface
- Hospital selection
- Demo data simulator

### 🔐 7. Security & Privacy

Security has been considered throughout the backend architecture.

- HMAC-signed, expiring session tokens
- Role-based and hospital-specific access checks
- Staff-only AI operations endpoints
- Input sanitisation and PII scrubbing
- API rate limiting
- Request body-size limits
- Timeout handling
- Generic error responses
- Server-side Gemini API key handling
- Audit logging
- No model-generated SQL execution
- Clinical question refusal

The AI cannot directly admit/discharge patients, modify bed or ambulance status, or edit medicine stock.

---

## 🧠 AI Architecture

MediCareX AI uses a controlled AI-assisted architecture rather than allowing an LLM to directly access or modify hospital operations.

```text
             PATIENT / HOSPITAL STAFF
                       |
                       v
              MEDICAREX FRONTEND
                (Browser + UI)
                       |
                       v
             NODE.JS / EXPRESS API
                       |
             +---------+---------+
             |                   |
             v                   v
       Authentication       Data Sanitiser
             |                   |
             +---------+---------+
                       |
                       v
               OPERATIONAL TOOLS
                 (10 Read-only)
                       |
                       v
              GEMINI AI / RULES
                       |
                       v
              RESPONSE VALIDATOR
                       |
             +---------+---------+
             |                   |
             v                   v
       Validated AI         Deterministic
         Response             Fallback
             |                   |
             +---------+---------+
                       |
                       v
              INSIGHTS / REPORTS
```

### AI Safety Design

- The LLM selects from predefined tool names.
- Backend logic executes the actual tools.
- No SQL is generated by the model.
- AI explanations are validated against tool results.
- Unsupported numbers and clinical wording are rejected.
- Invalid or unavailable AI responses fall back to deterministic logic.
- All operational data remains labelled as demo data.

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| AI Integration | Google Gemini API |
| AI Fallback | Rule-based processing |
| Storage | Browser IndexedDB, in-memory server snapshots |
| Audit | Append-only JSONL logs |
| PDF Generation | PDFKit |
| Testing | Node.js tests, headless Chromium checks |
| Data | Synthetic demo hospital directory |

## 🏗️ Architecture & Data Flow

The frontend maintains the existing browser-side operational state using IndexedDB.

When an authorised user accesses AI features:

1. The browser creates an operational snapshot.
2. The snapshot is sent to the Express backend.
3. A strict whitelist sanitiser creates a de-identified operational mirror.
4. The backend applies authentication and role checks.
5. Predefined tools retrieve relevant operational information.
6. Gemini processes permitted tool results when configured.
7. The response validator checks the generated output.
8. The backend returns validated AI insights or a deterministic fallback.

The server maintains an in-memory per-session snapshot with a session-based lifetime.

## 🔌 API Endpoints

### Authentication & Synchronisation

| Method | Endpoint |
|---|---|
| POST | `/api/session` |
| POST | `/api/session/switch` |
| POST | `/api/sync` |
| GET | `/api/health` |

### AI Operations

| Method | Endpoint |
|---|---|
| GET | `/api/ai/status` |
| POST | `/api/ai/copilot` |
| GET | `/api/ai/insights` |
| GET | `/api/ai/medicine-risk` |
| GET | `/api/ai/alerts` |
| POST | `/api/ai/report` |
| POST | `/api/ai/report/pdf` |
| GET | `/api/ai/audit` |
| POST | `/api/ai/audit/accept` |

### Smart Care Finder

| Method | Endpoint |
|---|---|
| GET | `/api/care/conditions` |
| POST | `/api/care/interpret` |
| POST | `/api/care/search` |
| POST / GET | `/api/care/requests` |
| POST | `/api/care/requests/:id/cancel` |
| GET | `/api/care/staff/requests` |
| POST | `/api/care/staff/requests/:id/decide` |
| POST | `/api/care/staff/publish` |
| POST | `/api/care/staff/unpublish` |

**Access control:** AI operations require a staff token. Patient-side Care Finder endpoints use viewer/patient sessions, while staff management endpoints require staff authorisation and hospital scoping.

## 🚀 Getting Started

### Prerequisites

Make sure you have:

- Node.js installed
- npm installed
- Git installed

### 1. Clone the repository

```bash
git clone https://github.com/abhay2geek/MEDICAREX_AI.git
cd MEDICAREX_AI
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file using the example configuration:

```bash
cp .env.example .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

Configure the required secrets and optional AI settings:

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_configured_model
STAFF_ACCESS_CODE=your_private_staff_code
TOKEN_SECRET=your_long_random_secret
PORT=3000
```

Never commit your `.env` file or expose API keys.

### 4. Start the application

```bash
npm start
```

Open:

```text
http://localhost:3000
```

### 5. Run tests

```bash
npm test
```

The application supports deterministic rule-based fallback operation when a Gemini API key is not configured.

## 🧪 Testing & Validation

Reported test results from the project build:

| Test Category | Result |
|---|---:|
| Backend automated tests | 47/47 passed |
| Browser validation checks | 22/22 passed |
| Care Finder test suite | 19 tests |
| Care Finder browser checks | 26 checks |

Testing covers:

- Input sanitisation and privacy protections
- Authentication and authorisation
- Hospital-specific data isolation
- AI response validation
- Hallucinated-number rejection
- Gemini outage and fallback handling
- Medicine stock-risk calculations
- Alert grouping
- PDF report generation
- Patient/staff access restrictions
- Care Finder matching and request workflows

*These are reported development-time results; rerun the tests in your own environment to independently verify them.*

## ⚠️ Known Limitations

MediCareX AI is a hackathon/prototype implementation. The following limitations are important:

1. All default hospital operational data is synthetic.
2. The Care Finder directory contains 72 generated demo hospitals.
3. There are no live hospital or government healthcare integrations.
4. The Gemini API has not yet been verified against the real service in the build environment.
5. Medicine stock forecasting uses a simple run-rate calculation, not a trained predictive ML model.
6. Forecast accuracy has not been evaluated.
7. The backend uses in-memory session snapshots and does not use an external database.
8. Staff authentication uses a shared access code rather than individual staff accounts.
9. Bed requests do not constitute confirmed admissions or reservations.
10. The condition-to-resource mapping is a draft requiring clinical review.
11. No production-grade hospital identity or patient management integration exists.
12. The existing browser application remains the source of operational data.

**This project must not be used to make clinical decisions or as a substitute for professional medical judgement.**

## 🔮 Future Scope

Potential improvements include:

- Integration with verified hospital data sources
- Persistent database-backed operational storage
- Individual staff authentication and permissions
- Real-time hospital availability updates
- Improved medicine demand forecasting with evaluated ML models
- Clinical review of condition-resource mappings
- Multilingual AI-assisted patient experience
- Interactive map integration
- Production-grade monitoring and deployment
- Expanded automated UI and security testing

## 🌍 Deployment

A separate Render web service can be created using this project.

Before production deployment:

1. Configure `GEMINI_API_KEY` securely.
2. Generate a strong `TOKEN_SECRET`.
3. Change `STAFF_ACCESS_CODE`.
4. Configure persistent storage for audit and request files if needed.
5. Verify `/api/health`.
6. Test authentication, authorisation, and all API endpoints.
7. Complete a security and clinical review.

Do not connect the prototype to real hospital operations without the required validation and safeguards.

---

## 👨‍💻 Project

**MediCareX AI — AI-Powered Hospital Operations Intelligence**

Developed as a hackathon project, building upon the existing MediCareX Hospital Operations Console.

**Repository:** https://github.com/abhay2geek/MEDICAREX_AI

---

<p align="center">
  <b>🏥 MediCareX AI</b><br/>
  <i>Bringing Intelligence to Hospital Operations & Healthcare Coordination.</i>
</p>
