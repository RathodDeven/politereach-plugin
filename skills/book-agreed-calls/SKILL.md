---
name: book-agreed-calls
description: Make sure LinkedIn prospects who agreed to a call actually book it. Records who agreed, matches calendar bookings to prospects, notices cancelled or moved calls, sends nudges on the user's schedule (by default two, then a polite close) through PoliteReach, and after the call records whether it happened (no-show or call done) and offers the next follow-ups. Use when the user asks who agreed to a call, who booked, whether someone booked, to follow up on a booking link, how a call went or who did not show up, or to put booking follow-up on a schedule.
---

# Get agreed calls booked

PoliteReach stores the booking state, matches names, works out who is due and refuses anything over the limits. It reads no calendar and writes no text: you read the user's calendar through the user's own calendar connector and write every word.

**This follow-up owns everyone who agreed to a call**, from `li_track_booking` until they book or it closes them: nothing else chases them. `li_track_booking` ends every active follow-up chain on the person (any account of the team) in the same write (`chainsCanceled`, `chainNote`), so `li_cancel_chain` first is not needed; `li_create_followup_chain` refuses them while they are agreed. Someone only sent the link, who never agreed, is not chased here: their follow-up is a chain of draft steps (the `answer-replies` skill), each sent only after a calendar check. Ask first is the default ("The ask" in the user's outreach skill): the link goes only in the reply to a yes, so almost everyone holding it is owned here.

## First: what must be connected

1. **The PoliteReach connector** (`li_*` tools). Missing: use the `get-started` skill.
2. **A calendar connector in the same app**, for part B. Any of:
   - Google Calendar.
   - Microsoft 365 / Outlook calendar.
   - A Calendly or Cal.com connector that lists bookings.
   It needs its list-events and get-event (or search-events) tools, allowed to run. Check by loading them before part B.
   Missing: tell the user "To see who booked, connect your calendar (Google Calendar or Microsoft 365 / Outlook) in this app's connector settings, then ask again." Do part A meanwhile. Skip B and C: without the calendar you cannot rule out that someone already booked, and a nudge to them is wrong. Never guess.
3. **The booking link** on each account, for nudges: `booking.urls` in `li_list_accounts` (empty = no link). Missing: ask for it and set it with `li_set_booking_settings` on a yes.

PoliteReach never connects to the calendar. You pass it only each external attendee's name, email, event id, times and description.

## A. Who agreed but has not booked (no calendar needed)

1. Start with the agreements already tracked; these need no inbox scan. `li_bookings` with `status: "agreed"` is the full waiting list; `li_booking_due` lists only those whose check date has arrived. A row that says agreed but has a `calendarEventId` / `meetingStart`: trust the meeting and flag the mismatch.
2. Read the replies waiting on the user (`li_replies_to_answer` with `includeThread: true`) and their conversations from the last 30 days (`li_list_conversations`, `li_conversation_history`).
3. List everyone who agreed to a call, with their own words about when.
4. Before tracking anyone, search the calendar for them (part B tools): someone who already booked gets `li_mark_booked`, never `li_track_booking`, and no message. For each one the user approves: `li_track_booking` with `profileUrls`, `agreed: true`, their words as `agreedDayText`, and `agreedDate` (YYYY-MM-DD, their timezone) if they named a day. Say which chains it ended. "Not now, maybe next month" is not an agreement: no `li_track_booking`; that is `li_snooze_reply` with the date (`resumeSequence: true` to let their campaign sequence go on then) or a one-step chain with `sendAt` (the `answer-replies` skill).
5. Anyone not yet sent the booking link: draft a short reply with the plain link for the user's approval. PoliteReach adds the recipient's name to the link by itself.

## B. Match the calendar (needs the calendar connector)

No calendar tools loaded: say so with the message above and stop after part A. Never guess whether someone booked.

1. **Find bookings.** On the calendar the bookings land on, list events from 7 days ago to 30 days ahead. Keep booking-tool events (cal.com, Calendly, or the user's booking link in the organiser, description, location or title). Ignore meetings with only the user's own team.
2. **Match.** One `li_match_contacts` call with every external attendee: `name`, `email`, `eventId`, `startsAt`, `createdAt`, and the full `description`.
   - `match`: `li_mark_booked` with `calendarEventId` and `meetingStart`. A booked call is `meeting_booked`, never `won`. A new booking also ends their follow-up chains. Safe to repeat; a reply with `unchanged: true` was already recorded, so it is not news. The attendee's email is theirs: `li_set_contact_email` with it (skip the user's own team).
   - The tool refuses `createdAt` or `description`: the connector's tool list is stale. Pass the other fields and tell the user to reconnect PoliteReach.
   - `ambiguous`: mark nobody; list the candidates for the user.
   - `none`: ignore, unless the attendee gave only one name; then list it for the user. When the user says it is not from LinkedIn: `li_ignore_calendar_event` with its `eventId` (or their `email` for every booking by them).
   - `ignored`: marked not from LinkedIn earlier. Skip it; never report it.
3. **Cancelled or moved.** `li_bookings` from 7 days ago onward, compared with the calendar.
   - Gone or cancelled: `li_mark_booking_cancelled`.
   - New start time: `li_mark_booked` with the same event id and the new time.

## C. Nudge or close (only after part B ran)

1. `li_booking_due` (all accounts at once). Read `truncated` and `excluded`; never contact anyone excluded. `excluded.activeChain` counts people a follow-up chain owns: they are not listed; leave them to it. `excluded.wroteSince` are people owed an answer: a LinkedIn reply is in `li_replies_to_answer`, one by email or a call (`li_log_touch` in) is in `li_warm_due` as `they_wrote_last`. Drop rows from accounts the user did not ask you to cover.
2. Per row, from the messages it carries (`thread`):
   - `bookingLinkSentAt` is null: the link never went out. Send it with one line, not a reminder about it.
   - `nudge`: one line pointing back to what they said about the call ("you mentioned thursday for a call"). If a message of ours after their last one already has the link, point to it ("can you grab a slot from the link above?") and never paste it again; otherwise the plain booking link on its own line, no full stop after it. Never add `?name=` or any parameter (PoliteReach adds their name), never a short or redirect link. Never propose a time, never pitch.
   - `close`: one line, no link, e.g. "Should I close this off, or still want a slot this week?" in the tone of the thread.
   - Read the whole thread first: each nudge is a natural next line in THIS conversation, easy to answer with a word or a click. A later nudge never repeats an earlier nudge's wording or angle (the first points to the day they named, a second offers an easy out on timing, a third is the shortest).
   - Max two short lines, no exclamation marks, no emojis, no "just checking in".
   - Greet with the row's `firstName` (already case-fixed). A name typed from elsewhere in all capitals or all lowercase gets normal capitals; a mixed-case one ("McDonald") stays as written.
3. If the thread shows they already booked, mark booked instead. If they changed their mind, skip and tell the user.
4. Right before sending, search the calendar once more for each person (full name, then first name + company): people book minutes after they are listed. Booked → `li_mark_booked`, send nothing.
5. Send from no named account: each nudge or close goes from the account its booking row is on (`accountId`), even when the person is on another account too.
6. Show the drafts. On a yes (or under a scheduled task's send mode): `li_send_reply` with `confirmSend: true`, `calendarChecked: true` and `replies`, `bookingNudge: true` for nudges, a separate call with `bookingClose: true` for closes. A refusal names its reason: relay it, never work around it, never retry that person; resend the other rows once. A batch cannot mix nudges and closes. A returned job id means queued.

## D. After the call (needs the calendar connector)

1. `li_bookings` with `status: "booked"`, from 7 days ago to now: calls whose start has passed. Skip anyone already given `no_show`, `call_done` or a later stage (`li_contact_dossier` shows it).
2. Per call:
   - Gone or cancelled on the calendar: part B, `li_mark_booking_cancelled`.
   - The calendar or booking tool marks them a no-show (Calendly and Cal.com can): `li_set_stage` `no_show` (`source: "routine"` in a scheduled task).
   - Otherwise ask the user how it went: `no_show`, or `call_done` with `note` (what was agreed), `nextStep`, `owner` and `dueDate` (YYYY-MM-DD). Set it with `li_set_stage`.
3. For `no_show`, search the calendar for a new booking first: rebooked = `li_mark_booked`, no chain. Otherwise offer that stage's chain from the user's outreach skill (`references/stage-templates.md`), written for this person: `li_create_followup_chain` with `stage` set (a booked person is accepted only for an after-call stage: `no_show`, `call_done`, `proposal_sent`, `invited_not_activated`, `trial`), preview, then `confirmChain: true` on their yes. Defaults when the skill has none: `no_show` a rebook offer (ask to pick a new time, no link: the link goes in the reply to their yes) 1 day after our last message and a close 4 days after that (`delayDays` 1, 4), sent by itself; `call_done` and `proposal_sent` drafted for the user. The `keep-warm-leads` skill has the rules. Report each chain on one line: name, account, step due dates.
4. A deal agreed on the call is `li_mark_outcome` `won`; the call alone is never `won`.

## Settings

Per account: `li_set_booking_settings`. Current values are in `li_list_accounts` (`booking`).

- `bookingUrls`: the booking links this account sends. Any outgoing message holding one marks the link as sent.
- `nudgeScheduleDays` [2, 5, 10]: each number is days after OUR previous message (the link, then each nudge). The last one is the close; the rest are nudges. [2, 5, 10] = a nudge 2 days after the link, another 5 days after that, a close 10 days after the second nudge. 1 to 4 numbers, each 1 to 30, never shrinking. [3] = no nudge, a close after 3 days. When they named a day for the call, the first check is never later than 09:00 their time the day before.
- `cancelRecheckHours`: how long after a cancelled call to check again.
- `prefillName`: PoliteReach adds the recipient's name to the link. Write the plain link.
- `attendanceCheck` (off by default) and `attendanceText`: about an hour before a BOOKED call, PoliteReach itself sends one short LinkedIn message asking them to confirm they are joining, in the user's words (`{first}` and `{time}` filled in). It uses the start you recorded with `li_mark_booked`, so a moved call needs `li_mark_booked` with the new start (the check follows it) and a cancelled one `li_mark_booking_cancelled`. It is not sent when they wrote after the call was booked or moved (answer them), it was booked or moved under 70 minutes before it starts, the verdict changed, they are on the do-not-contact list, or it is under 15 minutes away. A paused account does not send it; a send hold only delays it. A call recorded with `li_mark_outcome meeting_booked` has no time, so it gets none: use `li_mark_booked`. This routine never sends anything around the call time itself: no reminder, no meeting link, no "waiting for you". `li_bookings` shows each call's `attendanceCheck`. Chosen once at setup (the `get-started` and `outreach-skill-builder` skills).

`maxNudges`, `closeAfterDays` and `firstNudgeHours` are gone: `nudgeScheduleDays` replaces all three.

## Put it on a schedule

Follow `references/scheduled-task.md`.
