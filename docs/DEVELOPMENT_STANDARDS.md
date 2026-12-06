# Development Standards

Status: proposed baseline, subject to maintainer approval and repository-specific requirements.

## Architecture
Preserve existing project boundaries and stack. Prefer modular code, explicit interfaces, validated inputs, consistent error handling and documented API contracts. Introduce dependencies only with a clear need and review their licenses and maintenance status.

## Security
Use parameterized queries, server-side authorization, safe session handling, output encoding and CSRF protection where applicable. Keep secrets outside source control, avoid sensitive logging, use least privilege and review dependency alerts. Use synthetic or anonymized test data.

## Quality gates
For PHP consider lint, PHPStan, PHPUnit and Composer audit; for JavaScript/TypeScript consider lint, type checking, unit tests and production builds. Use integration and browser tests where relevant. Select checks appropriate to the repository; record failures and unexecuted tests. Do not weaken tests merely to obtain a pass.

## Git and CI
Use focused branches, descriptive commits and reviewable pull requests. Avoid force pushes to shared branches. Use approved Actions and verified full-length commit SHAs; restrict token scopes and avoid untrusted PR code in privileged contexts. Rules not enforced by the GitHub plan remain procedural requirements, not technical guarantees.
