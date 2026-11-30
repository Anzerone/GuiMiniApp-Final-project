# GuiMini change impact analysis

CR-01 | Choose the first lesson by learning goal

## 1 Summary

Proposed request: before the first lesson starts, let the learner choose a learning goal such as travel, daily communication or HSK preparation and receive a matching introductory lesson. The existing first-session flow always loads the first lesson. This change applies the personalized learning path already described by R-101 to the specific first-launch experience.

## 2 Affected use cases

UC-01 step 1: capture the learner's goal; step 4: make the corresponding introductory lesson available. UC-01 alternative 4a: apply the existing offline rule to the selected lesson. UC-03 preconditions: practice starts with a word from that lesson. Traceability: R-101 for the path, R-103 for lesson content, R-111 for HSK content and R-112 for offline availability.

## 3 Affected domain classes

Refine LearningPath and Lesson: one path contains one or more lessons, while a lesson may support more than one path. Learner has zero or one active LearningPath; a LessonSession uses exactly one chosen Lesson. Goal-to-path associations determine the introductory lesson. These associations are proposed model refinements; they do not add a second, competing requirement baseline.

## 4 Affected behaviour models

Extend the UC-01 sequence model with goal selection before lesson loading. Replace the fixed first-lesson action in the activity diagram with selection of the path's introductory lesson. Add outcomes for a missing goal match and an uncached offline lesson. Cancellation leaves the lesson unstarted; an unavailable match offers an existing introductory lesson only with the learner's agreement.

## 5 Estimate

Estimate: 2.5 person-days of analysis and design: goal and content mapping 0.75; use-case revision 0.5; domain model 0.5; behaviour models 0.5; consistency review 0.25. Assumptions: existing path categories and lesson content, one active goal and no placement examination. New lessons, coding and testing require separate work and are excluded.

## 6 Risks

Goal labels may overlap: define their meaning and a clear lesson mapping. A goal may lack suitable content: offer a supported alternative rather than silently selecting another goal. Offline access may differ by path: identify the selected lesson's availability before practice. Keep microphone permission handling unchanged so this proposal remains independent of permission-recovery changes.

## 7 Recommendation

Accept the first-session model refinement for review, subject to confirmation of the content mapping. Keep R-101 and the frozen baseline unchanged; document the proposed flow delta separately under CR-01 for Shchelokova Kseniia. Defence: making the existing learning-path choice effective at first launch gives the learner a relevant starting lesson without adding a placement system.
