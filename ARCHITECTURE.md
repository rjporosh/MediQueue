# MediQueue — Architecture

## Architecture style

Start with a **modular monolith**. One deployable API and one web app, with clear module ownership and internal interfaces. Avoid premature microservices.

## Logical modules

- Identity & Access
- Tenancy & Clinics
- Doctors & Chambers
- Scheduling & Appointments
- Queue
- Patient Records
- Clinical Encounters & Prescriptions
- Files & Reports
- Payments
- Notifications
- Imports & Exports
- Audit & Observability
- AI Orchestration

Modules may share one relational database initially, but should not freely reach into each other's internal implementation. Use application interfaces and domain events where useful.

## Suggested repository layout

```text
MediQueue/
  CLAUDE.md
  AI-BRAIN.md
  docs/
  backend/
    MediQueue.sln
    src/
      MediQueue.Api/
      MediQueue.SharedKernel/
      Modules/
        Identity/
        Tenancy/
        Clinics/
        Scheduling/
        Appointments/
        Queue/
        Patients/
        Clinical/
        Files/
        Payments/
        Notifications/
        Imports/
        Observability/
        Ai/
      Infrastructure/
        Persistence/
        Storage/
        Messaging/
    tests/
      UnitTests/
      IntegrationTests/
      ArchitectureTests/
  frontend/
    app/
    components/
    features/
    lib/
  infra/
    docker/
    deployment/
  scripts/
```

## Request flow

```text
Next.js PWA / Doctor Dashboard
             |
       HTTPS + Auth
             |
      ASP.NET Core API
             |
     Authorization + Tenant
             |
      Application Use Case
             |
       Domain Rules
             |
    Repository / Provider Adapter
             |
 PostgreSQL (initial) + private storage

SignalR: queue state changes -> authorized clients
Background worker: reminders/import processing
AI adapter: isolated, optional, human-reviewed
```

## Data ownership and tenancy

- Every tenant-owned row includes TenantId or is reachable only through a tenant-owned aggregate.
- Resolve tenant from authenticated membership/context, not a trusted arbitrary request field.
- Include tenant predicates in repository/query paths.
- Add database constraints/indexes that include tenant where appropriate.
- Test cross-tenant access attempts explicitly.
- Platform support roles require audited, time-bounded access.

## Data access strategy

Use an application-level repository/query boundary where it provides value, not a generic repository wrapping every ORM method.

- EF Core: default relational write model and migrations.
- Dapper: optional explicit SQL read models/reporting/hot paths.
- MongoDB: separate document repositories and document-oriented use cases.
- In-memory: unit-test fake or EF InMemory only for tests that do not depend on relational semantics; use SQLite/PostgreSQL integration tests for constraints/transactions.
- Access: isolated import/legacy adapter only.

## Transactions and events

- Keep appointment allocation, payment state changes and relational bulk import inside explicit transactions.
- Use optimistic concurrency/unique constraints to protect booking slots and serial numbers.
- Use an outbox pattern if reliable event delivery becomes necessary.
- Do not claim distributed atomic transactions across SQL + MongoDB + external payment gateways.
- External calls must be idempotent and recoverable.

## Real-time

SignalR groups should be authorized by tenant, doctor/chamber/session and patient ownership. Public queue view exposes token/status only, never names or health information.

## File storage

- Store file metadata, tenant, patient, uploader, consent/purpose, checksum, content type, size and scan status.
- Store bytes in private object storage.
- Use short-lived signed URLs or authenticated streaming.
- Validate file type/size and scan for malware.
- Never serve arbitrary uploaded files inline from the application origin.

## Scaling path

1. Single API + PostgreSQL + private object storage.
2. Add background worker and reliable outbox.
3. Add cache/Redis only after measured need.
4. Add RabbitMQ only when multiple consumers/services need broker semantics.
5. Extract independently deployable modules only when scaling/team/operational boundaries justify it.
