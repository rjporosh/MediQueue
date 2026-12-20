# AI Features and Clinical Safety

## Principle

AI is an assistant for administrative organization and clinician-reviewed drafting. It is not a doctor and must not independently diagnose, prescribe, triage emergencies or change treatment.

## Suggested rollout

### AI-1: Report extraction
- OCR/extract text from PDF or image.
- Detect candidate test name, value, unit, reference range and report date.
- Preserve source file/page/snippet reference.
- Mark extracted values as unverified.
- Doctor reviews and confirms before adding to structured record.
- Handle poor scans and uncertainty without inventing values.

### AI-2: Patient history summary
- Summarize existing verified records.
- Include source dates and provenance.
- Separate patient-reported facts from clinician-confirmed facts.
- Highlight missing/uncertain data.
- Never label a condition as diagnosed unless it exists in a verified clinician record.

### AI-3: Voice-to-note
- Transcribe clinician dictation.
- Format into draft sections.
- Keep original transcript available to clinician.
- Require clinician edit and confirmation before saving as official note.

### AI-4: Patient administrative assistant
- Answer app usage, booking, appointment time, clinic address and follow-up logistics.
- Retrieve only records the authenticated patient is allowed to see.
- Escalate medical questions to clinician; do not provide diagnosis or medication advice.

### AI-5: Follow-up agent
- Send clinician-configured reminders.
- Collect administrative response such as confirm/reschedule.
- Do not interpret symptoms or independently decide urgency.

## AI architecture

Use an `IAiProvider`/capability interface and provider-specific adapters. Keep model/vendor keys server-side. Do not send patient data to a vendor until privacy, processing location, retention, contractual and consent requirements have been reviewed.

## Output contract

AI output should include:
- `draft` content
- source record/file references
- model/provider metadata
- created timestamp
- confidence/uncertainty where supported
- review status: PendingReview, Approved, Rejected
- reviewer and review timestamp

AI output must never automatically become a signed prescription or definitive clinical record.

## Evaluation

- Test extraction against de-identified sample reports.
- Measure field-level precision/recall and abstention behavior.
- Test hallucination resistance and missing-data handling.
- Test Bangla and English.
- Test prompt injection embedded in uploaded documents; treat file text as untrusted data.
- Log model version and review outcome without logging unnecessary health content.
