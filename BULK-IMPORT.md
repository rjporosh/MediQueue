# CSV/XLSX Bulk Import

## User experience

1. Download a versioned CSV/XLSX template.
2. Upload file and choose import type.
3. Parse and validate without writing business records.
4. Show preview: total rows, valid rows, invalid rows, duplicate candidates.
5. Show grid with row number, column, error code and message.
6. User fixes file or explicitly confirms import.
7. Commit using all-or-nothing mode by default.
8. Return import batch ID and downloadable result report.

## Result contract example

```json
{
  "batchId": "imp_123",
  "mode": "Atomic",
  "status": "ValidationFailed",
  "totalRows": 3,
  "validRows": 2,
  "invalidRows": 1,
  "committedRows": 0,
  "errors": [
    {
      "rowNumber": 4,
      "column": "Phone",
      "code": "PHONE_INVALID",
      "message": "Enter a valid phone number."
    }
  ]
}
```

If validation fails in atomic mode, do not commit any rows. `committedRows` must be zero.

## Atomicity design

For relational stores:
- Parse into a bounded staging model.
- Validate all rows and cross-row constraints.
- Start transaction.
- Insert/update all valid rows.
- Commit only if all database constraints pass.
- Roll back on any failure.
- Return row-level database conflict details where safely attributable.

For large files, use a staging table and import batch state. Keep staging isolated from live business tables until validation passes.

For MongoDB:
- Multi-document transaction requires replica set/sharded deployment.
- On standalone MongoDB, do not claim atomic multi-document rollback.
- Either reject atomic mode, require a transactional deployment, or use a staged batch/visibility strategy with a documented recovery process.

For Access:
- Treat as a legacy source/import format, not a live SaaS transaction store.

## Error grid columns

- Row
- Column/Field
- Error code
- Human-readable message
- Severity
- Suggested correction (where deterministic)

## Common validations

- Required field missing
- Invalid date/time/phone/email
- Unknown doctor/chamber reference
- Duplicate patient or external reference
- Invalid enum/status
- Invalid file type/size
- Tenant ownership mismatch
- Conflicting appointment slot/serial
- Unsupported encoding or malformed spreadsheet

## Safety and limits

- File size and row count limits.
- Malware scan for attachments.
- Do not execute spreadsheet formulas/macros.
- Treat cell contents as untrusted data.
- Prevent formula injection on CSV exports by escaping cells beginning with `=`, `+`, `-`, `@` where appropriate.
- Do not include clinical details in generic error messages.
- Audit upload, preview, commit and rollback.
- Idempotency key prevents accidental duplicate submission.
