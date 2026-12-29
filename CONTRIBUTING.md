# Contributing to ADG — Zyden Retail ERP & POS

## Local development

Install Node.js, run `npm ci`, copy `.env.example` to `.env`, configure a unique local secret, and initialize a disposable SQLite database using the README.

Read the project [README](README.md) for platform-specific instructions and current limitations.

## Validate a change

`npm run prisma:generate`, `npm test`, `npm run build`

Exercise checkout, stock movement, receipt rendering, tax calculation and role-based flows using fictional demo records.

Run the relevant checks before submitting a change. Do not claim an untested platform, deployment or integration is verified.

## Change guidelines

- Keep changes focused and explain the user-facing behavior.
- Preserve existing functionality, accessibility and supported platforms.
- Include relevant tests or manual verification steps.
- Update the README when setup, interfaces, or configuration changes.
- Submit small, descriptive commits. Review the diff for unrelated generated files and confidential information.

## Privacy and security

Do not commit retail databases, customer or supplier data, invoice exports, staff credentials, encryption keys, `.env` files or production backups.

Use synthetic test fixtures and never test against a production account or data store without explicit authorization. See [SECURITY.md](SECURITY.md) for how to report security issues.

## Licensing

Review any license and asset credits included with the repository before contributing or redistributing work. If a license has not been supplied, seek the maintainer's permission instead of assuming an open-source license.
