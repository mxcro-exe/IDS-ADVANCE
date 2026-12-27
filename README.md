<div align="center">

<img src="assets/banner.svg" alt="PREVENT-X Enterprise Multi-Tenant Virtual Patching & Active Network Defense Platform" width="100%">

<br>

**Multi-Tenant Attack-Surface Discovery, Virtual Patch Compilation & Active Network Defense (`MOD-01` – `MOD-12`)**

[![Backend](https://img.shields.io/badge/FastAPI-0.110%2B-0B0F19?style=flat-square&logo=fastapi&logoColor=22D3EE)](backend/requirements.txt)
[![React 18](https://img.shields.io/badge/React_18-18_SPA_Pages-0B0F19?style=flat-square&logo=react&logoColor=61DAFB)](frontend/package.json)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-11_Alembic_Migrations-0B0F19?style=flat-square&logo=postgresql&logoColor=60A5FA)](backend/migrations/versions/)
[![Redis + Celery](https://img.shields.io/badge/Celery_5_+_Redis_7-Distributed_Locks-0B0F19?style=flat-square&logo=redis&logoColor=F87171)](backend/app/workers/celery_app.py)
[![CI](https://img.shields.io/badge/GitHub_Actions-197_Pytest_+_11_Vitest-0B0F19?style=flat-square&logo=githubactions&logoColor=34D399)](.github/workflows/ci.yml)

</div>

---

## Multi-Tenant Entity & Containment Model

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

## 12 Core Security Modules + Active Network Defense

<table>
<tr>
<th width="52%" align="left">Core Security Modules (`MOD-01` – `MOD-12`)</th>
<th width="48%" align="left">Active Network Defense (`modules/network_defense/`)</th>
</tr>
<tr>
<td valign="top">

- **`MOD-01`–`03` Discovery & Graphs:** CT/DNS/RDAP discovery (`attack_surface/` with SSRF socket-pinning), CPE vulnerability mapping, NetworkX attack-path DAGs + MITRE ATT&CK
- **`MOD-04`–`07` Zero Trust & Anomaly:** Continuous asset trust scores, emerging threat correlation, proactive hardening, zero-day outlier scoring (`zero_trust/`)
- **`MOD-08`–`11` Zero-Downtime Patching:** Nginx `waf_compiler.py` rule generation, SSE log correlation (`monitoring/`), staging probe validation (`security_validation/`), and distributed-lock `rollback_orchestrator.py`
- **`MOD-12` Multi-Tenant SOC:** Organization scoping, Argon2id + JWT auth, CSRF middleware, RBAC & immutable audit logs (`22` v1 routers)

</td>
<td valign="top">

- **10 Deep Detectors (`detection/engine.py`):** SSRF, XXE, SSTI, NoSQLi, LDAPi, Open Redirect, HTTP Smuggling, GraphQL Abuse, Mass Assignment, JWT None/Tampering
- **Multi-Pass Normalizer:** Recursive URL, hex, Unicode, HTML entity & Base64 unwrapping
- **Firewall & Containment:** Windows Defender Firewall (`netsh advfirewall` via `firewall/executor.py`) + Redis TTL IP bans + sliding-window rate limits
- **Honeypots, GeoIP & ML:** Decoy trap service, offline country/CIDR policies, traffic replay, and 16-feature Random Forest classifier

</td>
</tr>
</table>

---

## 7-Service Local Lab Orchestration (`start.bat` / `docker-compose.yml`)

| Service | Port | Role |
| --- | :-: | --- |
| **PostgreSQL 16** | `:54320` | Multi-tenant persistence across `11` Alembic schema migrations |
| **Redis 7** | `:6379` | Celery task broker, distributed locks, TTL bans & rate limits |
| **Upstream Target App** | `:8086` | Protected lab application origin |
| **Nginx WAF Edge Proxy** | `:8085` | Enforces compiled virtual patch rules in real time |
| **FastAPI Backend + Celery** | `:8002` | 22 v1 API routers, SSE telemetry, background scanning & rollback |
| **React 18 SPA (`frontend/`)** | `:5173` | 18 pages (`AttackSurface`, `AttackPaths`, `VirtualPatching`, `NetworkDefense`, `ZeroTrust`, ...) |

<details>
<summary><b>Launch & CI Test Commands (Windows 1-Click, Manual, Docker)</b></summary>

```powershell
# Windows 1-Click 7-service orchestrator
copy .env.example .env
.\start.bat
# Health check / shutdown: .\scripts\check_lab.ps1  |  .\scripts\stop_lab.ps1
```

```bash
# Manual Backend + Migrations + Worker + Frontend
pip install -r backend/requirements.txt
cd backend && python -m alembic upgrade head && cd ..
python scripts/bootstrap_admin.py
uvicorn backend.app.main:app --host 0.0.0.0 --port 8002 --reload
celery -A backend.app.workers.celery_app worker --loglevel=info -P solo
npm --prefix frontend install && npm --prefix frontend run dev

# Or full Docker Compose stack (:80)
docker-compose up -d --build

# Automated Tests (197 Pytest + 11 Vitest suites)
python -m pytest backend/tests -v
npm --prefix frontend test
npm --prefix frontend run build
```

</details>
