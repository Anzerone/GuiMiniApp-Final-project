# GuiMini change impact analysis

CR-01 | Choose the model audio speed

## 1 Summary

Proposed request: let the learner choose normal or slower model audio before recording a pronunciation attempt. UC-03 currently supplies one model playback before the learner records. The change adds a playback choice and optional replay of the same word; it does not change pronunciation scoring, the passing score of 60, or the three-attempt limit.

## 2 Affected use cases

UC-03 step 2: provide the chosen model speed and allow another playback before step 3. UC-04 step 2: offer the same choice when retrying a word. UC-01 step 4: make the available audio variants part of the lesson content. Traceability: R-104 for model audio, R-105 for pronunciation practice and R-112 for any saved audio used offline.

## 3 Affected domain classes

VocabularyItem is associated with one or more AudioSamples distinguished by playback speed. Each AudioSample belongs to one VocabularyItem. LessonSession records the selected playback speed; it contains zero or many PronunciationAttempts. Each attempt remains linked to one item and the original scoring criteria. These are proposed domain-model refinements, not an approved baseline change.

## 4 Affected behaviour models

Add an optional speed-selection and replay loop to the UC-03 and UC-04 sequence models before recording. Extend the first-session activity diagram between model playback and recording. The lesson state remains ready for an attempt during replay; only a scored recording advances the attempt count. If the slower variant is unavailable, offer normal playback or cancellation.

## 5 Estimate

Estimate: 2 person-days of analysis and design: use-case revision 0.5; domain model 0.5; sequence/activity models 0.5; interaction design and consistency review 0.5. Assumptions: two audio variants, pitch-preserving slower speech and unchanged scoring. Audio production and quality validation require a separate estimate if approved; coding and testing are outside this estimate.

## 6 Risks

Distorted tones could teach incorrect pronunciation: require a reviewed slower sample that preserves pitch. A missing offline variant could interrupt practice: show which speed is available and offer normal audio. Replay could be mistaken for another attempt: keep playback separate from scored recording. Cross-check the updated use cases and behaviour models against that rule.

## 7 Recommendation

Accept for model and design review, subject to the team change decision; retain the frozen requirement file. Record the proposed delta separately under CR-01 for Gorbunova Anna and link it to R-104/R-105. Defence: a bounded playback choice helps learners hear tones clearly without changing what a pronunciation score means.
