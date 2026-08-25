---
from: "8.0.0-rc.6"
to: "8.0.0-rc.7"
changes:
  - id: contract-artifacts-restamp
    summary: |
      The emitted `contract.json` / `contract.d.ts` embed the toolchain version, which moves
      to 8.0.0-rc.7. Run `contract emit` once after upgrading so the emitted artifacts match
      the installed toolchain. This release carries no other user-facing change: the
      toolchain re-released against `@prisma/cli-engine@0.2.3` (a CLI-side change with no
      ORM-facing surface).
    detection:
      glob: "**/contract.json"
      contains:
        - '"version": "8.0.0-rc.6"'
---

# 8.0.0-rc.6 → 8.0.0-rc.7 — User upgrade instructions

## `contract-artifacts-restamp`

For every `contract.json` matched by `detection`, run the project's emit command (`prisma contract emit`, or the project's `contract:emit` script) once after upgrading. The only expected diff is the embedded `version` moving to `8.0.0-rc.7`.
