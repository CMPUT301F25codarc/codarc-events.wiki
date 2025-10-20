# CRC Cards — Event Lottery System App
---

## Class: MainActivity

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Launch app entry point | N/A |
| Host fragments for browsing, profile, and organizer dashboards | EventBrowser, Entrant, Organizer |
| Handle navigation | N/A |
| Handle QR scanning intents | QRCodeService |
| Initialize global services | GeolocationService, NotificationService |

**Attributes**
| Name | Type | Description |
|---|---|---|
| navController | NavController | Handles navigation between fragments |
| viewModel | MainViewModel | Shared state across fragments |
| qrLauncher | ActivityResultLauncher | Launches QR scanning intent |

**Methods**
| Name | Return | Description |
|---|---|---|
| onCreate() | void | Initializes User Interface and navigation graph |
| onScanQRCode() | void | Opens scanner and parses result |
| navigateTo(page: String) | void | Navigates to given fragment |

---

## Class: Event

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Store event details and metadata | EventRepository |
| Maintain poster for event pages | ImageStorage |
| Maintain waiting list reference | WaitingList |
| Validate registration window | Schedule |
| Manage event lifecycle (open or close registration) | Organizer |
| Provide geolocation checks for entry rules | GeolocationService |
| Generate and provide QR code for sharing | QRCodeService |
| Participate in selection rounds | SelectionRound |

**Attributes**
| Name | Type | Description |
|---|---|---|
| eventID | String | Event unique identifier |
| name | String | Event name |
| description | String | Event Description  |
| dateTime | LocalDateTime | Event date and time |
| location | LatLng | Geological position |
| capacity | int | Maximum entrants |
| price | double | Entry fee |
| status | EventStatus | OPEN or CLOSED |
| posterUrl | String | Link to event image |
| qrCode | Bitmap | Generated QR code |

**Methods**
| Name | Return | Description |
|---|---|---|
| openRegistration() | void | Marks event open |
| closeRegistration() | void | Marks event closed |
| generateQRCode() | Bitmap | Creates event QR |
| updatePoster(uri: Uri) | void | Uploads via ImageStorage class |

---

## Class: EventBrowser

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Display available events | EventRepository |
| Filter and sort events | Filter |
| Show availability based on registration window | Event, Schedule |
| Show distance or map context | GeolocationService |
| Navigate to event detail view | Event |

**Attributes**
| Name | Type | Description |
|---|---|---|
| eventList | List<Event> | List of events |
| filter | Filter | Current active filter |
| adapter | RecyclerView.Adapter | User Interface adapter |

**Methods**
| Name | Return | Description |
|---|---|---|
| getEvents() | LiveData<List<Event>> | Retrieves events |
| applyFilter(f: Filter) | void | Filters events |
| onEventClick(e: Event) | void | Opens details fragment |

---

## Class: Filter

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Hold user search preferences | N/A |
| Build event query constraints | EventRepository |
| Apply distance and location constraints | GeolocationService |
| Reset or clear filters | N/A |

**Attributes**
| Name | Type | Description |
|---|---|---|
| categories | List<String> | Event categories |
| maxDistance | float | Radius in km |
| dateRange | Pair<Date, Date> | Start and end window |
| interests | List<String> | Entrant tags |

**Methods**
| Name | Return | Description |
|---|---|---|
| matches(event: Event) | boolean | Checks event criteria and match relevant ones|
| reset() | void | Clears filters |

---

## Class: Schedule

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Manage registration start and end | Event |
| Validate registration window is active | Event |
| Provide remaining time until close | Event |

**Attributes**
| Name | Type | Description |
|---|---|---|
| startTime | LocalDateTime | Registration start |
| endTime | LocalDateTime | Registration end |

**Methods**
| Name | Return | Description |
|---|---|---|
| isActive() | boolean | True if current time is within window |
| remainingTime() | Duration | Time left until close |

---

## Class: Entrant

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Join a waiting list for an event | WaitingList, Event |
| Leave a waiting list for an event | WaitingList, Event |
| Manage entrant profile and update information | ProfileRepository |
| Accept an invite | Invite, Registration |
| Decline an invite | Invite, SelectionRound |
| Receive notifications | Notification |
| Track device ID for authentication | AuthenticationDeviceIdProvider |
| Scan event QR codes to join or view event | QRCodeService, Event |

**Attributes**
| Name | Type | Description |
|---|---|---|
| entrantID | String | User unique identifier |
| name | String | Display name |
| email | String | Contact info |
| joinedEvents | List<Event> | Waiting lists joined |
| deviceID | String | From AuthenticationDeviceIdProvider class |

**Methods**
| Name | Return | Description |
|---|---|---|
| joinWaitingList(event: Event) | void | Adds entrant to event|
| leaveWaitingList(event: Event) | void | Removes entrant from event |
| updateProfile(info: Map) | void | Edits profile |
| acceptInvite(invite: Invite) | void | Accepts invite |
| declineInvite(invite: Invite) | void | Declines invite |

---

## Class: Organizer

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Create and edit events | Event, EventRepository |
| Configure registration period and rules | Event, Schedule |
| Enable or disable geolocation requirement | GeolocationService, Event |
| Manage waiting list capacity | WaitingList |
| Upload visuals to event page | ImageStorage, Event |
| Run lotteries and confirm winners | LotteryService, SelectionRound |
| Send notifications to entrants | Notification |

**Attributes**
| Name | Type | Description |
|---|---|---|
| organizerID | String | Organizer identifier |
| organization | String | Organization |
| managedEvents | List<Event> | Events managed by the Organizer |

**Methods**
| Name | Return | Description |
|---|---|---|
| createEvent(e: Event) | void | Creates new event |
| triggerLottery(e: Event) | void | Starts the selection process |
| uploadPoster(uri: Uri) | void | Uploads poster by ImageStorage |
| sendNotification(msg: String) | void | Sends notification |

---

## Class: Administrator

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Remove events and profiles | EventRepository, ProfileRepository |
| Remove images | ImageStorage |
| Review notification logs | NotificationLog |
| Enforce and present policies | Policy |

**Attributes**
| Name | Type | Description |
|---|---|---|
| adminID | String | System ID |
| permissions | List<String> | Available actions |

**Methods**
| Name | Return | Description |
|---|---|---|
| removeEvent(event: Event) | void | Deletes event |
| banUser(id: String) | void | Removes profile of banned user|
| getNotificationLogs() | List<LogEntry> | Get notification logs |

---

## Class: WaitingList

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Track entrants who joined | Entrant |
| Enforce optional capacity limit | Organizer |
| Provide entrant pool to lottery | LotteryService, SelectionRound |
| Provide geolocation data to organizer | GeolocationService, Organizer |
| Upkeep waiting list state | WaitingListRepository, EventRepository |

**Attributes**
| Name | Type | Description |
|---|---|---|
| entrants | List<Entrant> | Joined users |
| capacity | int | Maximum entrants |
| geolocationData | Map<Entrant, LatLng> | Geolocation data |

**Methods**
| Name | Return | Description |
|---|---|---|
| addEntrant(e: Entrant) | void | Adds entrant |
| removeEntrant(e: Entrant) | void | Removes entrant |
| getSize() | int | Get the current count of entrants|
| getCapacity() | int | Get the capacity |

---

## Class: SelectionRound

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Represent a single lottery draw | LotteryService, Event |
| Track selected entrants | WaitingList |
| Redraw replacements on cancellations | Registration, Invite |

**Attributes**
| Name | Type | Description |
|---|---|---|
| roundId | String | Identifier |
| selectedEntrants | List<Entrant> | Winners list |
| timestamp | Date | Draw time |

**Methods**
| Name | Return | Description |
|---|---|---|
| draw(count: int) | List<Entrant> | Randomly selects entrants |
| reDraw() | void | For replacements |

---

## Class: Invite

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Represent invitation with status | Entrant, Event |
| Handle expiry logic | Registration |
| Notify entrant about invitation updates | Notification |
| Upkeep invitation state | InviteRepository |

**Attributes**
| Name | Type | Description |
|---|---|---|
| inviteID | String | Identifier |
| status | InviteStatus | Pending or Accepted or Declined |
| expiry | Date | Valid until this time and date |

**Methods**
| Name | Return | Description |
|---|---|---|
| acceptInvitation() | void | Accept invitation |
| declineInvitation() | void | Decline invitation |
| isExpired() | boolean | Checks expiry time and date |

---

## Class: Registration

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Confirm selected entrants | Invite, Event |
| Process cancellations and replacements | SelectionRound |
| Produce final enrolled list for export to CSV | CSVExportService |
| Upkeep registration state | RegistrationRepository |

**Attributes**
| Name | Type | Description |
|---|---|---|
| registrationList | List<Entrant> | Confirmed entrants |
| cancellationList | List<Entrant> | Declined spots |

**Methods**
| Name | Return | Description |
|---|---|---|
| confirmInvite(invite: Invite) | void | Adds to registrationList |
| cancel(e: Entrant) | void | Removes entrant |
| exportCSV() | File | Uses CSVExportService to export list of entrants as CSV file |

---

## Class: LotteryService

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Randomly sample entrants for a round | WaitingList, SelectionRound |
| Log outcomes of draws | NotificationLog |
| Trigger notifications to winners | Notification |

**Methods**
| Name | Return | Description |
|---|---|---|
| runLottery(waitingList: WaitingList, count: int) | SelectionRound | Performs draw |
| logResult(round: SelectionRound) | void | Saves to log |

---

## Class: Notification

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Send “won” and “not chosen” notifications | Entrant, Organizer |
| Respect entrant opt-outs | Entrant |
| Record delivery logs | NotificationLog |
| Notify about invite status changes | Invite |

**Attributes**
| Name | Type | Description |
|---|---|---|
| message | String | Notification text |
| timestamp | Date | Sent time |

**Methods**
| Name | Return | Description |
|---|---|---|
| sendTo(entrant: Entrant) | void | Pushes notification to an entrant|
| broadcastToWaitingList(event: Event) | void | Sends to all entrants |

---

## Class: NotificationLog

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Store notification data | Notification |
| Provide logs for review | Administrator |

**Attributes**
| Name | Type | Description |
|---|---|---|
| entries | List<LogEntry> | Notification history |

**Methods**
| Name | Return | Description |
|---|---|---|
| record(notification: Notification) | void | Records notification |
| getLogs() | List<LogEntry> | Retrieves all logs |

---

## Class: QRCodeService

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Generate QR code for event | Event |
| Decode scanned data to event | Event |
| Route scan to event page or join process | EventBrowser, WaitingList |

**Methods**
| Name | Return | Description |
|---|---|---|
| generate(event: Event) | Bitmap | Builds QR code|
| decode(data: String) | Event | Parses scan |

---

## Class: GeolocationService

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Capture entrant join location | Entrant, WaitingList |
| Verify geolocation rules for event | Event, Organizer |
| Generate organizer map of entrant join locations | Event, WaitingList |
| Provide distance filtering for browsing | EventBrowser, Filter |

**Methods**
| Name | Return | Description |
|---|---|---|
| captureJoinLocation(entrant: Entrant) | LatLng | Gets entrant join location |
| verifyGeolocation(event: Event, entrant: Entrant) | boolean | Checks that the geolocation parameters are followed |
| generateMap(event: Event) | Bitmap | Generate a map of where entrants joined from |

---

## Class: AuthenticationDeviceIdProvider

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Generate unique device IDs | Entrant |
| Associate accounts with device IDs | Entrant, Organizer |
| Reset or reassign IDs on logout | Entrant, Administrator |

**Methods**
| Name | Return | Description |
|---|---|---|
| getDeviceId() | String | Returns unique ID |
| reset() | void | Clears local binding |

---

## Class: ImageStorage

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Upload and update event posters | Event, Organizer |
| Delete images | Administrator |
| Provide poster URLs to event pages | Event |

**Methods**
| Name | Return | Description |
|---|---|---|
| upload(uri: Uri) | String | Returns cloud URL |
| delete(id: String) | void | Removes image |

---

## Class: CSVExportService

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Export enrolled entrants to CSV | Registration, Event |
| Deliver export file to organizer dashboard | Organizer |

**Methods**
| Name | Return | Description |
|---|---|---|
| export(event: Event) | File | Creates CSV file |

---

## Class: Policy

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Store and display policy text | Administrator |
| Flag policy violations | Administrator, Organizer |
| Support admin enforcement actions | Administrator |

**Methods**
| Name | Return | Description |
|---|---|---|
| flagViolation(entityId: String) | void | Marks entity |
| getPolicyText() | String | Returns content |

---

## Class: Repository (abstract)

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Provide CRUD operations for domain objects | Event, Profile, WaitingList, Invite, Registration, Notification |
| Handle Firestore upkeep | N/A |
| Validate and index domain objects | N/A |

**Methods**
| Name | Return | Description |
|---|---|---|
| create(object: T) | void | Inserts new record |
| read(id: String) | T | Retrieves object |
| update(object: T) | void | Saves edits |
| delete(id: String) | void | Removes object |

---

Last updated: October 20th, 2025  
