# MediQueue — Product Requirements

## 1. Scope

A multi-tenant platform for doctors and small clinics. MVP prioritizes in-person appointments, patient context and clinic workflow. Online consultation and advanced AI follow after a safe core is proven.

## 2. User roles

- Platform Super Admin
- Clinic Owner/Admin
- Doctor
- Receptionist/Assistant
- Patient
- Optional Auditor/Support role with restricted access

Permissions must be enforced by the API, not merely hidden in the UI.

## 3. Functional requirements

### 3.1 Identity and tenancy
- Patient and staff registration/login.
- Role-based authorization.
- Clinic/tenant membership and doctor-to-clinic relationships.
- Password reset and session/token lifecycle.
- Consent capture with version, timestamp and purpose.
- Tenant isolation on every tenant-owned record and query.

### 3.2 Doctor and chamber
- Doctor profile, qualifications and specialties.
- Chamber/clinic address and contact information.
- Multiple chambers per doctor where allowed.
- Consultation fee and appointment duration.
- Weekly schedule, exceptions, holidays and leave.
- Booking window, cancellation cutoff and daily capacity.

### 3.3 Appointment
- Search/list doctors and chambers.
- Booking by time slot, serial queue, or chamber-configured hybrid mode.
- Prevent double booking under concurrency.
- Booking states: Requested, PendingPayment, Confirmed, CheckedIn, InConsultation, Completed, Cancelled, NoShow, Rejected, Refunded.
- Cancellation/reschedule policy.
- Booking reference and private patient details.
- Appointment history for patient and doctor.

### 3.4 Pre-consultation intake
- Configurable form per doctor/specialty.
- Chief complaint, duration, relevant history, current medication, allergies and previous treatment.
- Patient may submit known vitals; label them as patient-reported.
- Allow report attachments.
- Doctor can review before consultation.
- Do not infer diagnosis from intake.

### 3.5 Patient medical profile
- Demographics and emergency contact.
- Medical and surgical history.
- Allergies and reactions.
- Medication history (including start/end dates where known).
- Family history.
- Vitals: blood pressure, temperature, pulse, respiratory rate, SpO2, height, weight and BMI (calculated only when inputs valid).
- Visit/consultation history.
- Uploaded report metadata and secure file references.
- Patient correction/request workflow and provenance of entries.

### 3.6 Clinical encounter and prescription
- Doctor creates encounter linked to appointment.
- Notes, observations, assessment and plan entered by clinician.
- Prescription authored and signed/approved by clinician.
- Version history; amendments must be traceable.
- Patient can view/download only published prescription.
- AI-generated drafts cannot publish themselves.

### 3.7 Queue
- Generate a queue token/serial per doctor/chamber/date/session.
- Doctor/receptionist can call next, skip, pause, complete and mark no-show.
- Patient sees own position and aggregate public status without other patient identity.
- Live updates through SignalR with reconnect/poll fallback.
- Show estimated wait only if a transparent calculation is available; label it estimate.
- Prevent duplicate active queue entries.

### 3.8 Payments
- Support provider adapter for bKash, Nagad and bank transfer/manual reconciliation.
- Record amount, currency, purpose, reference, provider transaction ID and state.
- Verify payment via signed provider callback/API or reconciliation.
- Idempotent callback handling.
- Refund and failed-payment states.
- Never store card PIN, wallet PIN, OTP or banking password.
- Manual bank transfer requires authorized staff reconciliation; uploaded receipt is not payment proof.

### 3.9 Notifications
- In-app notification.
- Optional SMS/email provider adapters.
- Booking confirmation, cancellation, reminder, queue update and follow-up reminder.
- User communication preferences and consent.
- Retry with bounded attempts and visible failure status.

### 3.10 Reports and analytics
- Daily appointment and queue summary.
- Patient visit count.
- Doctor/chamber utilization.
- Payment reconciliation report.
- CSV/XLSX export with permission and audit.
- No cross-tenant aggregate leakage.

### 3.11 Bulk import
- CSV and XLSX upload.
- Template download and column mapping.
- Preview and validation before commit.
- Row/field error report.
- Atomic all-or-nothing default for supported transactional stores.
- Duplicate handling and import batch history.

### 3.12 Administration
- Manage clinics, doctors, users and subscription plans.
- Feature flags and configuration by tenant.
- Health/dependency dashboard.
- Secure log export for authorized administrators.
- Audit events for sensitive actions.

## 4. Non-functional requirements

- Security: least privilege, secure sessions, encryption in transit, protected storage, secret management.
- Privacy: purpose limitation, consent, retention policy, data export and deletion/correction workflow subject to legal obligations.
- Reliability: backups, restore tests, health checks, graceful dependency failure.
- Performance: pagination, indexes, bounded payloads, asynchronous I/O.
- Accessibility: mobile-first, readable typography, keyboard support and clear validation.
- Localization: Bangla and English; timezone-aware display, UTC storage.
- Observability: structured logs, metrics, traces, correlation IDs.
- Maintainability: modular monolith, automated tests, migration discipline.
- Portability: provider adapters with explicit compatibility matrix.

## 5. MVP acceptance criteria

- Two pilot doctors can independently configure schedules and fees.
- Patient can register and book without staff intervention.
- Concurrent booking attempts cannot create duplicate slot/serial allocation.
- Doctor/reception can operate daily queue.
- Patient medical profile persists across visits.
- Uploaded files are private and access-controlled.
- Doctor can create and publish a prescription.
- Audit events exist for sensitive record access/changes.
- CSV/XLSX preview returns actionable row errors.
- A failed transactional import leaves no partial rows.
- Dependency health clearly reports unavailable configured services.
- Automated tests cover tenant isolation and role authorization.
- Deployment, backup and restore procedures are documented.
