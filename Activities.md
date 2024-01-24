# Activities

Activities are separated into two different categories: Missions and Events. At present the difference is mostly cosmetic, primarily affecting where the activity appears on the home page and the default visibility of the activity which is determined by it's Responsible Agency.

## Missions
The Mission Activity Type is used to manage recent, active and pending mission activities. These activities appear at the top of the page and are typically visible to all organizations based on the default Responsible Agency.

## Events
The Event Activity Type is used the manage non-mission activities such as Training, Outreach, or Administrative activities. These activities appear in a separate list below the missions and typically have a narrower audience based on the default Responsible Agency: the organization that created the Event.

## Creating An Activity

New activities can be created by clicking on the "New Mission" or "New Event" buttons on the home page. An activity can be created with as little as a Name and a Location. All activity details can be edited after the activity is saved.

**Name** (required)  
The name of the mission or training activity.

**Location** (Required)  
The command post or other meeting location associated with the activity. Locations can be selected from a drop-down list of [Saved Locations](https://github.com/KingCountySAR/respond-next/wiki/Saved-Locations) or created on the fly with as much or as little detail as is available.

**Map Id**  
This field will take any string value, but if a Sartopo Map Id is provided then a Sartopo shortcut will also appear on the activity on the home page.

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