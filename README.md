# 🎓 SEVIMA UKT
### Multi-Tenant University Tuition Billing & Payment Reconciliation Platform

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Testing](https://img.shields.io/badge/Testing-Jest%20%7C%20Vitest%20%7C%20Playwright-99425B?style=for-the-badge)

**Secure tuition billing, institution-level data isolation, and reliable payment reconciliation.**

A multi-tenant university financial management platform that connects tuition invoicing, student billing, payment gateway webhooks, and transaction reconciliation through a secure, containerized full-stack architecture.

[Overview](#-overview) • [Architecture](#️-system-architecture) • [Engineering Features](#-core-engineering-features) • [API](#-rest-api-reference) • [Quick Start](#-getting-started) • [Testing](#-testing)

</div>

---

## 📖 Overview

**SEVIMA UKT** is a multi-tenant university tuition billing and payment reconciliation platform designed to manage semester-based student payments across multiple educational institutions.

The system enables university finance administrators to issue tuition invoices, monitor payment statuses, and inspect financial transactions, while students can access their personal billing information and payment histories.

At its core, the platform implements a secure payment processing pipeline built around cryptographically signed webhooks, database-level tenant isolation, idempotent event processing, and transactional state management.

Unlike a basic tuition management application, the system focuses on the engineering challenges of financial software:

- Isolating sensitive financial data across multiple institutions.
- Verifying the authenticity of external payment notifications.
- Preventing duplicate payment processing.
- Handling concurrent webhook deliveries safely.
- Maintaining consistent invoice and transaction states.
- Protecting authenticated sessions and state-changing requests.
- Providing persistent audit trails for payment events.

The application is built with **NestJS, React, TypeScript, PostgreSQL, Prisma, and Docker**, with automated testing across backend, frontend, and browser-based workflows.

---

## 🎯 Core Business Workflows

The platform supports two primary user roles.

### 🏛️ Finance Administrator

University finance administrators can:

- Access their institution's financial workspace.
- Create semester tuition invoices for students.
- View and filter institutional invoices.
- Monitor payment statuses.
- Inspect transaction and settlement records.
- Review incoming webhook events and processing outcomes.
- Simulate payment gateway notifications in development and demo environments.

### 🎓 Student

Students can:

- Authenticate securely.
- View their personal tuition invoices.
- Monitor outstanding and paid balances.
- Track payment statuses.
- Access their transaction histories.
- Review payment-related information.

### Payment Lifecycle

```text
         FINANCE ADMINISTRATOR
                  │
                  ▼
        Create Tuition Invoice
                  │
                  ▼
          Invoice: UNPAID
                  │
                  │
                  ▼
          PAYMENT GATEWAY
                  │
                  ▼
        Signed Payment Webhook
                  │
                  ▼
           HMAC-SHA256
         Signature Verification
                  │
          ┌───────┴────────┐
          │                │
          ▼                ▼
        Valid           Invalid
          │                │
          ▼                ▼
    Event Validation   Reject Request
          │
          ▼
    Idempotency Check
          │
          ▼
    Database Transaction
          │
          ├── Update Invoice
          ├── Record Transaction
          ├── Persist Webhook Event
          └── Enforce State Rules
                  │
                  ▼
          Invoice: PAID
                  │
                  ▼
           STUDENT PORTAL
                  │
                  ▼
       Updated Billing & History
```

---

## 🏗️ System Architecture

SEVIMA UKT follows a containerized client-server architecture with a single public HTTP entry point.

Nginx serves the React application and reverse-proxies API requests to the internal NestJS backend. The backend handles authentication, tenant resolution, financial operations, webhook verification, and database transactions.

```text
                    CLIENT BROWSER
                          │
                          │ HTTP
                          ▼
              ┌────────────────────────┐
              │                        │
              │       NGINX            │
              │       Port 8080        │
              │                        │
              │  React SPA             │
              │  Static Assets         │
              │  /api Reverse Proxy    │
              │                        │
              └───────────┬────────────┘
                          │
                    /api Requests
                          │
                          ▼
              ┌────────────────────────┐
              │                        │
              │     NestJS API         │
              │     Node.js 22         │
              │     Port 3000          │
              │                        │
              ├────────────────────────┤
              │ Authentication         │
              │ Tenant Isolation       │
              │ Invoice Management     │
              │ Payment Processing     │
              │ Webhook Verification   │
              │ Session Management     │
              │ Audit Logging          │
              │                        │
              └───────────┬────────────┘
                          │
                          ▼
              ┌────────────────────────┐
              │                        │
              │      PostgreSQL 16     │
              │                        │
              ├────────────────────────┤
              │ Institutions           │
              │ Users & Sessions       │
              │ Students               │
              │ Invoices               │
              │ Transactions           │
              │ Webhook Events         │
              │ Rate-Limit Counters    │
              │                        │
              └────────────────────────┘

              Docker Internal Network
```

### Infrastructure Design

| Component | Responsibility |
|---|---|
| Nginx | Public entry point, static frontend hosting, API reverse proxy |
| React SPA | Student and finance administration interfaces |
| NestJS | Application services, business logic, authentication, and API |
| Prisma | Database access and schema management |
| PostgreSQL | Persistent financial and application data |
| Docker Compose | Service orchestration and environment management |

The frontend, backend, and database are separated into independent services, with PostgreSQL accessible through the internal container network rather than directly exposed as a public application endpoint.

---

## ⚙️ Core Engineering Features

### 1. Multi-Tenant Data Isolation

<kbd>Database Architecture</kbd> <kbd>Security</kbd>

Multiple universities operate within a shared PostgreSQL database while maintaining institution-level data boundaries.

Key mechanisms:

- Institution-scoped data access.
- Composite foreign key constraints.
- Session-enforced tenant context.
- Institution-aware invoice and transaction queries.
- Isolation across students, invoices, transactions, and webhook records.
- Protection against cross-institution data access.

The application enforces tenant boundaries throughout financial operations rather than relying exclusively on frontend filtering.

### 2. Cryptographic Webhook Verification

<kbd>Security</kbd> <kbd>Payment Integrity</kbd>

Incoming payment notifications are authenticated using HMAC-SHA256 signatures.

The implementation includes:

- Signature validation against the original raw request body.
- Per-institution webhook secrets.
- Constant-time signature comparison.
- AES-256 encryption for webhook secrets stored at rest.
- Rejection of missing, malformed, or invalid signatures.

Signature format:

```text
X-Signature: sha256=<64-character-hex-digest>
```

Signature calculation:

```text
signature = "sha256=" + HEX(
    HMAC_SHA256(
        institution_secret,
        raw_request_body_bytes
    )
)
```

Verifying the raw request body ensures that the signature corresponds to the exact payload received by the application.

### 3. Idempotent Payment Settlement

<kbd>Financial Consistency</kbd> <kbd>Concurrency</kbd>

Payment gateways may deliver the same webhook multiple times due to network failures, retries, or delayed acknowledgements.

The platform implements idempotent event processing to prevent duplicate financial operations.

Key mechanisms:

- Per-institution event ID idempotency keys.
- Database row-level locking.
- Transactional invoice state updates.
- Duplicate event detection.
- Event conflict detection.
- Amount validation.
- Late payment handling.
- Persistent webhook processing records.

The implementation is designed to handle concurrent webhook deliveries, including 20-way concurrent retry scenarios.

**Example:**

```text
First Delivery
     │
     ▼
Validate Signature
     │
     ▼
Process Payment
     │
     ▼
Invoice: PAID
Transaction: CREATED
Event: PROCESSED


Duplicate Delivery
     │
     ▼
Validate Signature
     │
     ▼
Check Event ID
     │
     ▼
Event Already Exists
     │
     ▼
Return: DUPLICATE

No Additional Ledger Side Effects
```

### 4. Payment State Machine

The application maintains explicit payment and invoice processing rules.

| Scenario | Expected Outcome |
|---|---|
| Valid successful payment | Invoice marked `PAID` |
| Valid expiration event | Invoice marked `EXPIRED` |
| Previously processed event | `DUPLICATE` |
| Invalid signature | `INVALID_SIGNATURE` |
| Incorrect payment amount | `AMOUNT_MISMATCH` |
| Late payment on expired invoice | `REQUIRES_REVIEW` |
| Reused event ID with different payload | `EVENT_CONFLICT` |
| Invalid invoice or institution | Rejected |

The objective is to prevent invalid or repeated payment events from creating inconsistent financial records.

### 5. Secure Session Management

<kbd>Authentication</kbd> <kbd>Web Security</kbd>

The platform uses server-side PostgreSQL-backed sessions with secure cookie handling.

Security mechanisms include:

- HttpOnly session cookies.
- Rolling session expiration.
- Absolute session lifetime limits.
- CSRF token validation for state-changing requests.
- Login rate limiting.
- Server-side session invalidation.
- Institution-aware authenticated sessions.

Default session configuration:

| Setting | Value |
|---|---|
| Idle timeout | 60 minutes |
| Absolute lifetime | 12 hours |
| Session storage | PostgreSQL |
| Cookie protection | HttpOnly |
| CSRF protection | X-CSRF-Token |
| Login rate limiting | Enabled |

### 6. Payment Gateway Simulator

A built-in simulator allows administrators to test webhook processing without depending on an external payment gateway.

Supported test scenarios include:

- Valid payment settlements.
- Invalid signature submissions.
- Duplicate event replays.
- Unknown institution codes.
- Payment processing outcomes.
- Webhook audit inspection.

The simulator is designed for development and demo environments and is disabled in production.

### 7. Persistent Webhook Audit Trail

Payment notifications are recorded to support operational visibility and debugging.

The webhook monitor provides information about:

- Event identifiers.
- Institution context.
- Gateway event timestamps.
- Application receipt timestamps.
- Signature validation outcomes.
- Processing statuses.
- HTTP response outcomes.

This provides an auditable record of incoming payment events and their processing results.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Runtime | Node.js 22 |
| Backend Framework | NestJS 11 |
| Backend Language | TypeScript |
| Frontend Framework | React 19 |
| Frontend Language | TypeScript |
| Frontend Build Tool | Vite |
| Styling | Tailwind CSS 4 |
| Reverse Proxy | Nginx |
| ORM | Prisma 6 |
| Database Adapter | Prisma PostgreSQL `pg` adapter |
| Database | PostgreSQL 16 |
| Cryptography | HMAC-SHA256, AES-256 |
| Infrastructure | Docker, Docker Compose |
| Backend Testing | Jest, Supertest |
| Frontend Testing | Vitest, Testing Library |
| E2E Testing | Playwright |

---

## 🚀 Getting Started

The recommended way to run SEVIMA UKT is through Docker Compose.

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Docker Compose v2
- Git

No separate local installation of Node.js or PostgreSQL is required for the standard Docker deployment.

### 1. Clone the Repository

```bash
git clone https://github.com/tidiani-max/sevima-ukt-payment-management.git

cd sevima-ukt-payment-management
```

### 2. Configure Environment Variables

Create the environment configuration:

```bash
cp .env.example .env
```

Review the environment variables and configure the application settings.

### 3. Build and Start the Application

```bash
docker compose up --build
```

Docker Compose will build the application images and start the configured services.

### 4. Access the Application

Open the following URL:

```text
http://localhost:8080
```

The application will display the login interface.

You can use the seeded demo accounts below to explore the different institution and user workflows.

---

## 👥 Demo Accounts

<kbd>Demo Environment Only</kbd>

The following accounts are provided by the development seed configuration.

**Default demo password:** `demosevima`

### Finance Administrators

| Institution | Institution Code | Email |
|---|---|---|
| Universitas Negeri Malang | `UM001` | `admin.keuangan@um.ac.id` |
| Universitas Brawijaya | `UB001` | `admin.keuangan@ub.ac.id` |
| Universitas Indonesia | `UI001` | `admin.keuangan@ui.ac.id` |

### Students

| Institution | Student Email | Initial Invoice States |
|---|---|---|
| UM001 | `nadia.putri@student.um.ac.id` | UNPAID + PAID |
| UM001 | `farhan.akbar@student.um.ac.id` | PAID |
| UB001 | `rizky.aditya@student.ub.ac.id` | UNPAID |
| UI001 | `dimas.prasetyo@student.ui.ac.id` | PAID |

**Security warning:** These credentials are strictly for local development and demonstrations. Never use seeded demo accounts or passwords in production.

---

## 🧭 Application Walkthrough

The following workflow demonstrates the main financial processing lifecycle.

### Step 1: Create a Tuition Invoice

Sign in as:

```text
admin.keuangan@um.ac.id
```

Navigate to **Invoices** and create a new student tuition invoice.

The invoice is initially assigned the status:

```text
UNPAID
```

### Step 2: Simulate a Payment

Open the **Gateway Simulator**.

Submit a valid `payment.success` event for the newly created invoice.

The application verifies the signature, validates the payment, and processes the settlement.

Expected outcome:

```text
Webhook Status: PROCESSED
Invoice Status: PAID
Transaction: RECORDED
```

### Step 3: Test Idempotency

Replay the same webhook using the same `event_id`.

Expected response:

```text
Webhook Status: DUPLICATE
```

The duplicate delivery must not create another financial transaction or repeat the original ledger side effects.

### Step 4: Inspect Webhook Monitoring

Open the **Webhook Monitor** to inspect:

- Event processing status.
- Signature validation result.
- Gateway and application timestamps.
- HTTP response outcome.

### Step 5: Verify Student Billing

Sign in as:

```text
nadia.putri@student.um.ac.id
```

Verify the updated invoice status and associated transaction history.

### Step 6: Verify Tenant Isolation

Sign in as:

```text
admin.keuangan@ub.ac.id
```

Confirm that Universitas Brawijaya administrators cannot access Universitas Negeri Malang's financial records.

---

## 🐳 Docker Operations

Useful commands for managing the application.

| Operation | Command |
|---|---|
| Start application | `docker compose up --build` |
| Start in background | `docker compose up -d --build` |
| Stop containers | `docker compose down` |
| Remove database volumes | `docker compose down -v` |
| Backend logs | `docker compose logs -f backend` |
| Re-run migrations and seed | `docker compose run --rm migrate` |
| Run migrations only | `docker compose exec backend node_modules/.bin/prisma migrate deploy` |
| Print demo HMAC secrets | `docker compose exec backend node dist/prisma/show-secrets.js` |

**Warning:** `docker compose down -v` removes persistent volumes and resets the local database environment. Use it only when intentionally resetting development data.

---

## 💻 Local Development

For development with frontend hot module replacement, use the dedicated development Compose configuration.

```bash
docker compose -f docker-compose.dev.yml up --build
```

### Development Endpoints

| Service | URL |
|---|---|
| Frontend (Vite HMR) | `http://localhost:8443` |
| Backend API | `http://localhost:3000/api` |
| Backend Health | `http://localhost:3000/api/health` |
| PostgreSQL | `127.0.0.1:5432` |

The development environment provides direct access to the backend API and PostgreSQL while allowing frontend changes to be reflected through Vite's hot module replacement.

---

## 🔐 Environment Configuration

The application uses environment-based configuration for database connectivity, session security, encryption, and application behavior.

### Environment Variables

| Variable | Purpose |
|---|---|
| `POSTGRES_USER` | PostgreSQL username |
| `POSTGRES_PASSWORD` | PostgreSQL password |
| `POSTGRES_DB` | Database name |
| `APP_ENV` | Application environment: development, demo, or production |
| `SESSION_SECRET` | Secret used for session cookie signing |
| `SECRETS_ENCRYPTION_KEY` | Encryption key for institution webhook secrets |
| `COOKIE_SECURE` | Enables secure cookie transmission over HTTPS |
| `MOCK_GATEWAY_ENABLED` | Enables the development payment simulator |
| `SESSION_IDLE_MINUTES` | Rolling session inactivity timeout |
| `SESSION_ABSOLUTE_HOURS` | Maximum session lifetime |

### Generating Secure Secrets

Generate a session secret:

```bash
openssl rand -hex 32
```

Generate the Base64-encoded encryption key:

```bash
openssl rand -base64 32
```

### Production Environment Guards

When:

```env
APP_ENV=production
```

The backend enforces strict configuration requirements, including:

```env
MOCK_GATEWAY_ENABLED=false
COOKIE_SECURE=true
SEED_DEMO_DATA=false
```

Production startup also rejects placeholder or insufficiently secure secrets.

**Important:** Configure HTTPS/TLS termination before enabling secure production cookies. Never expose the payment simulator or development credentials in a production deployment.

---

## 📡 REST API Reference

All application endpoints are exposed under:

```text
/api
```

Request and response format:

```text
application/json
```

State-changing authenticated requests require:

```http
X-CSRF-Token: <token>
```

The token must match the `XSRF-TOKEN` cookie.

### Authentication

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/auth
