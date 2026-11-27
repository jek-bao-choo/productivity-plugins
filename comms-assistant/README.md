# comms-assistant

Draft and summarise Slack communications, summarise long Slack threads into Q&A blocks and prepend them to a tracking doc, build a daily TIL FAQ newsletter, draft technical questions to ask in Slack with a recommended channel, draft daily opportunity updates, draft PoC status update emails as Gmail drafts, rewrite text in 16 communication frameworks to pick from, and flatten communication with people across Slack, Gmail, Calendar, Drive and Zoom using MCP tools.

## Prerequisites

Slack MCP tools must be available in your Claude Code environment. These are typically provided by a Slack MCP server plugin (e.g., `plugin-dev@claude-plugins-official`).

Required MCP tools:
- `slack_search_channels` — find channels by name (also used by `drafting-technical-question-to-ask-in-slack` to recommend a channel)
- `slack_read_channel` — read recent messages in a channel
- `slack_read_thread` — read a specific thread
- `slack_send_message` — deliver composed content to your own self-DM for review
- `slack_read_user_profile` — look up your own Slack user ID at runtime (used by `flattening-communication`, `drafting-technical-question-to-ask-in-slack` and `drafting-daily-opp-update-for-slack`)
- `slack_search_public_and_private` (or `slack_search_public`) and `slack_search_users` — search messages and resolve people (used by `flattening-communication`; message search is also used by `drafting-technical-question-to-ask-in-slack`)

`flattening-communication` also uses Gmail, Google Calendar, Google Drive and Zoom MCPs when available. Without them it runs on Slack only and reports the gap.

`drafting-poc-update-for-gmail` needs a Gmail MCP server instead of Slack.

`summarising-slack-threads` edits `.docx`, `.md` and `.txt` tracking files locally. To add to a `.gdoc` or Google Docs URL it needs a Google Docs or Google Workspace MCP server with a tool that inserts text into a doc. Without one, the blocks stay in chat.

`drafting-daily-opp-update-for-slack` also uses Gmail, Google Calendar and Zoom MCPs when available. Without them it drafts from Slack only and lists the gap in its notes message.

## Skills

Every skill runs only when you type its slash command (for example `/drafting-poc-update-for-gmail`). Claude never starts them on its own.

### summarising-slack-threads

Summarise one or more long Slack threads into a fixed block you can paste into a doc or newsletter, written as a Datadog Solutions Architect. Give it one of three inputs, or a mix:

- **One Slack thread URL.** It reads the parent message and every reply, through all pages, including messages shared into the thread. A link to a reply works too.
- **Several Slack thread URLs**, separated by spaces, commas or new lines. Each thread is read in full and gets its own block, in the order you gave them. Two links to the same thread give one block. If a thread cannot be read, the rest are still summarised and the failed URL is named.
- **Text copied from Slack**, holding one thread or several. The paste itself is summarised.

URLs need Slack tools to be connected.

Each thread becomes:

```
DATE: {today, YYYY-MM-DD}

QUESTION: {the question, in one sentence}

ANSWER: {one paragraph, quoting key commands and settings word for word with the @username}

EXTERNAL_URLs: {every URL in the thread, separated by " | ", or None}

SLACK_URL: {the thread permalink, or Not available}
```

Several threads are separated by `---`. Threads with no conclusion end with "The discussion is ongoing/unresolved." Datadog product names (Monitors, APM, Log Management and so on) are used accurately. The result is not sent anywhere. It stays in chat and in the tracking file.

**Tracking file.** Every run also adds the blocks to the top of a tracking file, newest first, followed by a `---` line.

- **No file attached:** the blocks go into `slack-thread-tracker.md` in the project folder you started Claude in. The file is created if it does not exist. This is your own file, so the skill does not ask.
- **File attached:** attach or name a `.docx`, `.gdoc`, `.md` or `.txt` file, or a Google Docs URL, and the blocks go into that file instead, never the default tracker. Because an attached file may not be yours, the skill always asks first. The question names the file, its owner when it can tell, and whether the thread is already in the file. Nothing is written unless you choose **Prepend**. An existing local file is backed up to a temp folder before the change, and only the new blocks are added. A `.gdoc` is edited through a Google Docs or Google Workspace MCP tool, never by changing the `.gdoc` pointer file.

**Example prompts:**
- `/summarising-slack-threads` (then paste the thread)
- `/summarising-slack-threads https://example.slack.com/archives/C0123/p1731290040000100`
- `/summarising-slack-threads https://example.slack.com/archives/C0123/p1731290040000100 https://example.slack.com/archives/C0456/p1731300000000200`
- `/summarising-slack-threads https://example.slack.com/archives/C0123/p1731290040000100 @acme-poc-tracker.docx`
- `/summarising-slack-threads https://example.slack.com/archives/C0123/p1731290040000100 add it to https://docs.google.com/document/d/1AbC/edit`

### summarising-slack-channels

Summarise recent activity in one or more Slack channels into Q&A blocks with tags, then build a daily TIL FAQ newsletter from them. Start the agent in the folder where you want the files.

What it does, for each day in the period (GMT days):
1. Saves one summary file per channel for that day, named `{section}-{channel}-{YYYY-MM-DD}.md`.
2. Copies every Q&A block whose `TAGS:` match any newsletter tag, or whose `MESSAGE_COUNT` is more than 10, into `newsletter-{YYYY-MM-DD}.md` for that day. The file is created or appended to. Blocks already in it are skipped.
3. Moves that day's summary files into `archive-{YYYY-MM-DD}/`. A day with no messages still gets an empty archive folder.

With no timeframe given, it summarises from the latest `archive-YYYY-MM-DD` folder's date to now, up to 14 days. With no archive folder, it summarises the last 14 days.

Default newsletter tags are `#new-feature #presentation #deadline`. Tags you supply replace the defaults. Blocks with a stated deadline are tagged `#deadline`.

**Example prompts:**
- `/summarising-slack-channels #general` (since the last archive, max 14 days)
- `/summarising-slack-channels #engineering today`
- `/summarising-slack-channels #example-support for the past 3 days, newsletter tags #apm #breaking-change`

### flattening-communication

See what each person in a table is involved in (accounts, opportunities, projects, meetings and discussions across the workspace, not only with you) and how they are behaving. Each run writes a short, readable `analysis-{display-name}-{YYYY-MM-DD}.md` report per person. Start the agent in the folder where you want the files.

Input table:

```markdown
| SLACK_USER_ID | SLACK_DISPLAY_NAME | EMAIL_ADDRESS |
```

What it does:
1. Runs every Slack search type per person (from:, with:, mentions, is:thread, in:@ DM, is:dm, creator: files, reactions, saved), searches your Gmail by their address, reads their calendar (or the meetings you share with them), lists the Google Drive files they own or last edited that you can see (newest first, in a **Drive files** section, for the same timeframe as the report, optionally filtered by name keyword and type doc/sheet/slides/pdf), and pulls their Zoom meetings (with AI summaries and next steps), chats, canvases, notes and calls.
2. Removes duplicates within the run.
3. Writes `analysis-{display-name}-{YYYY-MM-DD}.md` for each person, named with the date it runs. A rerun on the same day replaces that day's file. Each report has a **Summary** (what they are involved in, mood, character, meetings, watch out, follow up), **Involved in** blocks grouped by account or project, and a one-line-per-item **Timeline**. Every involvement ends with **Sources** links such as `#channel-name · Thu 29 Oct 11:43`. Involvement blocks also list stated decisions, action items and open questions, each with its source. Character, behaviour and sentiment come only from the person's own words. Behaviour labels such as complaining or blaming always carry a quote.

Default timeframe is 00:00 GMT+8 yesterday until now, or from Friday 00:00 when run on a Monday. It is built for a daily Monday to Friday schedule. Meetings are included up to 23:59 today, so you also see what is still coming up. Any period you supply overrides it. Slack, Gmail and Drive only cover what your own account can see. Drive records only the last editor of a file.

**Example prompts:**
- `/flattening-communication people.md`
- `/flattening-communication` (then paste the table)
- `/flattening-communication people.md for the past week, Drive files: type sheet, name contains pipeline`

### drafting-technical-question-to-ask-in-slack

Refine rough question text so you can post it in a company Slack channel and get clear, relevant answers, with one recommended channel per question. It runs only when you type `/drafting-technical-question-to-ask-in-slack`; Claude never picks it up on its own. Paste the text with the command or in your next message.

What it does:
1. Splits the text into distinct questions. Each becomes one sentence starting with `Hi,` and `Can`, `Does`, `What`, `When`, `Where`, `Why`, `Who` or `How`, with a standalone `Context:` block. Grammar is fixed, technical details and uncertainty are kept, nothing is invented and the questions are not answered.
2. Searches Slack channels and messages to recommend one primary channel per question, with a link when the tools return one and a short reason. If no channel can be verified it says so instead of guessing.
3. Returns each block as:

```
Hi, [refined question]?

Context: [relevant background information]

Recommended Slack channel: [#channel-name and link] — [brief reason]
```

4. Sends each block to your own Slack self-DM so it is easy to copy. Your user ID is looked up from your Slack profile at runtime. The skill never posts to a channel or anyone else.

**Example prompts:**
- `/drafting-technical-question-to-ask-in-slack` (then paste the text in your next message)
- `/drafting-technical-question-to-ask-in-slack does the java tracer support log injection without a restart...`

### drafting-poc-update-for-gmail

Draft a PoC status update email to a prospect or customer from your sales notes, and save it as a draft in your own Gmail. You review it in Gmail and send it yourself. The skill never sends email.

The email follows `skills/drafting-poc-update-for-gmail/references/POC-STATUS-UPDATE-EMAIL-TEMPLATE.md`: a subject with the company name and date, the meeting mode and attendees, up to three **What's Achieved** points and up to three **What's Next** points with owners. It shows you the email for confirmation before saving the draft. The sign-off uses your Gmail display name, looked up at runtime, so no name is stored in this repo.

Requires a Gmail MCP server with a create-draft tool. Without one, the email is shown in chat only.

**Example prompts:**
- `/drafting-poc-update-for-gmail PoC update to ACME after today's Zoom call, notes: ...`
- `/drafting-poc-update-for-gmail status update for the Globex trial, send to kim@example.com, notes: ...`

### drafting-daily-opp-update-for-slack

Draft a short daily update for one or more opportunities, ready to post in each opportunity's Slack channel. It reads Slack, Zoom, Google Calendar and Gmail for the opportunity name over the window (today by default, or the dates you give), and writes three sections: **Updates**, **Roadblocks** and **Next Steps**, with the owner of each item when the sources name one. Calendar also looks ahead to the next working day so booked meetings show up as next steps.

If the opportunity name is missing, vague or matches more than one account, or the period is vague or could be read two ways (for example `since the workshop` or `11/12`), it asks you first and waits before reading anything. No period means today.

What it sends to your own Slack self-DM, per opportunity:
1. The update itself, in Slack formatting, nothing else, so you can copy it straight into the channel.
2. A notes message for you only: the opportunity channel to post to, the source links behind each item, and any gaps (for example Zoom not connected).

Owners are written as plain `@Name` text, never as real Slack mentions, so nobody is notified before you post. The skill never sends anywhere except your self-DM, and is read only on Slack, Gmail, Calendar and Zoom.

**Example prompts:**
- `/drafting-daily-opp-update-for-slack Acme Corp`
- `/drafting-daily-opp-update-for-slack Acme Corp, Globex for yesterday`
- `/drafting-daily-opp-update-for-slack Initech (Initech Bank, initech.com) 9 to 11 Nov`

### drafting-with-communication-frameworks

Rewrite a piece of text once in each of 16 communication frameworks so you can compare them side by side, learn how each one is built, and pick the version to use. Paste the text with the command, and optionally say who it is for and where it will go (Slack, email, a meeting).

Frameworks: BLUF, Minto Pyramid Principle, SCQA, PREP, STAR, CAR, What? So what? Now what?, PPP, RAG status, SBAR, SBI, DESC, AIDA, PAS, Before After Bridge and Monroe's Motivated Sequence.

What it returns:
1. A **Best fit** line naming the two or three frameworks that suit your audience and goal.
2. For each framework, a table showing which element each sentence plays, then the assembled message with its word count:

```
### 1. BLUF
_Decision → Reason / constraint → Action → Conditions → Contingency / fallback → Support_

| Element | How the message uses it |
|---|---|
| **Decision** | {sentence} |
| **Reason / constraint** | {sentence} |
| **Action** | {sentence} |

**Message (42 words):**
> {the sentences joined, ready to send}
```

Sentences are short and succinct, with one sentence per element. It uses only facts from your text, and marks anything missing as a `[placeholder]`. Frameworks that fit poorly still get a draft with a short fit note. When you reply with a number, it returns that message alone in a code block, ready to copy. The drafts stay in chat and are not sent anywhere.

**Example prompts:**
- `/drafting-with-communication-frameworks` (then paste the text)
- `/drafting-with-communication-frameworks quick update for #opp-acme: APM onboarded on 3 of 5 services, payments and ledger blocked on security approval...`
- `/drafting-with-communication-frameworks for my mid year review: migrated a bank customer from Splunk to Log Management...`
