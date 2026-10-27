# Product Requirements

## Product purpose

SquadSync is a social-event discovery app: **Tinder for social events**. Users discover nearby activities through swipeable event cards and meet people who share their interests and availability. Private friend groups are a secondary use case.

The product distinguishes between expressing interest in an event and committing to attend it.

## Core user journey

1. Create an account, choose a city or approximate location, and add interests.
2. Optionally provide weekly availability, including a time zone.
3. Browse nearby event cards filtered by location, interests, schedule, distance, and category.
4. Swipe right to save an event or left to skip it. Buttons provide the same actions without gestures.
5. Open a saved event and join while it has capacity and before its attendance deadline.
6. Chat with the organizer and confirmed participants.
7. See whether the event is confirmed or cancelled when its deadline is reached.
8. Attend a confirmed event or view its visible cancellation status.

## MVP scope

The intended MVP should support:

- Account creation, sign-in, sign-out, and protected actions.
- Profiles with display name, bio, interests, and matching location.
- Publicly safe profile information; home addresses and private location details are never exposed.
- Optional weekly availability with time zones and windows that can cross midnight.
- Discovery and swipe interactions for nearby events.
- Event creation, editing, cancellation, joining, and leaving.
- Capacity enforcement, including simultaneous join attempts and duplicate-join prevention.
- Minimum attendance and an attendance deadline.
- Event chat for the organizer and currently joined participants.
- Saved, joined, and created event views.
- Identity-verification status display, with the provider and retention policy agreed before implementation.
- Personalized recommendations with explicit rule-based filters and a documented fallback.

These are product requirements, not a claim that the current repository implements them end to end. At verified commit `aac95e2`, most domain workflows remain in the browser demo or in scaffold services.

## Event lifecycle

Every event starts as **Pending**. At its attendance deadline:

- It becomes **Confirmed** when minimum attendance is met.
- It becomes **Cancelled** when minimum attendance is not met.

The organizer counts toward minimum attendance and capacity when attending. For the MVP, if withdrawals reduce a confirmed event below its minimum before the event starts, the event is cancelled and the status is shown to participants.

## Product rules

- A right swipe expresses interest; it does not join the event.
- Joining is allowed only before the deadline and while capacity remains.
- A user can join an event only once.
- Full, cancelled, and past events reject new joins.
- Leaving removes the attendance and frees the space.
- Capacity must remain correct when multiple users join at the same time.
- Event chat is available only to the organizer and joined participants.
- Leaving an event revokes further chat access; participants can still view cancellation details after cancellation.
- Distance and schedule eligibility are explicit rules, even when recommendations are AI-assisted.
- If a user has not supplied availability, the app explains that recommendations are not schedule-filtered.
- Event times are stored consistently and displayed in the viewer's time zone.
- Public-venue locations are used for MVP events. Home addresses are not shown on profiles.
- Blocking prevents further direct contact. Shared-event behavior must be defined before launch.
- Cancelled, past, and otherwise ineligible events are excluded from recommendations.

## Core data entities

| Entity | Purpose |
|---|---|
| User / Profile | Account, public profile, matching location, and verification state |
| Interest | A discoverable interest or activity category |
| UserInterest | Relationship between a user and an interest |
| AvailabilityWindow | Weekly availability, time zone, and cross-midnight handling |
| Event | Activity details, venue, schedule, capacity, minimum attendance, deadline, and status |
| Swipe | A user's saved or skipped relationship to an event |
| Attendance | A user's explicit commitment to an event |
| Message | Persistent event-chat message with sender and timestamp |
| Report | Safety or moderation report |
| Block | Direct-contact restriction between users |

## User stories

### Required

- **US-01 — Create an account:** Sign up with valid details, provide a city or approximate area, and receive clear errors for invalid or duplicate credentials.
- **US-02 — Sign in:** Authenticate securely and protect account actions from unauthenticated access.
- **US-03 — Manage my profile:** Update display name, bio, interests, and matching location while keeping private matching information separate from public profile information.
- **US-04 — Verify my identity:** Show not-started, pending, verified, and unsuccessful states. Users cannot set their own verified status.
- **US-06 — Browse and swipe events:** See activity, type, time, location, and available spaces; swipe or use buttons; filter by distance and category; exclude past and cancelled events.
- **US-07 — Create an event:** Provide title, type, start/end time, location, and capacity. Only the organizer can edit or cancel the event.
- **US-08 — Join or leave an event:** Explicitly join or leave, with duplicate prevention, transactional capacity enforcement, and correct rejection of unavailable events.
- **US-09 — Chat with participants:** Let the organizer and joined participants read and send persistent messages; deny access to everyone else.
- **US-10 — Receive recommendations:** Use agreed user and event data, return real stored event IDs, exclude ineligible events, and provide a relevant fallback when history or the model is unavailable.

### Supporting

- **US-05 — Set availability:** Add, edit, and remove time-zone-aware weekly windows; match against the full event duration.
- **US-11 — View my events:** Group saved, joined, and created events, show their status, and expose only permitted actions.

## Current demo behavior

The current browser demo includes seeded Calgary-area squads, events, venues, profiles, availability, voting, final plans, calendar export, and chat. The demo login is `admin / password`. New demo accounts and demo changes are stored in the current browser only and can be reset from the profile page.

The UI still uses the local demo store for much of this functionality. The PostgreSQL-backed auth service and scaffolded domain APIs have not replaced the demo store yet.

## MVP demonstration scenario

1. User A creates a nearby soccer event with a minimum attendance of 3 and capacity of 4, including the organizer.
2. Users B and C discover it through location, interests, and availability, swipe right, and join.
3. The participants coordinate through event chat.
4. At the deadline, the event becomes confirmed because three people are attending.
5. A second event without enough participants becomes cancelled at its deadline.
6. A full event rejects another join attempt.
7. A user who has reached the active-event creation limit cannot create another active event.

## Open decisions before development

- What identity-verification provider, data-retention policy, and user actions are required?
- What behavior should blocking have when two blocked users share an event?
- What is the exact active-event creation limit and how is it communicated?
- Which fields and signals are used by the recommendation system, and how will it be evaluated against a simple filtering baseline?
- What is included in the initial release versus future extensions?

## Suggested next steps

1. Review and approve the rules and acceptance criteria.
2. Resolve the open decisions, especially verification, blocking, creation limits, and recommendation behavior.
3. Turn the required user stories into implementation tickets.
4. Define the event state machine and concurrency behavior for joins and withdrawals.
5. Build the MVP demonstration flow end to end.

## Future extensions

Notifications; active-event creation limits; organizer-controlled conditions; invite-only friend groups; group polls; interest-based communities; trending events; maps; and attendance achievements.
