# BitsCore Health Monitor

**Multi-tenant SaaS observability and operational monitoring platform.**

[![Python](https://img.shields.io/badge/Python-3.13%20%7C%203.14-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite)](https://www.sqlite.org/)
[![CI](https://github.com/Wricardo81/bitscore-health-monitor/actions/workflows/python-tests.yml/badge.svg?branch=main)](https://github.com/Wricardo81/bitscore-health-monitor/actions/workflows/python-tests.yml)
[![Validated tests](https://img.shields.io/badge/Validated%20tests-92%2F92-brightgreen)](https://github.com/Wricardo81/bitscore-health-monitor/actions/runs/47703098031)

Part of the **Engenharia de Bits** software ecosystem.

[English](#overview) | [Português](#português) | [Quick start](#quick-start) | [API reference](#api-reference)

## Overview

BitsCore Health Monitor centralizes operational health, tenant usage, product integration and subscription activity through an HTTP API and web dashboard. Platform version: 1.4.0; API version metadata: v1.

## Capabilities

| Domain | Features |
| --- | --- |
| Tenants | Onboarding, tenant-scoped persistence, plan entitlements |
| Usage | Metering, limits, idempotency, trends and forecasts |
| Risk | Risk evaluation, alert history and notification outbox |
| Subscriptions | Audit events, summaries, filtering and CSV export |
| Products | Heartbeats, usage records, compatibility and capabilities |
| Observability | Health, readiness, Prometheus-format metrics, request IDs and server timing |
| Security | Configurable product ingestion API key |
| Engineering | Build metadata, automated integration tests and CI |

## Architecture

```mermaid
flowchart TD
    A[Web dashboard] --> C[Python HTTP API]
    B[Product integrations] --> C
    C --> D[Tenant and usage logic]
    C --> E[Product health and metrics]
    C --> F[Subscription audit and notifications]
    D --> G[(SQLite)]
    E --> G
    F --> G
    C --> H[Health and readiness]
    C --> I[Prometheus-format metrics]
    J[GitHub Actions] --> K[Integration tests]
    K --> C
```

The diagram shows logical responsibilities within one application, not independently deployed microservices.

## Technology stack

Python standard library, ThreadingHTTPServer, SQLite, HTML/CSS/JavaScript, unittest and GitHub Actions. No third-party Python packages are required by the current backend.

## Repository structure

```text
.github/workflows/python-tests.yml
static/admin.html
static/favicon.svg
static/index.html
static/tenants.html
tests/test_tenant_api.py
.gitignore
app.py
README.md
```

## Quick start

Use Git and Python 3.13 (CI version). Python 3.14.6 was also validated locally. Use a dedicated development terminal and a fresh demo database, never production data.

```powershell
git clone https://github.com/Wricardo81/bitscore-health-monitor.git
cd bitscore-health-monitor
$env:BITSCORE_HOST = "127.0.0.1"
$env:BITSCORE_PORT = "8010"
$env:BITSCORE_DATABASE = Join-Path (Get-Location).Path "demo.db"
python app.py
```

Open http://127.0.0.1:8010/ in your browser. The administrative and tenant pages are available at `/admin.html` and `/tenants.html`. Stop the server with Ctrl+C.

In another terminal:

```powershell
$baseUrl = "http://127.0.0.1:8010"
Invoke-RestMethod "$baseUrl/api/health"
Invoke-RestMethod "$baseUrl/api/ready"
Invoke-RestMethod "$baseUrl/api/build"
Invoke-RestMethod "$baseUrl/api/platform/security"
Invoke-RestMethod "$baseUrl/metrics"
```

## Configuration

| Environment variable | Purpose |
| --- | --- |
| BITSCORE_HOST | Bind address; default 127.0.0.1 |
| BITSCORE_PORT | Port; default 8010 |
| BITSCORE_DATABASE | SQLite database location |
| BITSCORE_PRODUCT_API_KEY | Optional product ingestion credential |
| BITSCORE_BUILD_COMMIT | Build identity; default development |
| BITSCORE_ENVIRONMENT | Environment identity; default local |

Keep credentials outside version control.

## API reference

27 method/path operations (20 GET and 7 POST). This inventory is not an OpenAPI specification; consult `app.py` and the integration tests for payloads and query parameters.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /api/health | Service health |
| GET | /api/ready | Database readiness |
| GET | /api/build | Build metadata |
| GET | /metrics | Operational metrics |
| GET | /api/platform/security | Product authentication status |
| GET | /api/platform/capabilities | Capability contract |
| GET | /api/platform/compatibility | Product compatibility |
| GET | /api/platform/summary | Platform summary |
| GET | /api/tenants | Tenant directory |
| POST | /api/tenants | Tenant onboarding |
| GET | /api/tenant/entitlements | Plan capabilities |
| GET | /api/usage | Usage information |
| POST | /api/usage/consume | Consume allowance |
| POST | /api/usage/upgrade | Upgrade plan |
| GET | /api/usage/trend | Usage trends |
| GET | /api/usage/forecast | Usage forecast |
| GET | /api/usage/alerts | Risk alert history |
| POST | /api/usage/alerts/evaluate | Evaluate risk |
| GET | /api/subscription/events | Subscription history |
| GET | /api/subscription/events/export | CSV export |
| GET | /api/subscription/summary | Subscription summary |
| GET | /api/notifications | Notification outbox |
| POST | /api/notifications/dispatch | Dispatch next notification |
| GET | /api/products/heartbeat | Product health status |
| POST | /api/products/heartbeat | Record heartbeat |
| GET | /api/product-usage/summary | Product usage summary |
| POST | /api/product-usage/record | Record product usage |

## Security model

When `BITSCORE_PRODUCT_API_KEY` is configured, `POST /api/products/heartbeat` and `POST /api/product-usage/record` require the `X-BitsCore-Product-Key` header. Missing or invalid credentials return HTTP 401. Comparison uses `hmac.compare_digest`. When no key is configured, this check is disabled.

Tenant-scoped data and tested isolation do not establish complete identity-based authorization. The shared ingestion key is not global authentication or per-tenant identity. Do not expose this development server directly to the public internet.

## Persistence and observability

The SQLite schema includes `usage_counters`, `idempotency_records`, `usage_events`, `usage_risk_alerts`, `notification_outbox`, `product_usage_events`, `product_heartbeats` and `subscription_events`.

Operational monitoring includes health and readiness, request IDs, server timing, build metadata and Prometheus-format metrics. Heartbeat configuration defines degradation and offline thresholds of 90 and 300 seconds respectively, with a default refresh interval of 30 seconds and adaptive refresh recommendations.

## Automated testing

Run from the repository root in a dedicated local terminal without production configuration:

```powershell
$env:BITSCORE_HOST = "127.0.0.1"
Remove-Item Env:BITSCORE_PRODUCT_API_KEY -ErrorAction SilentlyContinue
python -m py_compile app.py tests/test_tenant_api.py
python -m unittest discover -s tests -v
```

The integration suite uses temporary SQLite databases, local HTTP servers and dynamically selected ports. It exercises tenant isolation, usage limits, idempotency, subscription audits, notifications, metrics, heartbeat, product authentication and dashboard contracts.

### Verified engineering evidence

| Validation | Result |
| --- | --- |
| Local regression (Python 3.14.6) | 92/92 passed |
| Pull request CI (Python 3.13) | 92/92 passed |
| Main post-merge CI | 92/92 passed |
| Audited commit | `415fc316754078e83024bb3859341ca1b3908ecb` |

Evidence recorded December 6, 2026: [PR #33](https://github.com/Wricardo81/bitscore-health-monitor/pull/33), [PR CI](https://github.com/Wricardo81/bitscore-health-monitor/actions/runs/47702724922), [main CI](https://github.com/Wricardo81/bitscore-health-monitor/actions/runs/47703098031).

GitHub Actions runs syntax validation and integration tests on Ubuntu with Python 3.13. It supports configured push branches, pull requests targeting main and manual execution.

## Current scope and limitations

- The built-in HTTP server is for local development and evaluation, not direct public production use.
- Complete identity-based authorization is not established.
- SQLite scalability and concurrency require workload-specific evaluation.
- External monitoring and notification delivery deployments are not demonstrated here.
- Regression results describe a specific snapshot, not complete coverage, production certification or load-test benchmarks.

## Português

O BitsCore Health Monitor é uma plataforma de observabilidade e monitoramento operacional SaaS multi-tenant do ecossistema Engenharia de Bits. O projeto demonstra competências em desenvolvimento backend, APIs HTTP, persistência, integração de produtos, rastreabilidade e testes automatizados.

Seus principais recursos incluem gerenciamento de tenants e planos, controle de consumo com idempotência, tendências e previsões, alertas de risco, notification outbox, auditoria de assinaturas, exportação CSV, heartbeat de produtos, métricas em formato Prometheus e autenticação configurável para ingestão de produtos.

A auditoria de dezembro de 2026 confirmou 92 testes aprovados localmente, no Pull Request e na main após o merge. A implementação deve ser avaliada em ambiente local; os testes não representam certificação de segurança ou prontidão integral para produção. Consulte as seções técnicas acima para execução, configuração, arquitetura e rotas.

## Author

**Wildson Ricardo Santos** — Computer Engineering Student | Software Developer

[GitHub](https://github.com/Wricardo81) · [Engenharia de Bits](https://engenhariadebits.com.br)

## License

No open-source license is declared. Public availability does not itself grant permission to reuse or redistribute the software.
