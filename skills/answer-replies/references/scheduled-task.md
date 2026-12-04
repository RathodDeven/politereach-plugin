# Scheduled task: LinkedIn replies

Create nothing until the user has answered part 1.

The task writes with the user's outreach skill, named "(company)-politereach-skill". Find it among their skills first. If theirs has another name, ask which one it is and use that name. If they have none, offer to build it first (the `outreach-skill-builder` skill, or `li_setup_guide` step `outreach_skill`) and stop.

## Part 1: ask first

If this app has a tool for asking a question with options to pick, ask each question with it (the default first; the user can always type their own answer). Otherwise ask in one message, numbered, defaults in brackets, so the user can answer "defaults". If their outreach skill already answers one, say what you took from it. Ask their timezone if unknown.

1. Which PoliteReach accounts should it cover? Use the names from `li_list_accounts`. [all of them]
2. Send or draft? Send: it answers the clear replies itself, starts the follow-ups for every thread it leaves open (from your skill's "Follow-up after our reply"), and flags the rest. Draft: it writes every reply and its follow-ups and sends nothing. [draft]
3. What must always come to you instead of being answered? [pricing beyond what your skill allows, contracts, NDAs, invoices, anything legal]
4. What do you ask people for when the conversation is ready: a call, an audit, a demo video, a resource? For a call: ask "want to get on a call?" first and send the link only after a yes, or send the link straight away? [whatever your skill's "The ask" says; none there: a call, ask first. Ask first means follow-ups can send themselves safely: nobody without the link can have booked] Your booking link, if your skill does not have it. And which calendar the bookings land on (connect it in this app: Google Calendar or Microsoft 365 / Outlook, with its tools allowed to run on their own), so it can see who already booked and never asks someone to book a call they booked minutes ago. Without one, anyone who has the link is flagged for you instead of answered.
5. When should it run, in your timezone? [every 2 hours from 10:00 to 20:00, every day]

## Part 2: create the task

Create a recurring scheduled task named "LinkedIn replies" at the chosen times, in the user's timezone, with the TASK PROMPT below: CONFIG filled in, the rest word for word. Attach the user's (company)-politereach-skill to the task and put its exact name in CONFIG, so every run loads it.

Then tell the user the task name and next run, and remind them to set every tool it uses to always allow: nobody is there to approve a tool while it runs. Choosing send mode here is the user's standing approval to send. Offer one run now so they can watch it.

## TASK PROMPT

```text
Answer my LinkedIn replies via PoliteReach. Nobody is watching this run: never ask a question, decide and act within MODE.

CONFIG
- Skill: (my company)-politereach-skill
- Accounts: (my account names)
- MODE: (send | draft). In draft mode never call li_send_reply or li_create_followup_chain: put each reply you would have sent, with the follow-ups you would have started, under DRAFTS in the report.
- Always flag, never answer: (my list)
- The ask: (a call, ask first | a call, link straight away | an audit | a demo video | a resource | other: what)
- Booking link: (my link)
- Calendar connector: (Google Calendar | Microsoft 365 | none)

SETUP
1. Load my outreach skill (named in CONFIG) and follow its voice and rules for every word. If it cannot be loaded, notify me "(task name) failed: skill not found" and stop.
2. Make sure the PoliteReach tools (li_*) are loaded (if this app defers tools, search for them first). If they are missing, notify me "(task name) failed: PoliteReach not connected" and stop.
3. li_list_accounts. Use the CONFIG accounts; if a name no longer matches, pick the closest. Skip and report any account that is paused or needs signing in again (fix: Reconnect on the PoliteReach Accounts page).

FIND WHAT IS OWED
4. Per account: li_replies_to_answer with includeThread true and threadMessages 12, AND li_list_conversations with onlyNeedsReply true, onlyAddressable true, sinceDays 30, limit 30. People never imported into a campaign show up in the first's outsideCampaigns (as of the last hourly sweep) and live in the second. Answer them in their own li_send_reply per account with sessionLabel, never in the queue's batch.
5. Merge and dedupe. Ignore threads between my own accounts and LinkedIn system messages. Only threads whose last message is 30 days old or newer; leave older ones out of the report entirely.
6. Read each thread in full first: li_conversation_history, or li_read_conversation with the profileUrl and that account's sessionLabel if nothing is stored.

DECIDE, one per thread
A. FLAG, never send: a voice note whose transcriptStatus is "unavailable" (nobody knows what they said; never guess it, the note says "ACTION NEEDED: voice note, listen in LinkedIn"), anything on the always-flag list (a price question my skill gives a line for is a normal B), someone asking us to use their own scheduler or contact someone else, anything senior or unclear. Give their last message, why, and a draft I can send myself. Leave the thread in my queue with li_mark_replied and a note starting "ACTION NEEDED:" and the reason (someone in no campaign: pass their profile URL, conversationUrn, participantName and sessionLabel).
B. SEND when confident: you understand the ask and the answer needs no fact you would have to invent. li_send_reply on the account the thread is on, confirmSend true, batch with replies[], each row carrying its seenThroughAt from li_replies_to_answer unchanged. A job id means queued; never send twice to anyone. A reply refused because the conversation moved on typed nothing and saved the live thread: if they wrote, answer that newer message (it is back in li_replies_to_answer); if your side wrote by hand, do not answer again, start the follow-up chain below when the thread is still open. A refusal saying the identical text already went in the last 10 minutes means it was sent: never resend, never force.
CALENDAR CHECK BEFORE ANY REPLY (hard): for every row with bookingCheckRequired, anyone who agrees to a call or says they booked, and any thread with my booking link in it, search my calendar for them (full name, then first name + company) before writing. Booked = an event for them created after the link went out. If booked: send NOTHING, li_mark_booked with the event id and start (unclear: li_match_contacts, mark only on match), no li_track_booking, and list them under BOOKED in the report. Search again right before li_send_reply and drop anyone who booked meanwhile. Not booked: send with calendarChecked true. No calendar connector: never send to them; FLAG them instead.
If they agreed to a call and have not booked: send my plain booking link (point to it if it is already in the last few messages) (PoliteReach adds their name), then li_track_booking with agreed true, their words as agreedDayText and agreedDate if they named a day. A row flagged bookingPending wrote again after agreeing: answer what they said, never a booking nudge. li_track_booking already sets them interested and ends any follow-up chain on them (the booking routine owns them now): give them no other verdict, no li_mark_reply_handled and no chain. They say they booked but no event shows yet: send nothing, li_mark_outcome meeting_booked with a note; the booking routine attaches the event later.
MAKING THE ASK: follow CONFIG "The ask". A call, ask first: ask whether they want a call, no link; the link goes only in the reply to their yes (asking for the link or a time is a yes). A call, link straight away: the link may go when the call comes up, in a direct reply only, never in a chain step. Never paste the link again if it is already in the last few messages; point to it.
If their last message is over 14 days old, open with one short "sorry, this slipped past me."
C. SKIP dead threads (a flat no, a thumbs up, a vendor pitching us). When unsure between send and skip, flag.

RECORD A VERDICT for every thread read, one li_mark_outcome call per verdict per account with a short note: not_interested (a clear no), interested (wants to talk, nothing agreed), meeting_booked (a call actually booked), won (a deal actually agreed; a demo is not), no_outcome (ran its course). For someone in no campaign, pass their profile URL, conversationUrn and sessionLabel. Still open after a send: li_mark_reply_handled. "Try again in (month)", "next week": li_snooze_reply with until (it ends their chains; start none). Add resumeSequence true only when my skill or I said their campaign sequence should go on by itself on that date; for one message on that date instead, a one-step chain whose step has sendAt, and no snooze. Skipped dead threads: li_mark_reviewed with conversationUrn, lastMessageAt, decision (skip | vendor_pitch | no_action) and sessionLabel, so the next run does not re-read them. Flagged: no verdict (only the li_mark_replied note above). Someone who gave an email address in the thread: li_set_contact_email with it.
A row's suggestedOutcome is a suggestion only, never a verdict: read their message, and mark not_interested only if it really is a no. "Remove me" or "stop messaging": list them under FLAGGED for a do-not-contact decision; never call li_suppress_profiles yourself.
FOLLOW-UPS AFTER A SEND: one owner per open thread. Their reply stopped the campaign sequence, so without a chain nobody follows up. Every thread you answered that stays open (you answered a question, sent what they asked for, or made the ask and they have not said yes) gets a follow-up chain now; their next message stops it. None for anyone who agreed, booked, got a final verdict (won, not_interested, no_outcome), was snoozed or was flagged: the booking routine, the snooze or I own those.
- Check the row's activeChain first. endsAtNextPass true (they wrote since it started), or a chain on this account that your reply makes wrong: create with replaceExisting true. Any other active chain, including one on another account (its accountId differs): leave it and start none. activeChainUnreadable, or activeChainLookupFailed on li_list_conversations: li_list_chains with their profile URL and apply the same rules; if that read fails too, start none and say so under CHAINS.
- Steps from my skill's "Follow-up after our reply" section (references/stage-templates.md). If it has none, these defaults, mode send. delayDays counts from our previous message, then from the previous step, so pass the GAPS shown (the day after our reply in brackets). Answered a question or made the ask: 3 [day 3] (did that answer it, plus the one next step), 4 [day 7] (one new useful thing not yet in the thread, a proof point or product fact, plus the ask), 7 [day 14] (the close). Sent what they asked for: 2 [day 2] (did you get a chance to look), 4 [day 6] (the ask), 7 [day 13] (the close). They said they will check or get back to us: 5 [day 5] (a light check), 7 [day 12] (the close). The close: "Should I close this off? If it's not a fit right now, mind sharing what's holding you back?"
- BOOKING LINK (hard): a send-mode step never contains my booking link (PoliteReach reads no calendar, so it could chase someone who booked minutes ago); it asks instead. My booking link is in the thread and they have not agreed: the same steps, pointing back to the link, every step mode draft, so my warm routine sends each one only after a calendar check.
- Write every step now for this person under MESSAGE RULES, never repeating the thread. li_create_followup_chain on the account the thread is on, with steps, a short label, an idempotencyKey and confirmChain true, right after the reply is queued (due times follow our latest message). A refusal (they agreed or booked, a chain already runs): start nothing for them and say why under CHAINS.
VERDICT QUEUE: then li_marked_conversations with outcome "undecided" and dueOnly true (people who replied 48+ hours ago with no verdict). Read each thread (li_conversation_history) and record a verdict as above (none for a thread you flagged in this run: it waits on me); suggestedOutcome on these rows is a suggestion too. Rows listed under excluded.owedReply still need an answer: they are in the queue above.

MESSAGE RULES (hard)
Max 3 short sentences, one idea per line, blank line between lines. No em dashes, no exclamation marks, no emojis. No filler: no "just checking in", "circling back", "hope this finds you well". Match the tone of the thread and my skill's voice. Never repeat what the thread already covered. End on a concrete ask, never "let me know". Never invent a price, client, metric or date. A name in all capitals or all lowercase gets normal capitals ("SOHAN" → "Sohan"); a mixed-case name ("McDonald", "deVries") stays exactly as written.

If any tool returns a security-check or sign-in error, stop work on that account and report it; never retry around it.

REPORT: FLAGGED first, then BOOKED (no reply sent), then SENT (or DRAFTS), each message in a code block, then CHAINS (one line each: name, account, each step's due date; refusals with why), then one "Skipped: N" line per account, then one line "Verdicts: N not interested, N meeting booked, N won, N no outcome, N left open, N booking tracked, N chains started".
Notify me once only when something was sent, drafted or flagged: first line the counts, then one short line per flagged person saying why, so I can act from my phone. Notify too if the run could not work (connector failing, every account blocked).
EMPTY RUN = SILENCE: nothing sent, drafted, flagged or recorded means no notification and no message. End with exactly "Nothing owed."
```
