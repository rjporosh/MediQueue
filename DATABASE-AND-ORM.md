# Database and ORM Configuration

## Important compatibility rule

"Configurable database" does not mean every ORM supports every database identically. The application must validate the selected provider/ORM pair at startup and fail with a clear message if unsupported.

## Recommended MVP

- Provider: PostgreSQL
- ORM: EF Core
- Optional Dapper for specific SQL read/report queries
- Separate MongoDB adapter only when a real document-store use case exists

## Compatibility planning matrix

| Store | EF Core | Dapper | Native/other access | Product stance |
|---|---|---|---|---|
| PostgreSQL | Yes, via Npgsql provider | Yes, Npgsql ADO.NET | Npgsql | First-class target |
| SQL Server | Yes, Microsoft provider | Yes, SqlClient | SqlClient | Planned relational adapter |
| MySQL/MariaDB | Yes, provider-specific (e.g. Pomelo/Oracle provider; validate versions) | Yes, MySqlConnector | MySqlConnector | Planned adapter |
| Oracle | Yes, Oracle provider/version compatibility must be verified | Yes, ODP.NET | ODP.NET | Planned adapter |
| SQLite | Yes | Yes | Microsoft.Data.Sqlite | Dev/test and lightweight deployment |
| EF InMemory | EF test provider only | No relational SQL | In-memory fake | Unit tests only; not production parity |
| Microsoft Access | No mainstream first-party EF Core provider; third-party support is limited/version-sensitive | Possible through OleDb/ODBC with constraints | OleDb (typically Windows) | Legacy import/bridge only |
| MongoDB | Not EF Core relational provider | Not SQL/Dapper | Official MongoDB .NET driver, LINQ/builders | Separate document adapter |

The exact package versions and provider support must be verified against the selected .NET/EF Core version before implementation. Do not silently substitute providers.

## Configuration contract

Example `appsettings.json` (non-secret defaults only):

```json
{
  "Persistence": {
    "Provider": "PostgreSql",
    "Orm": "EFCore",
    "ConnectionStringName": "PrimaryDatabase",
    "CommandTimeoutSeconds": 30,
    "EnableSensitiveDataLogging": false
  },
  "Mongo": {
    "Enabled": false,
    "ConnectionStringName": "MongoDatabase",
    "DatabaseName": "mediqueue"
  }
}
```

Environment overrides:

```bash
Persistence__Provider=PostgreSql
Persistence__Orm=EFCore
ConnectionStrings__PrimaryDatabase="Host=localhost;Database=mediqueue;Username=..."
Mongo__Enabled=false
```

Never commit real connection strings or credentials.

## Startup validation

Implement a provider registry/factory:
- Parse provider and ORM enums.
- Verify pair is supported.
- Verify required connection string exists.
- Register provider-specific DbContext/repositories.
- Run a lightweight connectivity check in readiness health check, not necessarily during local design-time migration commands.
- Return actionable configuration error, e.g. `PERSISTENCE_UNSUPPORTED_COMBINATION`.
- Do not fall back to an unexpected database.

## EF Core vs Dapper

- EF Core: LINQ, change tracking, relationships, migrations, unit-of-work.
- Dapper: explicit SQL, fast lightweight mapping, no EF change tracking and no universal LINQ query provider.
- Use EF Core for the initial write model.
- Use Dapper only for measured hot paths or complex reports; keep SQL provider-specific where needed.
- Do not run EF Core and Dapper against separate schemas without a documented consistency strategy.

## MongoDB

MongoDB uses its own driver and document modeling. Create a separate adapter such as `IPatientDocumentStore` only for data that genuinely benefits from document storage. Core transactional records (appointments, payment state, prescription publication) should remain in a transactional relational store initially.

MongoDB multi-document transactions require a replica set or sharded cluster. Standalone MongoDB does not provide the same multi-document transaction guarantee. Do not promise all-or-nothing bulk import on standalone MongoDB.

## Access

Microsoft Access is not an appropriate primary multi-tenant web SaaS database. It has file locking, concurrency, deployment and platform constraints. If needed, implement a Windows-hosted import/bridge using OleDb/ODBC, map data into the primary database, and keep it out of the production request path.

## Migration and test policy

- Keep migrations per supported relational provider where schema differences require them.
- A provider is production-supported only after CI integration tests, migration tests, transaction tests, backup/restore documentation and performance checks.
- Use Testcontainers or dedicated CI services for PostgreSQL/SQL Server/MySQL as needed.
- Never rely solely on EF InMemory tests for relational constraints or transaction behavior.
