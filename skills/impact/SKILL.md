---
name: impact
description: "Map dependencies and compatibility risks using Delphi OpenSpec."
---

# Map dependencies and compatibility risks

Use openspec/specs for approved behavior and openspec/changes/CHANGE for proposals and evidence. Start with an empty baseline for a new application.

Compare the delta with the baseline. Trace callers, published properties, inherited DFM names, DataModule field bindings and SQL migrations. Document rollback in design.md and order tests in tasks.md.

## Example

Check every caller of CalculateTotal and a persistent TCurrencyField.
