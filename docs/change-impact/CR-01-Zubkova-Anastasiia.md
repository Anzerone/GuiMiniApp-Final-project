# GuiMini change impact analysis

CR-01 | Replay a pronunciation attempt

## 1 Summary

Proposed request: after a low pronunciation score, let the learner replay the latest attempt and compare it with the model audio before retrying. UC-04 already includes recording and scoring under R-105; the new capability is learner-controlled replay and comparison. Keep only the current word’s latest recording during the active lesson, with no sharing or permanent voice archive.

## 2 Affected use cases

UC-04 steps 1–3: extend step 1 with an optional replay request; extend step 2 with the latest attempt and model audio; step 3 replaces the retained attempt when the learner retries. UC-03 step 3 provides the first recording passed to UC-04. UC-06 steps 2 and 4 retain progress and score only; raw audio is not restored after closure.

## 3 Affected domain classes

Extend PronunciationAttempt with a temporarily available recording. Associate each attempt with one Learner, one VocabularyItem and one LessonSession. A session has zero or many attempts; only the latest recording for the current item remains available. VocabularyItem supplies the reference audio. These are proposed concepts for the domain model.

## 4 Affected behaviour models

Extend the UC-04 sequence model with an optional replay/compare fragment before the next attempt. Add recording states Available, Replaced and Discarded to the attempt model. In the first-session activity diagram, add the optional comparison loop after low-score feedback. Lesson exit discards the clip; a resumed lesson offers a new recording.

## 5 Estimate

Estimate: 3 person-days of analysis and design: scope and use cases 0.5; domain model 0.75; behaviour models 1.0; interaction design 0.5; consistency review 0.25. Assumptions: existing recording/scoring capability, one temporary clip, no cross-device audio, no new scoring algorithm. This excludes coding and testing; six members do not remove modelling dependencies.

## 6 Risks

Voice retention: discard the recording at word completion or lesson exit and describe this to the learner. Missing or unplayable clip: explain the limitation and allow the normal retry. Scope growth: exclude archives, sharing and waveform analysis. Model drift: align UC-03, UC-04, UC-06, the activity model and the proposed sequence/state models before acceptance.

## 7 Recommendation

Accept for analysis and design review, subject to the team’s change decision; keep the frozen requirement file unchanged. Record the approved delta separately under CR-01 and link it to R-104/R-105 and progress boundaries under R-107. Defence: a bounded comparison loop supports the existing pronunciation goal without committing to a voice-storage product.
