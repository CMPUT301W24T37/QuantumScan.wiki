### CRC Cards

| Class | Responsibilities | Collaborators |
|-------|------------------|---------------|
| FireBaseConnection | - 1.Retrive data from firebase for authenticated user <br>- 2.Update data to FireBase | 1. Organizers <br>2. Attendees. <br>3. EventsAndOrganizer <br>4. Authentication |
| Administrator | - update, browser, remove user from Organizers, Attendees <br>- update, browser, remove Events | 1. Organizers <br>2. Attendees <br>3. EvetnsAndOrganiers |
| Authentication | - Identify whether the user is an attendee or an organizer | 1. Attendees <br>2. Organizers <br>3. Administrator <br>4. FireBaseInit |