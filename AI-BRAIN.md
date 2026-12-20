# MediQueue — AI Brain / Durable Project Context

## Identity

- Product name: **MediQueue**
- Product type: multi-tenant, AI-assisted healthcare appointment and practice-management SaaS
- Tagline: **Smarter Appointments. Better Patient Care.**
- Initial users: two doctor pilot users, then independent doctors/chambers and small clinics in Bangladesh.
- Initial market: Bangladesh. Localization, local payment methods, privacy obligations and local operational realities matter.

## Product vision

Help doctors manage appointments and patient context efficiently while giving patients a simple way to book visits, submit pre-consultation information, retain medical records and understand their queue position.

MediQueue is not an autonomous diagnostic system and is not a replacement for a doctor, hospital information system, emergency service or clinical judgement.

## MVP outcome

A real doctor should be able to:
1. Configure their chamber, consultation fee, availability and booking rules.
2. See and manage today's appointments.
3. View a patient's consented profile and previous visit information.
4. Review patient-submitted history and uploaded reports.
5. Record vitals and consultation notes.
6. Write and publish a prescription.
7. Operate an in-person serial queue and, when enabled, an online consultation queue.
8. See an audit trail of sensitive actions.

A patient should be able to:
1. Register and manage their own profile.
2. Find a doctor/chamber and book a slot or serial.
3. Submit pre-consultation information.
4. Upload reports and view approved prescriptions.
5. Pay through an enabled payment channel.
6. See live queue progress and receive notifications.

## Architectural decisions

- MVP architecture: modular monolith.
- Backend: ASP.NET Core Web API, .NET 10 LTS.
- Frontend: Next.js + React + TypeScript; PWA first.
- Initial database: PostgreSQL.
- ORM default: EF Core.
- Dapper: optional targeted relational query adapter.
- MongoDB: separate document repository adapter, not an EF Core provider.
- Access: optional legacy/interchange adapter only; not recommended for multi-user production SaaS.
- Real-time queue: SignalR.
- Background tasks: begin with hosted services or Hangfire; add Redis/RabbitMQ only when justified.
- File storage: private object storage; store metadata and access policy in DB.
- AI: provider abstraction; start with report extraction and history summaries after secure foundations.

## Database flexibility requirement

Support provider selection via configuration, but validate combinations at startup. A provider is only "supported" when its adapter, migrations/schema provisioning, integration tests, backup/restore and operational documentation exist.

Relational provider options to evaluate:
- PostgreSQL
- SQL Server
- MySQL/MariaDB
- Oracle
- SQLite / in-memory development/test
- Microsoft Access as constrained legacy adapter

Non-relational:
- MongoDB via native driver and document-specific repositories.

Do not promise one universal LINQ query surface across EF Core, Dapper, Access and MongoDB. EF Core LINQ applies only to configured EF providers; Dapper uses SQL; MongoDB uses its driver LINQ/builders and has different semantics.

## Diagnostics requirement

The product owner wants configurable:
- Application logs
- Exception logs
- Error logs
- Query logs
- Audit logs
- Per-category enable/disable and configurable root paths
- Protected log export API with date/type filters
- Detailed diagnostics: operation/method, correlation ID, duration, error code, provider/dependency status and safe root-cause hints.

Important engineering guardrails:
- Exact source line numbers require PDB/source metadata and may not always be available in production.
- Query logging must be opt-in and redact parameter values by default.
- Audit logs are security records and should not be casually disabled in production.
- Do not expose raw exception detail or log files to ordinary users.
- Log export must be admin-only, tenant-aware where appropriate, rate-limited and audited.
- Prefer structured logging and OpenTelemetry-compatible traces/metrics over hand-written text logs alone.

## Bulk import requirement

CSV and XLSX patient/appointment import:
- Preview/validate before commit.
- Return row number, field, error code and human-readable message.
- Default mode: all-or-nothing atomic import.
- Do not partially commit and then claim rollback.
- Use staging/validation and a transaction for relational providers.
- MongoDB multi-document transaction requires replica set/sharded deployment; otherwise use staging plus explicit compensating/commit strategy and label the limitation.
- Keep duplicate detection and idempotency explicit.
- Never import clinical records without authorization and appropriate consent.

## Live queue and urgent online consultation

- Doctor must explicitly enable online availability and define capacity/fee.
- Emergency/urgent online request is not an emergency medical service.
- Display a clear warning to contact local emergency services/hospital for life-threatening symptoms.
- Online consultation should only be confirmed after payment verification and doctor acceptance/availability.
- Queue updates use SignalR; polling fallback is acceptable.
- Do not expose other patients' names or personal data in public queue views; show token/serial only.
- Queue position is an estimate, not a guaranteed consultation time.

## AI boundaries

Permitted assistive features:
- OCR/extraction of uploaded reports into draft structured fields
- Summaries of existing patient records
- Speech-to-text and formatting of doctor-dictated notes
- Patient FAQ about app usage, appointment and follow-up logistics
- Reminder/follow-up workflow automation

Not permitted autonomously:
- Diagnosis
- Prescription/medication selection or dose changes
- Emergency triage decisions
- Declaring a report normal/abnormal without clinician review
- Sending medical advice as if it came from a doctor

All AI outputs must show source/provenance, confidence/uncertainty where feasible, and require clinician confirmation before becoming part of the official clinical record.

## Product strategy

1. Pilot with the two doctors.
2. Measure booking completion, missed appointments, time saved per consultation, queue transparency and patient satisfaction.
3. Fix workflow friction before adding advanced AI.
4. Add subscription and multi-clinic features after the pilot proves demand.
5. Keep data export and customer offboarding possible to build trust.

## Open decisions

- Final branding/logo and domain
- Whether first pilot uses time slots, serial queue, or both per chamber
- Payment gateway provider and merchant onboarding
- Hosting/data residency assessment
- SMS provider and per-message budget
- Telemedicine compliance and consent workflow
- Exact supported DB provider matrix after integration tests
