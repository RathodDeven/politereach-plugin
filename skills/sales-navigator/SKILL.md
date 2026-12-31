---
name: sales-navigator
description: Bring people from the user's own LinkedIn Sales Navigator into PoliteReach. Shows their lead lists and saved searches, reads the people in a list, a saved search or a pasted search address, and can make one of them keep a campaign supplied, checked about once a day. Use when the user mentions Sales Navigator, Sales Nav, a lead list, a saved search, "leads from my list", pastes a linkedin.com/sales address, or wants new people from a search added to a campaign by themselves or on a schedule.
---

# People from Sales Navigator

This needs a LinkedIn account that has Sales Navigator, connected to PoliteReach. PoliteReach only READS there: it opens the user's lists and searches in that account's own browser. It never saves a lead, edits a list or a search, opens a profile or sends anything from Sales Navigator.

**Pages are limited on purpose.** An account opens a small number of Sales Navigator pages a day (25 people a page), slowly, and every read shares them. That number is PoliteReach's own caution, not a LinkedIn number, and not a setting. It lowers the risk to the account; it does not remove it. Never say LinkedIn agrees to this, and never promise that nothing can happen. If LinkedIn asks the account to slow down, reading waits by itself (`hold` in `li_sales_nav_feeds`; `until: null` = until the user clears it). `li_clear_sales_nav_hold` ends it early, only when the user says so: tell them first that LinkedIn asked for the pause and that the next wait is longer. Invites and messages go on.

With more than one account, pass `sessionLabel` on every call that has no `feedId`. Never guess.

`li_list_accounts` says per account whether it has Sales Navigator (`salesNavigator.has`; PoliteReach finds out by itself for Premium accounts, null = not known yet) and how many sources use it. When it has one and no source, tell the user once what this can do for them, and offer part 3. Never raise it in a scheduled run.

## 1. See what they have

1. `li_sales_nav_feeds` is free and opens nothing. It says per account whether it has Sales Navigator (null = not looked yet), the pages left today, any `hold`, and which sources already feed a campaign.
2. `li_sales_nav_sources` lists the lead lists and saved searches. It returns a `jobId`: read it with `li_job_result` (`jobIds`, `waitMs: 120000`). Keep the ids, so you read this once.
   - `access: "no_seat"`: this account has no Sales Navigator. Say so and stop; `li_search_leads` finds people without it, for lookups.
   - `listsRead` or `savedSearchesRead` false: that half was not read in full. Never say "you have no saved searches" then.

## 2. Read the people

`li_sales_nav_leads` with ONE of `listId`, `savedSearchId`, or `searchUrl` (the whole address the user copied from a Sales Navigator people search). `maxLeads` is 25 by default (one page) and 200 at most.

1. Before more than one page, tell the user how many pages it takes and how many are left today (`pages` in the reply, or `accounts` in `li_sales_nav_feeds`).
2. Read the `jobId` as above. It can take several minutes. Never start a second read for the same account meanwhile.
3. `reachedEnd: false` means there are more people than you read. To go on, today or another day, ask for the same source with `startPage` = `nextPage` of the last answer. When the user wants a whole long list, or several lists one after another, set each up as a source with `includeExisting: true` instead (part 3): PoliteReach then reads the first one to its end over the days, and goes on to the next by itself.
4. Drop anyone with `degree: 1` (already connected) or `pendingInvitation: true`, and say how many. No `degree` = LinkedIn did not show it, so they may be connected; `-1` = outside the user's network.
5. Follow the `start-outreach` skill with the rest: research them, show the sequences, launch on the yes. Each `profileUrl` goes into every tool as it is.

## 3. Let a list or a search keep a campaign supplied

One source feeds one campaign on the same LinkedIn account. It is checked about once a day, and only people never seen before count.

1. **Pick the source.** A saved search grows by itself as people start to match it. A hand-made list grows only when somebody saves people to it. A search address the user pasted works too (`searchUrl`, whole, with a short `name`), but LinkedIn does not say who is new in it: it is read again from the top, 100 people a day, so in a long one somebody new can take several days to be found, and more than 2,500 people cannot be followed. Suggest saving the search in Sales Navigator when the user wants a steady supply: a saved one gives its new people the next day.
2. **Pick the campaign.** `li_list_campaigns`; it must be on the same account and not finished. None fits: create one with `li_create_campaign` and no targets, on the strategy they want.
3. **Ask how new people are written to:**
   - **You write to each one** (`mode: "draft"`, the default, better messages): new people wait until you research them and write their sequence. Works best with the routine in part 4.
   - **One text for everybody** (`mode: "auto"`): they are added by themselves with fixed text (`copy`), one text for every message the campaign's sequence sends, `{first}` the only variable. 1 lookup per person. Nobody looks at each person first, so the text must be true for anyone in that list or search. Never write that you saw their post or know their company.
4. **Ask about the people already there.** They are left out by default. `includeExisting: true` only when the user wants them too: all of them, read a few pages at a time, so a long source takes several days. It stays chosen when something else is changed later; `false` takes it back.
5. **Preview.** `li_set_sales_nav_feed` with the source id, its `name`, `campaignId`, `mode`, `copy` (auto only) and `dailyLimit` (default 10), without `confirm`. Show the user every sentence in `preview.lines` and the example text word for word.
6. **Wait for the yes.** In `auto` that one yes covers everybody added later: say so. Then the same call with `confirm: true`.

Later: `li_sales_nav_feeds` shows each source's counts, how far a long one has been read (`reading`), next check, `waitingBecause`, `lastError` and `stoppedReason`; relay those three in plain words. When the user wants a source checked now instead of at its next daily check, `li_check_sales_nav_feed` (it uses pages). Switch one off with `li_set_sales_nav_feed` (`feedId`, `enabled: false`). `li_remove_sales_nav_feed` forgets everybody it has seen: only when the user wants it gone.

## 4. Write to the people who wait (draft sources)

1. `li_sales_nav_feed_leads` with the `feedId` and `status: "waiting_draft"`, longest waiting first. Take at most `feed.dailyLimit` minus `feed.importedToday`.
2. Judge each on name, title and company against the user's outreach skill. Clearly not a fit: `li_skip_sales_nav_leads` with their `leadId` and a short reason. The source never brings them back, so when in doubt research first.
3. Research the rest in one `li_research_profiles` call, then write each sequence by the rules in `start-outreach`.
4. Show them. On the yes, `li_ingest_prospects` into the source's own campaign (`campaignId` from `feed`) with `confirmIngest: true` and an `idempotencyKey`. They turn `imported` in the source by themselves within about ten minutes; never skip somebody you imported.

## Put it on a schedule

A draft source needs somebody to write each day. Follow `references/scheduled-task.md`.

## Report

People read and from where, pages used and left today, who was left out and why, and for each source: added, waiting, skipped, and anything that stopped it.
