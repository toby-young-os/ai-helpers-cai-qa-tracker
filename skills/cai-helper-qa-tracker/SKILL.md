---
name: cai-helper-qa-tracker
description: General Q&A tracker for any CAI helper Slack bot (Brightspeed, Astound, Cable One, Charter, TDS and others). Logs each request made to a bot into that bot's "[Customer] Slack Agent Q&A Log" Google Sheet, with date, question, answer and an outcome (Successful / Not successful / Unknown) worked out from 👍 and 👎 reactions, negative comments, escalation tags and bot timeouts; groups repeated questions and keeps reviewers' manual overrides. Every bot-specific setting is read from the sheet's Config tab. Use when a scheduled Q&A log task runs for a named bot or sheet, when someone asks to set up or repair Q&A tracking for a CAI helper bot or channel (including setting it up for another bot owner to run), or when someone asks to update, sanity check or backfill the Q&A log for a named CAI helper bot or customer. Not for the older Brightspeed TEST sheet, which uses cai-bot-qa-tracker.
---

# CAI helper Q&A tracker (general)

Records each request made to a CAI helper bot in Slack as one row in that bot's Q&A log sheet, and classifies whether the answer worked. One skill serves every bot: everything specific to a bot lives in the **Config** tab of its own sheet.

## Fixed settings (same for every bot)

| Setting | Value |
|---|---|
| Drive folder for all Q&A logs | `ai-helper-cai-testing-suite`, ID `1N4NaHTleViGrBnalPCRgf8Hbr9AMHzbs` |
| Template sheet | `Generic CAI Team Slack Agent Q&A Log`, ID `1vYL9K7rzclNLwARrfvRsXM41pyUOel04mG_PIe_mgYI` (never write to it except to change the template on purpose) |
| Sheet name for each bot | `<Customer> Slack Agent Q&A Log`, matching the `<Customer> Slack Agent Performance Questionnaire` files in the same folder |
| Tabs | `Log` (sheetId 0), `Run log` (sheetId 1), `Config` (sheetId 2) |

Connectors needed: Slack (`slack_read_channel`, `slack_read_thread`, `slack_get_reactions`), Google Sheets (`get_values`, `update_values`, `update_spreadsheet`) and Google Drive (`search_files`). Read the `google-workspace` skill's `references/sheets.md` before the first write in a session if it is available.

**Never use `append_values` in this skill.** Appending inserts new rows directly under the last filled row and copies that row's formatting. On an empty sheet that's the header, so the new rows come out dark blue and bold. It also pushes the colour rules down below the data. Always write new rows into the existing empty rows with `update_values` at an exact range (Step 7).

## Modes

Work out the mode and the bot from the request. Default to **scheduled** when no mode is given.

| Mode | Trigger | Window of threads to scan | What it writes |
|---|---|---|---|
| scheduled | a scheduled task, or "update the <Customer> Q&A log" | catch-up window (Step 2) | adds new threads; re-checks every row whose Outcome is `Unknown` (and not manually overridden) and whose Date is within the Unknown re-check period; updates rows whose outcome changed; records any new manual overrides in Notes (Step 3) |
| sanity check | "sanity check the <Customer> log for the last X days" | today and the X−1 days before | adds any missing threads; re-classifies **every** thread in the window and updates rows whose Question, Answer, Outcome, Question group or Attempt is out of date, never changing a manually overridden Outcome; reports each change and lists overridden rows |
| backfill | "backfill the <Customer> log from YYYY-MM-DD" or "…last N days" | from the start date to today | same as sanity check. Before starting, read the channel once and report roughly how many bot threads the window holds; if it is more than about 40, say so and confirm before reading them all |
| setup | "set up Q&A tracking for <Customer> / #channel", or "repair the <Customer> Q&A log" | — | creates (or repairs) the bot's sheet from the template, fills in Config and creates the scheduled task. See **Setup mode** below; Steps 0–9 don't apply. |
| setup for another owner | "set up Q&A tracking for <Customer> for <owner>", "prepare the <Customer> Q&A log for <owner>", or "…to hand over to <owner>" | — | like setup, but **doesn't create a scheduled task**: the bot owner runs the scheduled updates on their own machine. Shares the sheet with the owner and unlocks Config for them (S7H), then tells the owner to run "repair". |

Connector note for setup: it also uses Drive `copy_file`, `get_file_metadata` and `share_file`, Slack `slack_search_channels`, `slack_search_users` and `slack_read_user_profile`, and the scheduled-task tools (`create_scheduled_task`, `list_scheduled_tasks`).

## Setup mode

Setup is interactive: confirm each looked-up value with the person running it before writing it (use the question tool when available), and never guess. Each step says what to do when something doesn't match.

There are two ways to run it:
- **Normal setup:** the bot owner runs it themselves. Steps S1–S9.
- **Setup for another owner:** someone (e.g. a maintainer) creates the sheet for a bot owner who will run the scheduled updates on their own machine, because the runs read Slack as whoever runs them. Steps S1–S6, then **S7H** instead of S7–S9. No scheduled task is created. The owner then runs **repair** on their own machine, which checks the sheet and creates the task there.

### S1. Work out the customer and channel

1. **Customer name:** list the Drive folder (`parentId = '1N4NaHTleViGrBnalPCRgf8Hbr9AMHzbs'`, following `nextPageToken`) and read the `<Customer> Slack Agent Performance Questionnaire` titles. Use the customer's name **exactly as spelled there** (e.g. `Cable One`, `IQ Fiber`). If the customer has no questionnaire, ask the owner for the spelling.
2. **Channel:** if the owner gave a channel name, use it. Otherwise search with `slack_search_channels` (`channel_types = public_channel,private_channel`), keywords from the customer name. The CAI channels are usually named `#cai-helper-<customer>`. Confirm the channel with the owner and note its ID.
3. **Access:** read the channel once (`slack_read_channel`, `limit = 50`). If that fails, the owner's Slack account isn't a member. Stop and ask them to join the channel first.

### S2. Check for an existing sheet

Search the folder for `title contains '<Customer> Slack Agent Q&A Log'` (follow `nextPageToken`), then **keep only files whose title is exactly** `<Customer> Slack Agent Q&A Log`. Drive's "contains" match is loose and also returns the questionnaire.
- **None:** continue with S3.
- **One:** don't create another. Switch to **repair**: check it against S5 and S6 (including protections), fill in or correct only what's missing or wrong (confirming each change with the owner), check the scheduled task (S7), and report. Never clear Log or Run log rows.
  - **Repair by the bot owner after a hand-over** (the sheet was made with setup for another owner, so Scheduled task ID is empty): check that the person running repair is the Bot owner in Config (if not, ask before going on). Then create the scheduled task on their machine (S7) and finish with S9, including "Run now" and "always allow". Skip S8 unless they ask for a backfill.
  - In setup for another owner, finding an existing sheet means S7H applies to it: check it, then share and unlock it for the owner.
- **More than one:** stop and list them; the owner decides which to keep.

### S3. Find the bot and the escalation people

1. **Bot:** in the messages read in S1.3, find top-level messages that tag a user and get replies from that user. Mentions look like `<@U0C54DM6YDP|CAI Brightspeed Helper>`, which gives the bot's user ID and display name, and the bot usually adds `:eyes:` to messages it picks up. Confirm the bot name and ID with the owner.
2. **Escalation people:** ask the owner who should be tagged when an answer is wrong (one or more people). Look each one up with `slack_search_users` and confirm the match (name, title, ID). Keep the names and IDs in the same order.
3. **Bot owner:** the person running setup, unless they name someone else. In setup for another owner, it's the named owner: look them up with `slack_search_users`, get their email (from the result or `slack_read_user_profile`) and confirm both name and email. The email is needed in S6 and S7H.
4. **Time zone:** ask, offering the owner's local time zone (`date +%Z` in the shell) as the default. Store an IANA name such as `Europe/Paris`. In setup for another owner, it's the **owner's** time zone, not that of the person running setup; ask for it.
5. **Timeout before answer counts as:** ask, with `Unknown` as the default and `Not successful` as the alternative. Explain briefly: Unknown matches the Brightspeed log; Not successful matches how the test questionnaires count "Timed Out".

### S4. Copy the template

1. `copy_file` with `fileId = 1vYL9K7rzclNLwARrfvRsXM41pyUOel04mG_PIe_mgYI`, `parentId = 1N4NaHTleViGrBnalPCRgf8Hbr9AMHzbs`, `title = <Customer> Slack Agent Q&A Log`.
2. Check the reply: the title must match and `parentId` must be the folder. If the copy landed somewhere else (Drive puts it in the owner's My Drive when they can't write to the folder), say so, give the link, and ask the owner to get edit access to the folder. Don't move it yourself: Drive may refuse, and the owner should fix the access. Keep going with setup only if the owner agrees to use the copy where it is for now.
3. Note the new sheet's ID and link.

### S5. Fill in Config

1. `get_values` on `'Config'!A:B` of the new sheet, and map each setting name to its row.
2. Write each value into its own cell (`'Config'!B<row>`), one cell per setting, leaving rows you don't change alone:
   - Customer name (S1.1), Bot name and Bot user ID (S3.1)
   - Slack channel name and ID (S1.2)
   - Escalation user(s) and Escalation user ID(s), comma-separated in the same order (S3.2)
   - Bot owner (S3.3), Time zone (S3.4), Timeout before answer counts as (S3.5)
   - Leave the other defaults unless the owner asks to change them.
   Prefix any value that starts with `=`, `+`, `-` or `@` with `'`.
3. Read `'Config'!A:B` back. Every required setting must be filled in and must match what you wrote.

### S6. Check the sheet

- The tabs are `Log`, `Run log` and `Config`.
- The Log and Run log headers match Step 1.6.
- Log has the three Outcome colour rules on column D, and Run log has the three Status colour rules on column B (`get_spreadsheet` with `fields: ["sheets.properties.title", "sheets.conditionalFormats.booleanRule.condition"]`).
- **Protections** (`get_spreadsheet` with `fields: ["sheets.properties.title", "sheets.protectedRanges"]`, on both the bot's sheet and the template). The sheet must have these, matching the template:

  | Tab | Protected range | Type | Editors |
  |---|---|---|---|
  | Config | the whole tab | **locked** (not warning-only) | the template's Config editors (the maintainer) **plus the bot owner's email** |
  | Log | columns A–C (`startColumnIndex 0`, `endColumnIndex 3`, all rows) | warning-only | any |
  | Log | columns E–L (`startColumnIndex 4`, `endColumnIndex 12`, all rows) | warning-only | any |
  | Log | header cell D1 (`startRowIndex 0`, `endRowIndex 1`, `startColumnIndex 3`, `endColumnIndex 4`) | warning-only | any |
  | Run log | the whole tab | warning-only | any |

  Column D below the header (Outcome) must **not** be protected, so reviewers can override outcomes. Warning-only ranges show a confirmation pop-up but don't block anyone; their editor list doesn't matter.

If anything is missing (most likely in repair), restore it to match the template rather than inventing new formatting. Read the template's settings for reference if needed.

**Restoring protections** with `update_spreadsheet`:
- A missing range: `addProtectedRange` with the same `range` (with this sheet's `sheetId`), `description` and `warningOnly` as the template's. For Config, set `editors.users` to the template's Config editors plus the bot owner's email.
- Config exists but the bot owner isn't an editor: `updateProtectedRange` with the range's `protectedRangeId`, `editors.users` = the current editors plus the owner's email, and `fields: "editors"`. Always send the full list; it replaces the old one.
- A protection on column D below the header, or Config set to warning-only: fix it to match the table (`deleteProtectedRange` or `updateProtectedRange`).
- If Sheets refuses a protection change (only the file owner and a range's own editors can change it, so this can happen in repair run by the bot owner), don't stop. Report exactly what's missing or wrong and ask the person who created the sheet to fix it. Carry on with the rest of setup.

### S7H. Hand over to the bot owner (setup for another owner only)

Do this instead of S7–S9. Don't create a scheduled task, and leave Config's Scheduled task ID empty: the owner's repair run fills it in.

1. **Share the sheet** with the owner as editor: Drive `share_file` with the owner's email and role `writer`. If they already have edit access (e.g. through the folder), say so and skip. If Drive refuses, give the person running setup the link and ask them to share it by hand.
2. **Config protection:** check again that the owner's email is among the Config editors (S6). Without it, their repair run can't write the task ID.
3. **Backfill:** only if the person running setup asks for one; then run S8 as normal. Otherwise logging starts with the owner's first scheduled run.
4. **Reply** with a short summary:
   - the sheet link, and that it's in the testing-suite folder
   - the Config values filled in (Bot owner = the owner)
   - the protection and sharing results, including anything that couldn't be fixed
   - what the owner does next, ready to paste to them:
     - get the `cai-helper-qa-tracker` skill (shared from the maintainer's Claude account), the Slack, Google Sheets and Google Drive connectors, and membership of the bot's channel
     - in a new Cowork task, ask: *"Use the cai-helper-qa-tracker skill to repair the <Customer> Q&A log."*
     - when asked, pick a run time when their computer is usually on, outside 15:00–18:00
     - open the new task under Scheduled, click **Run now** once and choose **"always allow"** for the Google Sheets and Slack tools
     - check that the sheet's Run log shows a **completed** row

### S7. Create the scheduled task

1. Task ID: `cai-qa-log-<customer>`, in lower case with spaces turned into hyphens (e.g. `cai-qa-log-cable-one`). Check `list_scheduled_tasks` first. If a task for this sheet already exists, don't create a second one; report it instead.
2. Schedule: every two days, at a time the owner picks when their computer is normally on and awake. If they have no preference, offer a time outside 15:00–18:00 local, e.g. `cronExpression: "0 14 */2 * *"`.
3. Title: `<Customer> – Q&A log update`. Description: `Every two days, log new <Bot name> threads to the <Customer> Slack Agent Q&A Log and re-check Unknown outcomes.`
4. Prompt (self-contained, because each run starts fresh):
   `Run the cai-helper-qa-tracker skill in scheduled mode for the <Customer> bot, using the Q&A log sheet <sheet ID> (<link>). Follow the skill exactly. All bot settings are in the sheet's Config tab. Finish with the skill's short summary.`
5. Write the task ID into `'Config'!B<Scheduled task ID row>`.

### S8. Offer a backfill

Count the bot threads in the channel for the last 14 days (one `slack_read_channel` pass, following `cursor`, without reading the threads). Tell the owner the count, and offer a backfill over a period they choose. Over about 40 threads, warn that it takes a while and uses a lot of tokens. Run the backfill only if they say yes, using backfill mode (Steps 0–9) on the new sheet.

### S9. Approve the writes and report

1. Tell the owner, clearly and as the last action item: **open the new task under Scheduled in the sidebar, click "Run now" once, and choose "always allow" for the Google Sheets writes.** Without this, unattended runs stop at the first write.
2. Reply with a short summary:
   - the sheet link and whether it's in the testing-suite folder
   - the Config values filled in
   - the task ID and schedule
   - the backfill result, if one was run
   - anything the owner still needs to do: folder access, joining the channel, approving the writes

## Step 0: Find the bot's sheet

- If the request or scheduled task gives a sheet ID or link, use it.
- Otherwise search the Drive folder for the bot's sheet: `search_files` with `parentId = '1N4NaHTleViGrBnalPCRgf8Hbr9AMHzbs' and title contains '<Customer> Slack Agent Q&A Log'`. Follow `nextPageToken` until none comes back, then keep only files whose title is **exactly** `<Customer> Slack Agent Q&A Log` (the loose match also returns the questionnaire). If none or several remain, stop and say so; don't guess.
- Never run against the template sheet.

## Step 1: Read Config and check the sheet

1. `get_values` on `'Config'!A:B`. Read settings **by name in column A**, not by row position, so adding a setting never breaks older sheets.
2. Required settings: Customer name, Bot name, Slack workspace URL, Slack channel name, Slack channel ID, Bot user ID, Escalation user(s), Escalation user ID(s), Bot owner, Time zone, Config version. If any is empty, stop without writing anything and list what's missing.
3. Optional settings and their defaults when empty:

   | Setting | Default |
   |---|---|
   | Scan window (days) | 3 |
   | Unknown re-check (days) | 30 |
   | Answer length cap | 1500 |
   | Test tag pattern | `Q<n>A<n>` |
   | Timeout message text | `The agent run timed out` |
   | Timeout before answer counts as | `Unknown` (the other allowed value is `Not successful`) |
   | Scheduled task ID | none |

4. Escalation user(s) and Escalation user ID(s) are comma-separated lists in the same order. If the two lists have different lengths, stop and say so.
5. Config version must be `1`. If it isn't, stop and say the skill doesn't know this Config layout.
6. Check the sheet's layout: `'Log'!A1:L1` must be `Date, Question, Answer, Outcome, Notes, Asked by, Thread link, Thread ID, Last checked, Rule outcome, Question group, Attempt`, and `'Run log'!A1:H1` must be `Run at, Status, Mode, Window, Threads scanned, Rows added, Rows updated, Notes`. If either differs, stop: the sheet wasn't made from the current template.

**When a check fails, leave a trace.** If the Run log header is correct, add a Run log row in the first empty row (with `update_values`, as in Step 2.4) with Status `failed`, the mode and the reason in Notes (e.g. `Config: Slack channel ID is empty.`) before stopping, so a failed scheduled run is visible in the sheet. If the Run log header itself is wrong, write nothing and give the reason in the reply.

Below, `<channel>`, `<bot ID>`, `<escalation IDs>`, `<workspace>`, `<tz>` and the other settings mean the values from Config.

## Step 2: Start the Run log entry and work out the window

1. Get the current time with `TZ=<tz> date '+%Y-%m-%d %H:%M'`. This is the **run time**: use it for Run at and for Last checked on every row this run writes.
   **Dates and times are written as text.** Sheets turns `2026-12-08` into a date number and `2026-12-08 09:46` into `9:46`-style values. So always send them with a leading apostrophe: `'2026-12-08`, `'2026-12-08 09:46`. This applies to Log columns A and I, and to Run log columns A and D.
2. `get_values` on `'Run log'!A:H`.
3. **Close unfinished runs.** Any earlier row whose Status is still `started` belongs to a run that stopped partway. For each one, write only its Status and Notes cells: Status `failed`, Notes `Did not finish; found by the run at <now>.` (keep any existing Notes text after it).
4. **Add this run's row** in the first empty row of the Run log: one after the last row with a value in column A, from the read in 2.2. Write it with `update_values` on `'Run log'!A<row>:D<row>`: Run at = run time, Status = `started`, Mode, and Window if it's already known (sanity check and backfill; otherwise leave it empty and fill it in at 2.6). Remember the row number, so Step 8 can complete it.
5. **Window:**
   - *Scheduled:* find the most recent Run log row with Status `completed` and Mode `scheduled`, `sanity check` or `backfill`. Its Window ends on some date E. Start the window on the earlier of E − 1 day (one day of overlap) and today − (Scan window − 1). If there's no completed run, use today − (Scan window − 1). If the window is longer than the Scan window, say in the summary that this run is catching up after a missed or failed run.
   - *Sanity check / backfill:* the window from the request.
6. If the Window wasn't written in 2.4, write it now (`'Run log'!D<row>`) as `'YYYY-MM-DD to YYYY-MM-DD`.

## Step 3: Read the Log

`get_values` on `'Log'!A:L`. Columns:

| Col | Header | Content |
|---|---|---|
| A | Date | thread start date, `YYYY-MM-DD` |
| B | Question | the request text |
| C | Answer | the bot's answer text |
| D | Outcome | `Successful`, `Not successful` or `Unknown` (dropdown) |
| E | Notes | why the outcome was given, plus anything notable |
| F | Asked by | display name of the person who started the thread |
| G | Thread link | `=HYPERLINK("<permalink>","Open thread")` |
| H | Thread ID | parent message `ts`, stored as text |
| I | Last checked | `YYYY-MM-DD HH:MM` of the last run that checked the row against Slack (or recorded an override on it), whether or not anything changed |
| J | Rule outcome | the outcome the rules in Step 6 gave on the last run; written only by this skill |
| K | Question group | ID shared by every row that asks the same question (Step 5) |
| L | Attempt | 1, 2, 3… in date order within the question group |

Build a map of Thread ID → row number (row 2 is the first data row). Thread ID is the unique key: never add a second row for an ID already in the sheet. Keep this read: Step 9 compares against it.

**Manual overrides.** People correct Outcome (col D) by hand. A row is **manually overridden** when J is filled and D ≠ J. For an overridden row:
- Never change D. The reviewer's value stands.
- Still update J with the latest rule outcome, and keep the other columns current.
- Notes start with `Manual override: set to <D> by a reviewer (rules give <J>).`, with the words "Manual override" in bold (Step 7). Keep the rest of the Notes after it.
- Don't re-check it in scheduled mode just because J is Unknown; only sanity check and backfill revisit it.
A row with J empty counts as not overridden.

**Record new overrides on every run (all modes, including scheduled).** From the Step 3 read, find rows where J is filled, D ≠ J, and Notes don't yet start with `Manual override`. These are overrides a reviewer made since the last run. For each one, without reading Slack:
- Write its Notes cell (rich text, Step 7) as `Manual override: set to <D> by a reviewer (rules give <J>).`, followed by the existing Notes text.
- Write its Last checked cell.
- Count it in Rows updated, and list it in the Run log Notes (`New override recorded: row <n> (<J> → <D>).`).

**When the rules come to agree with an override.** If a re-check (sanity check or backfill) gives a Rule outcome equal to the reviewer's Outcome, write J = D. The row is then no longer overridden. Rewrite its Notes as **plain text** (no bold): drop the `Manual override: …` sentence, start with `Earlier manual override; rules now agree.`, then the new outcome reason and the other parts (Step 6 order).

## Step 4: Find and read the bot's threads

1. Convert the window start to a Unix timestamp at 00:00 in `<tz>`.
2. `slack_read_channel` with `channel_id = <channel>`, `oldest = <window start>`, `limit = 100`. Follow `cursor` until there are no more pages.
3. Keep a top-level message as a **bot thread** only if it mentions the bot (`<@<bot ID>`), wasn't posted by the bot, and isn't a join/leave notice. Messages between people that don't tag the bot are skipped.
4. **Deleted questions:** a deleted parent shows up as "This message was deleted" from Slackbot, without the bot mention. If such a message has replies from the bot (or the bot's `:eyes:` reaction), it was a bot thread whose question was deleted: skip it, don't count it in Threads scanned, and mention it with its `ts` in the Run log Notes.
5. In scheduled mode, also re-check every Log row whose Outcome is `Unknown`, isn't overridden, and is dated within the Unknown re-check period, even if it's outside the window.
6. Read each thread with `slack_read_thread` and `response_format = detailed`. The concise format leaves out reactions. Run the reads in parallel. Don't rely on reactions shown by `slack_read_channel`; they can lag.

**Threads scanned** = the bot threads read in this run (new ones in the window plus re-checked rows), not counting skipped deleted ones.

**Question (col B):** the parent text with the leading bot mention (`<@<bot ID>|…>`) and any trailing `*Sent using* <@…|Claude>` line removed, leading punctuation left over from the mention (such as `, `) trimmed, and Slack formatting converted to plain text as for the Answer (so `*Q15A1:*` becomes `Q15A1:`). Keep the test tag at the start of the question. Add attached file names at the end as `[file: name]`. If the text starts with `=`, `+`, `-` or `@`, prefix it with `'` so Sheets keeps it as text.

**Answer (col C):** the bot's **main answer** to the original request: the bot message (or messages) that actually responds to what was asked.
- Look only at bot replies posted before the first human follow-up that starts a new request. A clarification ("use whatever definition you have") or a request to resume after a timeout isn't a new request; keep going past it.
- These are **not** the main answer: progress messages ("On it", "Quick update", "Progress:", "Still running", "Data's done…"), file-only messages, and short trailing notes after the answer (a review reminder such as "The deck hasn't been reviewed yet…", a "Sources:" list, a message that only carries SQL or links). Add the names of any attached files at the end as `[files: a.sql, b.xlsx]`.
- If the answer was split into consecutive bot messages posted within about a minute of each other, join them with a blank line. Treat them as one answer message for reactions too (Step 6).
- If there are several separate answers before a follow-up (for example a first answer and a corrected one), use the last of them.
- If there's no substantive answer, write `(no answer)` plus what happened, e.g. `(no answer: run timed out)` or `(no answer yet)`.
- **Plain text:**
  - drop `*` and `_` used as emphasis, but keep underscores inside identifiers such as `bspd_v1_all_months`
  - keep a `*` that marks a footnote, as in `1.58%*`
  - drop inline backticks around code
  - keep `•` bullets as they are
  - turn `<url|label>` into `label (url)`
  - turn a code-block table into one line per row, with ` / ` between columns. Columns are separated by two or more spaces, so split on that, never on single spaces.
  - leave code blocks that aren't tables (such as SQL) out of the answer, and add `[SQL in thread]` instead
- **Length:** the whole cell, including `[files: …]`, must fit within the Answer length cap. Cut the text at a sentence or line break so it fits, then add ` … [truncated, see thread]`, then the `[files: …]` list on its own line.
- Apply the same `'` prefix rule as the Question.

**Asked by (col F):** the parent author's display name.

**Thread link (col G):** `=HYPERLINK("<workspace>/archives/<channel>/p<ts without the dot>","Open thread")`.

## Step 5: Group repeated questions

Keep **one row per thread** (each is a separate bot attempt with its own outcome) and link repeats with Question group (K) and Attempt (L). Compare each new row against **every row already in the sheet**, not just the window.

1. **Test tag:** if the question starts with a tag matching the Test tag pattern (e.g. `Q15A1:`, which in Slack often appears in bold as `*Q15A1:*`), the group is `Q<number>` (here `Q15`). Strip the tag before any text comparison.
2. **Same or near-identical text:** otherwise compare with all existing rows, ignoring case, punctuation, spacing, the test tag, curly vs straight quotes and small wording differences (a typo, "pls" vs "please", reordered clauses). If it asks for the same thing (same metric, provider, period, geography and output), it joins that row's group, including a tagged `Q<number>` group.
3. **Different parameters are different questions:** a different month, quarter, cluster, provider, metric or output format means a new group.
4. **New question:** start group `G<n>`, one more than the highest `G` number in column K. When several new groups start in one run, number them in thread date order (the earliest gets the lowest number).
5. If a `Q<number>` tag is reused for a clearly different question, still group by the tag and add `Tag Q<n> reused for a different question.` to Notes.

**Attempt:** position in the group by thread date and time (1 = earliest). If a backfill adds an older thread to a group, renumber that group so attempts stay in date order, and update the affected rows.

**Repeat notes:**
- Attempt 2 and above: `Repeat of <date> <HH:MM>, asked by <name> (<group> attempt <n>).`, using attempt 1's date, time and asker.
- Attempt 1, when there is exactly one repeat: `Asked again on <date> at <HH:MM> by <name> in a separate thread (<group> attempt 2).`
- Attempt 1, when there are more: `Asked again: <group> has <N> attempts, latest on <date> by <name>.`
When a new attempt joins a group, update attempt 1's Notes cell too, even if that row is outside the window.

## Step 6: Classify the outcome

Only **human** activity counts. Ignore every message and reaction from the bot (`<bot ID>`). The bot adds `:eyes:` to messages it picks up; that's never a signal.

**Where reactions count.** A 👍 or 👎 reaction counts only when it is on **the question** (the parent message) or on **the first answer**. The first answer is the main answer (the message or messages used for col C) plus every other bot message that delivers it and was posted **before the first human reply** in the thread: preview images, file-only messages, SQL or links messages and trailing notes (e.g. a 👍 on the slide preview image counts). Reactions on anything else don't decide the Outcome: progress messages ("On it", "Quick update", …) and the bot's messages after the first human reply, including its answers to later follow-up requests. Mention them briefly in Notes if they're present (e.g. `Also 👍 from <name> on a follow-up answer.`). A reaction can come from anyone except the bot, not only the asker.

**Positive signal (P):**
- a counted reaction named `+1` or `thumbsup` (any skin tone, e.g. `+1::skin-tone-2`), or
- a human reply containing 👍, `:+1:` or `:thumbsup:` that refers to the answer.

**Negative signal (N):** any of:
- a counted reaction named `-1` or `thumbsdown` (any skin tone), or a human reply containing 👎, `:-1:` or `:thumbsdown:` that refers to the answer;
- a human reply (not the parent question) that **tags an escalation user about the answer**. That means the answer is wrong, incomplete or can't be produced, the bot is missing data or documents it needs to answer, or the person asks the escalation user to check the answer. A tag about **process** doesn't count: checking that knowledge or Playbook updates uploaded, merging PRs, access or admin unrelated to this answer, or general feedback on the workflow. Record a process tag in Notes (`<Escalation name> tagged by <name> about process (not counted): '<quote>'`);
- a human reply that is negative about the bot's answer. That means it says the answer is wrong, incorrect, incomplete or doesn't answer the question; corrects the bot's numbers or method; **questions why the bot's numbers differ from the person's own numbers** (e.g. "can you tell me why my numbers aren't matching yours?"); or expresses frustration with the result.
Clarifications, follow-up instructions, requests for more analysis, requests to resume, and neutral or positive comments are not negative.

Whenever a 👍 or 👎 reaction is present on a message, call `slack_get_reactions` on it to confirm at least one reactor isn't the bot and to get their name for Notes.

**Outcome:**

| P | N | Outcome | Notes must say |
|---|---|---|---|
| yes | no | `Successful` | who gave the 👍 and on which message |
| no | yes | `Not successful` | what triggered it: `👎 from <name> on <message>.`, `<Escalation name> tagged by <name>: '<short quote>'` and/or `Negative comment by <name>: '<short quote>'` |
| yes | yes | `Unknown` | both signals, e.g. `Conflicting: 👍 from <name>; 👎 from <name>.` |
| no | no | `Unknown` | `No feedback.` or the most relevant human comment, e.g. `Positive comment, no 👍: '<quote>'` |

**Bot timeouts.** A bot message containing the Timeout message text means a run timed out. What counts is when it happened:

- **Before the bot had answered the original request** (no substantive answer yet, as defined for col C), including when the asker had to ask it to resume:
  - If *Timeout before answer counts as* is `Unknown`: the Outcome is `Unknown` whatever P and N say. Notes, in this order: `Bot run timed out (Outcome kept Unknown).`, then `Run completed after resume.` or `No answer after timeout.`, then what the feedback says: `👍 from <name> (would be Successful).`, `👎 from <name> (would be Not successful).`, `<Escalation name> tagged by <name>: '<quote>' (would be Not successful).`, `Conflicting: …` or `No 👍 or negative feedback.`
  - If it's `Not successful`: the Outcome is `Not successful` whatever P and N say. Notes: `Bot run timed out before answering (counted as Not successful in Config).`, then the same resume and feedback parts as above.
- **After the bot had already answered the original request** (during a follow-up request in the thread): ignore the timeout for the Outcome and classify with the table. Add `Bot run timed out later, during a follow-up request (<short description>); the original answer was already complete.` to Notes.

**Order of the parts in Notes** (leave out parts that don't apply):
1. `Manual override: …` (overridden rows only, in bold; Step 7)
2. `Was <old outcome>.` (only when the Outcome changed in this run)
3. The outcome reason, from the table, or the timeout sentences
4. Reactions or tags that didn't count (process tags; reactions on other messages)
5. The repeat note (Step 5)
6. Anything else a reviewer would want, briefly: follow-up requests in the thread, the bot stopping to ask a clarifying question, files posted to Drive instead of Slack.

Keep each part to one short sentence and quotes under about 120 characters.

## Step 7: Write to the Log

- **New threads:** write them into the empty rows below the data, oldest first, with `update_values` on an exact range: from the first empty row (one after the last row with a Thread ID in column H, from the Step 3 read), e.g. `'Log'!A23:L32`. Columns A–L, J = D. Send **at most 10 rows per call** and move the start row on each time. Never use `append_values` (see the note at the top). Thread ID, Date and Last checked go in with a leading `'` (Step 2.1). Build each row once and send it; don't print the full answers again elsewhere.
- **Running out of rows:** if the new rows would go past the sheet's last row (`get_spreadsheet` with `fields: ["sheets.properties.gridProperties.rowCount"]`), first add 500 rows with `update_spreadsheet` `appendDimension` (`sheetId`, `dimension: "ROWS"`, `length: 500`). Then copy the body format onto them from row 2 with `copyPaste` and `pasteType: "PASTE_FORMAT"`, so they match the rows above.
- **Changed rows (not overridden):** `update_values` on `'Log'!A<row>:L<row>` with all 12 values in column order, J = D. When an Outcome changes, start Notes with the old value, e.g. `Was Unknown. Successful: 👍 from <name> on the bot's answer.`
- **Changed rows (overridden):** write every column except D. Re-read `'Log'!D<row>` just before writing and leave it as it is.
- **Bold "Manual override":** a plain value write clears bold text, so write an overridden row's Notes cell with `update_spreadsheet`:
  `{"updateCells": {"start": {"sheetId": 0, "rowIndex": <row-1>, "columnIndex": 4}, "rows": [{"values": [{"userEnteredValue": {"stringValue": "Manual override: …"}, "textFormatRuns": [{"startIndex": 0, "format": {"bold": true}}, {"startIndex": 15, "format": {"bold": false}}]}]}], "fields": "userEnteredValue,textFormatRuns"}}`
  and write that row's other columns on ranges that skip D and E (`'Log'!A<row>:C<row>` and `'Log'!F<row>:L<row>`). If a reviewer removes an override (D set back to equal J), rewrite Notes as plain text without the "Manual override" sentence. If the rules come to agree with an override, follow "When the rules come to agree with an override" in Step 3.
- **Write only the cells you mean to change.** When only some cells of an existing row change (an "Asked again" note, Last checked), write just those cells, e.g. `'Log'!E<row>`. Never write a partial row into a range starting at column A. Before every `update_values`, check that the range's first column matches the first value and that there's one value per column.
- **Rows checked but unchanged:** always update Last checked. Every existing row whose thread this run read from Slack (logged threads in the window and re-checked Unknown rows) gets the run time in col I, even if nothing else changed. A Last-checked-only write doesn't count in Rows updated. Write only col I, e.g. `'Log'!I<row>` with `'<run time>`; rows next to each other can go in one range such as `'Log'!I20:I22`, but only if every row in the range was checked.
- Never delete rows. If a logged thread no longer exists in Slack, leave the row and mention it in the Run log Notes.

## Step 8: Complete the Run log entry

Write this run's row (from Step 2), cells B and E–H only: Status `completed`, Threads scanned, Rows added, Rows updated, and Notes (catch-up, skipped or deleted threads, overrides kept, new overrides recorded, overrides the rules now agree with, new repeats, cells restored, anything odd).

If the run can't finish (a connector keeps failing, Config is invalid after the row was started, the sheet layout is wrong), set Status `failed` with the reason in Notes before stopping. If the run stops without being able to write at all, the next run marks the row `failed` (Step 2.3).

## Step 9: Verify and report

1. Read the Log again, **without the Answer column** to keep it small: `get_values` on `'Log'!A:B` and `'Log'!D:L`. Read `'Log'!C<row>` only for rows where you need to check an answer. Check:
   - no duplicate Thread IDs
   - every row in the window has an Outcome, Rule outcome, Question group and Attempt
   - attempts in each group run 1, 2, 3… in date order with no gaps
   - no overridden Outcome changed, and every overridden row's Notes starts with "Manual override"
   - no `#ERROR!` or `#NAME?` in column G
   - columns A and I (and Run log A) read back as `YYYY-MM-DD` and `YYYY-MM-DD HH:MM` text, not as date numbers or single-digit hours. Rewrite any that aren't, with a leading `'`.
   - **formatting is intact.** Check with `get_spreadsheet`, `fields: ["sheets.properties.title", "sheets.conditionalFormats.ranges"]`: the three colour rules on Log column D and Run log column B must start at row 2 (`startRowIndex: 1`). Also check one row written this run (`includeGridData`, range `'Log'!D<row>`, field `sheets.data.rowData.values.effectiveFormat.textFormat.bold`): it must not be bold. If either is wrong, restore them as in setup step S6, using the template as the reference.
   - every row that existed before this run still has the Step 3 values in Date (A), Question (B), Answer (C) and Thread ID (H), unless you meant to change them. Column B must always hold question text, never a date or a number.
   If anything changed by mistake, restore the Step 3 value (column B with `updateCells` and `fields: "userEnteredValue,userEnteredFormat.numberFormat"`, which also clears a stray date format) and add it to the Run log Notes.
2. Reply with a short summary: bot, window (and whether it was a catch-up), threads scanned, rows added, rows updated (old → new outcome), new repeats (row → group and attempt), and the window's totals by outcome. Link the sheet.
3. In sanity check mode, also list any thread whose Question or Answer text was corrected, and every overridden row (Outcome vs Rule outcome).

## Edge cases

- **Thread still in progress** (no answer yet): log it with `(no answer yet)` and `Unknown`; scheduled runs re-check it while it's Unknown.
- **An escalation user starts the thread:** the parent is the question, not a comment, so it's not a negative signal. Only replies count.
- **A second, different question in the same thread:** still one row, grouped by the original question. Mention it in Notes ("follow-up request in thread").
- **Re-asking inside the same thread** (e.g. "resume") isn't a new attempt; only a new top-level thread is.
- **More than 100 replies:** follow the `cursor` on `slack_read_thread`.
- **Slack or Sheets call fails:** retry once. If it still fails, write what you can, set the Run log row to `failed` with the error, and say so in the reply.
- **Unattended runs:** a scheduled task can't approve Google Sheets writes by itself. If a write is refused because it needs approval, the run can't finish; the next run catches up (Step 2). The owner fixes it by opening the task, clicking "Run now" and allowing the Sheets writes permanently.
