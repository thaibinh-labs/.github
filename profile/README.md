# BHMS: Boarding-House Management System

A full-stack web app for boarding-house owners, managers and cashiers. It covers properties and rooms, tenants, contracts and deposits, utility meters and billing, invoices, payments, debt and reports, in Vietnamese and English.

<a href="https://github.com/thaibinh-labs/BHMS_Frontend">
  <img src="https://raw.githubusercontent.com/thaibinh-labs/BHMS_Frontend/main/docs/images/dashboard.png" alt="BHMS dashboard with occupancy, collections, outstanding debt and six months of revenue" width="820">
</a>

<sub>Sample data.</sub>

## Repositories

| Repository | What it is | Stack |
|---|---|---|
| [**BHMS_Backend**](https://github.com/thaibinh-labs/BHMS_Backend) | REST API: modular monolith, Clean Architecture | .NET 10 · ASP.NET Core Minimal APIs · EF Core · PostgreSQL · Identity · MediatR · FluentValidation · Aspire |
| [**BHMS_Frontend**](https://github.com/thaibinh-labs/BHMS_Frontend) | Single-page web app | React 18 · TypeScript · Vite · TanStack Query · React Hook Form + Zod · Tailwind CSS · Radix UI |

## Architecture

```mermaid
flowchart LR
    U[Browser] --> FE[BHMS_Frontend<br/>React SPA]
    FE -->|REST / JSON| API[BHMS_Backend<br/>ASP.NET Core]
    API --> APP[Application<br/>use cases + validation]
    APP --> DOM[Domain<br/>entities + rules]
    API --> DB[(PostgreSQL)]
    API --> FS[(S3-compatible<br/>file storage)]
```

## Engineering highlights

- **Testing:** 200+ test files per repo: unit, integration against a real PostgreSQL, API functional tests, component tests and Playwright end-to-end tests
- **CI/CD:** GitHub Actions on every pull request; merges to `main` apply database migrations and deploy to Render
- **Reliability:** idempotency keys on create endpoints, health checks, security headers (CSP)
- **Access control:** fixed roles (Owner, Manager, Cashier) with an audit log
- **Workflow:** feature branches, pull requests, Conventional Commits, Dependabot, documented decisions

## Live demo

Try it at <https://bhms-demo.onrender.com>: sign in as `owner@local` with the password `demo`. The demo runs the web app on sample data in your browser, so it loads instantly and changes reset when you reload.

The production app, connected to the API, runs at <https://bhms-web.onrender.com>.

---

Built by [Vo Thai Binh](https://github.com/vo-thai-binh) · Licensed under MIT
