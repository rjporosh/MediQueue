# Start Here — AI Coding Agent

1. Read `CLAUDE.md`.
2. Read `AI-BRAIN.md`.
3. Read `REQUIREMENTS.md`, `ROADMAP.md`, `ARCHITECTURE.md`.
4. Read the relevant detailed documents before implementing a feature.
5. Inspect the repository and report what exists.
6. Do not build all features in one giant pass.

## First task prompt

"Read the MediQueue project handover documents. Inspect the current workspace. Do not implement the entire product at once. Propose a 5-day foundation sprint with a file-level plan, architecture decisions, database schema outline for tenancy/identity/doctor/chamber/schedule/patient/appointment, security risks, and test plan. Then wait for approval before making broad changes."

## Suggested follow-up prompts

- "Implement only the solution skeleton, configuration validation, PostgreSQL EF Core integration, health checks and CI build."
- "Implement tenant-aware identity and clinic membership with authorization tests."
- "Implement doctor/chamber schedules and concurrency-safe appointment booking."
- "Implement live serial queue with SignalR and privacy-safe public queue."
- "Implement patient profile, medical history, vitals, private report storage and audit events."
- "Implement CSV/XLSX preview, row-level errors and transactional all-or-nothing import."
- "Implement structured logging and secure log export according to the docs."
