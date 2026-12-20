# API Contract — Initial Conventions

Base path: `/api/v1`

## Conventions
- JSON request/response.
- UTC ISO-8601 timestamps.
- Decimal monetary values with explicit currency.
- Pagination: `page`, `pageSize`, bounded maximum.
- Stable machine-readable error `code`.
- RFC Problem Details for errors.
- Correlation/trace ID returned in response headers and error body.
- Idempotency key for payment callbacks and sensitive create operations where needed.

## Example route groups

### Identity
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/refresh`
- `POST /auth/logout`

### Doctors and clinics
- `GET /doctors`
- `GET /doctors/{doctorId}`
- `GET /clinics/{clinicId}/chambers`
- `GET /doctors/{doctorId}/availability`

### Appointments
- `POST /appointments`
- `GET /appointments/{appointmentId}`
- `GET /me/appointments`
- `POST /appointments/{appointmentId}/cancel`
- `POST /appointments/{appointmentId}/reschedule`

### Queue
- `GET /sessions/{sessionId}/queue/me`
- `GET /sessions/{sessionId}/queue/public`
- `POST /sessions/{sessionId}/queue/call-next`
- `POST /queue/{queueItemId}/complete`
- `POST /queue/{queueItemId}/skip`

### Patient records
- `GET /patients/{patientId}/profile`
- `PUT /patients/{patientId}/profile`
- `GET /patients/{patientId}/medical-history`
- `POST /patients/{patientId}/vitals`
- `POST /patients/{patientId}/reports`
- `GET /patients/{patientId}/reports`

### Clinical
- `POST /appointments/{appointmentId}/encounters`
- `POST /encounters/{encounterId}/prescriptions`
- `POST /prescriptions/{prescriptionId}/publish`

### Imports
- `POST /imports/{type}/preview`
- `POST /imports/{type}/commit`
- `GET /imports/{batchId}`
- `GET /imports/{batchId}/errors`

### Payments
- `POST /payments`
- `GET /payments/{paymentId}`
- `POST /payments/webhooks/{provider}`

### Operations
- `GET /health/live`
- `GET /health/ready`
- `GET /api/v1/admin/dependencies`
- `GET /api/v1/admin/logs/export`

These are proposed routes, not a finalized OpenAPI contract. Each route needs explicit role, tenant, validation and audit rules before implementation.
