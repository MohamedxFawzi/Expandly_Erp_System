# Graduation ERP Project

A graduation project exploring a **cross-industry Project Management ERP System** built on **ERPNext and the Frappe Framework**. The intended solution will use ERPNext configuration and customizations to support organizations in different industries that manage multiple subsidiary companies and need configurable modules and features.

> **Project status:** Business requirements gathering
> **January 2027 discussion:** Prepare the UI, define the proposed MVP, and present the planned ERP scope.
> **Final presentation:** June 1, 2027
> **MVP scope:** To be defined after requirements analysis

## Project Vision

The project explores how one ERP solution could support organizations in different industries, with different structures and operational needs. For example, one parent organization might manage four subsidiary companies, another five, and another two. Subsidiaries may operate in different industries, so the system should be designed to handle variable company structures and configurable functionality rather than relying on one fixed company count or one industry-specific workflow.

A second area of investigation is configurable functionality. The team wants to evaluate whether modules can be enabled for selected companies and whether individual features can be optional according to a company's needs and commercial tier.

These are **project goals to investigate**, not confirmed capabilities of the current implementation.

## Objectives

- Research the selected business domain and its project-management workflows.
- Gather and document business requirements.
- Evaluate ERPNext's standard capabilities against those requirements.
- Identify where configuration is sufficient and where customization may be needed.
- Investigate multi-company structure and company-level module availability.
- Investigate optional features and how feature availability could vary by company or package.
- Define a realistic MVP after requirements analysis.
- Use GitHub for version control, documentation, review, and collaboration.

## Proposed Technology

- **ERP platform:** ERPNext
- **Framework:** Frappe Framework
- **Database:** MariaDB (subject to confirmation against the selected supported versions)
- **Version control and collaboration:** Git and GitHub

The exact ERPNext/Frappe versions, deployment architecture, and implementation details have not yet been finalized.

## Documentation

### Business Research

- [Business Research Overview](docs/business-research/README.md)
- [Business Overview](docs/business-research/business-overview.md)
- [Business Processes](docs/business-research/business-processes.md)
- [ERPNext Fit-Gap Analysis](docs/business-research/erpnext-fit-gap-analysis.md)

### Requirements

- [Requirements Overview](docs/requirements/README.md)
- [Business Requirements](docs/requirements/business-requirements.md)
- [Functional Requirements](docs/requirements/functional-requirements.md)
- [Non-Functional Requirements](docs/requirements/non-functional-requirements.md)

### Planning and Architecture

- [Project Roadmap](docs/planning/roadmap.md)
- [Milestones](docs/planning/milestones.md)
- [Application Architecture](docs/architecture/application-architecture.md)

## Team Responsibilities and Progress

The team uses Notion as the central workspace for tracking team responsibilities, tasks, and progress. Since assignments and task status may change during the project, **refer to Notion for the current and most accurate information** rather than relying on a static list in this README.

- **Team workspace:** [ERP Graduation Project — Notion](https://gradxproject.notion.site/ERP-Graduation-Project-3bf9c60f3f9780a69f7fef51d91059b4)
- **GitHub:** Source code, version control, reviewed changes, and project documentation.

Keep this README focused on the project overview and links to documentation; maintain up-to-date ownership and progress details in Notion.

## Collaboration Workflow

1. Keep the `main` branch stable.
2. Use a separate branch for each meaningful change.
3. Open a pull request for review before merging changes to `main`.
4. Keep research findings, assumptions, and confirmed requirements clearly distinguished.
5. Do not commit credentials, passwords, private customer data, or environment-specific secrets.

## Scope and Decisions Still Open

- The exact business processes and target users.
- The initial MVP and its acceptance criteria.
- Which ERPNext standard features can be used without customization.
- The design for company-level module access and optional features.
- Whether feature availability is controlled by roles, configuration, a commercial package, or a combination of these.
- The supported software versions and final deployment approach.

See the files in `docs/` for the current research and requirements structure.
