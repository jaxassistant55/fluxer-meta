# Threads Design Packet

Design submission for fluxerapp/fluxer-meta#5.

## Files

- `threads-design-board.html` contains inspectable desktop, mobile, and admin mockups for the threads MVP.
- This README records the implementation handoff, state model, and review checklist.

## Scope Covered

- Desktop thread creation from message hover/context menu.
- Desktop thread preview card below the parent message.
- Joined thread placement under the parent channel in the channel list.
- Thread top bar treatment using the thread icon in place of the channel marker.
- Channel-level thread list dropdown with open, closed, archived, join, reopen, and manage states.
- Mobile long-press entry point, thread creation sheet, mobile thread preview card, and mobile thread view.
- Instance admin message tools and community channel tree treatment for threads.

## UX Decisions

- Threads behave like sub-channels, but their discovery starts from the parent message and the parent channel top bar.
- The in-channel thread preview is intentionally compact: name, last message, last author, timestamp, member count, and state badge.
- Previewed-but-not-joined threads appear temporarily in the channel list with a `Preview` badge.
- Joined threads remain under the parent channel until closed or archived. Closed threads can still be reopened by normal members; archived threads require manage-channel permission.
- The mobile design uses bottom sheets for message actions and thread creation so the parent message remains visible.
- Admin tools accept either `ChannelID` or `ThreadID`; when a thread is detected, the browse action and metadata switch to thread-specific labels.

## State Model

```text
Thread
  id
  parent_channel_id
  starter_message_id optional
  name
  creator_user_id
  creator_username_snapshot
  state: open | closed | archived
  created_at
  last_message_at
  last_message_preview
  last_message_author

Thread membership
  user_id
  thread_id
  mode: joined | previewing
  joined_at
  last_read_message_id
```

## Implementation Notes

- Route shape: `/channels/:communityId/:channelId/:threadId?/:messageId?`.
- Message rows need `thread_id` and `thread_name` when a message starts or belongs to a thread.
- Channel rows need parent channel, thread id/name, creator id/name snapshot, and thread state.
- Permission checks should reuse parent channel permissions.
- Bots should receive thread lifecycle events: `THREAD_CREATE`, `THREAD_UPDATE`, `THREAD_DELETE`, `THREAD_MEMBER_JOIN`, and `THREAD_MEMBER_LEAVE`.
- Do not expose thread actions in UI if the current role lacks permission; still enforce every action server-side.
- Thread previews should render from existing message data so closed and archived threads remain browsable.

## Review Checklist

- Desktop and mobile both show creation, discovery, joining, leaving, and management paths.
- Existing industry behavior is preserved: threads are sub-channels, not forums.
- Archived thread reopening is restricted to manage-channel users.
- Instance-level admin tools can browse threads and display parent-channel/community/user links.
- The design does not require a full redesign of channels, messages, or the admin panel.
