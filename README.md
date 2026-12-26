# PoliteReach plugin for Claude, ChatGPT and Codex

[![smithery badge](https://smithery.ai/badge/politereach/politereach)](https://smithery.ai/servers/politereach/politereach)

Run LinkedIn outreach from your own LinkedIn accounts by talking to Claude. Claude researches people, writes every invite note and message in your voice, and decides what to answer. [PoliteReach](https://politereach.com) does the LinkedIn work on its servers: it sends invites inside a per-account safety pace, notices acceptances, sends your pre-written message sequence, reads replies, accepts invitations and publishes posts.

The plugin has two parts:

- **A connector** to the PoliteReach MCP server at `https://mcp.politereach.com/mcp`. You sign in with your PoliteReach account (OAuth). No API key is stored in this plugin.
- **Skills** that teach Claude the PoliteReach workflows: what to read first, what to ask you, and when to stop and wait for your approval.

You need a PoliteReach account with at least one LinkedIn account connected. See [pricing](https://politereach.com/pricing/).

## Install

### Claude Code

```text
/plugin marketplace add RathodDeven/politereach-plugin
/plugin install politereach@politereach
```

Then run `/mcp`, choose `politereach` and sign in.

### claude.ai, Claude Desktop and Cowork

1. Go to **Customize > Plugins > Add > Add marketplace** and enter `https://github.com/RathodDeven/politereach-plugin`.
2. Install **PoliteReach**.
3. Open the plugin's **Connectors** tab, connect PoliteReach, and sign in with your PoliteReach email.
4. On the marketplace, turn on **Sync automatically** so new skill versions arrive by themselves.

The plugin is not listed in Anthropic's plugin directory yet. Until it is, use the marketplace above.

Then say "Set me up on PoliteReach" to go through the account, your outreach skill and the routines.

### Connector only

To use the tools without the skills, add a custom connector with the URL `https://mcp.politereach.com/mcp` and sign in. The `li_setup_guide` tool then serves the same setup and routine instructions the skills carry.

### ChatGPT

ChatGPT needs two parts, both added on chatgpt.com: the PoliteReach connector (the tools) and the PoliteReach skills plugin (the instructions). Developer mode is not needed. Tested on a Free account in December 2026.

**1. Add the connector**

1. Open **Plugins** in the sidebar, then **Add > Add custom MCP server**.
2. Fill in:
   - Name: `PoliteReach`
   - Description: leave blank (optional)
   - Connection: `https://mcp.politereach.com/mcp`
   - Authentication: OAuth
   - Tick **I understand and want to continue**.
3. **Create as a plugin**, then **Connect** and sign in with your PoliteReach email.

On Business, Enterprise and Edu, an admin may have to do this step or allow it first. With the connector alone you already have every tool: say "Set me up on PoliteReach" and the `li_setup_guide` tool serves the same setup and routine instructions the skills carry.

**2. Add the skills**

1. Get the ChatGPT skills ZIP (`politereach-chatgpt.zip`) from [PoliteReach](https://politereach.com/contact/). Don't unzip it.
2. **Plugins > Add > Upload plugin archive**, choose the ZIP, then **Add plugin**.
3. On the PoliteReach skills page, select **Connect**.
4. In a new chat, type `Set me up on PoliteReach.`

The ZIP is built from this repository's skills, reworded where ChatGPT differs from Claude. It holds no connector on purpose: a plugin ZIP with a connector imports as "Open in desktop app" only.

**Updates.** An uploaded ZIP is a copy and does not update itself, and ChatGPT refuses a second upload with the same name. To update the skills, delete the PoliteReach skills plugin, then upload the new ZIP. The connector's tools update by themselves.

**Differences from Claude.** ChatGPT scheduled tasks cannot load a skill, so each routine carries a short MY VOICE block in its prompt. A task may pause until you review an action that sends or changes data; draft mode (the default) makes that rarer. Active tasks are limited by plan (Free and Go 3, at most daily; Plus 5; Business and Edu 10; Pro and Enterprise 15).

### Codex

```text
codex plugin marketplace add RathodDeven/politereach-plugin
```

Then install **PoliteReach** from the plugin list and sign in. Codex reads `.agents/plugins/marketplace.json` ([Codex plugins](https://developers.openai.com/codex/plugins/build)). This path has not been tested with Codex yet.

**What the skills do there.** The skills are the same as in Claude. They work the same way once the PoliteReach tools are connected. The skill table below applies to every app. Two notes:

- The six routine skills (`answer-replies`, `inbound-invitations`, `book-agreed-calls`, `schedule-posts`, `keep-warm-leads`, `sales-navigator`) ask your app to create a recurring scheduled task. If your app cannot schedule tasks, run them by hand.
- `book-agreed-calls` needs a calendar connector in the same app (Google Calendar, or Microsoft 365 / Outlook calendar) with its list-events and get-event tools allowed. Without it, it records who agreed but cannot tell who booked, so it sends no nudges.

## Skills

| Skill | What it does |
|---|---|
| `using-politereach` | The overview: what to connect for each job (LinkedIn account, calendar for bookings, scheduled tasks), which skill does what, and every tool with its safety rule. |
| `get-started` | Connects the connector and your LinkedIn account, checks the account really works, and explains its invite pace and settings. |
| `outreach-skill-builder` | Interviews you about your company, ICPs and writing voice, then builds your own outreach skill that every other workflow writes with. |
| `start-outreach` | From LinkedIn profile links: looks each person up, researches what is missing, matches an ICP, writes the whole sequence, shows it to you and launches on your yes. |
| `sales-navigator` | Reads the lead lists and saved searches in your own Sales Navigator, brings the people into a campaign, and can keep one list or search feeding a campaign with new people. It only reads, a limited number of pages a day. Can run on a schedule. |
| `answer-replies` | Finds every reply waiting on you, drafts answers, sends the ones you approve, starts the follow-ups for threads left open, and records how each conversation went. Can run on a schedule. |
| `inbound-invitations` | Screens the invitations people sent you, accepts the ones that fit, and starts a short sequence for them. Can run on a schedule. |
| `book-agreed-calls` | Tracks who agreed to a call, matches bookings on your calendar, and follows up on the pace you set (nudges, then one polite close). Can run on a schedule. |
| `keep-warm-leads` | Plans the next few touches for warm people (agreed, no-show, call done, proposal sent), records where each deal stands, logs email, WhatsApp and call touches, and works the daily list of who is due. Can run on a schedule. |
| `schedule-posts` | Writes posts in your voice and schedules or publishes them on your accounts. Can run on a schedule. |
| `organic-growth` | Keeps a watchlist of people whose posts you comment on, reads their fresh posts, drafts comments for you to post by hand, and shows how your own posts did. Only for accounts that have it switched on. |
| `pipeline-check` | Daily digest, campaign progress, who accepted and what goes out next, pending invites, outcomes, and your do-not-contact list. |
| `queued-messages` | Shows what goes out soon and fixes or holds queued wording before it is sent. |

## How it behaves

- **You approve before anything is sent.** Every tool that sends, accepts, posts or writes previews first. A scheduled routine sends only in the mode you chose when you set it up.
- **Text is written ahead.** PoliteReach sends the words you approved and stored; it never writes messages on its own.
- **Invite pace is fixed per account.** It depends on the account's LinkedIn tier. It is PoliteReach's own safety policy, not a limit LinkedIn publishes, and it cannot be raised. After LinkedIn refuses with its own weekly limit, that account's weekly ceiling is lowered for a while. Too many invitations pending on LinkedIn only raise a warning (new invites still go out); turn on auto-withdraw to clean up old ones.
- **No LinkedIn passwords or cookies in chat.** LinkedIn sign-in happens in a real browser on PoliteReach's server, from a link PoliteReach gives you.
- **Your own LinkedIn accounts only.** Do-not-contact lists are checked before every invite and automated message.

## Data and privacy

This plugin contains only instructions and a connector address. It runs no code on your machine. When you use it, Claude sends the following to PoliteReach at `mcp.politereach.com`:

- LinkedIn profile links of people you ask about, and the notes, messages and posts you approve.
- Your decisions on replies and invitations (outcomes, notes).
- For `book-agreed-calls` only: the name, email, event id, times and description of external attendees on your calendar booking events, read by Claude through your own calendar connector, so PoliteReach can match them to prospects. PoliteReach never connects to your calendar.

Research tools (`li_enrich_profiles`, `li_enrich_company`) use lookups from your PoliteReach allowance.

- Privacy policy: https://politereach.com/privacy/
- Terms of service: https://politereach.com/terms/

## Support

- Contact: https://politereach.com/contact/
- Plugin issues: https://github.com/RathodDeven/politereach-plugin/issues

## License

The files in this repository are MIT licensed. See [LICENSE](LICENSE). The PoliteReach service is covered by its own terms.
