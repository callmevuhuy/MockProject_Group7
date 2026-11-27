# HANDOFF — Living Project State (Keep <= 1 page; overwrite each session)

Updated: 2026-11-27
Active milestone: Pre-M0 (SRS, Traceability & ERD Baseline Verified — Ready to Start M0)
Last completed step: Repo cleanup, broken-link fixes, ERD audit/fixes (`49` tables), `AGENTS.md` & `HANDOFF.md` setup
Branch / commit: `main` (working tree ready for clean baseline commit)

## Environment
- Workspace: `D:\VSCode\Project\Group Mock Project`
- Python: Python 3.12 (`python`) & Python 3.14 (`py`, `pytest 9.1.1` installed); `.venv` and `requirements.txt` deps not yet installed in a dedicated venv.
- PostgreSQL 16 & Node.js/npm (for `frontend/`): need local verification before M0/Frontend execution.
- `.env`: not yet created (template exists at `.env.example`).

## Done since last handoff
- Cloned `MockProject_Group7` (`main`) and removed non-SRS clutter (`docs/99_Support_Documents/`, `docs/04_Project_Management/`, `docs/00_Quy_Trinh/`, `demo.md`, `HUONG_DAN_25_KICH_BAN_DEMO_WEB.md`).
- Audited and placed [`docs/02_Design_ERD_SDS/09_ERD_AND_DB_DESIGN.md`](docs/02_Design_ERD_SDS/09_ERD_AND_DB_DESIGN.md) (49 tables, PostgreSQL 16, triggers, `M0–M9` migration plan).
- Fixed all identified ERD/SRS gaps: `request_tokens.expires_at`, `request_transport_details` (`pickup_is_warehouse`, `sender_name`, `receiver_name`), `quotes`/`service_orders` service-aware `planned_end_at`/`committed_end_at` & `quotes` `total_amount > 0` on non-draft, `service_orders.original_due_date` + `cancel_reason`, `lot_lines` (`planned_qty >= 0`, `version`, `trg_lot_line_immutability`), `warehouse_documents` (`counterparty_name` nullable for adjustments, `cancelled_*`), `adjustment_requests` & `cancel_requests` (`version`, `CHECK`, `trg_decision_immutability`), `catalog_services` + `ADM-03` non-empty checks + `trg_catalog_unit_name_immutability`, `attachments.entity_type` (`INCIDENT`, `attachment_category`, `retention_until`), `audit_log.object_id` nullable (`ADM-06`), `idempotency_records.scope` expanded, `trg_immutable_intake()`.
- Fixed all broken paths/stale table names across `docs/01_SRS/`, `docs/03_Testing_UAT/`, `README.md`, `docs/README.md`, `tests/unit/test_structure_smoke.py`.
- Created [`AGENTS.md`](AGENTS.md) and [`HANDOFF.md`](HANDOFF.md).
- Verified `py -m pytest -v` (11/11 passed) and zero broken Markdown links.

## In progress
- Ready to begin **M0 (Backend Foundation + PostgreSQL 16 + Alembic Setup)**.

## Next 3 tasks
1. **M0:** Create `.venv`, install Phase 1 `requirements.txt` (+ `nh3`, `reportlab`, `mypy` if added), configure `.env` + local PostgreSQL 16 (`mockproject_group7_db`, `mockproject_group7_test`), configure `alembic.ini` / `backend/app/db/migrations/env.py`, implement `backend/app/core/*` (`db`, `clock`, `errors`, `logging`, `security`, `permissions`, `pagination`, `sequences`, `audit`, `idempotency`), and create M0 migration + concurrency tests.
2. **M1:** Implement Auth & RBAC (`ADM-01`, `ADM-02` core) — `users`, `roles`, `user_roles`, `sessions`, `login_attempts` + lockout/idle-timeout/revoke tests.
3. **M2:** Implement Catalogs & Intake (`ADM-03`, `PUB-02/03`, `SAL-01..03`) — `catalog_*`, `customers`, `service_requests`, `request_*_details`, `request_clarifications`, `communication_logs`.

## Open questions / blockers
- **Missing Policy/SOP/TPL/FAQ PDFs:** Referenced inside the 9 SRS PDFs, not provided in repo (`data/policies/` is empty). Conservative schema defaults are documented in `09_ERD_AND_DB_DESIGN.md`; do not invent unrequested business rules.
- **PostgreSQL 16 & `.env` credentials:** Must be configured locally before running M0 Alembic migrations and PostgreSQL concurrency tests.
- **Token expiration duration (`PUB-04`):** SRS requires expired token handling; exact default TTL after order completion/cancellation should be configured via `.env` (e.g., `PUBLIC_TOKEN_EXPIRY_DAYS`, nullable if open).

## Gotchas for the next agent
- Read `AGENTS.md` first — this repo uses `backend/` (FastAPI) + `frontend/` (React + TS), NOT `app/` + Jinja2/HTMX.
- Keep `src/`, `tests/agent_eval/`, and `data/policies/` untouched during Phase 1 (AI libraries stay commented out in `requirements.txt`).
- Never use `audit_logs`, `user_sessions`, `master_categories`, or `public_contents` — canonical table names are in `09_ERD_AND_DB_DESIGN.md` (`audit_log`, `sessions`, `catalog_*`, `cms_pages`).
