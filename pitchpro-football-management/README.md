<div align="center">

# ⚽ PitchPro

### Football Pitch Management & AI-Assisted Revenue Reconciliation

**From customer booking to daily financial closing — one connected business workflow.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.2-092E20?style=for-the-badge&logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

![AI](https://img.shields.io/badge/AI-Evidence%20Analysis-7C3AED?style=flat-square)
![BPMN](https://img.shields.io/badge/Business%20Analysis-BPMN-0F766E?style=flat-square)
![Project](https://img.shields.io/badge/Project-Academic%20Prototype-64748B?style=flat-square)

[Overview](#-project-overview) · [Features](#-key-features) · [AI Integration](#-ai-powered-assistance) · [Architecture](#-system-architecture) · [Quick Start](#-quick-start)

</div>

---

## 📌 Project Overview

**PitchPro** is a web-based football pitch management system developed as an academic Business Process Management project (MIS3047). It connects customer booking, staff operations, payment tracking and end-of-day revenue reconciliation in a single application.

The project translates business requirements into executable workflows, combining **business analysis, full-stack development, database modeling, AI integration and software testing**.

> **Vietnamese:** Hệ thống quản lý sân bóng, đặt sân, vận hành, thanh toán và đối soát doanh thu cuối ngày. AI hỗ trợ đọc chứng từ và gợi ý nguyên nhân chênh lệch, trong khi nhân viên và quản lý vẫn chịu trách nhiệm kiểm tra, phê duyệt.

| 2 connected business processes | 3 user roles | 3 configurable AI providers |
| :---: | :---: | :---: |
| Pitch Operations & Reconciliation | Customer · Staff · Manager | Gemini · OpenAI · Ollama |

### Business problem & solution

| Business challenge | PitchPro solution |
| --- | --- |
| Fragmented booking and pitch availability | Centralized booking and availability checking |
| Difficult tracking of payments and services | Linked bookings, invoices, payments and inventory |
| Manual comparison of cash and bank transactions | Structured daily reconciliation and exception detection |
| Time-consuming investigation of discrepancies | AI-assisted evidence analysis and suggested verification steps |
| Unclear approval responsibility | Role-based access and manager approval workflow |

## ✨ Key Features

| Module | Implemented capabilities |
| --- | --- |
| **Customer Portal** | Account registration, login, pitch availability, booking and personal booking history |
| **QT01 — Pitch Operations** | Booking, check-in/out, cancellation rules, invoicing, deposits, cash/bank transfer payments, simulated QR and inventory |
| **QT02 — Revenue Reconciliation** | Cash count, manual bank statement entry, transaction matching, discrepancy detection, exception resolution, outstanding items, manager approval, closing and CSV export |
| **AI Evidence Analysis** | Extract text from supported evidence, suggest possible causes of discrepancies and identify verification steps |
| **Authentication & Authorization** | Unified login, role-based routing and server-side permission checks |

### User roles

| Role | Main responsibilities |
| --- | --- |
| 👤 **Customer** | Check availability, book pitches and view personal bookings |
| 🧑‍💻 **Staff** | Operate pitches, process payments, reconcile revenue and explain exceptions |
| 🛡️ **Manager** | Review exceptions, approve or return reconciliation reports, and close sessions |

## 🔄 Business Process Workflow

### QT01 — Football Pitch Operations

```mermaid
flowchart LR
    A[Check availability] --> B[Create booking]
    B --> C[Check in]
    C --> D[Add services]
    D --> E[Check out / invoice]
    E --> F[Record payment]
    F --> G[Transaction records]
```

### QT02 — End-of-day Revenue Reconciliation

```mermaid
flowchart TD
    A[Open daily session] --> B[Count cash and enter bank statement]
    B --> C[Compare transaction records]
    C --> D{Discrepancy detected?}
    D -->|Yes| E[Review evidence and explain exception]
    E -. Optional .-> F[AI suggests causes and checks]
    F -. Human review .-> E
    E --> G[Resolve / review exceptions]
    D -->|No| H[Submit reconciliation report]
    G --> H
    H --> I{Manager review}
    I -->|Return| J[Staff revises report]
    J --> H
    I -->|Approve| K[Lock session and export report]
```

The diagrams are simplified workflow summaries. Detailed business rules and mappings are available in [BPMN-to-code documentation](docs/bpmn-to-code.md).

## 🤖 AI-Powered Assistance

AI is integrated into **QT02 exception investigation**, where staff can provide supporting evidence when financial discrepancies are detected.

```mermaid
flowchart LR
    A[PDF / TXT / CSV or pasted text] --> B[Extract text]
    B --> C[Combine exception context]
    C --> D[Configured AI provider]
    D --> E[Structured suggestions]
    E --> F[Staff and manager review]
```

| Input | AI output |
| --- | --- |
| Text-based PDF, TXT, CSV or pasted evidence | Possible causes of the discrepancy |
| Reconciliation exception context | Relevant evidence and uncertain points |
| Existing transaction information | Recommended verification steps and suggestions |

**Human-in-the-loop:** AI provides recommendations only. It does not modify financial records, approve reports or lock reconciliation sessions. Analysis history is stored for review.

**Technical implementation:** `backend/process_2/ai_service.py` supports configurable Gemini, OpenAI and local Ollama integrations. The application uses one configured provider at a time, with structured JSON responses.

[Explore the AI module →](backend/process_2/ai_service.py) · [Read AI documentation →](docs/ai-reconciliation.md)

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph UI[Presentation Layer]
        A[Customer portal]
        B[Staff / Manager dashboard]
    end
    subgraph BE[Django Application]
        C[Authentication and JSON APIs]
        D[Process 1 - Pitch operations]
        E[Process 2 - Reconciliation]
        F[Shared models and utilities]
    end
    A --> C
    B --> C
    C --> D
    C --> E
    D --> F
    E --> F
    F --> G[(SQLite database)]
    E --> H[AI provider]
    H --> E
```

### Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Backend | Python, Django 5.2, Django ORM, JSON APIs |
| Database | SQLite, Django migrations |
| AI integration | Gemini API, OpenAI API, Ollama |
| Document processing | pypdf, text and CSV processing |
| Analysis & testing | BPMN-to-code mapping, business rules, Django automated tests, manual test scenarios |

## 📂 Project Structure

```text
.
├── assets/                  # CSS and JavaScript
│   ├── css/
│   └── js/
├── backend/
│   ├── config/              # Django settings and routing
│   ├── operations/          # Shared business models and demo data
│   ├── process_1/           # Booking and pitch operations
│   ├── process_2/           # Reconciliation and AI services
│   ├── shared/              # API helpers and serializers
│   ├── manage.py
│   └── requirements.txt
├── docs/                    # Business and technical documentation
├── auth.html                # Authentication
├── customer.html            # Customer portal
├── index.html               # Staff / manager dashboard
├── start-windows.bat        # Local demo launcher
├── requirements.txt
├── .gitignore
└── README.md
```

## 🎯 Skills Demonstrated

| Area | Project evidence |
| --- | --- |
| **Business Analysis** | Process modeling, workflow decomposition, business rules, role permissions and BPMN-to-code mapping |
| **Backend Development** | Modular Django applications, ORM, JSON endpoints, validation and access control |
| **Frontend Development** | Customer and staff/manager interfaces, JavaScript-driven interactions |
| **Database Design** | Relational models for bookings, invoices, payments and reconciliation records |
| **AI Application** | Evidence text extraction, provider integration, structured suggestions and human review |
| **Software Testing** | Automated Django tests, mocked AI responses, permission checks and manual workflow scenarios |

## 🚀 Quick Start

**Requirements:** Python 3.10+ and pip. Internet access is needed to install dependencies.

### Option 1 — Windows launcher

From the repository root, double-click **`start-windows.bat`**. It prepares the local environment, installs dependencies, applies migrations, creates demo data and opens the browser.

### Option 2 — Manual setup (PowerShell)

```powershell
git clone https://github.com/anhha122/SanBong.git
cd SanBong
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
cd backend
..\.venv\Scripts\python.exe manage.py migrate
..\.venv\Scripts\python.exe manage.py seed_demo
..\.venv\Scripts\python.exe manage.py runserver
```

Open **[http://127.0.0.1:8000/](http://127.0.0.1:8000/)**.

> These commands assume the application files are at the repository root. If the repository contains an additional `pitchpro-football-management/` folder, enter that folder first.

### Demo accounts

| Role | Username | Password |
| --- | --- | --- |
| Customer | `khachhang` | `PitchPro@2026` |
| Staff | `nhanvien` | `PitchPro@2026` |
| Manager | `quanly` | `PitchPro@2026` |

These credentials are for local demonstration only. Never use them in a public deployment. The original database is not included; the demo seed command creates sample data. Do not run the seeder against production or personal data.

### Optional AI configuration

Choose a provider before starting Django. For example, configure Gemini in PowerShell:

```powershell
$env:QT02_AI_PROVIDER = "gemini"
$env:GEMINI_API_KEY = Read-Host "Enter your Gemini API key"
$env:GEMINI_MODEL = Read-Host "Enter an available Gemini model name"
```

Use a model available to your API account. Restart the server from the same terminal. API keys must remain private and must never be committed to Git. Use synthetic or redacted evidence.

See the [installation guide](docs/setup.md) for OpenAI and Ollama configuration.

## 🧪 Testing & Quality Assurance

The repository includes automated Django test cases and manual reconciliation scenarios covering customer access, booking operations, payment handling, reconciliation exceptions, manager permissions and mocked AI responses.

From `backend/`, using the configured Python environment:

```bash
python manage.py check
python manage.py test
```

| Test area | Example scenario |
| --- | --- |
| Authorization | Staff cannot approve or lock reconciliation sessions |
| Payment | Pending QR payments are excluded until confirmed |
| Reconciliation | Missing transaction references generate exceptions |
| Approval | Changed source transactions prevent approval of stale reports |
| AI | Mocked provider responses and error handling |

[View manual test scenarios →](docs/reconciliation-test-scenarios.md)

**Validation note:** The full Django suite and live AI calls were not executed during the repository reorganization. No pass rate or measured performance improvement is claimed.

## 📚 Documentation

| Resource | Description |
| --- | --- |
| [System Overview](docs/system-overview.md) | System architecture and business workflows |
| [BPMN to Code](docs/bpmn-to-code.md) | Mapping process activities to source code |
| [Authentication & Roles](docs/authentication-and-roles.md) | Access control and role-specific routing |
| [AI Reconciliation](docs/ai-reconciliation.md) | Evidence analysis and provider configuration |
| [Test Scenarios](docs/reconciliation-test-scenarios.md) | End-to-end manual test cases |
| [Setup Guide](docs/setup.md) | Local installation and demo configuration |

## 📈 Scope & Future Improvements

PitchPro is an academic prototype, not a production accounting or payment platform. Bank statements are manually entered, QR payments are simulated, customer online payment is not implemented, and SQLite is used for local demonstration.

Potential next steps:

- PostgreSQL and production-ready configuration.
- Secure integration with real payment gateways and bank statement sources.
- Expanded automated testing and CI/CD.
- Stronger deployment security and privacy controls.

---

<div align="center">

### PitchPro · Business Analysis × Software Development × Applied AI

Academic project | Management Information Systems

[GitHub Repository](https://github.com/anhha122/SanBong)

</div>
