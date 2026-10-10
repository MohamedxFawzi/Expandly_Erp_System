# ERPNext Fit-Gap Analysis

Use this document to compare the validated business requirements with the standard capabilities of the selected ERPNext version.

## Classification

Classify each requirement as one of the following:

- **Standard:** Supported by existing ERPNext functionality without project-specific changes.
- **Configuration:** Achievable mainly through supported settings, roles, permissions, workflows, or other configuration.
- **Customization:** Requires project-specific changes or additional functionality.
- **External dependency:** Requires an integration or service outside the planned ERPNext setup.
- **Out of scope:** Not planned for the current project.
- **Needs investigation:** Not yet validated.

## Analysis Table

| Requirement ID | Requirement summary                     | ERPNext capability | Classification      | Evidence/test | Gap or proposed approach                           | Decision |
| -------------- | --------------------------------------- | ------------------ | ------------------- | ------------- | -------------------------------------------------- | -------- |
| TBD            | Variable number of subsidiary companies | To investigate     | Needs investigation | TBD           | Determine company structure and isolation needs    | Open     |
| TBD            | Module availability by company          | To investigate     | Needs investigation | TBD           | Check whether standard configuration is sufficient | Open     |
| TBD            | Optional features within a module       | To investigate     | Needs investigation | TBD           | Define feature boundaries and enforcement rules    | Open     |

## Important Design Distinction

Company structure, user permissions, and feature availability are different concerns. The team should evaluate them separately rather than assuming that hiding a menu or restricting a role fully disables a feature.

Do not record a capability as supported until it has been checked against documentation or tested in the selected version.
