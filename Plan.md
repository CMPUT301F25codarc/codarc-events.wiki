# Lean Implementation Plan (Aligned to CRC and User Stories)

This plan keeps the structure simple and “good enough” for a student project. It aligns directly with `Desc/crc.md` and implements `part 3/user_stories/user_stories.md` with minimal ceremony.

---

## Minimal Project Structure
- activities/ and fragments/: Screens with click handlers and basic state
- data/: Lightweight Firestore helpers
  - `EventDB` (events + waitlist subcollection)
  - `EntrantDB` (entrant profiles/device identity mirror)
- models/: Plain POJOs (Event, Entrant, WaitlistEntry, Draw/Invitation if needed)
- utils/: Only cross-cutting helpers (QRCodeUtils, DateTimeUtils) – optional

No services/DI layer. Small validations live next to the UI that needs them. Extract only if reused 3+ times.

---

## CRC → Code Mapping (practical)
- Event → `models/Event`
- EventDB → `data/EventDB`
- Entrant → `models/Entrant`
- EntrantDB → `data/EntrantDB`
- EntrantActivity / OrganizerActivity → concrete screens in `activities/`
- LotteryService → simple selection functions placed in `activities/DrawActivity` or `data/EventDB`

---

## Key Screens and Data Hooks
- Entrant
- `LandingActivity` → initializes device identity, routes to Event Browser
- `EventBrowserActivity` → `EventDB.getAllEvents()`
- `EventDetailsActivity` → `EventDB.getEvent()`, `joinWaitlist()`, `leaveWaitlist()`
- `QRScannerActivity` → opens details by eventId
- `InvitationActivity` → confirm/decline via `EventDB.updateInviteStatus()`
- Organizer
- `CreateEventActivity` → `EventDB.createEvent()`
- `EntrantListActivity` → `EventDB.getWaitlist(eventId)`
- `DrawActivity` → random sample + `EventDB.markInvited()`
- `FinalEnrolledActivity` → `EventDB.getConfirmed(eventId)`

---

## Minimal Data Helpers (signatures only)
```java
class EventDB {
  // events
  void createEvent(Event e, Callback<Event> cb);
  void getEvent(String eventId, Callback<Event> cb);
  void getAllEvents(Callback<List<Event>> cb);

  // waitlist
  void joinWaitlist(String eventId, String deviceId, Callback<Void> cb);
  void leaveWaitlist(String eventId, String deviceId, Callback<Void> cb);
  void getWaitlist(String eventId, Callback<List<WaitlistEntry>> cb);

  // draw/invitations
  void markInvited(String eventId, List<String> entrantIds, Callback<Void> cb);
  void updateInviteStatus(String eventId, String deviceId, String status, Callback<Void> cb);

  // final
  void getConfirmed(String eventId, Callback<List<WaitlistEntry>> cb);
}

class EntrantDB {
  void getOrCreateEntrant(String deviceId, Callback<Entrant> cb);
  void updateEntrant(Entrant e, Callback<Entrant> cb);
}
```

---

## Simple Validation Rules (inline)
- Registration window: `now` within `[start, end]` before allowing join
- Capacity: if `maxCapacity` set, disallow when reached
- Duplicate join: joining twice does nothing (idempotent)

Place these checks inside the click handler in `EventDetailsActivity` before calling `EventDB.joinWaitlist()`.

---

## Staging Plan (lean)

### Stage 0 – Foundations
- Device ID via SharedPreferences
- `models/` POJOs
- `EventData`, `EntrantData` class files (no heavy abstractions)
- Landing page → identity + route to Event Browser
- Event list/details skeleton + navigation + QR scanner shell

Exit: App opens list → details (via list or QR).

User stories in this stage:
- ~01.06.01 Entrant Device Identification~
- ~01.01.03 Entrant View Event List (UI shell only)~
- 01.05.01 Entrant View Event via QR (Postponed until after 02.01.01)

Files to create/modify:
- Java
  - app/src/main/java/.../data/EventDB.java (create)
  - app/src/main/java/.../data/EntrantDB.java (create)
  - app/src/main/java/.../models/Event.java (fields to be added later)
  - app/src/main/java/.../models/Entrant.java (fields to be added later)
  - app/src/main/java/.../models/WaitlistEntry.java (fields to be added later)
  - app/src/main/java/.../activities/LandingActivity.java (launcher, identity)
  - app/src/main/java/.../activities/EventBrowserActivity.java (create, shell)
  - app/src/main/java/.../activities/EventDetailsActivity.java (create, shell)
  - app/src/main/java/.../activities/QRScannerActivity.java (create, shell)
  - app/src/main/java/.../Identity.java (deviceId via SharedPreferences)
- Layout
  - res/layout/activity_landing.xml
  - res/layout/activity_event_browser.xml (shell)
  - res/layout/activity_event_details.xml (shell)
  - res/layout/activity_qr_scanner.xml (shell)

### Stage 1 – Entrant Join/Leave
- Implement `getAllEvents`, `getEvent`
- Join/Leave buttons on details with simple validation

Exit: Entrant can join/leave; UI reflects state.

User stories in this stage:
- ~01.01.03 Entrant View Event List~
- ~01.05.02 Entrant Sign Up from Event Details~
- 01.01.01 Entrant Join Waiting List
- 01.01.02 Entrant Leave Waiting List

Files to create/modify:
- Java
  - app/src/main/java/.../data/EventDB.java
    - getAllEvents(), getEvent(), joinWaitlist(), leaveWaitlist()
  - app/src/main/java/.../activities/EventBrowserActivity.java (bind list)
  - app/src/main/java/.../activities/EventDetailsActivity.java (join/leave clicks, inline validation)
- Layout
  - res/layout/item_event.xml (event row)
  - res/layout/activity_event_details.xml (add Join/Leave buttons)

### Stage 2 – Organizer Basics
- Create event screen → Firestore write
- Entrant list screen → live waitlist

Exit: Organizer can create event and see list.

User stories in this stage:
- 02.01.01 Organizer Create Event and Generate QR Code (QR file/link only; generator optional)
- 02.01.04 Organizer Set Registration Period
- 02.03.01 Organizer Limit Entrant Count (enforced in join path)
- 02.02.01 Organizer View Entrant List

Files to create/modify:
- Java
  - app/src/main/java/.../activities/CreateEventActivity.java (form + write)
  - app/src/main/java/.../activities/EntrantListActivity.java (list waitlist)
  - app/src/main/java/.../data/EventDB.java
    - createEvent(), getWaitlist(eventId)
  - app/src/main/java/.../utils/QRCodeUtils.java (optional encode(eventId) only)
- Layout
  - res/layout/activity_create_event.xml
  - res/layout/activity_entrant_list.xml
  - res/layout/item_entrant.xml

### Stage 3 – Draw and Invitations
- Simple random selection in `DrawActivity`
- Persist invited status; in-app notification list or badge (no push required)
- Accept/Decline screen updates status

Exit: Full invite loop works (invite → accept/decline).

User stories in this stage:
- 02.05.02 Organizer Sample Attendees
- 02.05.01 Organizer Notify Chosen Entrants (in-app list/badge)
- 01.04.05 Entrant View Lottery Criteria (static text)
- 01.04.02 Entrant Accept Invitation
- 01.04.03 Entrant Decline Invitation
- 02.06.01 Organizer View Chosen Entrants

Files to create/modify:
- Java
  - app/src/main/java/.../activities/DrawActivity.java (random sample + write invited)
  - app/src/main/java/.../activities/InvitationActivity.java (accept/decline)
  - app/src/main/java/.../activities/ChosenEntrantsActivity.java (list invited + status)
  - app/src/main/java/.../fragments/LotteryInfoFragment.java (static content)
  - app/src/main/java/.../data/EventDB.java
    - markInvited(), updateInviteStatus(), getInvited(eventId)
- Layout
  - res/layout/activity_draw.xml
  - res/layout/activity_invitation.xml
  - res/layout/activity_chosen_entrants.xml
  - res/layout/item_chosen_entrant.xml
  - res/layout/fragment_lottery_info.xml

### Stage 4 – Replacement and Final List
- Redraw replacement when declined
- Final enrolled view (CONFIRMED)

Exit: Final list view ready for demo.

User stories in this stage:
- 02.05.03 Organizer Draw Replacement Entrant
- 02.06.03 Organizer View Final Enrolled Entrants

Files to create/modify:
- Java
  - app/src/main/java/.../activities/FinalEnrolledActivity.java
  - app/src/main/java/.../data/EventDB.java
    - replaceOne(eventId), getConfirmed(eventId)
- Layout
  - res/layout/activity_final_enrolled.xml
  - res/layout/item_final_entrant.xml

---

## Definition of Done (per stage)
- Screen renders without crashes on device/emulator
- Buttons perform the expected Firestore read/write
- Basic empty/loading/error states
- Demo script updated for that stage

This is enough to implement `user_stories.md` and match the CRC without over-engineering.
