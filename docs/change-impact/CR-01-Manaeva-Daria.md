# GuiMini change impact analysis

CR-01 | Synchronize locally retained lesson results

## 1 Summary

Proposed request: after lesson results cannot be saved to the profile and are retained locally, let GuiMini synchronize them when a connection becomes available. The learner should be able to distinguish pending results from results already saved to the profile. UC-05 currently ends after local retention and notification; later synchronization is not yet promised.

## 2 Affected use cases

UC-05 alternative 2b: retain an identifiable pending lesson result after the three submission retries fail. Steps 2 and 3: report whether the result is pending or saved and prevent duplicate counting. UC-06 step 3: allow pending completed results to synchronize when the learner returns, independently of resuming an unfinished lesson. Traceability: R-107 for progress and profile saving.

## 3 Affected domain classes

LessonResult gains a save status and stable identity. Each result belongs to exactly one completed LessonSession and one LearnerProfile; a profile has zero or many results. A result may have zero or many synchronization attempts, but it represents one lesson completion. An unfinished session checkpoint remains distinct from a completed result awaiting synchronization.

## 4 Affected behaviour models

Extend the UC-05 sequence model with deferred synchronization and recognition of an already saved result. Add result states PendingSync and Saved; failure leaves the result pending. Extend the activity diagram after local retention with a later connection-available event. A returning learner can resume a lesson while pending completed results are handled separately.

## 5 Estimate

Estimate: 3 person-days of analysis and design: save-status rules 0.5; use cases 0.5; domain model 0.5; sequence/state models 0.75; interaction design and consistency review 0.75. Assumptions: the same learner profile, retained local data, one result per lesson completion and no manual editing during synchronization. Coding and testing are excluded.

## 6 Risks

Repeated submission could count a lesson twice: require recognition of the same completion. Local data deletion could lose a pending result: make pending status visible and state the same-device retention boundary. An account change could attach results to another learner: synchronize only to the original profile. Repeated failure must preserve pending status rather than falsely report success.

## 7 Recommendation

Accept for model and design review, subject to the team change decision; leave the frozen requirement file unchanged. Document the proposed extension separately under CR-01 for Manaeva Daria and trace it to R-107. Defence: deferred synchronization closes the gap between local retention and profile progress while making failure and duplicate handling explicit.
