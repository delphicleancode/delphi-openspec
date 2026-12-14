---
name: dops-archive
description: "Consolidate a verified change with Delphi OpenSpec (/dops:archive)."
---

# Consolidate a verified change

Use openspec/specs for approved behavior and openspec/changes/CHANGE for proposals and evidence. Start with an empty baseline for a new application.

Require matching passing evidence for all changed and preserved IDs. Check for concurrent baseline edits. Merge the delta by ID into specs/FEATURE/spec.md and retain removal history. Move the complete change to changes/archive/YYYY-MM-DD-CHANGE without overwriting an archive.

## Example

Keep AC-01 unchanged and archive the approved line discount delta.
