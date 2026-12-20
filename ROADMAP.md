# MediQueue — Delivery Roadmap

Estimates assume one experienced developer using AI coding assistance, focused scope and timely feedback from the two pilot doctors. These are planning ranges, not guarantees.

## Milestone 0 — Product discovery (1–2 days)
- Confirm appointment mode per chamber: slot, serial or hybrid.
- Collect doctor workflow, fee, schedules and sample blank prescription format.
- Confirm patient intake fields and consent wording with clinicians.
- Select hosting, SMS and payment vendors after compliance review.
**Exit:** signed-off MVP scope and clickable workflow.

## Milestone 1 — Foundation (3–5 working days)
- Backend and frontend skeleton.
- Configuration validation and environment templates.
- PostgreSQL + EF Core migrations.
- Identity, roles, tenant/clinic boundary.
- CI build, formatting and basic tests.
**Exit:** secure login and tenant-scoped API.

## Milestone 2 — Doctor/chamber and appointments (4–6 days)
- Doctor profiles, chambers, schedules and fees.
- Slot/serial booking.
- Concurrency-safe allocation.
- Patient appointment history.
**Exit:** patient can book; doctor can manage bookings.

## Milestone 3 — Queue and notifications (3–5 days)
- Check-in and queue states.
- SignalR live queue.
- Patient-safe queue display.
- In-app notification; SMS adapter can follow.
**Exit:** pilot chamber can run a session.

## Milestone 4 — Patient records (5–7 days)
- Patient medical profile.
- Allergies, medications, history and vitals.
- Private file upload and report metadata.
- Encounter notes and clinician-authored prescription.
- Audit trail.
**Exit:** doctor can review a patient's longitudinal record and publish a prescription.

## Milestone 5 — Import, logs and operational readiness (5–7 days)
- CSV/XLSX templates, preview, validation and import.
- Structured application/error/audit logs.
- Health checks and dependency status.
- Secure log export.
- Backup/restore and deployment runbook.
**Exit:** pilot-ready MVP with recovery and diagnostics tested.

## Milestone 6 — Pilot and stabilization (1–2 weeks calendar)
- Onboard two doctors and a small number of consenting patients.
- Observe real workflows.
- Fix usability and operational issues.
- Measure booking completion, missed appointments, queue accuracy and doctor time saved.
**Exit:** pilot sign-off and prioritized product backlog.

## Milestone 7 — Commercial beta (2–4 weeks after pilot)
- Subscription/tenant administration.
- Payment gateway integration and reconciliation.
- Doctor onboarding flow.
- AI report extraction and patient-history summary with clinician review.
- Bangla/English polish and support workflow.
**Exit:** first external paying customer, subject to legal/vendor readiness.

## Milestone 8 — Expansion
- Flutter patient app if PWA usage justifies it.
- Online consultation with consent, availability, payment and queue.
- Voice-to-note workflow.
- Additional database adapters only when a customer use case justifies support.
- Scale-out, Redis/RabbitMQ and service extraction only after measured bottlenecks.

## Fastest credible release

- 7–12 working days: narrow appointment + doctor dashboard pilot, not full clinical record product.
- 4–6 weeks: core MVP with patient records, prescription, queue, security and testing.
- 6–9 weeks: AI-assisted beta if secure data handling and human review are in place.
- 10–14 weeks: more polished commercial SaaS, depending on payment, SMS, compliance and pilot feedback.

## Definition of done for every milestone

- Acceptance criteria met.
- Automated tests pass.
- No known critical/high security issue left unexplained.
- Configuration and migration docs updated.
- Release notes updated.
- Manual test checklist recorded.
- Limitations and rollback path documented.
