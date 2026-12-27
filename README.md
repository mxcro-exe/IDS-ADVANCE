<div align="center">

<img src="assets/banner.svg" alt="PREVENT-X: Zero-Downtime Virtual Patching and Network Defense Platform" width="100%">

<br>

**An autonomous, multi-tenant Virtual Patching and Active Network Defense platform for zero-downtime edge protection.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18.2_%2B_TS-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7_%2B_Celery_5-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-197_Tests-22C55E?style=for-the-badge&logo=pytest&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-EAB308?style=for-the-badge)

[**🚀 Quick Start**](#-quick-start) &nbsp;•&nbsp; [**✨ Features**](#-features) &nbsp;•&nbsp; [**🧩 Architecture**](#-architecture) &nbsp;•&nbsp; [**🧪 Testing & CI**](#-testing--ci)

</div>

---

## 💡 Overview

Internet-facing SMB applications face automated exploit traffic immediately after vulnerability disclosure, while application code fixes often lag by weeks. **PREVENT-X** closes that exposure window by synthesizing, staging-validating, and hot-deploying compensating virtual patches directly into an edge Nginx reverse proxy with zero application downtime and atomic rollback.

Alongside its **12 Core Security Modules (`MOD-01` to `MOD-12`)**, PREVENT-X includes an **Active Network Defense Layer** (`backend/app/modules/network_defense/`) covering Windows Defender Firewall (`netsh`) integration, Redis TTL IP containment, sliding-window rate limiting, recursive payload deobfuscation, 10 deep threat detectors, traffic replay verification, decoy honeypots, offline GeoIP policies, and an explainable 16-feature Random Forest classifier.

> [!TIP]
> On Windows, `start.bat` (via `start.ps1`) orchestrates all 7 local lab services in strict dependency order — PostgreSQL (`:54320`), Redis (`:6379`), Upstream App (`:8086`), Nginx WAF Proxy (`:8085`), Celery Worker, FastAPI Backend (`:8002`), and React Frontend (`:5173`).

---

## 🧭 Edge Protection & Virtual Patching Flow

```mermaid
flowchart LR
    A(["🌐 External Traffic"]) --> B(["🛡️ Nginx Edge Proxy<br/>Virtual Patch Rules :8085"])
    B --> C(["🔓 Multi-Pass Normalizer<br/>& 10 Threat Detectors"])
    C --> D(["⏱️ Redis Rate Limit<br/>GeoIP & Honeypots"])
    D --> E(["🤖 16-Feature ML<br/>& Zero-Trust Engine"])
    E -->|"Exploit / Ban"| F(["🚫 HTTP 403 + Firewall<br/>netsh & Redis TTL"])
    E -->|"Verified Clean"| G(["🖥️ Upstream App :8086<br/>+ SSE Telemetry :8002"])
    classDef blue fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef amber fill:#d97706,stroke:#fcd34d,color:#fff
    classDef violet fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef red fill:#dc2626,stroke:#fca5a5,color:#fff
    classDef teal fill:#0f766e,stroke:#5eead4,color:#fff
    class A,B blue
    class C,D amber
    class E violet
    class F red
    class G teal
```

---

## ✨ Features

### 🧩 12 Core Security Modules (`MOD-01` – `MOD-12`)

| Module | Name | Core Responsibility |
| :-: | --- | --- |
| **MOD-01** | **Attack Surface Intelligence** | CT log, DNS, RDAP & CNAME discovery (`attack_surface/`) with SSRF socket-pinning protection |
| **MOD-02** | **Vulnerability Mapping** | CPE matching, vulnerability feed ingestion, and deterministic risk scoring (`vulnerability/`) |
| **MOD-03** | **Attack Path Analysis** | NetworkX DAG attack graph engine, MITRE ATT&CK mapper, and remediation guidance (`attack_path/`) |
| **MOD-04** | **Zero Trust Security** | Continuous asset trust evaluation, anomaly scoring, and automated trust response (`zero_trust/`) |
| **MOD-05** | **AI Threat Intelligence** | Threat intel tracking and emerging exposure correlation (`zero_trust/threat_intel_engine.py`) |
| **MOD-06** | **Proactive Security Hardening** | Security header synthesis, rate-limit profiles, and edge hardening policies |
| **MOD-07** | **Zero-Day & Unknown Threat** | Behavioral anomaly scoring and outlier flagging (`zero_trust/anomaly_engine.py`) |
| **MOD-08** | **Intelligent Virtual Patching** | Nginx virtual-patch rule generation, compilation (`waf_compiler.py`), and proxy reload |
| **MOD-09** | **Real-Time Traffic Monitoring** | Edge log parsing, correlation engine, log sanitization, and live SSE streaming (`monitoring/`) |
| **MOD-10** | **Automated Security Validation** | Non-destructive exploit probe test suite verifying patches in staging (`security_validation/`) |
| **MOD-11** | **Response & Reliable Rollback** | Distributed lock coordination (`distributed_lock.py`) and one-click rollback (`rollback_orchestrator.py`) |
| **MOD-12** | **Centralized SMB Security Center** | Multi-tenant posture overview, incident tracking, RBAC, and audit trails |

### 🌐 Active Network Defense & Platform Engineering

<table>
<tr>
<td width="50%" valign="top">

#### 🔎 10 Deep Detectors & Deobfuscation
`network_defense/detection/engine.py` & `normalization/normalizer.py` decode recursive URL/hex/unicode/HTML/Base64 evasion and detect **SSRF**, **XXE**, **SSTI**, **NoSQLi**, **LDAPi**, **Open Redirect**, **HTTP Smuggling**, **GraphQL Abuse**, **Mass Assignment**, and **JWT None/Tampering**.

</td>
<td width="50%" valign="top">

#### 🧱 Host Firewall & Redis Containment
`network_defense/firewall/executor.py` orchestrates Windows Defender Firewall (`netsh advfirewall`) rules safely, paired with Redis TTL IP bans (`blocking/service.py`) and sliding-window rate limits (`rate_limiting/limiter.py`).

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🪤 Honeypots, GeoIP & ML Classifier
`honeypot/service.py` captures reconnaissance on decoy routes, `geoip/service.py` applies offline country/CIDR policies, and `ml/classifier.py` evaluates 16 extracted traffic features with explainable importance.

</td>
<td width="50%" valign="top">

#### 🔐 Multi-Tenant Security & Migrations
Argon2id password hashing (`argon2-cffi`), JWT session lifecycle, CSRF protection (`csrf_middleware.py`), security headers, tenant-scoped repositories, and 11 Alembic migrations (`backend/migrations/versions/`).

</td>
</tr>
</table>

---

## 🚀 Quick Start

### 1️⃣ Prerequisites
- **Python 3.10+** & **Node.js 18+ / npm**
- **PostgreSQL 16** & **Redis 7** (or use Docker Compose / the local Windows lab orchestrator)

### 2️⃣ Launch

**🪟 Windows, one-click 7-service lab:**
```powershell
copy .env.example .env
.\start.bat
# Or in PowerShell: .\start.ps1
```
To verify lab health or shut down cleanly: `.\scripts\check_lab.ps1` and `.\scripts\stop_lab.ps1`.

> [!CAUTION]
> Review `.env.example` and rotate `SECRET_KEY`, `BOOTSTRAP_TOKEN`, and initial administrator credentials (`scripts/bootstrap_admin.py` / `scripts/rotate_admin_credential.py`) before exposing any instance outside local development.

<details>
<summary><b>🐧 🍎 Manual & Docker Compose setup</b></summary>

<br>

**Manual multi-terminal setup:**
```bash
git clone https://github.com/mxcro-exe/IDS-ADVANCE.git
cd IDS-ADVANCE
cp .env.example .env

# 1. Backend & migrations
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r backend/requirements.txt
cd backend && python -m alembic upgrade head && cd ..
python scripts/bootstrap_admin.py
uvicorn backend.app.main:app --host 0.0.0.0 --port 8002 --reload

# 2. Celery worker (separate terminal)
celery -A backend.app.workers.celery_app worker --loglevel=info -P solo

# 3. Frontend SPA (separate terminal, :5173)
npm --prefix frontend install
npm --prefix frontend run dev
```

**Docker Compose (PostgreSQL + Redis + FastAPI + Celery + React + Nginx on `:80`):**
```bash
docker-compose up -d --build
```

</details>

---

## 🧩 Architecture

```mermaid
flowchart LR
    UI["🖥️ React 18 SPA<br/>frontend/ :5173"] <-->|"Cookie / Bearer + CSRF<br/>REST & SSE"| API["⚡ FastAPI Backend<br/>22 v1 Routers :8002"]
    API <--> CORE["🛡️ 12 Core Modules<br/>+ Network Defense Layer"]
    API <--> CEL["⚙️ Celery 5 Workers<br/>& Distributed Locks"]
    API -->|"Nginx Rules & Reload"| EDGE["🌐 Nginx Edge Proxy<br/>:8085 -> Upstream :8086"]
    API <--> PG["🐘 PostgreSQL 16<br/>11 Alembic Migrations"]
    CEL <--> RD["🔴 Redis 7<br/>Cache, Rate Limit, Broker"]
    classDef ui fill:#2563eb,stroke:#93c5fd,color:#fff
    classDef core fill:#7c3aed,stroke:#c4b5fd,color:#fff
    classDef sec fill:#d97706,stroke:#fcd34d,color:#fff
    classDef ext fill:#0f766e,stroke:#5eead4,color:#fff
    class UI,API ui
    class CORE,CEL core
    class EDGE sec
    class PG,RD ext
```

<details>
<summary><b>📁 Project Structure</b></summary>

<br>

```text
IDS-ADVANCE/
├── backend/
│   ├── alembic.ini                # Alembic configuration
│   ├── requirements.txt           # Pinned FastAPI, SQLAlchemy, Celery, Redis, Argon2 deps
│   ├── app/
│   │   ├── main.py                # FastAPI entrypoint, CSRF/rate-limit/security-header middleware
│   │   ├── api/v1/                # router.py + 22 v1 endpoint modules
│   │   ├── core/                  # config, distributed_lock, exceptions, logging
│   │   ├── database/              # SQLAlchemy base, GUID type, session
│   │   ├── integrations/          # redis_client.py
│   │   ├── middleware/            # csrf_middleware, rate_limit_middleware, security_headers
│   │   ├── models/ & schemas/     # ORM models & Pydantic schemas
│   │   ├── repositories/ & services/
│   │   ├── security/              # argon2 passwords, JWT tokens, permissions, CSRF, rate limiter
│   │   ├── workers/               # celery_app.py & background tasks
│   │   └── modules/               # definitions.py (MOD-01..12) + attack_surface, vulnerability,
│   │                              # attack_path, zero_trust, virtual_patch, monitoring,
│   │                              # security_validation, network_defense/
│   ├── migrations/versions/       # 001_initial_schema .. 011_monitoring_security_center
│   └── tests/                     # 29 pytest modules (197 tests)
├── frontend/
│   ├── package.json               # React 18, TypeScript, Vite, Tailwind CSS, Recharts, Vitest
│   ├── src/pages/                 # 18 SPA pages (Dashboard, AttackSurface, AttackPaths,
│   │                              # VirtualPatching, SecurityValidation, NetworkDefense, ZeroTrust, ...)
│   └── tests/                     # 11 Vitest component test suites
├── infrastructure/                # Dockerfiles, Nginx configs, postgres init.sql, redis.conf
├── scripts/                       # bootstrap_admin, rotate_admin_credential, start/stop/check_lab
├── docs/                          # Architecture diagrams, ADRs, deployment & demo guides
├── .github/workflows/ci.yml       # GitHub Actions CI (Pytest + Vitest + Vite build)
├── docker-compose.yml             # 6-service containerized stack
├── start.bat & start.ps1          # One-click Windows 7-service lab orchestrator
└── LICENSE                        # MIT License
```

</details>

---

## 🧪 Testing & CI

```bash
python -m pytest backend/tests -v     # runs all 29 backend test modules (197 tests)
npm --prefix frontend test            # runs all 11 Vitest frontend suites
npm --prefix frontend run build       # TypeScript compile + Vite production bundle
python scripts/audit_execution.py     # automated runtime health & integration audit
```

---

<div align="center">

## 📄 License

Released under the [MIT License](LICENSE).

</div>
