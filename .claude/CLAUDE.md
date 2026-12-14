# Delphi OpenSpec

This is the **Delphi OpenSpec**, the development guide for Delphi (Object Pascal) development in this repository.

## Project Stack
- **Language:** Object Pascal (Delphi)
- **Native IDE:** RAD Studio / Delphi
- **Main Frameworks:** VCL, FMX, FireDAC
- **Tests:** DUnitX
- **Build / Tooling:** MSBuild, dcc32/dcc64, Boss (Package Manager)

## Crucial Directives (Memory Management)
- **Watched Blocks (Required):** Each temporary object you instantiate with `.Create` (if it is `TObject` and does not have `Owner`) **MUST** have a `try..finally` on the IMMEDIATELY subsequent line.
  ```pascal
  Obj := TMyClass.Create;
  try
    Obj.DoSomething;
  finally
    Obj.Free; //or FreeAndNil(Obj)
  end;
  ```
- **DO NOT use** `with`.
- **DO NOT create** God Classes. Use SOLID Principles.
- Isolate visual components (FMX/VCL) from strict business rules. Do not access DBGrid or form edits in pure logical units.
- For dependency injection, pass abstractions in the constructor.

## File Organization & Naming (PascalCase)
- Classes: Start with `T` (ex: `TCustomer`).
- Interfaces: Start with `I` (ex: `ICustomer`).
- Exceptions: Start with `E` (ex: `EValidationError`).
- Private attributes or fields: Start with `F` (ex: `FName`).
- Local variables: Start with `L` (ex: `LCustomer`).
- Parameters: Start with `A` (ex: `ACustomer`).
- Unit nomenclature: `Project.Layer.Domain.Feature.pas`

*(See the `AGENTS.md` global file for guidelines specific to frameworks such as FireDAC, Rest, Horse and Database).*

## Optional Delphi workflow

Delphi OpenSpec — Specification-driven change management for existing Delphi applications.

Use openspec/specs for approved behavior and openspec/changes/CHANGE for proposals and evidence. Start with an empty baseline for a new application.

Use these aliases as prompt labels when requested. Follow the corresponding instructions below. Write project artifacts in English.

### /dops:explore

Follow a user action from DFM events through inherited forms, uses and DataModules to SQL. Separate observations from hypotheses. For new code record the empty starting state.

**Example** — Trace the discount edit through OnExit to the order total.

### /dops:baseline

Create specs/FEATURE/spec.md from observed contracts and characterization tests. Assign stable AC IDs. Record unknowns and preserve existing approved specifications.

**Example** — AC-01 records the existing total for an order with zero discount.

### /dops:propose

Write proposal.md and delta.md under changes/CHANGE. Separate ADDED, MODIFIED, REMOVED and preserved requirements. Include old and new results and a test for each change.

**Example** — Add a line discount while preserving the zero discount total.

### /dops:impact

Compare the delta with the baseline. Trace callers, published properties, inherited DFM names, DataModule field bindings and SQL migrations. Document rollback in design.md and order tests in tasks.md.

**Example** — Check every caller of CalculateTotal and a persistent TCurrencyField.

### /dops:apply

Run characterization tests first. Implement one delta at a time, preserving unaffected signatures and file formats. Keep the baseline unchanged until verification. Record task outcomes.

**Example** — Add a calculation overload and keep existing callers compiling.

### /dops:verify

Rebuild applications and tests. Check the delta and baseline against fresh results. Exercise inherited forms separately. Record evidence per ID and block archival on failed or pending checks.

**Example** — Compare totals for zero, ten and invalid eleven percent discounts.

### /dops:archive

Require matching passing evidence for all changed and preserved IDs. Check for concurrent baseline edits. Merge the delta by ID into specs/FEATURE/spec.md and retain removal history. Move the complete change to changes/archive/YYYY-MM-DD-CHANGE without overwriting an archive.

**Example** — Keep AC-01 unchanged and archive the approved line discount delta.
