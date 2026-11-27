# AGENTS.md — MockProject_Group7 (Phase 1: Software Build)

Canonical language: English. Updates may be given in EN or VN. Adapted for `MockProject_Group7` (`D:\VSCode\Project\Group Mock Project`).

## 0. CRITICAL RULES (read first, never violate)

1. **The 9 SRS PDFs are the sole contract.** Source: [`docs/01_SRS/baseline/`](docs/01_SRS/baseline/) (`00_Overall_SRS.pdf` .. `08_Acceptance_and_Traceability.pdf`), condensed in [`docs/01_SRS/01_Overview_and_Authorization.md`](docs/01_SRS/01_Overview_and_Authorization.md), [`02_SRS_User_Stories_and_Flows.md`](docs/01_SRS/02_SRS_User_Stories_and_Flows.md), [`03_Business_Rules_and_NFR_Constraints.md`](docs/01_SRS/03_Business_Rules_and_NFR_Constraints.md). If code and SRS disagree, the SRS wins. If the SRS is silent or ambiguous, pick the most conservative interpretation aligned with existing BRs/NFRs and flag it in your report and `HANDOFF.md`. Never silently invent business rules.
2. **Backend enforces everything.** Permissions, state transitions, validation, and concurrency are checked server-side in the service layer (`backend/app/services/`). Hiding a UI button in `frontend/` is never a control.
3. **Money = integer VND (`BIGINT`).** Never float. Counted warehouse quantities = positive integers. Rounding only via `Decimal` + `ROUND_HALF_UP` per `BR-03`.
4. **Concurrency and idempotency are first-class.** Every operation listed in `NFR-05` must be transactional, race-safe (PostgreSQL constraints + `SELECT ... FOR UPDATE`), and idempotent via `idempotency_records`. Test it with concurrent requests.
5. **Immutability.** Confirmed orders/snapshots, `SENT`/`ACCEPTED` quotes, `POSTED`/`CANCELLED` warehouse documents, `POSTED` payments, decided surcharges/adjustments/cancellations, initial intake payloads, and `audit_log` rows are never updated or deleted (enforced by DB triggers + services). Corrections use linked adjustment (`WHS-05`) or reversal (`PAY-03`) records.
6. **Audit everything in `BR-17`** (actor, time, object, action, before/after, reason) in the same DB transaction as the change.
7. **No leaks (`BR-18`, `NFR-03`, `NFR-08`).** Public responses use dedicated whitelist Pydantic schemas (`PublicTrackingResponse`). No secrets, tokens, passwords, or unneeded personal data in logs, `audit_log`, URLs, or CSV exports.
8. **Phase 1 contains NO AI/LLM code or dependencies.** Keep `src/`, `tests/agent_eval/`, and `data/policies/` as clean placeholders for Phase 2 (`# pypdf`, `# openai` stay commented out in `requirements.txt`). Apply Phase 2 readiness hooks at the data/API boundary (`users.actor_type`, `outbox_events`, `feature_flags`, immutable `initial_payload`, append-only logs, clean OpenAPI).
9. **Implement only what the task asks.** No scope creep, no gold-plating, no features outside the 9 SRS PDFs.
10. **Never mark work done without running the checks** in Section 7 and reporting their exact results.

## 1. Precedence Order (when sources conflict)

1. Explicit instruction from the project owner in the current task
2. [`docs/01_SRS/baseline/00_Overall_SRS.pdf`](docs/01_SRS/baseline/00_Overall_SRS.pdf) .. `08_Acceptance_and_Traceability.pdf` (esp. `00` for BR/NFR and `08` for UAT/E2E/NEG/version rules)
3. [`docs/02_Design_ERD_SDS/09_ERD_AND_DB_DESIGN.md`](docs/02_Design_ERD_SDS/09_ERD_AND_DB_DESIGN.md) (approved 49-table PostgreSQL 16 schema)
4. [`docs/01_SRS/01..03`](docs/01_SRS/) and [`docs/03_Testing_UAT/Test_Plan_and_Traceability.md`](docs/03_Testing_UAT/Test_Plan_and_Traceability.md)
5. This `AGENTS.md` file

Note: Policy/SOP/Template/FAQ docs (`POL-*`, `SOP-*`, `TPL-*`, `FAQ-*`, `ORG-*`) referenced inside the 9 PDFs were NOT provided. Only `ACTIVE` versions referenced in the SRS apply (`POL-COM-003 v1.1`, `POL-TRN-001 v2.0`, `SOP-WHS-001 v1.1`, `SOP-ADM-001 v1.1`). Never treat `SUPERSEDED` versions (`POL-COM-003 v1.0`, `POL-TRN-001 v1.0/v1.1`, `SOP-WHS-001 v1.0`, `SOP-ADM-001 v1.0`) as expected behavior.

## 2. Project Snapshot

Internal operations portal (`1366x768`) + public website (`390px+`) for one company with 3 services: freight transport (`TRANSPORT`), truck rental without driver (`RENTAL`), and short-term transshipment warehouse (`WAREHOUSE`). Flow: request → quote → confirmed order → fulfillment → manual payment tracking. 7 roles (`GST`, `SAL`, `DSP`, `WHS`, `FIN`, `MGR`, `ADM`), 40 user stories (39 `Must`, 1 `Should`: `ADM-06`), 3 E2E scenarios (`E2E-01..03`), 24 negative tests (`NEG-01..24`), 12 NFRs (`NFR-01..12`). Currency `VND`, timezone `Asia/Ho_Chi_Minh`. Out of scope: real-time GPS, route optimization, mobile apps, multi-branch/multi-warehouse, general accounting, e-invoice/VAT, payment gateway/bank integration, partner integration, AI auto-pricing (Phase 1), full vehicle maintenance management.

## 3. Stack

- **Backend (`backend/`):** Python 3.12+ · FastAPI · Pydantic v2 · SQLAlchemy 2.0 · Alembic · PostgreSQL 16 (`btree_gist`, `pg_trgm`) · `psycopg[binary]` · `argon2-cffi` · `nh3` (HTML sanitizing) · `ReportLab` (quote PDF with Vietnamese Unicode font).
- **Frontend (`frontend/`):** React 18 · TypeScript · Vite · React Router (Public Portal `390px+` & Internal Portal `1366x768`, consuming Backend REST/OpenAPI JSON only — never direct DB access).
- **Testing & Quality:** `pytest` · `httpx` · `ruff` (plus `mypy` / `tsc -b` / `eslint`).

## 4. Repository Layout

```text
MockProject_Group7/
├── artifacts/                  # Test reports, NFR-04 benchmark outputs, UAT evidence
├── backend/
│   ├── main.py                 # FastAPI entrypoint & /health
│   └── app/
│       ├── api/                # REST routers (public, sales, transport, rental, warehouse, payment, admin)
│       ├── core/               # config, db, security, errors, idempotency, audit, clock, permissions, pagination
│       ├── db/migrations/      # Alembic versioned migrations (M0 -> M9; never edit applied migrations)
│       ├── models/             # SQLAlchemy 2.0 ORM models (49 tables per 09_ERD_AND_DB_DESIGN.md)
│       ├── repositories/       # Data access & SELECT ... FOR UPDATE / version checks
│       ├── schemas/            # Pydantic v2 DTOs (whitelist response schemas, strict validation)
│       └── services/           # Business logic, state machines, transaction boundaries
├── data/
│   ├── policies/               # Phase 2 RAG policies (inactive in Phase 1)
│   ├── seed/                   # UAT seed data (08_Acceptance_and_Traceability.pdf §2) & NFR-04 perf scripts
│   └── uploads/                # Safe UUID-named attachments outside web root (<= 5MB PDF/JPG/PNG)
├── docs/
│   ├── 01_SRS/                 # 9 baseline PDFs + 01_Overview, 02_User_Stories, 03_BR_NFR
│   ├── 02_Design_ERD_SDS/      # 09_ERD_AND_DB_DESIGN.md (+ future SDS/UI specs)
│   └── 03_Testing_UAT/         # Test_Plan_and_Traceability.md
├── frontend/
│   └── src/
│       ├── components/         # Shared UI components
│       ├── portals/public/     # GST public website (390px+)
│       ├── portals/internal/   # Staff portal for SAL, DSP, WHS, FIN, MGR, ADM (1366x768)
│       ├── services/api/       # Typed REST client matching backend OpenAPI
│       └── types/              # TypeScript domain contracts
├── src/                        # Phase 2 AI Agent placeholders (DO NOT implement in Phase 1)
├── tests/
│   ├── unit/                   # Gate checks, state machines, BR math/time/validators
│   ├── integration/            # API, RBAC/IDOR, concurrency/idempotency, NEG-01..24 on PostgreSQL
│   ├── e2e/                    # E2E-01..03 full workflows
│   └── agent_eval/             # Phase 2 AI evaluation (inactive in Phase 1)
├── AGENTS.md                   # Engineering rules & workflow for AI/dev agents
├── HANDOFF.md                  # Living session handoff state (keep <= 1 page)
├── README.md
└── requirements.txt
```

Layer rule: `api/` calls `services/` only; `services/` owns DB transactions and calls `repositories/`/`AuditService`; `frontend/` calls `backend/` REST API only.

## 5. Non-Negotiable Engineering Invariants

- **IDs (`BR-01`):** system-issued human codes via `sequence_counters` (`CUS-`, `REQ-`, `QTE-`, `ORD-`, `TRP-`, `RNT-`, `LOT-`, `DOC-`, `PAY-`, `SUR-`, `ADJ-`, `VEH-`, `DRV-`), immutable via `trg_immutable_code()`. Sequence acquisition occurs late in the write transaction right before `INSERT` to minimize row-lock contention (`NFR-04`).
- **Time:** `TIMESTAMPTZ` in UTC; display/date boundaries in `Asia/Ho_Chi_Minh`. Ranges are `[start, end)` (`BR-07`). Validity/due dates are local `DATE`; quotes expire after `23:59:59` local on `valid_until`. Actual timestamps: `<= now()` and `>= previous_milestone`; store `occurred_at` and `entered_at` separately. Planned timestamps at creation: `>= now()`. Use injectable `clock`, never raw `datetime.now()`.
- **State machines:** explicit transition tables in services; anything unlisted is rejected (`400`/`409`/`422`) with zero data change. Test all illegal transitions.
- **Bookings (`BR-07/08/09`):** PostgreSQL `EXCLUDE USING gist` on `resource_bookings` for vehicle and driver `[start_at, end_at)` (`HELD`, `IN_USE`), plus `uq_booking_one_in_use_vehicle` / `uq_booking_one_in_use_driver`, plus service checks (`ACTIVE`, capacity, `IN_USE` block). One shared booking table for `TRANSPORT` and `RENTAL`.
- **Stock (`BR-10/11/12`):** ledger of `POSTED` `warehouse_documents` is the truth; `lot_lines.on_hand` maintained under `SELECT ... FOR UPDATE` with `CHECK (on_hand >= 0)`; reconciliation invariant must hold (`SUM(INBOUND + ADJUSTMENT_OUTBOUND) - SUM(OUTBOUND + ADJUSTMENT_INBOUND) == on_hand`). Never sum different units.
- **Payments (`BR-13/14`):** lock `service_orders` row when posting/reversing. `receivable = quoted_amount + SUM(APPROVED surcharges)`, `collected = SUM(PAYMENT POSTED)`, `outstanding = receivable - collected >= 0`. Max 1 reversal per payment (`reverses_payment_id UNIQUE`). Cancelled order → receivable `0`, status `NOT_APPLICABLE`.
- **Optimistic locking:** `version` column on editable records (`Customer`, `ServiceRequest`, `Quote`, `ServiceOrder`, `LotLine`, etc.); stale update → `409 Conflict` with reload prompt.
- **Idempotency (`NFR-05`):** `idempotency_records` (`scope`, `idempotency_key`) for `PUB_SUBMIT`, `QUOTE_ACCEPT`, `BOOKING_HOLD`, `TRIP_DELIVER`, `RENTAL_HANDOVER`, `RENTAL_RETURN`, `WHS_POST`, `PAY_RECORD`, `PAY_REVERSE`, `SURCHARGE_APPROVE`, `ADJUSTMENT_APPROVE`, `ORDER_CANCEL`.
- **Errors (`NFR-08/10`):** uniform JSON `{code, message, fields[], correlation_id}`; validation preserves valid inputs; zero stack traces or secrets to users.
- **Security (`NFR-01/02/03/07/12`):** Argon2id password hashing; revocable `sessions` (30m idle timeout, immediate revoke on lock/reset/role-change/logout); lockout 5 fails/15m; public lookup token >= 128-bit hashed in DB, body-only (never URL/log); rate limits (lookup 10 fails/IP/15m; public submit 5/IP/10m); uploads `PDF/JPG/PNG <= 5 MB` magic-byte verified, stored outside web root; `nh3` HTML sanitization for CMS; CSV export formula-injection neutralization (`=`, `+`, `-`, `@`).
- **Lists & UI (`NFR-06`):** paginated, filterable, searchable by code. Public portal responsive at `390px+`; Internal portal usable at `1366x768`.
- **Retire, don't delete (`BR-16`):** no hard delete of referenced records.

## 6. How to Work a Task (Milestone Order `M0` → `M9`)

1. Read [`HANDOFF.md`](HANDOFF.md) (current state) and the relevant User Stories/BRs in [`docs/01_SRS/`](docs/01_SRS/) + [`docs/03_Testing_UAT/Test_Plan_and_Traceability.md`](docs/03_Testing_UAT/Test_Plan_and_Traceability.md).
2. Cross-check schema, triggers, and invariants in [`docs/02_Design_ERD_SDS/09_ERD_AND_DB_DESIGN.md`](docs/02_Design_ERD_SDS/09_ERD_AND_DB_DESIGN.md).
3. Write failing tests first (acceptance criteria + `NEG-*` + concurrency where `NFR-05` applies).
4. Implement in clean layers: `models/` → Alembic migration → `repositories/` → `schemas/` → `services/` → `api/` → `frontend/`.
5. Run checks (Section 7). Update `HANDOFF.md` before ending the session.
6. Commit small, one milestone/story slice per commit (e.g., `PAY-02: record payment (BR-13/14, NFR-05)`).

Work by DB/Feature milestone (`M0` → `M9` in `09_ERD_AND_DB_DESIGN.md` §5); do not start a milestone before the previous exit gate passes unless the owner approves.

## 7. Required Checks Before "Done"

```bash
ruff check backend tests && ruff format --check backend tests
py -m pytest -q                              # unit + integration + NEG + concurrency
alembic upgrade head && alembic downgrade -1 && alembic upgrade head
cd frontend && npm run build && npm run lint # when frontend/ is touched
```

Per-story Definition of Done: acceptance criteria tested (happy + reject); RBAC/IDOR test per role; `audit_log` rows asserted; idempotency/concurrency test where `NFR-05` applies; Alembic migration included; `HANDOFF.md` updated; no silent TODOs.

## 8. Final Report Format (at task completion)

```text
Task/Story: <ids>            Status: DONE | PARTIAL | BLOCKED
Changed: <key files/modules>
Checks: <commands + pass/fail counts>
SRS rules covered: <BR/NFR/NEG ids>
Open questions / blockers: <items or none>
Known gaps: <explicit list or none>
Next suggested task: <id>
```

## 9. Forbidden

Float money · hard-deleting referenced rows · editing applied migrations · business logic only in UI · default/hard-coded credentials · logging tokens/passwords · using `SUPERSEDED` policy versions · merging with red tests · AI/LLM code in Phase 1 · silently widening scope.
