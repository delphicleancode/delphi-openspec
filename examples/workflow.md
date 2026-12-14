# Delphi OpenSpec walkthrough

> /dops:explore Add an order discount with a maximum of 10%. Reject 11% before writing to FireDAC. Preserve the total for zero discount.

Use openspec/specs for approved behavior and openspec/changes/CHANGE for proposals and evidence. Start with an empty baseline for a new application.

| Input | Expected result | DUnitX case |
|---|---|---|
| 0% on 100 | 100 | Calculate_Zero_ReturnsSubtotal |
| 10% on 100 | 90 | Calculate_Maximum_ReturnsDiscountedTotal |
| 11% | Reject before saving | Save_AboveLimit_DoesNotWrite |

| Command alias | Natural language request | Example |
|---|---|---|
| `/dops:explore` | Investigate an existing Delphi feature | Trace the discount edit through OnExit to the order total. |
| `/dops:baseline` | Capture current behavior before a change | AC-01 records the existing total for an order with zero discount. |
| `/dops:propose` | Describe a scoped behavior change | Add a line discount while preserving the zero discount total. |
| `/dops:impact` | Map dependencies and compatibility risks | Check every caller of CalculateTotal and a persistent TCurrencyField. |
| `/dops:apply` | Apply an approved change incrementally | Add a calculation overload and keep existing callers compiling. |
| `/dops:verify` | Check changed and preserved behavior | Compare totals for zero, ten and invalid eleven percent discounts. |
| `/dops:archive` | Consolidate a verified change | Keep AC-01 unchanged and archive the approved line discount delta. |

## Example artifacts

[Baseline](discount/baseline.md) · [Proposal](discount/proposal.md) · [Delta](discount/delta.md)

## Run the discount example

From a RAD Studio PowerShell session, run [Test-Example.ps1](../scripts/Test-Example.ps1) from the repository root. It compiles the [DUnitX runner](../examples/discount/DiscountTests.dpr) in a temporary directory and checks three acceptance IDs against a fresh NUnit XML report. The [test fixture](../examples/discount/Discount.Tests.Orders.Service.pas) verifies the zero and maximum discounts and proves an invalid discount never reaches persistence.
