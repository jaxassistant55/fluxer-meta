# Events Calendar Mobile Design Packet

Design submission for fluxerapp/fluxer-meta#3, with the related safety/admin requirements from #20 called out where they affect the calendar flow.

## Files

- `events-calendar-design-board.html` contains inspectable mobile-first mockups plus desktop/admin reference screens.
- This README records the state model, mobile flow decisions, and implementation handoff.

## Scope Covered

- Community calendar channel on mobile with month and agenda views.
- Event detail bottom sheet with local time, creator, description, location, attendees, RSVP, export, and event status.
- Event creation/editing sheet with start/end time, location, repeat schedule, optional password, and temporary guest access.
- My Journal personal calendar for subscribed events across communities.
- External event link states before, during, and after the event window.
- Admin calendar/event browsing with image scan state, temporary accounts, edit history, and audit links.

## UX Decisions

- The calendar channel sits above normal rooms and opens to a combined month strip plus agenda list on mobile.
- The event detail sheet is the primary mobile interaction pattern; full-page navigation is reserved for external invite links.
- RSVP is a toggle button that immediately updates attendee avatars and notification reminders.
- Ongoing events make their location button active; future events show a disabled start-time state; ended events are muted and read-only.
- Event creation keeps repeat, password, and temporary guest access grouped as advanced settings so normal community events stay quick to create.
- My Journal uses the same event cards but groups by community so users can manage all subscribed events without revisiting each community.
- Temporary accounts are always visibly marked in client and admin surfaces.

## State Model

```text
Calendar
  id
  community_id optional
  owner_user_id optional
  type: community | personal
  visibility_channel_id

Event
  id
  calendar_id
  creator_user_id
  name
  description
  location_type: voice_channel | link_channel | external_url
  location_id_or_url
  starts_at
  ends_at
  repeat_rule optional
  password_required_for_guests
  external_export_enabled
  image_attachment_id optional
  safety_scan_state: pending | clear | blocked
  state: scheduled | ongoing | ended | cancelled

Event attendee
  event_id
  user_id
  attendance: going | not_going
  reminder_offsets_minutes: [60, 5]

Temporary guest
  event_id
  guest_id
  username
  expires_at
  status: waiting | active | expired
```

## Implementation Notes

- Community event visibility should follow `view_channel` on the event location.
- Creating and managing events should use separate `create_event` and `manage_event` permissions.
- Bots should be allowed to create, edit, subscribe, and delete events through the same permission checks as users.
- Export links should expose only the event fields needed for external calendar clients.
- Temporary guests should receive access only to the linked voice channel and only during the event window.
- Password-protected VC access should affect temporary guests only; existing authorized community members should not need the password.
- Calendar images must pass NSFW/CSAM scanning before they appear in event cards, admin browse views, or external pages.

## Review Checklist

- Mobile design covers subscribe, create, edit, export, ongoing, ended, and personal-calendar states.
- External link flow covers before-event, active-event, and ended-event states.
- Admin view surfaces calendar events, scan status, temporary accounts, creator, editors, and edit history.
- The design can be implemented without introducing forums, task boards, or unrelated scheduling features.
