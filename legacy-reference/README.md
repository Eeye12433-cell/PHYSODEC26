# Legacy reference files — not production implementation

Copied from the exact source commit recorded in `REFERENCE_MANIFEST.md` for review and selective reuse. These files are not an approved target architecture and must not be assumed safe or production-ready.

- `src/components/`, `src/App.tsx`, and `src/index.css`: UI/workflow reference; adapt to target API, accessibility, Arabic/RTL, and authorization requirements.
- `src/types/clinical.ts`, `src/utils/`: domain/scoring/recommender reference only; not authoritative schemas or client-side production logic.
- `src/services/`, `src/lib/firebase.ts`, `server.ts`, Firestore rules/tests, and `security_spec.md`: historical integration/security reference for gap analysis; replace or redesign for the approved target stack.
- `src/assets/images/`: verify ownership/licensing and suitability before reuse.

Create target implementation separately after architecture review. Keep this folder segregated; do not import it into production builds.


## Public-release note

Credential-bearing legacy files were intentionally excluded: `src/services/clinicalAuth.ts`, `src/components/ClinicalMemoryBankView.tsx`, `src/components/ClinicalWorkspaceView.tsx`, and `src/components/DashboardView.tsx`. They include weak preset PINs/bypass checks and staff identifiers. See `REFERENCE_MANIFEST.md`; source files were not modified.