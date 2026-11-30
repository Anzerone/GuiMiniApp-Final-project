# UC-02 Open microphone settings after denying access

## Use case ID
UC-02

## Name
Open microphone settings after denying access

## Actors
Learner (primary; the foreign learner in the activity diagram).

## Scope
Learning: recovery from denied microphone permission.

## Brief description
The learner needs to locate the microphone permission setting after refusing access. GuiMini explains why access is needed and guides the learner to device settings. This supports pronunciation practice under R-105.

## Preconditions
The first-launch microphone permission request is pending, or access has just been denied at UC-01, step 3. Device settings are accessible to the learner.

## Postconditions
Success: device settings for microphone access are open; permission remains denied unless the learner changes it there. Direct grant: permission is granted and UC-01 continues at step 4. Cancellation: permission remains denied and pronunciation practice has not started.

## Flow of events
### Main success path
1. The learner denies the initial microphone permission request. (R-105)
2. The system explains the permission requirement and how to enable access. (R-105)
3. The learner follows the guidance to open device settings. (R-105)

### Alternative flows
1a Permission has already been denied in UC-01. Continue at step 2 without requesting another denial. (R-105)

1b The learner grants permission at the initial request instead. Continue at UC-01, step 4; this guidance use case ends. (R-105)

3a The learner does not proceed to device settings. Access remains denied and pronunciation practice does not start. The use case ends. (R-105)

## Traceability
R-105. Priority: Must. The activity diagram provides the denied-permission branch and its endpoint in device settings. Enabling permission later is outside this branch.

Specification responsibility: Nartynov Matvei. Detail level: Concise.

Sources: GuiMini_Requirements_Baseline.docx; HanPal_Activity_Diagramm.mdj.
