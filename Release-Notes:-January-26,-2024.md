# Release Notes: January 26, 2024
_This page is tracking items that have not been deployed yet._

## Summary
ADD: Navigation Link.  
ADD: Timeline Editing.  
ADD: Roster review/print view on desktop.  
ADD: Location data and Saved Locations.  
CHANGED: Timeline UI to Tiles for better mobile experience.  
CHANGED: Updated to consistent date formatting throughout the app.  
CHANGED: Set "relative time" as the default for dates that are within 1 day.  
CHANGED: Added "Switch From" status changes when dual members switch units during a mission.  
FIX: Removed excess padding on mobile "Roster" pane on inactive Activities.  

## Navigation Link
When coordinates are available for the mission/training location, a blue Google Maps navigation link will appear.

![image](https://github.com/KingCountySAR/respond-next/assets/11284884/031d6384-9b5f-46d6-a2aa-8fd275fe81de)

## Timeline UI and Editing
Responder timeline's have been updated to a tile format to improve readability on smaller screens; clicking on a timeline value will allow it to be edited, inline.

![image](https://github.com/KingCountySAR/respond-next/assets/11284884/4eda2d4f-50d6-4673-93bd-316b864213b9)
![image](https://github.com/KingCountySAR/respond-next/assets/11284884/ec7eaeae-83ae-43b5-a92d-3a2e3dee3bd8)

## Roster View
A new, desktop-only, view is available that presents the timeline data for all participants. For now, this is just for manual review and/or printing; but it gets us closer to being able to automate database entry of the roster.

![image](https://github.com/KingCountySAR/respond-next/assets/11284884/91784ad5-2f0b-4179-ab23-d7989f590078)

![image](https://github.com/KingCountySAR/respond-next/assets/11284884/1b09c54b-9fef-45b9-b9f7-06828bdf04e5)

## Relative Time
Dates in Respond will appear as "Relative Time" by default when they are within 1 day. For example, "Today at 1730" instead of "Sun 2024-01-14 1730". Clicking on the date will switch between formats.

![image](https://github.com/KingCountySAR/respond-next/assets/11284884/c75cb79e-6474-4381-aac4-5b790e10b3ea)
![image](https://github.com/KingCountySAR/respond-next/assets/11284884/4ae4b4a8-72a7-49ac-acc5-fac7bc9028e9)

## "Switch From" Status Changes
Clearer status changes have been implemented for dual members who switch between units while signed into a mission. Signing in from a different unit portal will present options to switch from, or sign out of the previous unit.

![image](https://github.com/KingCountySAR/respond-next/assets/11284884/c656f6da-f9d5-4ead-90ee-6c0fd27927c9)

## Location Data & Saved Locations
Mission/Training locations can now be selected from a list of Saved Locations, or created on the fly with as little as a name.
* When a Location has not been selected, the "Add Location" button appears next to the Location Picker.
* When a Location has been selected, the "Edit" button appears next to the Location Picker.

By Default, editing only changes the location for that mission; but changes can be optionally updated on the Saved Location as well.

![image](https://github.com/KingCountySAR/respond-next/assets/11284884/f293abe3-5f81-42ac-be34-31043b1f0ac5)

![image](https://github.com/KingCountySAR/respond-next/assets/11284884/b07cdfc7-e75b-4f58-a315-d0e2e770295a)

