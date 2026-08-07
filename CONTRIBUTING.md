# Contributing to LedgerForge

Thank you for your interest in LedgerForge.

## Before contributing

Please:

1. Read the [Code of Conduct](CODE_OF_CONDUCT.md).
2. Search existing Issues and Discussions.
3. For substantial changes, open a feature request or Discussion before investing significant implementation time.
4. Never include credentials, personal data, private customer data, proprietary datasets, or confidential configuration in an issue, pull request, test fixture, screenshot, or commit.

## Development workflow

LedgerForge uses a pull-request workflow.

1. Fork the repository.
2. Create a short-lived branch from the current `main`.
3. Make one focused change.
4. Add or update tests.
5. Update documentation when behavior changes.
6. Run the project's formatter, linter, tests, and build locally.
7. Commit with a clear message.
8. Open a pull request against `main`.

Suggested branch names:

- `feat/short-description`
- `fix/short-description`
- `docs/short-description`
- `refactor/short-description`
- `test/short-description`
- `chore/short-description`

## Pull request expectations

A good pull request:

- Solves one coherent problem.
- Explains why the change is needed.
- Describes important implementation decisions.
- Includes tests where reasonable.
- Includes screenshots for visible UI changes.
- Includes migration/upgrade notes when data or configuration changes.
- Does not introduce secrets or sensitive data.
- Passes all required CI checks.

Maintainers may request changes before merging.

## Commit messages

Use short, descriptive commit messages. Conventional Commit prefixes are encouraged:

- `feat:`
- `fix:`
- `docs:`
- `refactor:`
- `test:`
- `chore:`
- `ci:`
- `build:`

## Database changes

When the application stack is present:

- Use migrations for schema changes.
- Never require maintainers or users to edit production data manually as part of a normal upgrade.
- Include rollback considerations.
- Avoid destructive schema changes without an explicit migration path.
- Document upgrade-impacting changes.

## Security

Do not open a public issue for a suspected security vulnerability.

See [SECURITY.md](SECURITY.md).

## Licensing of contributions

Unless explicitly stated otherwise, contributions intentionally submitted for inclusion in LedgerForge are provided under the Apache License 2.0, consistent with the project's license.
