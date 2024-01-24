# Overview

Activities are separated into two different categories: Missions and Events. At present the difference is mostly cosmetic, primarily affecting where the activity appears on the home page and the default visibility of the activity which is determined by it's Responsible Agency.

## Missions
The Mission Activity Type is used to manage recent, active and pending mission activities. These activities appear at the top of the page and are typically visible to all organizations based on the default Responsible Agency.

## Events
The Event Activity Type is used the manage non-mission activities such as Training, Outreach, or Administrative activities. These activities appear in a separate list below the missions and typically have a narrower audience based on the default Responsible Agency: the organization that created the Event.

# Finding An Activity

Activities appear in "tiles" on the home page. The activity tile provides a high-level preview of the activity details including its name, the location, and the mission status. Certain additional information is contextual depending on the current state of the activity. For example, the start date/time will only appear if the mission is scheduled in the future. Missions that are active will have a "Status Updater" which provides one or more options for participants to sign in or otherwise change their status.

![image](https://github.com/KingCountySAR/respond-next/assets/11284884/440c0ded-4777-4d16-9f6c-7f935e71c0c6)

**Activity Name**  
The name of the Activity appears at the top of the tile and, when clicked, will navigate to the [Activity Dashboard](https://github.com/KingCountySAR/respond-next/wiki/Activity-Dashboard).

**Activity Details**  
A selection of Activity details is provided; some of the details are contextual to the Activity Status and will not always appear.

**Organization Badges**  
![image](https://github.com/KingCountySAR/respond-next/assets/11284884/a50bd124-6d0b-4a15-848c-958fd45a71cc)  
The short name of each responding organization is shown in a badge, accompanied by the number of active responders.

**Status Updater**  
![image](https://github.com/KingCountySAR/respond-next/assets/11284884/dffb2df4-799f-47d4-86e3-b927926fd6b5)  
The Status Updater presents one or more options for participants to sign in or otherwise [change status](https://github.com/KingCountySAR/respond-next/wiki/Participant-Status-and-Transitions). The primary button shows the next expected status; other secondary options may appear in a dropdown menu.

**Sartopo Link**  
![image](https://github.com/KingCountySAR/respond-next/assets/11284884/4d545e67-ab48-4e57-bb03-c0a225b15836)  
Activities that have a Map Id will show a Sartopo link in the bottom left corner. If you are on a mobile device, the map may open in the Caltopo App directly.

**Navigation Link**  
![image](https://github.com/KingCountySAR/respond-next/assets/11284884/82e174e7-e83e-436e-961e-c6dd197660ec)  
Activities that have location coordinates will show a blue Google Maps navigation link in the bottom left corner.

# Creating/Editing An Activity

New activities can be created by clicking on the "New Mission" or "New Event" buttons on the home page. An activity can be created with as little as a Name and a Location. All activity details can be edited after the activity is saved.

**Name** *(required)*  
The name of the mission or training activity.

**Location** *(required)*  
The command post or other meeting location associated with the activity. Locations can be selected from a drop-down list of [Saved Locations](https://github.com/KingCountySAR/respond-next/wiki/Saved-Locations) or created on the fly with as much or as little detail as is available.

**Map Id**  
This field is intended for a Sartopo Map Id. For example if the Map URL is http://sartopo.com/m/ABC12 then the Id is "ABC12".

When provided, a Sartopo shortcut will also appear on the activity on the home page. On a mobile device, [SarTopo links can be configured to open in the CalTopo App](https://github.com/KingCountySAR/respond-next/wiki/Troubleshooting:-Sartopo-Link).

**State Number**  
This field is for the official identifier of the mission or event.

**Responsible Agency**  
Organizations have a hierarchical relationship and the organization that is assigned as the Responsible Agency determines the visibility of activities; all organizations in the hierarchy below the Responsible Agency have visibility.

**Early Sign In Window**  
The Early Sign In Window determines how early responders can sign into an activity that is scheduled in the future. The default is 4 hours which provides a long enough period to handle typical response times, several additional options are available up to and including allowing participants to sign in immediately. Prior to the early sign in window the only option participants will have is "Standby."

* The Early Sign In Window makes it more-apparent to participants that a mission is in the future; participants are less likely to inadvertently respond early if the default (and only) option is to Standby.
* The Early Sign In Window helps keep timeline data in check; roster data will require less cleanup if the timelines that they are generated from have data that is closer to reality.

**Start Date/Time**  
The Start Date/Time indicate the time that a given activity is set to begin; when participants should arrive at the designated location.

**Description**  
The description is a multi-line text input. Long messages will be hidden behind a "Show More" toggle.

**Standby Only**  
When this setting is active participants will only be able to respond as "Standby", even if the activity start time is in the past. The purpose of this setting is to allow the activity to be published even if there is not an active response. For example, sometimes we create the activity for an incident that is in-progress in order to get a responder headcount before making a go/no-go decision. When this setting is toggled off, participants will be able to sign in.

**Run As Mock Mission**  
At present, this setting will have some minor cosmetic impacts such as changing certain labels/verbiage. It is implemented in anticipation of additional mission-management functionality that may be applicable to certain types of training events.