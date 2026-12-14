# PHYSODEC26 — PsychoContext V8 rebuild inputs

This repository is a clean, curated input set for reviewing and rebuilding PsychoContext V8. It contains current architecture documents, the complete supplied architecture-input package, and selected files archived from the legacy application at commit `3404a0f2f815496ff3c9898657ac9359451b8a5a`.

## Layout

- Root `00`–`19` documents, the merged baseline, and `docs/execution/`: current architecture and execution-plan inputs from the upstream repository at `origin/main` commit `2f0abc8cfcc25bccdb2ed7f698ab8df98a3c437b`.
- `docs/architecture-inputs/`: Baseline 2.2.1, proposals, and audit/comparison reports staged for architecture review.
- `legacy-reference/`: selected historical implementation files only; reference material, not approved production code. Review security, licensing, clinical governance, and compatibility before reuse.

The old application history and unrelated runtime/configuration files were not imported. Credential-bearing legacy files were excluded from the public reference package: `src/services/clinicalAuth.ts`, `src/components/ClinicalMemoryBankView.tsx`, `src/components/ClinicalWorkspaceView.tsx`, and `src/components/DashboardView.tsx`. They contain weak preset PINs, bypass-style checks, or staff identifiers; source files were not modified. Image rights must be verified before reuse.

No production implementation is asserted by this repository. Treat the architecture documents as review inputs and resolve conflicts in the decision register before coding.