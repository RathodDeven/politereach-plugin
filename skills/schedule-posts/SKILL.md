---
name: schedule-posts
description: Write LinkedIn feed posts in the user's voice and schedule or publish them on their own accounts through PoliteReach. Use when the user wants a LinkedIn post written, posted now or later, a content calendar for one or more accounts, to see or cancel scheduled posts, or to put post planning on a schedule.
---

# Plan and schedule LinkedIn posts

Posting is not capped by PoliteReach. The user's approval is the gate, so never publish or schedule text the user has not approved (or a scheduled task they set up to do it).

## Steps

1. **See what is already queued.** `li_scheduled_posts`. Skip any slot already filled. A failed post carries its reason. An account that is signed out or paused: skip its slot and say so; never move its post to another account's day.
2. **Know the plan.** Which account posts on which day, what each account posts about, the posting window, anything a post must never say, and the one call to action allowed. Take these from the user's outreach or content skill, or ask. Defaults: one post per weekday with the accounts taking turns; never pitch or name the product; at most one soft "DM me" per batch.
3. **Write.** One text post per slot, up to 3,000 characters. If anchoring to news, use a real development from the last 72 hours in that account's space; never invent news, numbers or personal details. Humanize: no em dashes, no AI words, no "not X, it is Y", varied openings. A blank line (`\n\n`) between paragraphs; bullet lines single-spaced.
4. **Show every post** with its account, date and time. Change anything the user asks.
5. **On a yes:**
   - Later: `li_schedule_post` with `sessionLabel`, `text` and `scheduledAt` (ISO time with the user's offset, a varied minute inside the window). The time is kept exactly as given. A reply with `accountHold` means that account cannot post right now (paused, signed out, plan ended): the post fails at its time unless that is fixed, so tell the user and hand over the link in it. Never move the post to another account.
   - Now: `li_create_post` with `confirmPost: false` to preview, then `confirmPost: true`. Only when the user wants it out right now.
   - Optional photo, GIF or video, one per post: see below.
6. **Confirm.** `li_scheduled_posts` again: check the times and that the blank lines survived. If they did not, `li_cancel_scheduled_post` and schedule the fixed text again.

To cancel a post that has not gone out: `li_cancel_scheduled_post`. A published post cannot be un-posted this way.

## Add a photo or video

One file per post: a PNG, JPEG, WEBP or GIF up to 5 MB, or an MP4 up to 200 MB and 15 minutes.

1. `li_upload_media` with the file's `type`, exact size in `bytes`, `name`, and `sessionLabel` of the account that will post it. It returns a `mediaId` and a `curl` command that works once and must be started within 15 minutes.
2. Run the command in the folder that holds the file. It is in when curl prints `complete: true`. If you cannot run commands where the file is, ask the user to upload it on the PoliteReach Posts page, then find its `mediaId` with `li_uploaded_media`.
3. Preview the post with `mediaId` and `confirmPost: false` (`li_create_post` or `li_schedule_post`). Show the user the text, the time and the file. Post or schedule with `confirmPost: true` only after they say yes.

A public image link works too: pass `imageUrl` instead of `mediaId`, never both. A post with a video can take several minutes to go out. If the call times out, never post again: check `li_job_result`. Cancelling a scheduled post deletes its file, and a failed post keeps it for 3 days, so the same `mediaId` can be scheduled again.

## Report

For each post: date, account, time, the news it is tied to, and the full text, plus any skipped slot and why.

## Put it on a schedule

Follow `references/scheduled-task.md`.
