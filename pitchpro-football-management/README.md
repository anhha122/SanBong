# PitchPro | Football Pitch Management System

A Django-based football pitch management and end-of-day reconciliation system with AI-assisted discrepancy analysis. Built as an academic business process management project (MIS3047).

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-5.2-092E20?logo=django&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?logo=javascript&logoColor=black)

## Overview

PitchPro connects customer self-service booking, staff operations and manager approval within one application. Two business workflows share a transaction database but maintain separate business logic and API modules.

*Vietnamese: Hệ thống quản lý đặt sân bóng, vận hành sân và đối soát doanh thu cuối ngày, tích hợp AI hỗ trợ đọc chứng từ và phân tích chênh lệch.*

## Key features

| Module | Capabilities |
| --- | --- |
| Customer portal | Register, sign in, check pitch availability, book a pitch and view personal bookings |
| Process 1 — Pitch operations | Booking, check-in/check-out, cancellation rules, invoicing, deposits, cash/transfer payments, demo QR and inventory |
| Process 2 — Reconciliation | Cash counting, statement entry, transaction matching, discrepancy handling, outstanding invoices, approval, day closing and CSV export |
| AI assistant | Read text-based PDF/TXT/CSV evidence or pasted text; suggest possible discrepancy causes and verification steps |
| Access control | Customer, Staff and Manager roles; server-side access checks and a unified sign-in page |

AI provides recommendations only. It does not edit financial records, approve reports or close reconciliation sessions.

## Technology stack

- **Backend:** Python, Django 5.2, Django ORM, JSON APIs
- **Frontend:** HTML, CSS and vanilla JavaScript
- **Database:** SQLite, Django migrations
- **AI integration:** OpenAI, Gemini or local Ollama (select one provider)
- **Business analysis:** BPMN-to-code mapping, role permissions, business rules and reconciliation test scenarios
- **Testing:** Django automated tests, including mocked AI responses

## Project structure

```text
pitchpro-football-management/
├── assets/                  # Frontend styles and JavaScript
│   ├── css/
│   └── js/
│       └── process_2/       # Reconciliation UI
├── backend/                 # Django application
│   ├── config/              # Settings, routing and WSGI
│   ├── operations/          # Shared data models, admin and demo seed
│   ├── process_1/           # Pitch operations and customer APIs
│   ├── process_2/           # Reconciliation, AI and reporting
│   ├── shared/              # API utilities and serializers
│   ├── manage.py
│   └── requirements.txt
├── docs/                    # Setup and business documentation
│   └── archive/             # Historical implementation notes
├── auth.html                # Unified authentication
├── customer.html            # Customer portal
├── index.html               # Staff / manager dashboard
├── start-windows.bat        # Local Windows startup
├── requirements.txt
├── .gitignore
└── README.md
```

The original application layout is intentionally retained so Django template discovery, static asset paths, imports and migration dependencies remain unchanged.

## Getting started

**Windows:** run `start-windows.bat` from the repository root for a fresh local demo. It installs dependencies, runs migrations, seeds demo data and opens the browser.

Alternatively, use a terminal at the repository root (Python 3.10+):

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
cd backend
..\.venv\Scripts\python.exe manage.py migrate
..\.venv\Scripts\python.exe manage.py seed_demo
..\.venv\Scripts\python.exe manage.py check
..\.venv\Scripts\python.exe manage.py runserver
```

Open <http://127.0.0.1:8000/>. The original SQLite file is deliberately excluded; migrations and `seed_demo` create a new demonstration database. Do not run the demo seeder on production or personal data.

### Demo accounts

| Role | Username | Demo password |
| --- | --- | --- |
| Customer | `khachhang` | `PitchPro@2026` |
| Staff | `nhanvien` | `PitchPro@2026` |
| Manager | `quanly` | `PitchPro@2026` |

These are intentionally public local demo credentials. The manager account is a demo superuser. Never use these credentials for a public deployment.

### AI configuration (optional)

The AI feature is enabled by configuring a provider in the backend environment. Example for Gemini in PowerShell, before starting the server:

```powershell
$env:QT02_AI_PROVIDER = "gemini"
$env:GEMINI_API_KEY = Read-Host "Enter your Gemini API key"
$env:GEMINI_MODEL = "gemini-3.1-flash-lite"
```

The model above is the original application's default; access depends on your provider account. See [AI reconciliation](docs/ai-reconciliation.md) and [Setup](docs/setup.md) for alternatives. Do not commit API keys or uploaded evidence. No `.env` loader is added by this repository cleanup.

## Tests

From `backend/`, with the virtual environment active:

```bash
python manage.py check
python manage.py test
```

See [reconciliation test scenarios](docs/reconciliation-test-scenarios.md). Tests cover booking, access control, payments, reconciliation, approval and mocked AI integration. This repository reorganization did not execute the full Django suite; see [validation notes](docs/repository-cleanup.md).

## Documentation

| Document | Description |
| --- | --- |
| [Setup](docs/setup.md) | Vietnamese installation and demo guide |
| [System overview](docs/system-overview.md) | Original architecture and workflow reference |
| [Authentication and roles](docs/authentication-and-roles.md) | Role-based access and routes |
| [BPMN to code](docs/bpmn-to-code.md) | Mapping business activities to implementation |
| [AI reconciliation](docs/ai-reconciliation.md) | AI scope and provider configuration |
| [Test scenarios](docs/reconciliation-test-scenarios.md) | Manual end-to-end reconciliation tests |
| [Historical notes](docs/archive/) | Earlier implementation stages and changes |

## Scope and limitations

This is a local academic prototype, not a production payment or accounting service. Bank statements are entered manually, QR payments are simulated, customer online payments are not implemented, and SQLite is intended for demonstration. AI outputs require human review. Production deployment requires secure credentials, HTTPS, hardened settings and additional concurrency and data protection controls.
