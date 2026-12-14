# Commands

Use these aliases as plain prompt labels. Only tools with installed command adapters interpret slash commands directly. In other tools use the request column with the feature description.

| Command alias | Natural language request | Example |
|---|---|---|
| `/dops:explore` | Investigate an existing Delphi feature | Trace the discount edit through OnExit to the order total. |
| `/dops:baseline` | Capture current behavior before a change | AC-01 records the existing total for an order with zero discount. |
| `/dops:propose` | Describe a scoped behavior change | Add a line discount while preserving the zero discount total. |
| `/dops:impact` | Map dependencies and compatibility risks | Check every caller of CalculateTotal and a persistent TCurrencyField. |
| `/dops:apply` | Apply an approved change incrementally | Add a calculation overload and keep existing callers compiling. |
| `/dops:verify` | Check changed and preserved behavior | Compare totals for zero, ten and invalid eleven percent discounts. |
| `/dops:archive` | Consolidate a verified change | Keep AC-01 unchanged and archive the approved line discount delta. |
