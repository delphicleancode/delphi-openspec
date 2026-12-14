---
name: firebird-database
description: "Apply Delphi firebird conventions."
---

# Firebird Database

Firebird is the most used corporate database with Delphi. Access via **FireDAC** (driver `FB`).

### Mandatory Connection Configuration

```pascal
FConnection.DriverName := 'FB';
FConnection.Params.Values['CharacterSet'] := 'UTF8';    //ALWAYS UTF8
FConnection.Params.Values['SQLDialect'] := '3';          //NEVER Dialect 1
FConnection.Params.Values['Protocol'] := 'TCPIP';        //Or 'Local' for embedded
FConnection.Params.Values['PageSize'] := '16384';         // 16 KB recommended
FConnection.TxOptions.Isolation := xiReadCommitted;       //Standard isolation
```

### Essential Rules Firebird

- **Dialect 3 ALWAYS** — Dialect 1 is InterBase legacy and causes ambiguity with `DATE`
- **CharacterSet UTF8** — required for correct accent support
- **Parameterized queries** — never concatenate strings in SQL
- **RETURNING with Open** — `INSERT ... RETURNING id` requires `LQuery.Open`, not `ExecSQL`
- **Generators** for auto-increment with `BEFORE INSERT` triggers
- **Domains** to centralize types and validations in the schema
- **Stored Procedures:** Selectable (with `SUSPEND`) uses `SELECT FROM SP`; Executable uses `EXECUTE PROCEDURE`
- **Explicit transactions** for compound operations (StartTransaction/Commit/Rollback)
- **Treat deadlocks** via `EFDDBEngineException.Kind = ekRecordLocked`

### Firebird Anti-Patterns

- ❌ `SQLDialect := '1'` — ALWAYS use `'3'`
- ❌ `ExecSQL` with `RETURNING` — use `Open`
- ❌ Concatenate SQL — use parameters
- ❌ Ignore `CharacterSet` — set `UTF8`
- ❌ `PAGE_SIZE 4096` — use `16384` for production
- ❌ Bypass deadlocks — handle `ekRecordLocked`
- ❌ `CREATE TABLE IF NOT EXISTS` — does not exist in Firebird (check via `RDB$RELATIONS`)
