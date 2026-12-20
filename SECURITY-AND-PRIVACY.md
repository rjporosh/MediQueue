# Security and Privacy Baseline

MediQueue handles sensitive health and identity information. Security is a release requirement, not a later enhancement.

## Authentication and authorization
- Secure password hashing and account recovery.
- MFA for privileged roles where feasible.
- Short-lived access tokens and controlled refresh/session revocation.
- Role- and tenant-scoped authorization on every API operation.
- Avoid insecure direct object references; verify ownership for patient, appointment, report and prescription IDs.
- Support staff access must be limited, justified and audited.

## Data protection
- HTTPS everywhere.
- Encrypt database/storage backups and sensitive files at rest where supported.
- Secrets only in environment/secret manager.
- Do not store payment PINs, OTPs, card security codes or banking passwords.
- Keep patient files private; short-lived signed URLs or authenticated streaming.
- Define retention, export, correction and deletion processes with legal review.

## Consent and transparency
- Record consent purpose, policy version, timestamp and actor.
- Separate consent for care operations, notifications and optional AI processing where required.
- Explain who can access records and why.
- Patient-submitted information must be labelled as such.

## Audit
Audit at least:
- Login/security events
- Patient record view and change
- Report upload/download
- Prescription create/publish/amend
- Appointment/queue changes
- Payment verification/refund
- Bulk import/export
- Log export
- Privileged support access

## Operational security
- Rate limits and abuse protection.
- CSRF protection where cookie auth is used.
- CORS allowlist.
- Input validation and output encoding.
- Upload MIME/content validation, size limits and malware scanning.
- Dependency scanning and patching.
- Backups and restore drills.
- Incident response contact and breach workflow.

## Bangladesh deployment and compliance

Before production, obtain qualified legal/compliance review of applicable Bangladesh data protection, health/telemedicine, medical-professional and payment requirements. Confirm hosting/data-residency obligations and vendor contracts. This document is an engineering baseline, not legal advice.
