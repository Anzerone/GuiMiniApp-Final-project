# GuiMini change impact analysis

CR-01 | Choose whether to resume or restart a lesson

## 1 Summary

Proposed request: when an unfinished lesson is available on the next launch, let the learner resume it or start that lesson again. UC-06 currently restores the saved lesson automatically. Restart should create a new attempt at the lesson with no inherited score; the earlier partial session remains separate so the learner's progress is not silently overwritten.

## 2 Affected use cases

UC-06 step 4: present the saved lesson state and request the learner's decision before continuing. Step 5: resume the saved session or begin a new session; alternative 5a saves the active session. UC-05 step 2: associate a completed result with the session that produced it. Traceability: R-107 for progress retention and R-103 for access to the lesson.

## 3 Affected domain classes

LessonSession gains a status distinguishing active, abandoned and completed sessions. One Learner may have several sessions for the same Lesson; each session has its own score and zero or one current checkpoint. Restart creates a separate session and marks the previous partial session abandoned only after confirmation. It does not copy pronunciation attempts into the new session.

## 4 Affected behaviour models

Add a resume-or-restart decision to the UC-06 sequence model and the next-launch branch of the activity diagram. Extend the session state model with a confirmed restart transition to a new active session. Cancellation preserves the existing checkpoint. Repeated closure saves the active session; abandoning an earlier session must not overwrite the new session's progress.

## 5 Estimate

Estimate: 2.25 person-days of analysis and design: restart and retention rules 0.5; use-case revision 0.5; domain model 0.5; behaviour models 0.5; consistency review 0.25. Assumptions: one device, the same learner profile, retained lesson content and no cross-device conflict resolution. Coding and testing are outside this estimate.

## 6 Risks

An accidental restart could discard useful progress: require explicit confirmation and preserve the old checkpoint until the decision is complete. Scores could mix across sessions: associate every attempt and result with exactly one session. Multiple partial sessions could confuse resumption: identify the current active session and explain that restart begins with a fresh score.

## 7 Recommendation

Accept the proposed model change for review, subject to agreement on abandoned-session retention. Keep the frozen baseline unchanged and record the delta separately under CR-01 for Chicheva Daria. Defence: an explicit choice gives the learner control over returning to a lesson while keeping saved scores and session histories consistent.
