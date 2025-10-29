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
| Maintain poster for event pages | |
| Provide poster URLs to event pages |  |
| Maintain waiting list reference | WaitingList |
| Validate registration window | Schedule |
| Manage event lifecycle (open or close registration) | Organizer |
| Provide geolocation checks for entry rules | GeolocationService |
| Generate and provide QR code for sharing | QRCodeService |
| Participate in selection rounds | SelectionRound |
| Give out invitation with status |  |
| Handle invite expiry logic |  |
| Notify entrant about invitation updates |  |
| Upkeep invitation state |  |
| Manage registration start and end |  |
| Validate registration window is active |  |
| Provide remaining time until close |  |
| Confirm selected entrants | |
| Process cancellations and replacements |  |
| Upkeep registration state |  |
| Produce final enrolled list for export to CSV | |
| Export the final enrolled list as CSV | |
| Generate QR code for event | Event |
| Decode scanned data to event | Event |
| Route scan to event page or join process |  |


## Class: EventBrowser

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Display available events | EventRepository |
| Filter and sort events |  |
| Hold user search preferences |  |
| Build event query constraints |  |
| Apply distance and location constraints |  |
| Reset or clear filters |  |
| Show availability based on registration window | Event |
| Show distance or map context |  |
| Navigate to event detail view | Event |
| Capture entrant join location | Entrant |
| Verify geolocation rules for event | Event |
| Generate organizer map of entrant join locations | Event |
| Provide distance filtering for browsing | |

---

## Class: EventWaitingList

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Track entrants who joined | Entrant |
| Enforce optional capacity limit based on Organizer request | Organizer |
| Provide entrant pool to lottery | LotteryService |
| Provide geolocation data to organizer | Organizer |
| Upkeep waiting list state |  |

## Class: Entrant

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Join a waiting list for an event | WaitingList, Event |
| Leave a waiting list for an event | WaitingList, Event |
| Manage entrant profile and update information |  |
| Accept an invite | Event |
| Decline an invite | Event |
| Receive notifications |  |
| Track device ID for authentication | AuthenticationDeviceIdProvider |
| Scan event QR codes to join or view event |  Event |
| Generate unique device IDs |  |
| Associate account with device ID |  |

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
| Send notifications to entrants |  |
| Respect entrant notification opt-outs | Entrant |
| Record delivery logs |  |

---

## Class: Administrator

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Remove events and profiles | EventRepository, ProfileRepository |
| Remove images |  |
| Review notification logs | |
| Enforce and present policies |  |
| Respect entrant notification opt-outs | Entrant |
| Record delivery logs |  |

---

## Class: LotteryService

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Randomly sample entrants for a round | WaitingList, SelectionRound |
| Perform a lottery draw |  |
| Track selected entrants |  |
| Redraw replacements on cancellations |  |
| Log outcomes of draws |  |
| Send “won” and “not chosen” notifications | Entrant |

---

Last updated: October 29th, 2025