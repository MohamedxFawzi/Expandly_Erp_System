# Application Architecture

**Status:** Initial design questions — no final architecture approved.

## Intended Platform

The project intends to use ERPNext and the Frappe Framework, with configuration and customizations as the planned approach. The exact implementation boundaries must be decided after the requirements and fit-gap analysis.

## Architecture Questions

### Organization Structure

- How will parent organizations and subsidiary companies be represented?
- Which records belong to a company?
- Which records may be shared?
- How will cross-company reporting work, if required?

### Module and Feature Availability

- Is availability controlled per company, per group of companies, or by a package?
- How will module/feature availability interact with roles and permissions?
- Will a disabled feature prevent data creation and API actions, or only hide UI elements?
- What happens to existing records and reports when a feature is disabled?

### ERPNext Configuration vs. Customization

For each requirement, document whether it can be handled by:

1. Standard ERPNext functionality.
2. Supported configuration.
3. Customization.
4. A requirement change or an out-of-scope decision.

## Important Principle

The intended “optional feature” model is a product requirement to investigate. Do not assume ERPNext provides per-company feature licensing automatically. Validate the design and security implications before implementation.

## Decisions Log

| Decision                              | Status                   | Rationale / evidence                      | Owner | Date |
| ------------------------------------- | ------------------------ | ----------------------------------------- | ----- | ---- |
| Use ERPNext and Frappe Framework      | Intended direction       | Project direction supplied by the team    | Team  | TBD  |
| Configuration and customizations only | Current planned approach | Must be validated by fit-gap analysis     | Team  | TBD  |
| Final MVP scope                       | Open                     | To be defined after requirements analysis | Team  | TBD  |
