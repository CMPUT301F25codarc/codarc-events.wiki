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

---

## Class: EventBrowser

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Display available events | EventRepository |
| Filter and sort events | Filter |
| Show availability based on registration window | Event, Schedule |
| Show distance or map context | GeolocationService |
| Navigate to event detail view | Event |

---

## Class: Filter

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Hold user search preferences | N/A |
| Build event query constraints | EventRepository |
| Apply distance and location constraints | GeolocationService |
| Reset or clear filters | N/A |

---

## Class: Schedule

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Manage registration start and end | Event |
| Validate registration window is active | Event |
| Provide remaining time until close | Event |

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

---

## Class: Administrator

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Remove events and profiles | EventRepository, ProfileRepository |
| Remove images | ImageStorage |
| Review notification logs | NotificationLog |
| Enforce and present policies | Policy |

---

## Class: WaitingList

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Track entrants who joined | Entrant |
| Enforce optional capacity limit | Organizer |
| Provide entrant pool to lottery | LotteryService, SelectionRound |
| Provide geolocation data to organizer | GeolocationService, Organizer |
| Upkeep waiting list state | WaitingListRepository, EventRepository |

---

## Class: SelectionRound

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Represent a single lottery draw | LotteryService, Event |
| Track selected entrants | WaitingList |
| Redraw replacements on cancellations | Registration, Invite |

---

## Class: Invite

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Represent invitation with status | Entrant, Event |
| Handle expiry logic | Registration |
| Notify entrant about invitation updates | Notification |
| Upkeep invitation state | InviteRepository |

---

## Class: Registration

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Confirm selected entrants | Invite, Event |
| Process cancellations and replacements | SelectionRound |
| Produce final enrolled list for export to CSV | CSVExportService |
| Upkeep registration state | RegistrationRepository |

---

## Class: LotteryService

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Randomly sample entrants for a round | WaitingList, SelectionRound |
| Log outcomes of draws | NotificationLog |
| Trigger notifications to winners | Notification |

---

## Class: Notification

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Send “won” and “not chosen” notifications | Entrant, Organizer |
| Respect entrant opt-outs | Entrant |
| Record delivery logs | NotificationLog |
| Notify about invite status changes | Invite |

---

## Class: NotificationLog

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Store notification data | Notification |
| Provide logs for review | Administrator |

---

## Class: QRCodeService

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Generate QR code for event | Event |
| Decode scanned data to event | Event |
| Route scan to event page or join process | EventBrowser, WaitingList |

---

## Class: GeolocationService

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Capture entrant join location | Entrant, WaitingList |
| Verify geolocation rules for event | Event, Organizer |
| Generate organizer map of entrant join locations | Event, WaitingList |
| Provide distance filtering for browsing | EventBrowser, Filter |

---

## Class: AuthenticationDeviceIdProvider

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Generate unique device IDs | Entrant |
| Associate accounts with device IDs | Entrant, Organizer |
| Reset or reassign IDs on logout | Entrant, Administrator |

---

## Class: ImageStorage

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Upload and update event posters | Event, Organizer |
| Delete images | Administrator |
| Provide poster URLs to event pages | Event |

---

## Class: CSVExportService

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Export enrolled entrants to CSV | Registration, Event |
| Deliver export file to organizer dashboard | Organizer |

---

## Class: Policy

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Store and display policy text | Administrator |
| Flag policy violations | Administrator, Organizer |
| Support admin enforcement actions | Administrator |

---

## Class: Repository (abstract)

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Provide CRUD operations for domain objects | Event, Profile, WaitingList, Invite, Registration, Notification |
| Handle Firestore upkeep | N/A |
| Validate and index domain objects | N/A |

---

Last updated: October 20th, 2025