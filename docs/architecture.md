# Delphi OpenSpec architecture

Use openspec/specs for approved behavior and openspec/changes/CHANGE for proposals and evidence. Start with an empty baseline for a new application.

Use Presentation → Application → Domain ← Infrastructure. Declare repository contracts in Domain. Inject implementations at the composition root. Keep FireDAC and form dependencies outside Domain. Model UI lifetime separately from worker lifetime.

[Workflow decisions](workflows.md)
