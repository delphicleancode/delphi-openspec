# 🚀 Delphi OpenSpec

<div align="center">

**Specification-driven change management for existing Delphi applications.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Delphi](https://img.shields.io/badge/Delphi-Object%20Pascal-red?logo=delphi)](https://www.embarcadero.com/products/delphi)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-Ready-blue?logo=github)](https://github.com/features/copilot)
[![Cursor](https://img.shields.io/badge/Cursor-Rules-purple)](https://cursor.sh)
[![Claude](https://img.shields.io/badge/Claude-Code-brown?logo=anthropic)](https://claude.ai)
[![Gemini](https://img.shields.io/badge/Gemini-Skills-orange?logo=google)](https://gemini.google.com)
[![Kiro](https://img.shields.io/badge/Kiro-Steering-teal)](https://kiro.dev)

</div>

## Sponsorship

**[Inovefast](https://www.inovefast.com.br/) — Delphi/Lazarus components**

Integrations with payment platforms and services (Asaas, MercadoPago, Cielo, PagSeguro, D4sign, Webstore, MelhorEnvio, Groq)

**[i9DBTools](https://www.inovefast.com.br/i9dbTools/)**

Manage MySQL, PostgreSQL, Firebird and SQLite in one place, with AI to generate and explain SQL in natural language, optimize queries and create Brazilian fake data in seconds.

## 📋 Index

- [What is this project?](#-what-is-this-project)
- [Why use it?](#-why-use-it)
- [Supported AI Tools](#-supported-ai-tools)
- [Key Guidelines](#-key-guidelines-taught-to-ai)
- [Supported Frameworks](#libraries)
- [Kit Structure](#-kit-structure)
- [Quick Start](#-quick-start)
- [Examples](#-examples-of-good-practices)
- [Workflow and commands](#workflow-and-commands)
- [Run the discount example](#run-the-discount-example)
- [Contributions](#-contributions)

## 💡 What is this project?

Document the behavior of an existing Delphi application, propose a change and check its effect on callers, inherited forms and stored data. Keep approved behavior separate from work in progress.

## 🤔 Why use it?

When an ERP starts accepting discounts, existing orders must still total correctly. The [worked change](examples/workflow.md) separates new acceptance criteria from the behavior that must survive.

## 🤖 Supported AI Tools

| Tool | Copy alongside AGENTS.md | Invocation |
|---|---|---|
| Codex | `.agents/skills/` | Use `$dops-explore` with the feature request |
| Claude Code | `.claude/` | Use `/dops:explore` or request the named skill |
| GitHub Copilot | `.github/copilot-instructions.md` | Ask chat to follow the named step |
| Cursor | `.cursor/rules/` | Attach the framework rule to chat |
| Gemini / Antigravity | `.gemini/skills/` | Ask for the named skill |
| Kiro | `.kiro/steering/` | Reference the steering document |
| Other assistants | `AGENTS.md` | Provide the workflow as context |

## 🌟 Key Guidelines Taught to AI

Keep form events thin, inject interfaces and protect unowned allocations immediately. Verify behavior with isolated DUnitX tests. Read the [full conventions](AGENTS.md).

<a id="libraries"></a>
## 🛠️ Supported Frameworks and Libraries

VCL, FMX, FireDAC, Firebird, PostgreSQL, MySQL, Horse, DMVCFramework, Dext, DevExpress, ACBr, IntraWeb and DUnitX.

## 📂 Kit Structure

- `AGENTS.md` contains Delphi standards and workflow instructions.
- `skills/` contains individual development procedures.
- `openspec/templates/` contains reusable feature documents.
- `examples/` contains Object Pascal examples and a walkthrough.
- `scripts/` contains local validation tools.

## ⚡ Quick Start

Download or clone delphi-openspec. Copy `AGENTS.md`, `openspec/templates/` and the relevant directories from [supported tools](docs/supported-ai-tools.md) to the project root. Merge existing instructions manually. Keep the source checkout available for examples. No package manager or sibling checkout is required.

Alternatively run from the extracted kit in PowerShell.

```powershell
.\Install.ps1 -Target "C:\Projects\MyERP" -Agent All -WhatIf
.\Install.ps1 -Target "C:\Projects\MyERP" -Agent Codex
```

Choose Codex, Claude, Copilot, Cursor, Gemini, Antigravity, Kiro or All. The installer adds a marked instruction block to existing UTF-8 instruction files and preserves conflicting files. Review warnings and merge custom changes by hand. Reinstalling leaves existing blocks intact. For upgrades, compare the installed block with the current source before replacing it manually. Keep feature work separate from templates.

## 💡 Examples of Good Practices

> /dops:explore Add an order discount with a maximum of 10%. Reject 11% before writing to FireDAC. Preserve the total for zero discount.

[Test the boundary with a fake](examples/workflow.md) and review the [service example](examples/service-pattern.pas).

## 🚫 AI Ignore / Context Checklist

Exclude credentials, IDE caches and compiled output. See the [context policy](docs/ai-ignore-strategy.md).

## 🤝 Contributions

Use English for code, comments, documentation and commits. Include a reproduction and test evidence. Run `.\scripts\Test-Kit.ps1` in a clean checkout. Original content uses the [MIT license](LICENSE).

## Workflow and commands

Use openspec/specs for approved behavior and openspec/changes/CHANGE for proposals and evidence. Start with an empty baseline for a new application.

| Command alias | Natural language request | Example |
|---|---|---|
| `/dops:explore` | Investigate an existing Delphi feature | Trace the discount edit through OnExit to the order total. |
| `/dops:baseline` | Capture current behavior before a change | AC-01 records the existing total for an order with zero discount. |
| `/dops:propose` | Describe a scoped behavior change | Add a line discount while preserving the zero discount total. |
| `/dops:impact` | Map dependencies and compatibility risks | Check every caller of CalculateTotal and a persistent TCurrencyField. |
| `/dops:apply` | Apply an approved change incrementally | Add a calculation overload and keep existing callers compiling. |
| `/dops:verify` | Check changed and preserved behavior | Compare totals for zero, ten and invalid eleven percent discounts. |
| `/dops:archive` | Consolidate a verified change | Keep AC-01 unchanged and archive the approved line discount delta. |


[Worked example](examples/workflow.md) · [Methodology reference](https://github.com/Fission-AI/OpenSpec) · [Changelog](CHANGELOG.md)

[AI Ignore Strategy](docs/ai-ignore-strategy.md) · [Architecture](docs/architecture.md) · [Commands](docs/commands.md) · [Delphi Conventions](docs/delphi-conventions.md) · [FAQ](docs/faq.md) · [Getting Started](docs/getting-started.md) · [Installation](docs/installation.md) · [Supported AI Tools](docs/supported-ai-tools.md) · [Testing](docs/testing.md) · [Troubleshooting](docs/troubleshooting.md) · [Workflows](docs/workflows.md)

## Run the discount example

From a RAD Studio PowerShell session, run [Test-Example.ps1](scripts/Test-Example.ps1) from the repository root. It compiles the [DUnitX runner](examples/discount/DiscountTests.dpr) in a temporary directory and checks three acceptance IDs against a fresh NUnit XML report. The [test fixture](examples/discount/Discount.Tests.Orders.Service.pas) verifies the zero and maximum discounts and proves an invalid discount never reaches persistence.
