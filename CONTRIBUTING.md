# Contributing Guide

## 1. Branch Strategy

We use three levels of branches:

- `main`: Stable and approved version of the project.
- `staging`: Integration and testing branch.
- `feature/*`: Individual tasks and features.

## 2. Starting a New Task

Always start from the latest `staging` branch:

```bash
git switch staging
git pull origin staging
git switch -c feature/your-task-name
```

Use a clear branch name that describes your task.

Examples:
- `feature/business-requirements`
- `feature/erpnext-analysis`
- `feature/ui-design`
- `docs/update-roadmap`
- `fix/validation-error`

## 3. Committing Changes

Make small, meaningful commits.

Examples:

```bash
git add .
git commit -m "docs: update business requirements"
git push -u origin feature/your-task-name
```

Commit message prefixes:

- `feat:` New functionality
- `fix:` Bug fixes
- `docs:` Documentation changes
- `refactor:` Code improvements without changing behavior
- `test:` Tests
- `chore:` Maintenance tasks

## 4. Pull Requests

- Open a Pull Request from your feature branch into `staging`.
- Explain what you changed and why.
- Request a review from another team member.
- Resolve review comments before merging.
- Do not push directly to `main` or `staging`.

Only merge `staging` into `main` when the team agrees that the changes are stable and ready.

## 5. Important Rules

- Do not commit passwords, API keys, tokens, or real `.env` files.
- Do not modify another member's work without coordination.
- Keep tasks focused and branches short-lived.
- Pull the latest `staging` before starting a new task.
- Update the relevant documentation when requirements or project decisions change.