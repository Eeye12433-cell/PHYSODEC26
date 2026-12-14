# Legacy reference manifest

- Source repository: D:\Physo\Physiological
- Source ref: 
3404a0f2f815496ff3c9898657ac9359451b8a5a
- New branch base ref: origin/main
- Resolved base commit: 
3404a0f2f815496ff3c9898657ac9359451b8a5a
- Copy method: `git archive` from pinned Git commit; working-tree contents were not used.
- Use status: reference only; review and classify before reuse.

## Included paths

- `src/App.tsx`
- `src/index.css`
- `src/types/clinical.ts`
- `src/utils/psychometrics.ts`
- `src/utils/aiRecommender.ts`
- `src/utils/speechMatcher.ts`
- `src/components/Navbar.tsx`
- `src/components/LandingPage.tsx`
- `src/components/DemographicsStep.tsx`
- `src/components/QuestionnaireStep.tsx`
- `src/components/OverallScaleProgressBar.tsx`
- `src/components/InfoModals.tsx`
- `src/components/RadarChart.tsx`
- `src/components/PatientVisitEvolution.tsx`
- `src/components/VoiceComplaintIntake.tsx`
- `src/components/VoiceInputAssistant.tsx`
- `src/components/CbtModule.tsx`
- `src/components/TreatmentPathwaysSection.tsx`
- `src/components/ClinicalCloudDatabaseView.tsx`
- `src/components/ManagementViews.tsx`
- `src/services/clinicalDatabase.ts`
- `src/services/driveClinicalService.ts`
- `src/lib/firebase.ts`
- `server.ts`
- `firestore.rules`
- `firestore.rules.test.ts`
- `security_spec.md`
- `src/assets/images/clinic_logo_emblem_1794080276936.jpg`
- `src/assets/images/hero_banner_psychocontext_1794110718618.jpg`


## Deliberate public-release exclusions

- `src/services/clinicalAuth.ts`, `src/components/ClinicalMemoryBankView.tsx`, `src/components/ClinicalWorkspaceView.tsx`, and `src/components/DashboardView.tsx` were not copied. They contain preset weak PINs, bypass-style credential checks, or staff identifiers. Do not deploy or publish those files as-is. The original files remain untouched in the source repository.