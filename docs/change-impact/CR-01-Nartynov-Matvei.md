# GuiMini change impact analysis

CR-01 | Continue after returning from microphone settings

## 1 Summary

Proposed request: after following microphone guidance to device settings, let the learner return to GuiMini and continue the first lesson immediately if access is now granted. UC-02 currently ends in device settings and does not specify the return. If access remains denied, the learner should receive a clear explanation and retain control over whether to revisit settings or leave.

## 2 Affected use cases

UC-02 step 3: add a return-from-settings extension that determines the current permission outcome. If granted, continue at UC-01 step 4; if denied, return to guidance at UC-02 step 2 or end on cancellation. UC-01 alternative 3a points to this recovery. Traceability: R-105 for microphone-dependent practice and R-103 for the lesson-loading handoff.

## 3 Affected domain classes

Refine LessonSession with a pending lesson reference and a microphone-access state. Each session belongs to one Learner and refers to zero or one pending Lesson before practice begins. Returning from settings updates the observed permission state; it does not imply that consent was granted. The existing lesson association is reused rather than creating a duplicate learning session.

## 4 Affected behaviour models

Extend the UC-02 sequence model with a return event and granted/denied alternatives. In the first-session activity diagram, connect return from settings to either loading the pending lesson or permission guidance. Add session states AwaitingPermission and ReadyToPractise. Leaving guidance ends the recovery flow; it must not cause an automatic loop back to settings.

## 5 Estimate

Estimate: 1.75 person-days of analysis and design: use-case revision 0.5; domain/state refinements 0.5; sequence/activity models 0.5; consistency review 0.25. Assumptions: the same device, the pending first lesson and an observable permission outcome on return. Device-specific behavior needs separate validation; coding and testing are excluded.

## 6 Risks

Permission may remain denied after returning: determine the actual outcome instead of assuming success. Repeated returns could start duplicate lessons: reuse the pending session. Device settings may differ: describe the intended outcome without promising one settings layout. The learner may abandon the process: retain the denied state and provide a clear endpoint without repeated permission requests.

## 7 Recommendation

Accept the recovery-flow refinement for review, subject to agreement on device behavior; retain the frozen requirement file. Record the proposed delta separately under CR-01 for Nartynov Matvei and link it to R-105/R-103. Defence: specifying the return from settings completes a currently unfinished learner journey without granting permission on the learner's behalf.
