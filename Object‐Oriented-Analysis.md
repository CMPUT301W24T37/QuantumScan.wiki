### CRC Cards

| Class | Responsibilities | Collaborators |
|-------|------------------|---------------|
| FireBaseConnection | - 1.Retrive data from firebase for authenticated user <br>- 2.Update data to FireBase | 1. Organizers <br>2. Attendees. <br>3. EventsAndOrganizer <br>4. Authentication |
| Administrator | - 1.update, browser, remove user from Organizers, Attendees <br>- 2.update, browser, remove Events | 1. Organizers <br>2. Attendees <br>3. EvetnsAndOrganiers |
| Authentication | - 1.Identify whether the user is an attendee or an organizer | 1. Attendees <br>2. Organizers <br>3. Administrator <br>4. FireBaseInit |
| Organizers | - 1. Add or remove organizers <br>- 2. Get Organizer | 1. Organizer <br>2. Administrator <br>3. EventAndOrganizer |
| Attendees | - 1. Add or remove attendees <br>- 2. Get Attendee | 1. Attendee <br>2. Administrator |
| EventsAndOrganizer | - 1. Keep track of which Organizer has what event(s) <br>- 2. remove events - get Event | 1. Event <br>2. Organizer |
| Organizer | - 1. Store personal information for the current organizer <br>- 2. Store Events information created by current organizer <br>- 3. Store Code generated for the Event <br>- 4. Share Code Through Announcement <br>- 5. Update Event information (text, visual etc) <br>- 6. Request Attendee's permission for location | 1. Event <br>2. CodeManager <br>3. Organizers |
| Attendee | - 1. Store information for each attendee: (Name, Id, profile pic etc.) <br>- 2. keep track of the attendee's check-in status for an event ( this involves scanning the code) <br>- 3. keep track of the attendee's geolocation <br>- 4. keep track of which event did attendee joined <br>- 5. keep track of announcement from the events <br>- 6. keep track of Attendee's event(s) <br>- 7. Keep track of Attendee's app permission| 1. CodeManager <br>2. Events <br>3. Attendees |
| Event | - 1. Keep track of new announcement and other updated information <br>- 2. Keep track of evet information (text, visual) <br>- 3. Keep track of Attendees who joined this Event <br>- 4. Keep track of who Organized this event <br>- 5. Keep track of Code that belong to this event | 1. CodeGenerator <br>2. Organizer <br>3. Attendee <br>4. Code_Scanner | 
| CodeManager | - 1. generate new code(QR / Bar code) <br>- 2. update code status when user activate the code <br>- 3. recycle and reuse code <br>- 4. Keep track of all existing Code  | 1. Code <br>2. Organizer | 
| Code | - 1. Keep track whether the current Code can be recycled and reused <br>- 2. Store Code information (image) <br>- 3. Keep track of which event does this Code belong to <br> | 1. Event <br>2. Attendees <br>3. CodeManager <br> |
| Map | - 1. Obtain location, and Attendee's information <br>- 2. Display given location <br>| 1. Organizer|