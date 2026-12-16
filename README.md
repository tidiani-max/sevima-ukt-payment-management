# 🎓 SEVIMA UKT — Multi-Tenant University Tuition Billing System

> A multi-tenant full-stack tuition (*UKT*) billing and payment reconciliation platform. Finance administrators issue semester tuition invoices per student, payment gateways report settlements via **HMAC-SHA256** signed webhooks, and students track billing statuses and transaction histories with strict institution-level data isolation.

---

## 🏗️ Architecture & Tech Stack

```text
Browser ──HTTP──▶ Nginx (:8080) ──/api──▶ NestJS API (:3000) ──▶ PostgreSQL (:5432)
 (SPA, static)     (Public gateway)         (Internal network)       (Internal volume)
```

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS 4, Nginx reverse proxy (`/api`) |
| **Backend** | Node.js 22, NestJS 11, REST API, Prisma 6 (`pg` adapter) |
| **Database** | PostgreSQL 16 (invoices, transactions, webhook audit trail, sessions, rate-limit counters) |
| **Infrastructure** | Docker, Docker Compose (dev, demo & test profiles), multi-stage non-root images, health checks |
| **Testing** | Jest + Supertest (real PostgreSQL), Vitest + Testing Library, Playwright E2E |

---

## ✨ Key Engineering Features

- **Strict Multi-Tenant Data Isolation** — Multiple institutions share a single PostgreSQL database with composite foreign keys and session-enforced tenant boundaries across invoices, students, transactions, and webhook logs.
- **Cryptographic Webhook Verification** — Validates incoming payment events using constant-time **HMAC-SHA256** raw-body signature verification, with per-institution webhook secrets encrypted at rest (`AES-256`).
- **Idempotent Settlement State Machine** — Uses database row locks and per-institution `event_id` idempotency keys to safely handle duplicate deliveries, 20-way concurrent retries, amount mismatches, and late events (`REQUIRES_REVIEW`).
- **Session Security & CSRF Protection** — Stateless API backed by PostgreSQL sessions (`HttpOnly` cookies), rolling/absolute expiration, CSRF token headers, and login rate limiting.
- **Built-In Payment Gateway Simulator** — Interactive admin tool to test valid settlements, signature tampering, duplicate event replays, and unknown institution codes.

---

## 🚀 1. Quick Start (Docker Only)

**Prerequisites:** Docker Desktop (Compose v2)

```bash
cp .env.example .env
docker compose up --build
```

Open `http://localhost:8080` and sign in with one of the seeded demo accounts below (or click **"Fill Demo Account"** on the login page).

| Action | Command |
| :--- | :--- |
| Stop containers (keep data) | `docker compose down` |
| Reset database & re-seed | `docker compose down -v` |
| View backend logs | `docker compose logs -f backend` |
| Re-run migrations + seed | `docker compose run --rm migrate` |
| Run migrations only | `docker compose exec backend node_modules/.bin/prisma migrate deploy` |
| Print demo HMAC secrets | `docker compose exec backend node dist/prisma/show-secrets.js` |

### Seeded Demo Accounts (Password: `demosevima`)

| Role | Institution | Email |
| :--- | :--- | :--- |
| Finance Admin | `UM001` Universitas Negeri Malang | `admin.keuangan@um.ac.id` |
| Finance Admin | `UB001` Universitas Brawijaya | `admin.keuangan@ub.ac.id` |
| Finance Admin | `UI001` Universitas Indonesia | `admin.keuangan@ui.ac.id` |
| Student | `UM001` | `nadia.putri@student.um.ac.id` (`UNPAID` + `PAID` invoices) |
| Student | `UM001` | `farhan.akbar@student.um.ac.id` (`PAID`) |
| Student | `UB001` | `rizky.aditya@student.ub.ac.id` (`UNPAID`) |
| Student | `UI001` | `dimas.prasetyo@student.ui.ac.id` (`PAID`) |

### 5-Minute Walkthrough

1. Log in as `admin.keuangan@um.ac.id` → **Invoices** → Create a new invoice (initial status: `UNPAID`).
2. Open **Gateway Simulator** → Send `payment.success` for that invoice → Status returns `PROCESSED`. Replay the same `event_id` → Returns `DUPLICATE` with zero ledger side effects.
3. Inspect **Webhook Monitor** to view gateway vs. received timestamps, signature validation status, and HTTP outcomes.
4. Log in as `nadia.putri@student.um.ac.id` to verify the updated `PAID` status and transaction receipt.
5. Log in as `admin.keuangan@ub.ac.id` to confirm zero cross-tenant data visibility.

---

## 💻 2. Local Development (Hot Reload)

```bash
docker compose -f docker-compose.dev.yml up --build
```

- **Frontend (Vite HMR):** `http://localhost:8443`
- **Backend Health:** `http://localhost:3000/api/health`
- **PostgreSQL:** `127.0.0.1:5432`

---

## 🔒 3. Environment & Production Guards

When `APP_ENV=production`, the backend enforces strict startup checks (`MOCK_GATEWAY_ENABLED=false`, `COOKIE_SECURE=true`, `SEED_DEMO_DATA=false`, and non-placeholder secrets).

| Variable | Purpose |
| :--- | :--- |
| `POSTGRES_USER/PASSWORD/DB` | Database credentials used by Compose |
| `APP_ENV` | `development` · `demo` · `production` |
| `SESSION_SECRET` | `>= 32` char secret for signing session cookies (`openssl rand -hex 32`) |
| `SECRETS_ENCRYPTION_KEY` | Base64-encoded 32-byte key encrypting institution HMAC secrets at rest (`openssl rand -base64 32`) |
| `COOKIE_SECURE` | Set `true` behind HTTPS/TLS termination |
| `MOCK_GATEWAY_ENABLED` | Enables `/api/dev/webhooks/simulate` and Simulator UI (`false` in production) |
| `SESSION_IDLE_MINUTES` / `SESSION_ABSOLUTE_HOURS` | Rolling idle timeout (`60`) and absolute session lifetime (`12`) |

---

## 📡 4. REST API Reference

Base path: `/api` · Format: `application/json` · Write endpoints require `X-CSRF-Token` matching the `XSRF-TOKEN` cookie.

| Method & Path | Access | Description |
| :--- | :--- | :--- |
| `POST /auth/login` | Public | Authenticate user (`429` on rate limit exceeded) |
| `GET /auth/me` | Session | Restore active session and tenant context |
| `POST /auth/logout` | Session | Invalidate server-side session |
| `POST /invoices` | Admin | Issue new `UNPAID` tuition invoice (enforces per-institution uniqueness) |
| `GET /invoices?status=&q=` | Admin | List and filter institution invoices |
| `GET /invoices/:id` | Session | Retrieve invoice details (tenant/owner scoped) |
| `GET /me/invoices`, `GET /me/transactions` | Student | View personal invoices and payment history |
| `GET /transactions` | Admin | View institution settlement ledger |
| `GET /webhooks/events?status=` | Admin | Inspect persistent webhook delivery audit log |
| `POST /webhooks/payment` | HMAC | Payment gateway settlement webhook |
| `POST /dev/webhooks/simulate` | Admin | Trigger signed/tampered test webhook (dev/demo only) |
| `GET /health`, `GET /ready` | Public | Liveness and PostgreSQL readiness probes |

### Webhook Contract: `POST /api/webhooks/payment`

Headers: `Content-Type: application/json`, `X-Signature: sha256=<64-char-hex>`

```json
{
  "event_id": "evt_000001",
  "event_type": "payment.success",
  "institution_code": "UM001",
  "invoice_number": "UKT-2026-0001",
  "amount": 6500000,
  "occurred_at": "2026-11-08T10:30:00+07:00"
}
```

Signature calculation: `sha256=` + `hex(HMAC_SHA256(institution_secret, raw_request_body_bytes))`

| HTTP | Status | Meaning |
| :--- | :--- | :--- |
| `200` | `PROCESSED` | Signature verified; invoice updated (`PAID`/`EXPIRED`) and transaction recorded |
| `200` | `DUPLICATE` | Identical `event_id` already processed; safely ignored |
| `401` | `INVALID_SIGNATURE` | Missing, malformed, or invalid `X-Signature` |
| `400` | `INVALID_PAYLOAD` | Malformed JSON or invalid event fields |
| `404` | `UNKNOWN_INSTITUTION` / `INVOICE_NOT_FOUND` | Unregistered institution or invoice not found within tenant |
| `422` | `AMOUNT_MISMATCH` | Payment amount differs from invoice amount |
| `409` | `INVALID_STATE` / `REQUIRES_REVIEW` / `EVENT_CONFLICT` | State conflict, late payment on expired invoice, or payload mismatch on reused `event_id` |

---

## 🧪 5. Automated Testing

All backend integration tests run against a live PostgreSQL 16 instance without database mocks.

```bash
docker compose --profile test run --rm tests            # Backend unit, tenant isolation, concurrency & webhook tests
docker compose --profile test run --rm frontend-tests   # Frontend component & service tests
docker compose up -d --build --wait                     # Start full stack for browser E2E
docker compose --profile test run --rm e2e              # Playwright end-to-end suite
docker compose --profile test down -v                   # Clean up test containers
```

---

## 📂 6. Repository Structure

```text
sevima-ukt-payment-management/
├── backend/       # NestJS API, Prisma schema & migrations, seed scripts, integration tests
├── frontend/      # React 19 SPA, Nginx reverse proxy config, Vitest suite
├── e2e/           # Playwright end-to-end specifications
├── docs/          # Architecture decision records & commit plan
├── docker-compose.yml
└── docker-compose.dev.yml
```

---

## 📄 License

MIT License
