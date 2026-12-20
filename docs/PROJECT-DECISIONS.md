# Project Decisions and Open Questions

## Decisions already recommended

| Topic | Initial decision |
|---|---|
| Product | MediQueue |
| Architecture | Modular monolith |
| Backend | ASP.NET Core Web API, .NET 11 LTS |
| Frontend | Next.js + TypeScript |
| First database | PostgreSQL |
| Default ORM | EF Core |
| Optional SQL access | Dapper |
| MongoDB | Separate native adapter |
| Mobile | PWA first, Flutter later |
| Live queue | SignalR |
| Logging | Structured logging + audit trail |
| Bulk import | Preview + row errors + atomic default |
| AI | Human-reviewed assistive capabilities |

## Must confirm with pilot doctors

- Slot booking, serial booking or both?
- Doctor-specific appointment duration and buffer.
- Chamber schedules, holidays and leave.
- Walk-in patient handling.
- Receptionist permissions.
- Required patient intake questions.
- Prescription layout and required fields.
- Whether patients can edit medical history or only submit correction requests.
- Follow-up workflow and reminder timing.
- Emergency/urgent online consultation scope and doctor availability.
- Fee, cancellation and refund rules.

## Vendor decisions

- Hosting provider and data location.
- SMS provider and sender ID.
- bKash/Nagad merchant/gateway integration route.
- Bank transfer reconciliation workflow.
- Object storage provider.
- AI provider and data processing terms.
- Email provider.

## Release gate

Do not enable production patient data until access control, tenant isolation, secure file storage, backups, restore test, audit, privacy/consent review and operational monitoring are verified.
