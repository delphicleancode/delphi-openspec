---
paths:
  - "**/*.pas"
  - "**/*.dpr"
  - "**/*.dfm"
  - "**/*.fmx"
---

# Delphi source review

Check published event handlers against the streamed form resource before renaming them. Keep the event signature and move business behavior into a constructor-injected service. Review component ownership, interface cycles and queued closures that can outlive a form. Guard unowned objects immediately with try/finally. Verify driver-specific SQL conventions in AGENTS.md and run the affected DUnitX fixtures.
