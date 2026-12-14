---
name: postgresql-database
description: "Apply Delphi postgresql conventions."
---

# PostgreSQL Database

PostgreSQL is the most advanced open-source database, ideal for modern projects. Access via **FireDAC** (driver `PG`).

### Connection Configuration

```pascal
FConnection.DriverName := 'PG';
FConnection.Params.Values['Server'] := 'localhost';
FConnection.Params.Values['Port'] := '5432';
FConnection.Params.Database := 'sampledb';
FConnection.Params.UserName := 'postgres';
FConnection.Params.Password := 'password';
FConnection.Params.Values['CharacterSet'] := 'UTF8';
FConnection.TxOptions.Isolation := xiReadCommitted;
```

### Essential Rules PostgreSQL

- **IDENTITY instead of SERIAL** — use `GENERATED ALWAYS AS IDENTITY` for new projects (PG 10+)
- **RETURNING with Open** — `INSERT ... RETURNING id` requires `LQuery.Open`, not `ExecSQL`
- **native UPSERT** — `INSERT ... ON CONFLICT (col) DO UPDATE SET ...`
- **JSONB** — for semi-structured data, indexable with GIN
- **ENUM types** — `CREATE TYPE status AS ENUM ('active', 'inactive')` mapped to Pascal enum
- **PL/pgSQL** — Functions (`RETURNS TABLE` = Selectable), Procedures (`CALL`, PG 11+)
- **Explicit transactions** — `StartTransaction/Commit/Rollback`, supports `SAVEPOINT`
- **Full-Text Search** — `tsvector` + `tsquery` with GIN index
- **Metadata via `information_schema`** — do not use `RDB$` (this is Firebird)

### PostgreSQL Anti-Patterns

- ❌ Concatenate SQL — use parameterized parameters
- ❌ `ExecSQL` with `RETURNING` — use `Open`
- ❌ `SERIAL` in new projects — use `IDENTITY`
- ❌ `SELECT *` in large tables — select required columns
- ❌ N+1 queries — use JOIN or subquery
- ❌ Save JSON as TEXT — use `JSONB`
- ❌ Ignore indexes on WHERE/JOIN columns
