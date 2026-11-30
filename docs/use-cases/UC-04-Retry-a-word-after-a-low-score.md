# UC-04 Retry a word after a low score

## Use case ID
UC-04

## Name
Retry a word after a low score

## Actors
Learner (primary; the foreign learner in the activity diagram).

## Scope
Learning and review: further pronunciation attempts for the same word.

## Brief description
The learner wants to improve a word after a low pronunciation score. GuiMini replays the model audio (R-104) and scores each further attempt (R-105). A word still below the passing threshold after three scored attempts enters personalized review (R-109).

## Preconditions
The current word has one or two scored attempts below 60 in this lesson. Retry feedback is available and microphone access is enabled. UC-03, step 4a, or this use case, step 4a, establishes this state.

## Postconditions
Score at least 60: the word is complete and the next word or lesson results can follow. Second score below 60: two unsuccessful attempts are recorded and a third attempt is available. Third score below 60: the word is in the review queue; it is not marked as passed, and the lesson proceeds beyond it.

## Flow of events
### Main success path
1. The learner requests another attempt for the same word. (R-105)
2. The system plays the model pronunciation of that word. (R-104)
3. The learner records another pronunciation attempt. (R-105)
4. The system presents a score of at least 60 and completes the word. (R-105)

### Alternative flows
4a The second scored attempt is below 60. The system presents retry feedback. Return to step 1 for the third attempt; the count is now two. (R-105)

4b The third scored attempt is below 60. The system places the word in the review queue. Continue to the next word, or UC-05, step 2, if no words remain. This use case ends. (R-109, R-107)

4c The score is at least 60. Continue to the next word, or UC-05, step 2, if no words remain. This use case ends. (R-105, R-107)

## Traceability
R-104, R-105 and R-109; R-107 covers the results handoff. Priority: Must. The activity diagram defines score < 60 and a limit of three total attempts, including the first attempt in UC-03.

Specification responsibility: Zubkova Anastasiia. Detail level: Detailed.

Sources: GuiMini_Requirements_Baseline.docx; HanPal_Activity_Diagramm.mdj.
