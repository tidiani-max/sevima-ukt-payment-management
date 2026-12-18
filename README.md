# 🎓 SEVIMA UKT
### Multi-Tenant Universities Tuition Billing & Payment Reconciliation Platform

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-22-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Secure tuition billing, institution-level data isolation, and reliable payment reconciliation.**

</div>

---

## 📖 Overview

**SEVIMA UKT** is a containerized multi-tenant university tuition billing and payment reconciliation platform. Finance administrators manage semester invoices and inspect settlement records, while students view their billing history—backed by **HMAC-SHA256 webhook verification**, **database-level tenant isolation**, and **idempotent event processing**.

---

## 🏗️ Architecture

```text
Browser ──► Nginx (:8080) ──► React SPA / /api Proxy
                                │
                                ▼
                     NestJS API (Node 22, :3000)
                     (Auth • Tenant Isolation • Webhooks • Audit)
                                │
                                ▼
                     PostgreSQL 16 (Prisma 6)
                     (Docker Internal Network)
```

---

## ⚙️ Core Engineering Features

- **Multi-Tenant Data Isolation:** Institution-scoped queries, composite foreign keys, and session-enforced tenant context across students, invoices, transactions, and webhook logs.
- **Cryptographic Webhook Verification:** Per-institution secrets encrypted with **AES-256** at rest; incoming notifications verified against the raw request body via constant-time **HMAC-SHA256** (`X-Signature: sha256=<hex>`).
- **Idempotent Settlement & Concurrency:** Per-institution `event_id` idempotency keys, row-level locking, and transactional updates designed for concurrent retries (20-way).
- **Payment State Machine:** Explicit handling for `PAID`, `EXPIRED`, `DUPLICATE`, `INVALID_SIGNATURE`, `AMOUNT_MISMATCH`, `REQUIRES_REVIEW` (late payments), and `EVENT_CONFLICT`.
- **Secure Sessions & Audit Trail:** PostgreSQL-backed `HttpOnly` sessions (60m idle / 12h absolute), `X-CSRF-Token` validation, login rate limiting, and persistent webhook audit logs.
- **Built-in Payment Simulator:** Test valid settlements, invalid signatures, and duplicate replays in dev/demo environments (disabled when `APP_ENV=production`).

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js 22, NestJS 11, TypeScript, Prisma 6, PostgreSQL 16 |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS 4 |
| **Infra & Security** | Docker Compose, Nginx, HMAC-SHA256, AES-256 |
| **Testing** | Jest, Supertest, Vitest, Testing Library, Playwright |

---

## 🚀 Getting Started

### Prerequisites
- Docker Desktop & Docker Compose v2
- Git

### Quick Start

```bash
git clone [https://github.com/tidiani-max/sevima-ukt-payment-management.git](https://github.com/tidiani-max/sevima-ukt-payment-management.git)
cd sevima-ukt-payment-management
cp .env.example .env
docker compose up --build
```

Open **`http://localhost:8080`** to access the application.

### Useful Commands

| Operation | Command |
| :--- | :--- |
| Run in background | `docker compose up -d --build` |
| Backend logs | `docker compose logs -f backend` |
| Stop containers | `docker compose down` |
| Reset database volumes | `docker compose down -v` |
| Local dev (Vite HMR `:8443`) | `docker compose -f docker-compose.dev.yml up --build` |
| Print demo HMAC secrets | `docker compose exec backend node dist/prisma/show-secrets.js` |

---

## 👥 Demo Accounts *(Dev/Demo Only)*

**Password:** `demosevima`

| Role | Institution | Email |
| :--- | :--- | :--- |
| Finance Admin | `UM001` (Universitas Negeri Malang) | `admin.keuangan@um.ac.id` |
| Finance Admin | `UB001` (Universitas Brawijaya) | `admin.keuangan@ub.ac.id` |
| Finance Admin | `UI001` (Universitas Indonesia) | `admin.keuangan@ui.ac.id` |
| Student | `UM001` | `nadia.putri@student.um.ac.id` *(UNPAID + PAID)* |
| Student | `UB001` | `rizky.aditya@student.ub.ac.id` *(UNPAID)* |

---

## 🔐 Production Security

When `APP_ENV=production`, the backend enforces `MOCK_GATEWAY_ENABLED=false`, `COOKIE_SECURE=true`, and `SEED_DEMO_DATA=false`, and rejects placeholder secrets. Generate strong secrets with:

```bash
openssl rand -hex 32     # SESSION_SECRET
openssl rand -base64 32  # SECRETS_ENCRYPTION_KEY
```
