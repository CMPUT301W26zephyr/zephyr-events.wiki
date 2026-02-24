## Model:

| User |  |
| :---- | :---- |
| Responsibilities: 
Holds data for a user profile:  
device\_id, type (Admin, Organizer/Entrant (?)) name, email, phone number\*, contact info\*, opt out of notifications\*, location\* Provides getters and setters | Collaborators: UserRepository UserController |

| Event |  |
| :---- | :---- |
| Responsibilities: Holds data for an event:  id, name, time, location, organizer, num\_limit\*, extra guidelines, event poster, registration\_start, registration\_end, schedule\_notifications, geolocation\_required, etc. QR code hash (may be from id) Provides getters and setters | Collaborators: EventRepository EventController |

| WaitlistEntry |  |
| :---- | :---- |
| Responsibilities: Maps a user to an event they signed up for: user\_id, event\_id, timestamp, location Stores Status: Pending, Selected, Accepted, Declined, Cancelled. Provides getters and setters | Collaborators: WaitlistRepository EventController LotteryController  |

| Notification |  |
| :---- | :---- |
| Responsibilities: Holds information required for a notification: id, user\_id, event\_id, time, type, text, sent, read Provides getters and setters | Collaborators: NotificationRepository NotificationController |

| UserRepository |  |
| :---- | :---- |
| Responsibilities: Create/Retrieve/Update/Delete user profiles Manages user roles Query users by role, status | Collaborators: Firebase User UserController |

| EventRepository |  |
| :---- | :---- |
| Responsibilities: CRUD for events Provide method for real-time event updates Generate QR code hashes Query events based on filters (id, date, timestamp, still running, category)  Work with ImageRepository to store/retrieve posters | Collaborators:Firebase Event ImageRepository  |

| WaitlistRepository |  |
| :---- | :---- |
| Responsibilities: CRUD for waitlist entries Query waitlists based on filters (event, timestamp, date, location) Provide method to access WaitList corresponding to Event ID | Collaborators: Firebase WaitlistEntry  |

| NotificationRepository |  |
| :---- | :---- |
| Responsibilities: CRUD for notifications Pushes notifications to Firebase Cloud Messaging (manual from NotificationController, automatic from LotteryController) | Collaborators: Firebase NotificationController LotteryController |

| ImageRepository |  |
| :---- | :---- |
| Responsibilities: Store/Retrieve images Provide methods to access poster by event id  | Collaborators: Firebase EventRepository AdminController |


## Controller:
| EventController |  |
| :---- | :---- |
| Responsibilities: Create new events and updating details (Organizer) Deletion of events Provide event details to views Including filtering? Joining/leaving waitlist of event,  validating registration period Handle UI action logic on EventListView,  EventDetailView,  OrganizerEventView HomePageView | Collaborators: EventsRepository Event (model) WaitlistRepository WaitlistEntry (model) Used by: EventListView EventDetailView OrganizerEventView HomePageView  |

| UserController |  |
| :---- | :---- |
| Responsibilities:  Handle user creation, modification, and deletion.  Retrieve profile data for Views. Implement notification preferences. Handles UI logic on: UserProfileView | Collaborators: UserRepositoryEventRepository UserProfileView User |

| LotteryController *(Service?)* |  |
| :---- | :---- |
| Responsibilities: Randomly sample entrants when scheduled Enforce limits, location, etc. Get replacement from waitlist if declined Coordinate with NotificationController Use Firebase Cloud FunctionsOR something else | Collaborators: UserRepositoryEventRepository WaitlistRepository NotificationController |

| NotificationController *(Service?)* |  |
| :---- | :---- |
| Responsibilities: Send automatic notifications Send organizer manual notification Log notifications Send notification to NotificationView OR use NotificationManager to send notification to system OR use Firebase Cloud Messaging | Collaborators: NotificationRespository UserRepository  |

| AdminController |  |
| :---- | :---- |
| Responsibilities: Remove users (Entrant profiles) Remove organizers violating policies Remove uploaded images View notification logs Handle & view system logs Handles UI logic on AdminDashboardActivity, etc. | Collaborators: EventRepository UserRepository ImageRepository NotificationRespository  |


## View:
| SignUpView |  |
| :---- | :---- |
| Responsibilities: Display the signup page. Allow the user to input name, email, phone number. Display the terms and conditions to be accepted Create the user | Collaborators: UserRepository |

| HomePageView |  |
| :---- | :---- |
| Responsibilities: Display the signup main landing page Display the featured events | Collaborators: EventController  |

| SearchView |  |
| :---- | :---- |
| Responsibilities: Display the search page Accept search input  Add filters (category, date, etc..) Display results | Collaborators: EventController  |

| EventsListView |  |
| :---- | :---- |
| Responsibilities: Display all events Filter events by interests, availability, etc. Navigate to EventDetailView Sync with event updates | Collaborators: EventController |

| EventDetailView |  |
| :---- | :---- |
| Responsibilities: Display event details  Capture user actions on event (e.g. join/leave waitlist) Display QR code Display map (embedded perhaps?) with participant pin locations. | Collaborators: EventController External maps app?   |

| UserProfileView |  |
| :---- | :---- |
| Responsibilities:  Display the user profile Option to delete profile | Collaborators: UserProfileController |

| UserProfileEditView |  |
| :---- | :---- |
| Responsibilities:  Allows the user to edit and save name, email, etc. | Collaborators: UserProfileController |

| UserProfileSettingsView |  |
| :---- | :---- |
| Responsibilities:  Allows the user to edit and save notification settings | Collaborators: UserProfileController |

| UserNotificationListView |  |
| :---- | :---- |
| Responsibilities:  Display list of notifications for current user | Collaborators: NotificationController  |

| OrganizerEventDetailView |  |
| :---- | :---- |
| Responsibilities:  Display event details Navigation to (OrganizerEventAddEditView) | Collaborators: EventController NotificationController |

| OrganizerEventAddEditView |  |
| :---- | :---- |
| Responsibilities:  Display and allow organizer to edit event details registration period, time, location, etc. Create/update event upon saving Edit notification settings (Auto, Manual, time, etc) | Collaborators: EventController NotificationController  |

| OrganizerEntrantsListView |  |
| :---- | :---- |
| Responsibilities:  Display list of entrants that signed up for an event Allow filtering by entry status (Selected, Cancelled, etc.) Allow sending manual notification to selected entrants  | Collaborators: EventController NotificationController  |

| AdminDashboardView |  |
| :---- | :---- |
| Responsibilities:  Display some stats and offer navigation to other views  | Collaborators: AdminController  |

| AdminManageUsersView |  |
| :---- | :---- |
| Responsibilities:  Display user profile cards Provide navigation to detailed user profile view Allow deletion of user profiles | Collaborators: AdminController UserController |

| AdminManageImagesView |  |
| :---- | :---- |
| Responsibilities:  Display all images in the database Allow filtering images by type, etc. Provide UI for deleting inappropriate images | Collaborators: AdminController  |

| AdminEventsListView |  |
| :---- | :---- |
| Responsibilities:  Display all events in database Provide navigation to detailed user profile view Allow deletion of user profiles | Collaborators: AdminController  |

| MapFragment |  |
| :---- | :---- |
| Responsibilities:  Provided a set of coordinates and a main coordinate, display them on a map Uses Google Maps SDKUsed to display event entrants. | Collaborators: EventController  |

| QRCodeFragment |  |
| :---- | :---- |
| Responsibilities:  Displays a QR code Allows  | Collaborators: EventController  |
