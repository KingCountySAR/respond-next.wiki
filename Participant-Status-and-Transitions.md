# Participant Status and Transitions

Participant Status indicates the participant's current status for a given Activity. Status Transitions move the participant between statuses. Participants can change status using the Status Updater. The next expected transition is presented as the primary option; other allowed transitions, when available, are presented in a dropdown menu.

![image](https://github.com/KingCountySAR/respond-next/assets/11284884/2a0ef3ab-ccb8-4e5a-b052-89a2fbf688a9)

The current functionality intends to track a participant through the statuses that would be applicable for producing the data required for the paper roster. In the future we also plan to implement some mission management functionalities; for example, tracking participant team assignments.

**The expected flow would look something like this:**  
[Standby] > SignedIn > Available > Demobilized > SignedOut

From the timeline that is generated, we are able to parse roster data and automate database entry from Respond.

_Roster View (In Development)_  
![image](https://github.com/KingCountySAR/respond-next/assets/11284884/cae2ef54-9506-47b8-85c6-81c3c0bf66dd)

## Participant Statuses
**Standby** (active)  
Participant intends to respond but is not currently responding.

**Remote** (active)  
Participant is actively participating in a remote capacity.

**SignedIn** (active)  
Participant is actively responding but has not arrived on scene yet.

**Available** (active)  
Participant is on scene and currently available.

**Assigned** (active)  
Participant is on scene and already has an assignment; is not currently available.  
_This status is not actively used, but is implemented to support future functionality._

**Demobilized** (active)  
Particpant has departed the scene or turned around, but has not arrived home yet.

**SignedOut** (inactive)  
Participant responded to the Activity and is no longer active.

**Not Responding** (inactive)  
This is the assumed status of any Participant that has not interacted with the Activity. It is only actually assigned to an Activity Participant as a fallback to reset the status in case of an error.

## Status Transitions
**Stand By**  
Moves the Participant to "Standby".  
Available when initially signing in. If an activity is scheduled in the future this may be the only option until the activity is "Open for Sign In."

**Stand Down**  
Moves the Participant to "SignedOut".  
Only available when in "Standby".

**In Town**  
Moves the Participant to "Remote".  
Available when initially signing in, or from "Standby".

**Sign In**  
Moves the Participant to "SignedIn".  
Available when initially signing in, or from "Standby".

**Turn Around**  
Moves the Participant to "Demobilized".  
Only available from "SignedIn".

**Arrive Base**  
Moves the participant to "Available".  
Available from "SignedIn" or "Demobilized".

**Assigned**  
Moves the Participant to "Assigned".  
Only available from "Available".

**Available**  
Moves the Participant to "Available".  
Only available from "Assigned".

**Depart Base**  
Moves the Participant to "Demobilized".  
Only available from "Available".

**Sign Out**  
Moves the Participant to "SignedOut".  
Available from "SignedIn" or "Demobilized".

## Flow Chart
![image](https://github.com/KingCountySAR/respond-next/assets/11284884/c36b01dc-9c31-46ef-946a-55301f4c3df2)
