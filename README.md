# LedgerForge

> **Open-source, self-hosted budgeting, forecasting, purchasing, and financial operations software.**

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Project Status](https://img.shields.io/badge/status-pre--release-orange.svg)](#project-status)
[![GitHub Issues](https://img.shields.io/github/issues/NixterTech/ledgerforge)](https://github.com/NixterTech/ledgerforge/issues)
[![GitHub Discussions](https://img.shields.io/github/discussions/NixterTech/ledgerforge)](https://github.com/NixterTech/ledgerforge/discussions)

LedgerForge is an open-source financial operations platform for organizations that want a practical way to manage budgets, purchasing, supporting documents, actual-versus-budget performance, forecasting, and reporting while retaining control of their own infrastructure and data.

LedgerForge is maintained as a **Nixter Technologies** open-source project.

---

## Project Status

> [!IMPORTANT]
> LedgerForge is currently in **pre-release development**. The repository and community foundation are public, but the application is **not yet considered production-ready**.

The project is currently establishing its application architecture, deployment model, testing standards, documentation, security controls, and initial product implementation.

Until an official release is published:

- Do not treat `main` as a production release.
- Do not deploy LedgerForge for critical financial operations.
- Installation instructions should be considered incomplete unless tied to an official release.
- Interfaces, configuration, database structure, and features may change without backward compatibility.

The first stable public release will be **LedgerForge v1.0.0**.

---

## Why LedgerForge?

Many organizations still manage operational budgets using a collection of spreadsheets, shared folders, email threads, purchase-order trackers, receipts, exports, and manually assembled reports.

LedgerForge is intended to bring those workflows together without forcing organizations into a proprietary hosted platform.

The project is being designed around a few core principles:

- **Self-hosted** — organizations should be able to operate LedgerForge on infrastructure they control.
- **Open source** — the application should be inspectable, modifiable, and redistributable under a permissive license.
- **Finance-friendly** — budgets, actuals, forecasts, exports, supporting documents, and purchasing workflows should be first-class concepts.
- **Auditable** — important financial and administrative actions should leave useful history.
- **Secure by default** — authentication, authorization, secrets, uploads, and administrative functions should be designed with security in mind.
- **Upgradeable** — normal upgrades should use migrations and documented procedures rather than manual database edits.
- **Extensible** — integrations and organization-specific workflows should be possible without turning the core application into a one-off implementation.
- **Usable** — financial operations software should not require users to understand the underlying database or application architecture.

---

## Planned Capabilities

LedgerForge's scope is expected to include the following areas.

### Budget Management

- Fiscal-year budgeting
- Multi-year budget history
- Departments, cost centers, accounts, categories, and line items
- Budget allocations
- Budget revisions
- Notes and supporting context
- Year-over-year comparison

### Actual vs. Budget

- Actual expenditure tracking
- Budget consumption
- Remaining balances
- Variance calculations
- Period and fiscal-year views
- Actual-versus-budget reporting

### Forecasting

- Forecasted year-end spend
- Projection adjustments
- Variance forecasting
- Recurring expense projections
- Historical trend support

### Purchasing & Vendors

- Vendor records
- Purchase orders
- PO numbers
- Purchase status tracking
- Purchasing history
- Receipts and supporting documents
- Recurring purchases and expenses

### Documents & Records

- Receipt uploads
- Quotes
- Invoices
- Purchase-order documentation
- Supporting financial records
- Attachment metadata
- Controlled access to uploaded documents

### Reporting & Export

- Financial dashboards
- Budget summaries
- Variance reporting
- Fiscal-year reporting
- Department and category views
- CSV and spreadsheet-friendly exports
- Finance-oriented exports and reconciliation workflows

### Administration

- Organization configuration
- User administration
- Role-based access control
- Permissions
- Authentication configuration
- Audit history
- Storage configuration
- Email and notification configuration
- System health and operational settings

### Deployment & Operations

The project is intended to provide documented workflows for:

- Self-hosted deployment
- Containerized deployment
- Database migrations
- Environment-based configuration
- Backup and restore
- Upgrades
- Scheduled/background jobs
- Reverse proxies and HTTPS
- Production hardening
- Troubleshooting

The exact implementation and supported deployment targets will be documented as the application architecture is finalized.

---

## What LedgerForge Is Not

LedgerForge is not intended to be:

- A replacement for professional accounting advice
- A tax preparation platform
- A banking platform
- A payment processor
- A guarantee of regulatory, accounting, or financial compliance
- A hosted SaaS service operated by Nixter Technologies by default

Organizations remain responsible for determining whether LedgerForge is appropriate for their accounting, financial, legal, security, retention, and regulatory requirements.

---

## Installation

Installation documentation will be published when the first runnable LedgerForge release is available.

> [!NOTE]
> If you are viewing the repository before the first development release, there is intentionally no recommended production installation procedure yet.

When available, installation and deployment documentation will be maintained with the source code so instructions can be versioned alongside releases.

---

## Releases & Versioning

LedgerForge will use [Semantic Versioning](https://semver.org/).

Expected release conventions:

| Version | Meaning |
| --- | --- |
| `v0.x.x` | Pre-stable development releases |
| `v1.0.0` | First stable public release |
| `v1.x.x` | Backward-compatible features and fixes |
| `v2.0.0+` | Releases containing documented breaking changes |

Public releases will be published through **GitHub Releases**.

Release tags are expected to use the format:

```text
vMAJOR.MINOR.PATCH
```

Example:

```text
v0.1.0
v0.2.0
v1.0.0
v1.1.0
v2.0.0
```

---

## Contributing

Contributions are welcome.

Before contributing, please read [CONTRIBUTING.md](CONTRIBUTING.md).

A typical contribution workflow is:

1. Search existing Issues and Discussions.
2. Fork the repository.
3. Create a short-lived branch from the latest `main`.
4. Make one focused change.
5. Add or update tests where appropriate.
6. Update documentation when behavior changes.
7. Open a pull request against `main`.

For substantial features or architecture changes, please open a Discussion or feature request before investing significant implementation time.

---

## Community

LedgerForge uses different GitHub features for different types of conversation.

### GitHub Issues

Use [Issues](https://github.com/NixterTech/ledgerforge/issues) for:

- Reproducible bugs
- Concrete feature requests
- Documentation problems
- Trackable project work

### GitHub Discussions

Use [Discussions](https://github.com/NixterTech/ledgerforge/discussions) for:

- Installation and deployment questions
- Configuration help
- General troubleshooting
- Early feature ideas
- Integration discussions
- Community projects
- General LedgerForge conversation

Please follow the project's [Code of Conduct](CODE_OF_CONDUCT.md) whenever participating in the LedgerForge community.

---

## Security

Security vulnerabilities **must not be reported through public Issues, Discussions, pull requests, comments, or social media posts**.

Please follow the private reporting process documented in [SECURITY.md](SECURITY.md).

When reporting a vulnerability, include as much of the following as possible:

- Affected version or commit
- Affected component
- Vulnerability type
- Reproduction steps
- Expected impact
- A safe proof of concept, when appropriate
- Suggested remediation, if known

Please do not access, alter, or disclose data that does not belong to you while researching a vulnerability.

---

## Sensitive Information

LedgerForge is financial operations software, so contributors and users should take special care not to publish sensitive organizational data.

Never post real:

- Passwords
- API keys
- Access tokens
- Private certificates or keys
- Database credentials
- Production connection strings
- Private financial records
- Customer or employee information
- Receipts containing sensitive information
- Production database exports
- Confidential configuration
- Internal-only infrastructure information

Sanitize logs, screenshots, exports, database samples, and configuration before posting them publicly.

---

## Documentation

Project documentation will live in the repository and be versioned alongside the code.

As LedgerForge develops, documentation is expected to cover:

- Installation
- Configuration
- Deployment
- Authentication
- Authorization
- Administration
- Backup and restore
- Upgrades
- Architecture
- Security
- Troubleshooting
- Integrations
- API usage
- Development

Documentation should be considered part of the product, not an afterthought.

---

## Development Philosophy

LedgerForge aims to favor:

- Clear, maintainable implementations over unnecessary complexity
- Explicit migrations over manual production database edits
- Configuration over source-code customization
- Secure defaults over convenient but risky behavior
- Automated testing for important financial calculations and workflows
- Accessible and understandable user interfaces
- Documented upgrade paths
- Backward compatibility where practical
- Small, reviewable pull requests
- Transparent project decisions

---

## License

LedgerForge source code is licensed under the **Apache License 2.0**.

See [LICENSE](LICENSE) for the full license text.

Unless explicitly stated otherwise, contributions intentionally submitted for inclusion in LedgerForge are provided under the same Apache License 2.0 terms.

---

## Branding & Trademarks

The software license does not grant unrestricted rights to the **LedgerForge** name, logo, or official project branding.

Forks and derivative projects may accurately describe themselves as being based on LedgerForge, but should use distinct branding and should not imply that they are official LedgerForge releases or are endorsed by Nixter Technologies unless permission has been granted.

---

## Maintainers

LedgerForge is maintained as a **Nixter Technologies** open-source project.

Repository ownership and review responsibility are managed through the LedgerForge maintainers team and the repository's `CODEOWNERS` configuration.

---

## Roadmap

The immediate project direction is focused on:

1. Finalizing the application architecture and development environment
2. Establishing the core organization, authentication, and authorization model
3. Implementing fiscal-year and budget structures
4. Building actual-versus-budget tracking
5. Adding vendor, purchase-order, receipt, and supporting-document workflows
6. Implementing forecasting and reporting
7. Creating a complete self-hosted deployment and upgrade process
8. Completing security, accessibility, performance, and recovery reviews
9. Publishing pre-release builds for community testing
10. Reaching the first stable `v1.0.0` release

More detailed roadmap tracking will move into GitHub Issues, Milestones, and Projects as implementation begins.

---

## Project Links

- **Repository:** https://github.com/NixterTech/ledgerforge
- **Issues:** https://github.com/NixterTech/ledgerforge/issues
- **Discussions:** https://github.com/NixterTech/ledgerforge/discussions
- **Security:** [SECURITY.md](SECURITY.md)
- **Contributing:** [CONTRIBUTING.md](CONTRIBUTING.md)
- **Code of Conduct:** [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- **License:** [LICENSE](LICENSE)

---

## A Nixter Technologies Project

LedgerForge is developed and maintained as an open-source project by **Nixter Technologies**.

The goal is straightforward: build a capable financial operations platform that organizations can understand, host, extend, and rely on without giving up control of their data or infrastructure.
