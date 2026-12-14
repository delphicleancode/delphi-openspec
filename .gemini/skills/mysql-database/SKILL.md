---
name: mysql-database
description: "Apply Delphi mysql conventions."
---

# MySQL / MariaDB Database

MySQL is the most popular open-source database in the world. MariaDB is a compatible fork. Access via **FireDAC** (driver `MySQL`).

### Connection Configuration

```pascal
FConnection.DriverName := 'MySQL';
FConnection.Params.Values['Server'] := 'localhost';
FConnection.Params.Values['Port'] := '3306';
FConnection.Params.Database := 'sampledb';
FConnection.Params.UserName := 'root';
FConnection.Params.Password := 'password';
FConnection.Params.Values['CharacterSet'] := 'utf8mb4';  //NEVER 'utf8' (only 3 bytes!)
FConnection.TxOptions.Isolation := xiReadCommitted;
```

### Essential Rules MySQL

- **`utf8mb4` ALWAYS** — `utf8` in MySQL only has 3 bytes (does not support emoji). Use `utf8mb4`
- **AUTO_INCREMENT + LAST_INSERT_ID()** — MySQL does NOT support `RETURNING`. Get ID via `LAST_INSERT_ID()`
- **native UPSERT** — `INSERT ... ON DUPLICATE KEY UPDATE`
- **Native JSON** — `JSON` type with `->>`/`JSON_EXTRACT` operators (MySQL 5.7+)
- **InnoDB ALWAYS** — never MyISAM in new projects (needs FK and transactions)
- **Stored Procedures** — `CALL sp_name(...)` for procedures, `SELECT fn_name(...)` for functions
- **Explicit transactions** — `StartTransaction/Commit/Rollback`, supports `SAVEPOINT`
- **COLLATE** — `utf8mb4_unicode_ci` for correct case-insensitive comparison
- **Metadata via `information_schema`** — use `DATABASE()` for current schema

### MySQL Anti-Patterns

- ❌ `utf8` as charset — use `utf8mb4`
- ❌ Try `RETURNING` — does not exist, use `LAST_INSERT_ID()`
- ❌ `MyISAM` in new tables — use `InnoDB`
- ❌ Concatenate SQL — use parameters
- ❌ `SELECT *` without `LIMIT` — page results
- ❌ N+1 queries — use JOIN or subquery
- ❌ Ignore indexes on WHERE/JOIN columns
