# Where does it go?

| I want to add...                       | Put it in                                              |
|----------------------------------------|--------------------------------------------------------|
| A new DocType / Report / Page          | expandly_erp/<module>/ (via Desk, developer mode)      |
| An API the React app calls             | expandly_erp/api/<module>.py (with @frappe.whitelist)  |
| Business logic used by many modules    | expandly_erp/services/                                 |
| A change to an ERPNext/HRMS DocType    | expandly_erp/hooks.py (doc_events / overrides) + fixtures/ |
| A data migration                       | expandly_erp/patches/ + patches.txt                    |
| A React page/component for a module    | frontend/src/features/<module>/                        |
| A UI component used by many features   | frontend/src/components/                               |
| The provisioning worker script         | services/provisioning/ (repo root, outside the package)|
| A diagram                              | docs/diagrams/                                         |

Backend and frontend use the SAME module name:
expandly_erp/accounting/  <->  api/accounting.py  <->  features/accounting/

## Naming rules
- Module "Core" belongs to Frappe, so ours is "Expandly Core" (folder expandly_core).
- ERPNext already has a Workspace called "Accounting": every Workspace we create must start with "Expandly " (e.g. "Expandly Accounting").
- A new module = a folder with __init__.py + a line in modules.txt (human name: "AI Assistant" -> folder ai_assistant) + bench migrate.

After every pull that adds a module or DocType: bench --site <your-site> migrate
