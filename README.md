# MediQueue

**AI-Powered Healthcare & Practice Management SaaS**  
**Tagline:** Smarter Appointments. Better Patient Care.

MediQueue is a multi-tenant healthcare practice platform for independent doctors, chambers, and small clinics. The first release focuses on appointment booking, live serial queues, patient profiles, medical history, reports, prescriptions, and doctor workflows. AI features are assistive and always subject to clinician review.

## Product principles

1. Ship a useful, safe pilot quickly; do not over-engineer the first release.
2. Start with a modular monolith and explicit module boundaries.
3. Keep tenant and patient data isolated by default.
4. Treat medical data as sensitive data, not ordinary CRM data.
5. Keep provider-specific database behavior behind adapters.
6. Never silently pretend an unsupported database/ORM combination works.
7. AI summarizes and organizes information; clinicians make clinical decisions.
8. Payments must be verified against trusted provider callbacks/reconciliation, never merely because a patient uploaded a screenshot.

## First delivery target

A working pilot for two doctors:
- Doctor/chamber profiles and configurable schedules
- Patient registration and pre-consultation intake
- Appointment booking, cancellation, rescheduling and serial generation
- Doctor dashboard and live queue
- Patient medical profile, allergies, medications, vitals and uploaded reports
- Clinician-authored prescription
- Role-based access, audit trail, backups and deployment documentation

## Documentation map

- `CLAUDE.md` — instructions for Claude Code and coding agents
- `AI-BRAIN.md` — durable project context and engineering decisions
- `REQUIREMENTS.md` — functional and non-functional requirements
- `ROADMAP.md` — delivery milestones and acceptance gates
- `ARCHITECTURE.md` — architecture, modules, data access and provider strategy
- `DATABASE-AND-ORM.md` — database/ORM compatibility matrix and configuration contract
- `LOGGING-AND-OBSERVABILITY.md` — logging, exception handling, diagnostics and log export
- `BULK-IMPORT.md` — CSV/XLSX validation and all-or-nothing import behavior
- `APPOINTMENTS-QUEUE-PAYMENTS.md` — live queue, emergency consultation and payment flows
- `AI-AND-CLINICAL-SAFETY.md` — AI capabilities, boundaries and human review
- `SECURITY-AND-PRIVACY.md` — security baseline and patient data handling
- `API-CONTRACT.md` — initial API conventions
- `RELEASE-NOTES.md` — release history

## Suggested initial stack

- Backend: ASP.NET Core Web API on .NET 10 LTS
- Frontend: Next.js + React + TypeScript
- Database: PostgreSQL first
- Relational access: EF Core first; Dapper for targeted read/report paths
- Real-time: ASP.NET Core SignalR
- Background jobs: Hangfire or hosted background services initially
- File storage: private S3-compatible object storage or private local storage for development
- AI service: isolated provider interface; optional Python service only when it adds clear value
- Mobile: responsive PWA first; Flutter later if validated

Do not add Redis, RabbitMQ, Kubernetes, microservices, or a separate Python service to the MVP unless a measured requirement justifies it.

## Agent startup

1. Read `CLAUDE.md`, then `AI-BRAIN.md`, `REQUIREMENTS.md`, `ROADMAP.md`, and the relevant design docs.
2. Inspect the repository before changing anything.
3. Report detected SDK/runtime versions and existing project state.
4. Create a concise implementation plan and identify assumptions.
5. Implement one vertical slice at a time.
6. Run tests and report exact commands/results.
7. Never claim a feature is complete without working code and tests.
8. Ask before using paid external services, real patient data, or production credentials.

This archive contains the project handover and specification, not a completed application implementation.
