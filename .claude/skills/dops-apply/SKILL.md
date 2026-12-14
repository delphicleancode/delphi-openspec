---
name: dops-apply
description: "Apply an approved change incrementally with Delphi OpenSpec (/dops:apply)."
---

# Apply an approved change incrementally

Use openspec/specs for approved behavior and openspec/changes/CHANGE for proposals and evidence. Start with an empty baseline for a new application.

Run characterization tests first. Implement one delta at a time, preserving unaffected signatures and file formats. Keep the baseline unchanged until verification. Record task outcomes.

## Example

Add a calculation overload and keep existing callers compiling.
