# CRC Cards — Event Lottery System App
---

## Class: Event

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Store event details and metadata | Organizer  |
| Maintain poster for event pages | LotteryService |
| Provide poster URLs to event pages |  |
| Maintain waiting list reference | |
| Validate registration window | |
| Manage event lifecycle (open or close registration) | |
| Provide geolocation checks for entry rules | |
| Generate and provide QR code for sharing |  
| Facilitate Lottery for Entrants | |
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
| Generate QR code for event |  |

## Class: EventBrowserActivity

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Display available events | EventRepository |
| Filter and sort events | Event |
| Hold user search preferences | Entrant |
| Build event query constraints |  |
| Apply distance and location constraints |  |
| Reset or clear filters |  |
| Show availability based on registration window | |
| Show distance or map context |  |
| Navigate to event detail view | |
| Capture entrant join location |  |
| Verify geolocation rules for event |  |
| Generate organizer map of entrant join locations |  |
| Provide distance filtering for browsing | |

---

## Class: EventDB

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Track entrants who joined | Entrant |
| Enforce optional capacity limit based on Organizer request | Organizer |
| Provide entrant pool to lottery | LotteryService |
| Provide geolocation data to organizer | |
| Upkeep waiting list state |  |

## Class: Entrant

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Manage profile data and preferences in memory | EntrantDB |
| Authenticate using stored device ID |  |
| Scan event QR codes to join or view events |  |

---

## Class: EntrantActivity

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Join or leave a waiting list for an event | EventWaitingList |
| Accept or decline invitations | Event |
| Receive and view notifications | UserProfileActivity |
| Update user profile information |  |

## Class: EntrantDB

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Maintain entrant profiles and device IDs | Entrant |
| Maintain event participation history | EventDB |
| Store and update entrant invitation status | Event |
| Fetch entrant data for profile screen | UserProfileActivity |
| Generate unique device IDs for new entrants |  |
| Provide CRUD operations for entrant records |  |

---

## Class: UserProfileActivity

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Display entrant profile information | EntrantDB |
| Allow editing of user details | Entrant |
| Handle profile picture upload and updates |  |
| Sync updated profile data to database |  |
| Display entrant’s joined or past events |  |
| Manage logout, password reset, or account deletion |  |
| Provide UI feedback for profile operations |  |

---

## Class: Organizer

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Manage waiting list capacity | EventDB |
| Send notifications to entrants | Entrant |
| Respect entrant notification opt-outs |  |
| Record delivery logs |  |

## Class: OrganizerActivity

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Create and edit events | Event |
| Configure registration period and rules |  |
| Enable or disable geolocation requirement | |
| Upload visuals to event page |  |

## Class: OrganizerDB
| **Responsibility** | **Collaborator(s)** |
|---|---|
| Store events | Event |
| Store delivery logs |  |


## Class: Administrator

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Enforce and present policies | Entrant |
| Respect entrant notification opt-outs |  |
| Record delivery logs |  |

---

## Class: AdministratorActivity

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Remove events and profiles | |
| Remove images |  |
| Review notification logs | |

## Class: LotteryService

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Randomly sample entrants for a round | EventWaitingList |
| Perform a lottery draw | Entrant |
| Track selected entrants |  |
| Redraw replacements on cancellations |  |
| Log outcomes of draws |  |
| Send “won” and “not chosen” notifications |  |

---

## Class: QRCodeScannerActivity
|---|---|
| **Responsibility** | **Collaborator(s)** |
| Decode scanned data to event |  |
| Route scan to event page or join process |  |

## Class: AdministratorActivity

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Remove events and profiles | |
| Remove images |  |
| Review notification logs | |

Last updated: October 29th, 2025