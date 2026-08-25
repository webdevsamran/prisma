---
from: "8.0.0-rc.6"
to: "8.0.0-rc.7"
changes:
  - id: contract-space-restamp
    summary: |
      The emitted contract artifacts embed the toolchain version, which moves to 8.0.0-rc.7.
      Rebuild the extension's contract space (the package's `build:contract-space` script)
      once after upgrading so the emitted artifacts match the installed toolchain. There are
      no extension-authoring changes in this release: the toolchain re-released against
      `@prisma/cli-engine@0.2.3` (a CLI-side change with no extension-facing surface).
    detection:
      glob: "**/contract.json"
      contains:
        - '"version": "8.0.0-rc.6"'
---

# 8.0.0-rc.6 → 8.0.0-rc.7 — Extension upgrade instructions

## `contract-space-restamp`

For every `contract.json` matched by `detection`, run the extension package's `build:contract-space` script (or its emit command) once after upgrading. The only expected diff is the embedded `version` moving to `8.0.0-rc.7`.
