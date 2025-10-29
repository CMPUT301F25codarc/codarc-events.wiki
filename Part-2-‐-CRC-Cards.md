# CRC Cards — Event Lottery System App
---

## Class: Event

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Store event details and metadata | |
| Maintain poster for event pages | |
| Provide poster URLs to event pages |  |
| Maintain waiting list reference | EventWaitingList |
| Validate registration window | Schedule |
| Manage event lifecycle (open or close registration) | Organizer |
| Provide geolocation checks for entry rules | |
| Generate and provide QR code for sharing |  
| Facilitate Lottery for Entrants | Lottery Event | |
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
| Filter and sort events | Event |
| Hold user search preferences |  |
| Build event query constraints |  |
| Apply distance and location constraints |  |
| Reset or clear filters |  |
| Show availability based on registration window | |
| Show distance or map context |  |
| Navigate to event detail view | |
| Capture entrant join location | Entrant |
| Verify geolocation rules for event |  |
| Generate organizer map of entrant join locations |  |
| Provide distance filtering for browsing | |

---

## Class: EventWaitingList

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
| Join a waiting list for an event | EventWaitingList |
| Leave a waiting list for an event |  |
| Manage entrant profile and update information |  |
| Accept an invite | Event |
| Decline an invite |  |
| Receive notifications |  |
| Track device ID for authentication | |
| Scan event QR codes to join or view event |  |
| Generate unique device IDs |  |
| Associate account with device ID |  |

---

## Class: Organizer

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Create and edit events | Event |
| Configure registration period and rules | |
| Enable or disable geolocation requirement |  |
| Manage waiting list capacity |  |
| Upload visuals to event page |  |
| Send notifications to entrants | Entrant |
| Respect entrant notification opt-outs |  |
| Record delivery logs |  |

---

## Class: Administrator

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Remove events and profiles | |
| Remove images |  |
| Review notification logs | |
| Enforce and present policies |  |
| Respect entrant notification opt-outs | Entrant |
| Record delivery logs |  |

---

## Class: LotteryService

| **Responsibility** | **Collaborator(s)** |
|---|---|
| Randomly sample entrants for a round | EventWaitingList |
| Perform a lottery draw |  |
| Track selected entrants |  |
| Redraw replacements on cancellations |  |
| Log outcomes of draws |  |
| Send “won” and “not chosen” notifications | Entrant |

---

Last updated: October 29th, 2025