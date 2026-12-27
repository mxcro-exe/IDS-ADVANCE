<div align="center">

<img src="assets/banner.svg" alt="PREVENT-X Enterprise Multi-Tenant Virtual Patching & Active Network Defense Platform" width="100%">

<br><br>

**Multi-Tenant Attack-Surface Discovery, Zero-Downtime Virtual Patching & Active Network Defense (`MOD-01` – `MOD-12`)**

[![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-0B0F19?style=for-the-badge&logo=fastapi&logoColor=22D3EE)](backend/requirements.txt)
[![React 18](https://img.shields.io/badge/React_18-18_SPA_Pages-0B0F19?style=for-the-badge&logo=react&logoColor=61DAFB)](frontend/package.json)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-11_Alembic_Migrations-0B0F19?style=for-the-badge&logo=postgresql&logoColor=60A5FA)](backend/migrations/versions/)
[![Celery + Redis](https://img.shields.io/badge/Celery_5_+_Redis_7-Distributed_Locks-0B0F19?style=for-the-badge&logo=redis&logoColor=F87171)](backend/app/workers/celery_app.py)
[![GitHub CI](https://img.shields.io/badge/CI-197_Pytest_+_11_Vitest-0B0F19?style=for-the-badge&logo=githubactions&logoColor=34D399)](.github/workflows/ci.yml)

[**🗂️ Entity Schema**](#-multi-tenant-entity--containment-model) &nbsp;•&nbsp; [**🧩 Modules & Defense**](#-12-core-modules--active-network-defense) &nbsp;•&nbsp; [**🧰 Toolchain**](#-enterprise-tools--18-spa-pages) &nbsp;•&nbsp; [**⚙️ 7-Service Lab**](#️-7-service-local-lab-orchestration) &nbsp;•&nbsp; [**🧪 Run & CI**](#-launch--ci-verification)

</div>

---

## 🗂️ Multi-Tenant Entity & Containment Model

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : "contains"
    ORGANIZATION ||--o{ ASSET : "owns"
    ROLE ||--o{ AUDIT_LOG : "governs"
    ASSET ||--o{ VULNERABILITY : "exposes"
    ASSET ||--o{ ATTACK_PATH : "maps_DAG"
    VULNERABILITY ||--o| VIRTUAL_PATCH : "compiles_nginx_rule"
    HONEYPOT_EVENT }o--|| DYNAMIC_BLOCK : "triggers_redis_ttl_or_netsh"
    TRAFFIC_EVENT }o--|| ML_VERDICT : "scores_16_features"
```

---

## 🧩 12 Core Modules + Active Network Defense

<table>
<tr>
<th width="52%" align="left">🛡️ Core Security Modules (`MOD-01` – `MOD-12`)</th>
<th width="48%" align="left">🌐 Active Network Defense (`modules/network_defense/`)</th>
</tr>
<tr>
<td valign="top">

- 🔍 **`MOD-01`–`03` Discovery & Attack Graphs:** CT log, DNS & RDAP asset discovery (`attack_surface/` with SSRF socket-pinning), CPE vulnerability correlation, NetworkX DAG attack paths + MITRE ATT&CK
- 🔐 **`MOD-04`–`07` Zero Trust & Anomaly:** Continuous trust scoring, emerging threat feeds, proactive security header synthesis, zero-day anomaly flagging (`zero_trust/`)
- ⚡ **`MOD-08`–`11` Zero-Downtime Virtual Patching:** Nginx `waf_compiler.py` rule synthesis, live SSE correlation (`monitoring/`), non-destructive staging probes (`security_validation/`), and distributed-lock `rollback_orchestrator.py`
- 🏢 **`MOD-12` Multi-Tenant Center:** Org isolation, RBAC, and immutable audit ledger across `22` FastAPI v1 endpoint modules

</td>
<td valign="top">

- 🎯 **10 Deep Detectors (`detection/engine.py`):** `SSRF`, `XXE`, `SSTI`, `NoSQLi`, `LDAPi`, `Open Redirect`, `HTTP Smuggling`, `GraphQL Abuse`, `Mass Assignment`, & `JWT None/Tampering`
- 🔓 **Multi-Pass Normalizer:** Recursive URL, hex, Unicode, HTML entity & Base64 unwrapping
- 🧱 **Firewall & Containment:** Windows Defender Firewall (`netsh advfirewall` via `firewall/executor.py`) + Redis TTL IP bans (`blocking/service.py`) + sliding-window rate limits
- 🪤 **Honeypots, GeoIP & ML:** Decoy routes, offline country/CIDR policies, traffic replay, and 16-feature Random Forest classifier

</td>
</tr>
</table>

---

## 🧰 Enterprise Tools & 18 SPA Pages

| Layer | Verified Stack & Tools | Details |
| --- | --- | --- |
| **⚡ Backend & Security** | `FastAPI 0.110`, `Pydantic v2`, `Argon2id (argon2-cffi)`, `PyJWT[crypto]`, `CSRFMiddleware`, `Ruff`, `Mypy` | Strict tenant scoping, Argon2id credentials, CSRF & security-header middleware |
| **🗄️ Data & Async Workers** | `PostgreSQL 16`, `SQLAlchemy 2`, `Alembic` (`11` migrations), `Redis 7`, `Celery 5`, `distributed_lock.py` | Reliable migrations, distributed lock rollbacks, and SQLite fallback for isolated tests |
| **🎨 Frontend (`18` Pages)** | `React 18`, `TypeScript 5.4`, `Vite 5`, `Tailwind CSS`, `Recharts 2.12`, `Axios`, `Vitest`, `Testing Library` | `DashboardPage`, `AttackSurfacePage`, `AttackPathsPage`, `VirtualPatchingPage`, `SecurityValidationPage`, `NetworkDefensePage`, `ZeroTrustPage`, `VulnerabilitiesPage`, `AssetsPage`, `OrganizationsPage`, `RolesPage`, `UsersPage`, `AuditLogsPage`, `SecurityCenterPage`, `SystemHealthPage`, `SettingsPage`, `BootstrapPage`, `LoginPage` |

---

## ⚙️ 7-Service Local Lab Orchestration

| Service | Port | Purpose |
| --- | :-: | --- |
| 🐘 **PostgreSQL 16** | `:54320` | Multi-tenant persistence across `11` Alembic migrations (`001`–`011`) |
| 🔴 **Redis 7** | `:6379` | Celery broker, distributed locks, TTL IP bans & rate limits |
| 🎯 **Upstream Target App** | `:8086` | Protected demo origin server |
| 🛡️ **Nginx WAF Proxy** | `:8085` | Applies compiled virtual patch rules inline |
| ⚡ **FastAPI + Celery Worker** | `:8002` | 22 v1 API routers, SSE telemetry, background scans & rollback |
| 🖥️ **React 18 SPA (`frontend/`)** | `:5173` | 18-page SecOps management interface |

---

## 🚀 Launch & CI Verification

<details open>
<summary><b>🪟 Windows 1-Click Lab, Manual Setup, Docker & CI Tests (`197` Pytest + `11` Vitest)</b></summary>

```powershell
# 🪟 Windows 1-Click 7-Service Lab
copy .env.example .env
.\start.bat
# Health check / shutdown: .\scripts\check_lab.ps1  |  .\scripts\stop_lab.ps1
```

```bash
# 💻 Manual Setup
pip install -r backend/requirements.txt
cd backend && python -m alembic upgrade head && cd ..
python scripts/bootstrap_admin.py
uvicorn backend.app.main:app --host 0.0.0.0 --port 8002 --reload
celery -A backend.app.workers.celery_app worker --loglevel=info -P solo
npm --prefix frontend install && npm --prefix frontend run dev

# 🐳 Docker Compose (:80)
docker-compose up -d --build

# 🧪 Automated CI Suite (.github/workflows/ci.yml)
python -m pytest backend/tests -v     # 29 backend test modules (197 tests)
npm --prefix frontend test            # 11 Vitest suites
npm --prefix frontend run build       # tsc && vite build
python scripts/audit_execution.py     # runtime audit script
```

</details>
