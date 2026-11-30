# UC-01 Start the first lesson

## Use case ID
UC-01

## Name
Start the first lesson

## Actors
Learner (primary; the foreign learner in the activity diagram).

## Scope
Learning: first launch and access to the first pronunciation lesson.

## Brief description
The learner wants to begin pronunciation practice. GuiMini obtains microphone permission and makes the first vocabulary lesson available. This connects vocabulary learning (R-103) with pronunciation practice (R-105).

## Preconditions
GuiMini is installed. No lesson has started and microphone permission has not yet been decided on this device. The first lesson exists in the learning content.

## Postconditions
Success: the first lesson is open at its first word and microphone permission is granted. Permission denied: the lesson has not started and the learner continues with UC-02. Content unavailable offline: no lesson has started and the learner has received an explanation.

## Flow of events
### Main success path
1. The learner opens GuiMini to begin learning. (R-103, R-105)
2. The system requests microphone access for pronunciation practice. (R-105)
3. The learner grants microphone access. (R-105)
4. The system makes the first lesson available at its first word. (R-103)

### Alternative flows
3a Permission is denied. The system provides permission guidance; continue at UC-02, step 2. UC-01 ends without starting practice. (R-105)

4a The device is offline and the first lesson is not cached. The system explains that the lesson is unavailable offline. The use case ends without starting practice. (R-112; diagram branch REQ-CONN-01)

## Traceability
R-103 and R-105; R-112 supplies the offline-study context. Priority: Must. REQ-CONN-01 is an activity-diagram branch label, not a new frozen requirement.

Specification responsibility: Shchelokova Kseniia. Detail level: Concise.

Sources: GuiMini_Requirements_Baseline.docx; HanPal_Activity_Diagramm.mdj.
