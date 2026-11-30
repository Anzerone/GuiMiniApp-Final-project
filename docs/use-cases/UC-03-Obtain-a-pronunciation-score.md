# UC-03 Obtain a pronunciation score

## Use case ID
UC-03

## Name
Obtain a pronunciation score

## Actors
Learner (primary; the foreign learner in the activity diagram).

## Scope
Learning: the first scored pronunciation attempt for the current word.

## Brief description
The learner wants feedback on the pronunciation of a word. GuiMini supplies a model pronunciation (R-104) and scores the learner's attempt (R-105). A low score leads to further practice rather than completing the word.

## Preconditions
A lesson is open at a word with a model audio sample. Microphone access is enabled. The learner has made no scored attempt on this word in the current lesson.

## Postconditions
Score at least 60: the current word is complete; the next word is available, or UC-05 begins at step 2 if no words remain. Score below 60: one unsuccessful attempt is recorded for this word, feedback is available and UC-04 can begin. Interrupted lesson: progress and score are handled by UC-06.

## Flow of events
### Main success path
1. The learner starts pronunciation practice for the current word. (R-105)
2. The system plays the model pronunciation of that word. (R-104)
3. The learner records a pronunciation attempt. (R-105)
4. The system presents a score of at least 60 for the attempt. (R-105)

### Alternative flows
4a The first score is below 60. The system presents the score and retry feedback. Continue at UC-04, step 1, with one unsuccessful attempt. (R-105)

4b The score is at least 60 and more words remain. The learner continues with the next word; this use case ends for the current word. (R-103, R-105)

4c The score is at least 60 and no words remain. The last word is complete; continue at UC-05, step 2. (R-105, R-107)

## Traceability
R-104 and R-105; R-103 and R-107 cover the continuation to the next word or lesson results. Priority: Must. The score threshold of 60 comes from the activity diagram, not the baseline text.

Specification responsibility: Gorbunova Anna. Detail level: Detailed.

Sources: GuiMini_Requirements_Baseline.docx; HanPal_Activity_Diagramm.mdj.
