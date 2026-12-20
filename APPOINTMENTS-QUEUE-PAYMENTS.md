# Appointments, Live Queue and Online Consultation

## Appointment modes

Each chamber/session can select:
- TimeSlot: fixed start times and duration.
- Serial: ordered tokens within a session.
- Hybrid: booking window plus serial assignment.

Do not assume one mode suits every doctor.

## Live queue

Queue item fields:
- TenantId, ClinicId, DoctorId, ChamberId, SessionId
- AppointmentId, PatientId (private)
- PublicToken (non-identifying)
- SerialNumber
- Status: Waiting, Called, InConsultation, Completed, Skipped, Cancelled, NoShow
- CreatedAtUtc, CalledAtUtc, CompletedAtUtc

Public view shows token/serial and status only. Patient sees their own position. Do not display other patients' names, phone numbers or medical information.

Queue operations require doctor/reception authorization. Use concurrency-safe updates and audit each call/skip/complete action.

SignalR:
- Authorized doctor/reception group for session controls.
- Patient group or authenticated subscription for own status.
- Reconnect and polling fallback.
- Avoid exposing a broad unprotected session feed.

## Emergency/urgent online consultation

This is a paid priority consultation workflow, not an emergency medical service.

- Doctor explicitly toggles online availability and capacity.
- Patient sees availability and fee.
- Clear warning: severe/life-threatening symptoms require local emergency care immediately; do not wait for online queue.
- Patient requests urgent consultation.
- Payment is verified.
- Doctor accepts or declines based on availability and clinical suitability.
- Queue token and estimated position appear after confirmation.
- If doctor declines/unavailable, trigger refund/reversal workflow according to provider capability.
- Keep a record of consent, consultation start/end and clinician notes.
- Follow applicable telemedicine rules and professional guidance before enabling this feature.

## Payment states

Created -> Pending -> Verified -> Captured/Completed  
Alternative states: Failed, Expired, Cancelled, RefundPending, Refunded, ReconciliationRequired.

Payment methods:
- bKash gateway/merchant integration
- Nagad gateway/merchant integration
- Bank transfer with staff reconciliation
- Future providers through payment adapter

Security:
- Verify callback signature/token using provider's official process.
- Verify amount, currency, merchant, invoice/reference and transaction status server-side.
- Idempotently process repeated callbacks.
- Never trust client redirect alone.
- Never treat uploaded payment screenshot as verified.
- Never store wallet PIN, OTP or bank login credentials.

## Fee and refund policy

Store fee snapshot on booking so later doctor fee changes do not rewrite historical transactions. Define cancellation, no-show and refund policy per clinic and show it before payment.
