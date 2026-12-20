# Claude Code Instructions — MediQueue

You are working on **MediQueue**, a healthcare practice-management SaaS. Read `AI-BRAIN.md` and the relevant documents before coding.

## Non-negotiable rules

- Build a **modular monolith** for the MVP. Do not introduce microservices by default.
- Use clear module boundaries and dependency inversion. Keep domain logic independent of EF Core, HTTP, AI vendors, and payment vendors.
- Default stack: .NET 10 LTS Web API, Next.js/React/TypeScript, PostgreSQL, EF Core. Use Dapper selectively for measured query/report needs.
- Do not claim all databases work through all ORMs. Follow `DATABASE-AND-ORM.md`.
- MongoDB is a separate document-store adapter; do not force it into relational abstractions.
- Microsoft Access is an optional legacy/import adapter, not a recommended production SaaS database. Access support is platform/provider constrained.
- Configuration must be environment-driven and validated at startup. Never commit secrets.
- Never log passwords, access tokens, payment credentials, full medical records, or raw uploaded documents.
- Do not expose stack traces, SQL, file paths, or internal exception messages to end users.
- Every patient/tenant-sensitive operation must enforce authorization and tenant isolation server-side.
- AI output is untrusted draft content. A licensed clinician must review/approve clinical content.
- Never let AI autonomously diagnose, prescribe, change medication, or triage emergencies.
- Payment status is not successful until verified by provider callback/API/reconciliation. A screenshot is not proof of payment.
- Bulk import must validate before writing and provide row-level feedback. Use a real transaction where the selected provider supports it; document provider limitations.
- Tests are required for authorization, tenant isolation, booking conflicts, payment verification, import atomicity and log access.

## Working style

1. Inspect first. Do not overwrite existing work or regenerate the project blindly.
2. Keep changes small and cohesive.
3. Prefer readable code over clever abstractions.
4. Add migrations and tests with schema changes.
5. Update docs and `RELEASE-NOTES.md` when behavior or configuration changes.
6. Keep `.env.example` free of real secrets.
7. Run formatter, build, unit tests, integration tests and frontend checks where available.
8. If a dependency is unavailable (Postgres, Redis, RabbitMQ, storage, AI vendor), fail gracefully with a clear health/dependency status. Do not silently switch to a different production dependency.
9. If a feature is too large for one task, implement a thin end-to-end slice and leave explicit TODOs with acceptance criteria.
10. At the end, summarize changed files, commands run, test results, known limitations and next steps.

## Preferred implementation sequence

- Solution skeleton and configuration validation
- Identity, roles, tenant/clinic boundary
- Doctor/chamber/schedule
- Patient profile and consent
- Appointment booking + concurrency protection
- Live queue
- Medical history, vitals and file metadata
- Clinician-authored prescription
- Notifications
- Import/export
- Observability and operational hardening
- AI-assisted features

## Code conventions

- Nullable reference types enabled.
- Async I/O with cancellation tokens.
- UTC timestamps in storage; convert to clinic/user timezone for display.
- Use decimal for money.
- Use explicit enums/value objects or constrained strings for status fields.
- Use structured logging with correlation/trace IDs.
- Validate all external input.
- Use pagination and bounded query limits.
- Avoid N+1 queries.
- Avoid leaking ORM entities directly from API endpoints.
- API errors should use Problem Details with stable error codes.
- Never use a client-provided tenant ID as authorization proof.

## Before declaring completion

Provide:
- Build status
- Test command and results
- Migration status
- Security/authorization test status
- Configuration changes
- Database/provider compatibility verified
- Manual test steps
- Known gaps
