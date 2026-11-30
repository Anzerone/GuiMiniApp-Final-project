# UC-05 View lesson results

## Use case ID
UC-05

## Name
View lesson results

## Actors
Learner (primary; the foreign learner in the activity diagram).

## Scope
Learning progress: lesson completion, result saving and the session summary.

## Brief description
The learner wants the outcome of a completed lesson. GuiMini saves the lesson results to the learner's profile and presents the summary (R-107). If saving to the profile remains unsuccessful, GuiMini retains the results locally and informs the learner.

## Preconditions
A learner profile exists under R-107. The lesson is active and only its final word remains, or UC-03/UC-04 has just finished that word and hands off at step 2. The completed lesson results have not yet been saved to the profile.

## Postconditions
Success: the completed lesson results are saved to the profile and the session summary is visible. Retry success: the same success condition holds. Retry exhaustion: a local copy of the results exists and the learner has been notified that profile saving failed; profile saving is not claimed.

## Flow of events
### Main success path
1. The learner finishes practice on the last word. (R-105)
2. The system saves the completed lesson results to the learner's profile. (R-107)
3. The system presents the session summary. (R-107)
4. The learner views the lesson results. (R-107)

### Alternative flows
2a Saving to the profile fails. The system retries the same result submission up to three times after the initial failure. On success, continue at step 3. If all retries fail, follow 2b. (R-107)

2b All three retries fail. The system keeps the results locally and informs the learner of the saving failure and local retention. The use case ends with the local-copy postcondition. (R-107)

## Traceability
R-105 and R-107. Priority: Must. The activity diagram defines submission retry, local retention and notification. Local retention does not imply later automatic synchronization; no such promise is added here.

Specification responsibility: Manaeva Daria. Detail level: Detailed.

Sources: GuiMini_Requirements_Baseline.docx; HanPal_Activity_Diagramm.mdj.
