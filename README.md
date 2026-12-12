# Expandly ERP

A multi-company, multi-tenant ERP built on [Frappe](https://github.com/frappe/frappe) and [ERPNext](https://github.com/frappe/erpnext), for organizations that manage several subsidiary companies and need configurable modules and features.

Graduation project · CIC · 2026/2027

> **Status:** early development. The app structure and development environment are ready. The modules are not implemented yet, and the MVP scope is still being defined.

## Key dates

| When | What |
|---|---|
| January 2027 | Discussion: UI, proposed MVP and planned scope |
| June 1, 2027 | Final presentation |

## What we are exploring

- A parent organization with a variable number of subsidiaries, possibly in different industries.
- Enabling or disabling modules per company.
- Optional features depending on a company's needs or package.

These are project goals, not features of the current code.

## Planned modules

| Module | Folder |
|---|---|
| Expandly Core | `expandly_erp/expandly_core` |
| Accounting | `expandly_erp/accounting` |
| Retail | `expandly_erp/retail` |
| Construction | `expandly_erp/construction` |
| Consolidation | `expandly_erp/consolidation` |
| Provisioning | `expandly_erp/provisioning` |
| AI Assistant | `expandly_erp/ai_assistant` |

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Frappe v16, ERPNext v16 |
| Backend | Python 3.14 |
| Frontend | React 19, Vite, Tailwind CSS 4 |
| Database | MariaDB 11.8 |
| Cache and queues | Redis |

## Getting started

Use the shared Dev Container in [expandly-dev-env](https://github.com/Expandly-ERP/expandly-dev-env#readme). It pins the exact versions and installs this app from the `staging` branch.

## Project structure

```
expandly_erp/            Frappe app
  <module>/              DocTypes, reports and pages
  api/                   Whitelisted endpoints, one file per module
  services/              Shared business logic
  frontend/              React app
  www/                   Pages that load the React app
services/provisioning/   Provisioning worker, runs outside Frappe
docs/                    Research, requirements, planning, architecture
```

See [Where does it go?](docs/ARCHITECTURE.md) before adding code.

## Documentation

- **Business research:** [Overview](docs/business-research/business-overview.md) · [Processes](docs/business-research/business-processes.md) · [ERPNext fit-gap analysis](docs/business-research/erpnext-fit-gap-analysis.md)
- **Planning:** [Roadmap](docs/planning/roadmap.md) · [Milestones](docs/planning/milestones.md)
- **Architecture:** [Application architecture](docs/architecture/application-architecture.md)
- **Requirements:** in progress in [`docs/requirements`](docs/requirements)

Tasks and responsibilities are tracked in the [team Notion workspace](https://gradxproject.notion.site/ERP-Graduation-Project-3bf9c60f3f9780a69f7fef51d91059b4).

## Contributing

`feature/*` → Pull Request into `staging` → `main`

Do not push directly to `staging` or `main`, and never commit passwords or keys. See the [contributing guide](CONTRIBUTING.md).
