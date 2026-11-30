# UC-06 Resume an unfinished lesson

## Use case ID
UC-06

## Name
Resume an unfinished lesson

## Actors
Learner (primary; the foreign learner in the activity diagram).

## Scope
Learning progress: saving and restoring an unfinished lesson on the same device.

## Brief description
The learner wants to return to an unfinished lesson. GuiMini retains partial progress and the earned score when the learner closes the app, then restores that state on the next launch. This is the continuation behavior of saved progress under R-107.

## Preconditions
A lesson is active with at least one scored word and at least one word still to practise. Its partial progress and score are available. The learner returns on the same device with the saved lesson data retained.

## Postconditions
Success: the same unfinished lesson is restored with the saved progress and score, and the learner can continue it. Repeated closure: the latest partial progress and score are retained for the next launch; the lesson remains unfinished.

## Flow of events
### Main success path
1. The learner closes GuiMini during the unfinished lesson. (R-107)
2. The system retains the partial lesson progress and score. (R-107)
3. The learner reopens GuiMini on the same device. (R-107)
4. The system restores the unfinished lesson with the saved progress and score. (R-107)
5. The learner continues the unfinished lesson. (R-107)

### Alternative flows
5a The learner closes GuiMini again before completing the restored lesson. The system retains the latest partial progress and score. Return to step 3 on the next launch. (R-107)

## Traceability
R-107. Priority: Must. The activity diagram specifies mid-session closure, partial progress and score saving, and resumption on the next launch. Reinstallation and cross-device recovery are outside this use case.

Specification responsibility: Chicheva Daria. Detail level: Concise.

Sources: GuiMini_Requirements_Baseline.docx; HanPal_Activity_Diagramm.mdj.
