# StockGuard

[![CI](https://github.com/bhautik7/StockGuard/actions/workflows/ci.yml/badge.svg)](https://github.com/bhautik7/StockGuard/actions/workflows/ci.yml)

StockGuard is a full-stack inventory system for products that expire. It tracks each batch, uses the earliest-expiring stock first, and prevents overselling when many users reserve at the same time.

## Features

- **Batch tracking:** receive, transfer, adjust and quarantine stock by batch and warehouse.
- **FEFO allocation:** "first expired, first out" reservations across batches.
- **Safe reservations:** optimistic concurrency and idempotency keys.
- **Purchase orders:** draft, submit, approve, receive and cancel. A user cannot approve their own order.
- **Role-based access:** five roles with JWT login and refresh tokens.
- **Live alerts:** SignalR sends low-stock and expiry alerts to the UI.

## How it works

```mermaid
flowchart LR
    web[Angular UI] -->|REST + JWT| api[ASP.NET Core API]
    api -->|SignalR alerts| web
    api --> sql[(SQL Server)]
    api --> redis[(Redis cache)]
    worker[Background worker] --> sql
    worker -->|alerts| api
```

The backend is a modular monolith that follows Clean Architecture. Architecture tests check the dependency direction in CI.

| Project | Responsibility |
| --- | --- |
| `StockGuard.Domain` | Entities and business rules |
| `StockGuard.Application` | Use cases, validation, FEFO service |
| `StockGuard.Infrastructure` | EF Core, Identity, repositories |
| `StockGuard.Api` | Controllers, authentication, SignalR hub |
| `StockGuard.Worker` | Expiry checks and outbox publisher |
| `StockGuard.Web` | Angular frontend |

## Tech stack

| Part | Tools |
| --- | --- |
| Backend | ASP.NET Core 10, EF Core, FluentValidation, SignalR |
| Data | SQL Server (Azure SQL Edge), Redis |
| Frontend | Angular 22, TypeScript |
| Quality | xUnit, Moq, NetArchTest, k6, GitHub Actions |

## Getting started

You need Docker, the .NET 10 SDK and Node.js.

**1. Start the database and cache**

```bash
git clone https://github.com/bhautik7/StockGuard.git
cd StockGuard
docker compose up -d sql redis
```

**2. Start the API**

```bash
dotnet run --project src/StockGuard.Api --launch-profile http    # http://localhost:5270
```

The API applies migrations and adds demo data at startup.

**3. Start the frontend** in a second terminal

```bash
cd src/StockGuard.Web
npm install
npm start                                                         # http://localhost:4200
```

**4. Start the worker** in a third terminal, if you want expiry and low-stock alerts

```bash
dotnet run --project src/StockGuard.Worker
```

To run only the backend in containers, use `docker compose up --build`. The API is then at `http://localhost:8080`, and the frontend does not connect to that port by default.

### Demo accounts

These accounts are for local use only. The password for each one is `Passw0rd!`.

| Email | Role |
| --- | --- |
| `admin@stockguard.dev` | Administrator |
| `manager@stockguard.dev` | Inventory manager |
| `staff@stockguard.dev` | Warehouse employee |

## Design decisions

- **Concurrency:** each batch has a `rowversion` column. If two requests change the same batch, the second save fails and stock is not oversold.
- **Outbox pattern:** an inventory event is saved in the same transaction as the stock change. A worker publishes it later. The publisher currently writes to the log, and a message broker can replace it.
- **Separation of duties:** the API rejects an approval from the user who created the order.

## Load test results

These results come from k6 on one local machine with Docker Compose.

| Test | Load | Result |
| --- | --- | --- |
| Concurrent reservations | 100 users, one 50-unit batch | No overselling, checked in the database |
| `GET /api/products` | 10 users, 424 requests | p95 of 9.3 ms, no failures |

See [docs/metrics.md](docs/metrics.md) for the commands and limits.

## Tests

```bash
dotnet test
```

The unit, integration and architecture tests also run in CI on each push and pull request to `main`.
