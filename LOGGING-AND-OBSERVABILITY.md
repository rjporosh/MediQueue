# Logging, Exception Handling and Observability

## Goals

Provide useful operational diagnostics without leaking patient data or secrets.

## Log categories

1. Application — lifecycle and business workflow events.
2. Exception — unexpected exceptions with safe structured context.
3. Error — failed operations and stable error codes.
4. Query — database operation metadata and duration; disabled or metadata-only by default in production.
5. Audit — security-sensitive access and changes; append-only where feasible.

Audit logging is a security control. Production configuration should not allow casual disabling. Any exceptional override must be restricted, documented and alerted.

## Recommended implementation

Use `ILogger` with structured logging and a provider such as Serilog. Add OpenTelemetry traces/metrics when useful. Avoid hand-written logger code in every method.

Capture:
- Timestamp UTC
- Level/category/event ID
- Correlation ID / trace ID
- Tenant ID and actor ID where safe
- Module/use-case/operation name
- HTTP route template, status and duration
- Dependency name and health state
- Exception type and stable error code
- Source file/line only when available and safe

## Source method and line number

Use caller-info attributes for explicitly instrumented methods or PDB-backed stack traces for exceptions. Exact source line numbers are not guaranteed in optimized/trimmed builds or when symbols are unavailable. Do not promise exact line numbers for every operation. Never make a stack trace a user-facing response.

## Query logging

- Disabled by default in production, or metadata-only.
- Capture operation name, provider, duration, row count when available and success/failure.
- Redact parameter values by default.
- Never log patient names, phone numbers, report contents, prescription text, passwords, tokens or payment secrets.
- Sensitive-data logging must be an explicit non-production-only override.

## Configuration example

```json
{
  "Observability": {
    "Application": { "Enabled": true, "Path": "logs/application" },
    "Exception": { "Enabled": true, "Path": "logs/exceptions" },
    "Error": { "Enabled": true, "Path": "logs/errors" },
    "Query": { "Enabled": false, "Path": "logs/queries", "CaptureParameters": false },
    "Audit": { "Enabled": true, "Path": "logs/audit" },
    "RetentionDays": 30,
    "MaxFileSizeMb": 50,
    "ExportApiEnabled": true
  }
}
```

Environment override example:
`Observability__Query__Enabled=true`

Paths must be normalized and constrained to an application-owned log root. Do not permit arbitrary path traversal from API input.

## Exception strategy

- Central exception middleware.
- Return RFC Problem Details with stable `code`, `traceId` and safe user message.
- Map validation, authorization, not-found, conflict, dependency-unavailable and unexpected errors.
- Log full exception internally with redaction.
- Do not return SQL, stack trace, connection string, internal file path or raw exception message.
- Preserve cancellation semantics.
- Avoid swallowing exceptions or returning success-shaped responses on failure.

## Dependency health

Expose:
- `/health/live`: process is alive.
- `/health/ready`: required dependencies for serving traffic are ready.
- Admin diagnostic view: configured dependencies and status.

For a dependency outage, report:
- Dependency name
- Required/optional classification
- State: Healthy, Degraded, Unavailable, NotConfigured
- Last check time and duration
- Stable error code and safe remediation hint

If PostgreSQL is required and down, readiness should fail and the app should explain `DATABASE_UNAVAILABLE`. If Redis/RabbitMQ is optional and not configured, the app should report `NotConfigured`, not crash. If configured as required and unavailable, mark degraded/unready according to deployment policy. Never silently pretend the dependency is working.

## Secure log export API

Suggested endpoint:
`GET /api/v1/admin/logs/export?type=Error&fromUtc=...&toUtc=...&format=zip`

Requirements:
- Admin/support permission and MFA/step-up authentication for production.
- Tenant-aware scoping where logs contain tenant context.
- Strict maximum date range and file size.
- Allowlisted log categories only.
- Path traversal protection.
- Streaming response; do not load huge files into memory.
- Audit every export.
- Redact secrets and sensitive health data.
- Rate-limit and retain export audit events.
- Prefer downloadable structured JSONL/CSV/ZIP over raw unrestricted filesystem access.

## Recommended log event structure

```json
{
  "timestampUtc": "2026-01-01T10:00:00Z",
  "level": "Error",
  "category": "Appointment",
  "eventName": "AppointmentBookingFailed",
  "errorCode": "APPOINTMENT_SLOT_CONFLICT",
  "operation": "BookAppointment",
  "durationMs": 42,
  "traceId": "trace-id",
  "tenantId": "tenant-id",
  "dependency": "PostgreSql",
  "exceptionType": "DbUpdateException"
}
```

Do not put actual patient identifiers or clinical details in general logs.
