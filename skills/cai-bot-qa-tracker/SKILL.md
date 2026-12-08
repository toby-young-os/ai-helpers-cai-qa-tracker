---
name: cai-bot-qa-tracker
description: Log questions asked of the CAI Brightspeed Helper Slack bot (#cai-helper-brightspeed) into a Google Sheet with date, question, answer and an outcome (Successful / Not successful / Unknown) worked out from thumbs-up reactions, negative comments, tags of kyle.cornetta and bot timeouts, grouping repeated questions and keeping reviewers' manual outcome overrides. Use for the scheduled every-two-days run, for a "sanity check last X days" of the sheet against Slack, for a backfill from a start date, or whenever someone asks to update, check or audit the CAI helper / knowledge bot Q&A log or success tracker.
---

# CAI Helper Q&A tracker

Records each request made to the CAI Brightspeed Helper bot in Slack as one row in a Google Sheet, and classifies whether the answer worked.

## Config

| Setting | Value |
|---|---|
| Slack channel | `#cai-helper-brightspeed`, ID `C0C4WNNR44T` (private) |
| Slack workspace URL | `https://comlinkdata.slack.com` |
| Bot user ID | `U0C54DM6YDP` ("CAI Brightspeed Helper") |
| Escalation user | kyle.cornetta, ID `U02T5TTJ3` |
| Google Sheet ID | `1iKzDei87ablDnxZgQ0JIy-PAAhmZA4hYHwysMIvqcdc` (TEST sheet; replace with the real log sheet when it exists) |
| Log tab | `Log` (sheetId 0) |
| Run log tab | `Run log` (sheetId 1) |
| Dates | Use the date of the thread's first message as Slack reports it (the connector's local time). |

Connectors needed: Slack (`slack_read_channel`, `slack_read_thread`, `slack_get_reactions`) and Google Sheets (`get_values`, `append_values`, `update_values`, `update_spreadsheet`). Read the `google-workspace` skill's `references/sheets.md` before the first write in a session if it is available.

## Sheet formatting

When pointing the skill at a new sheet, or if the Outcome colours are missing, set these conditional-format rules on `Log!D2:D`:

| Rule | Format |
|---|---|
| text equals `Successful` | green fill (#B7E1CD) |
| text equals `Not successful` | red fill (#F4C7C3) |
| text equals `Unknown` | yellow fill (#FCE8B2) |

Overridden rows look exactly like other rows in the Outcome column (same colour, plain text). Don't add any conditional-format rule for overrides. The override is marked only by the bold words "Manual override" at the start of Notes (see Step 5). Also set a dropdown on `D2:D` (Successful, Not successful, Unknown), freeze row 1, centre columns K and L, and give the Run log tab the same header style.

## Modes

Work out the mode from the request. Default to **scheduled** when the request gives none.

| Mode | Trigger | Window of threads to scan | What it writes |
|---|---|---|---|
| scheduled | the scheduled task, or "run the tracker" | today and the 2 days before (3 calendar days) | appends new threads; re-checks every row whose Outcome is `Unknown` (and not manually overridden) and whose Date is within the last 30 days, and updates it if the outcome changed |
| sanity check | "sanity check last X days" | today and the X−1 days before | appends any missing threads; re-classifies **every** thread in the window and updates rows whose Question, Answer, Outcome, Question group or Attempt is out of date, never changing a manually overridden Outcome; reports each change and lists overridden rows |
| backfill | "backfill from YYYY-MM-DD" or "backfill last N days" | from the start date to today | same as sanity check |

## Step 1: Read the sheet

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
| H | Thread ID | parent message `ts`, stored as text (e.g. `1796307655.380579`) |
| I | Last checked | `YYYY-MM-DD HH:MM` of the run that last wrote the row |
| J | Rule outcome | the outcome the rules in Step 4 gave on the last run; written only by this skill |
| K | Question group | ID shared by every row that asks the same question (see Step 3b), e.g. `Q15` or `G4` |
| L | Attempt | 1, 2, 3… in date order within the question group |

Build a map of Thread ID → sheet row number (row 2 is the first data row). Thread ID is the unique key: never add a second row for an ID already in the sheet. Keep this Step 1 read: Step 6 compares against it.

**Manual overrides.** People review the sheet and correct Outcome (col D) by hand. A row is **manually overridden** when J is filled and D ≠ J. For an overridden row:
- Never change D. The reviewer's value stands.
- Still update J with the latest rule outcome, and keep the other columns current.
- Make sure Notes starts with `Manual override: set to <D> by a reviewer (rules give <J>).` Keep the rest of the Notes after it.
- Don't re-check it in scheduled mode just because J is Unknown; only sanity check and backfill revisit it.
- List overridden rows in the sanity-check report, so reviewers can see where their call differs from the rules.
A row with J empty (written before this column existed) is treated as not overridden.

## Step 2: Find bot threads in Slack

1. Get the current time with `date` in the shell and compute the window start as 00:00 local time on the first day of the window, as a Unix timestamp.
2. `slack_read_channel` with `channel_id = C0C4WNNR44T`, `oldest = <window start>`, `limit = 100`. Follow `cursor` until there are no more pages.
3. Keep a top-level message as a **bot thread** only if all are true:
   - its text mentions the bot (`<@U0C54DM6YDP`),
   - it was not posted by the bot itself,
   - it is not a join/leave notice.
   Messages between people that don't tag the bot (status updates, guidance to testers) are not requests and are skipped.
4. For scheduled mode, also add every row from the sheet whose Outcome (D) is `Unknown`, that is not manually overridden, and that is dated within the last 30 days to the list to re-check, even if it is outside the 3-day window.

## Step 3: Read each thread

For each bot thread, call `slack_read_thread` with `response_format = detailed` (the concise format leaves out reactions). Run the reads in parallel. Don't rely on the reactions shown by `slack_read_channel`; they can lag behind the thread read.

**Question (col B):** the parent message text with the leading bot mention (`<@U0C54DM6YDP|CAI Brightspeed Helper>`) removed and any trailing `*Sent using* <@...|Claude>` line removed. Note any attached file names at the end as `[file: name]`. If the text starts with `=`, `+`, `-` or `@`, prefix it with `'` so Sheets keeps it as text.

**Answer (col C):** the bot's main answer to the original request:
- Take bot replies posted before the first human follow-up that starts a new request in the thread. (A clarification such as "use whatever definition you have", or a request to resume after a timeout, is not a new request; keep going past it.)
- Skip short progress messages ("On it", "Quick update", "Progress:", "Still running") and messages that only attach a file, but add the attached file names at the end as `[files: a.sql, b.xlsx]`.
- If several substantive bot replies remain, use the last one (it is usually the full answer).
- If the bot never replied with a substantive answer, write `(no answer)` plus what happened, such as `(no answer: run timed out)`.
- Convert Slack formatting to plain text: drop `*` and `_` emphasis markers, turn `<url|label>` into `label (url)`, and turn code-block tables into one line per row with ` / ` between values.
- If the answer is longer than 1,500 characters, cut it at a sentence or line break before 1,500 and add ` … [truncated, see thread]`. The thread link has the full answer.
- Apply the same `'` prefix rule as the Question.

**Asked by (col F):** the parent message author's display name.

**Thread link (col G):** `=HYPERLINK("https://comlinkdata.slack.com/archives/C0C4WNNR44T/p<ts without the dot>","Open thread")`.

## Step 3b: Group repeated questions

The same question is often asked more than once: test runs ask each question several times on purpose (`Q1A1`, `Q1A2`, `Q1A3`), people re-ask after a timeout, and testers repeat old questions weeks later. Keep **one row per thread** (each is a separate bot attempt with its own outcome) and link the repeats with Question group (K) and Attempt (L).

**Assign the group** for each new row, comparing against **every row already in the sheet**, not just the scan window:
1. **Test tag:** if the question starts with a tag like `Q15A1:` (pattern `Q<number>A<number>`), the group is `Q<number>` (here `Q15`). Strip the tag before any text comparison.
2. **Same or near-identical text:** otherwise compare the question with all existing rows, ignoring case, punctuation, spacing, the test tag, curly vs straight quotes and small wording differences (a typo, "pls" vs "please", reordered clauses). If it asks for the same thing (same metric, same provider, same period, same geography, same output), it joins that row's group. This also applies when an untagged question matches a tagged group: it joins the `Q<number>` group.
3. **Different parameters are different questions:** a different month, quarter, cluster, provider, metric or output format means a new group, even if the wording is otherwise the same.
4. **New question:** start a new group `G<n>`, where `<n>` is one more than the highest `G` number already in column K.
5. If the same `Q<number>` tag is used for clearly different questions, still group by the tag and add to Notes: `Tag Q<n> reused for a different question.`

**Attempt:** the row's position in its group by thread date and time (1 for the earliest). If a backfill adds an older thread to an existing group, renumber that group's attempts so they stay in date order, and update the affected rows.

**Notes for repeats (attempt 2 and above):** add `Repeat of <date> <HH:MM>, asked by <name> (<group> attempt <n>).` after the outcome reason, where the date and name are those of attempt 1. On attempt 1, when later attempts exist, add `Asked again: <group> has <N> attempts.` (or for a single repeat, e.g. `Asked again at 12:49 in a separate thread (Q15 attempt 2).`). When a new attempt joins a group, also update attempt 1's Notes to match, even if that row is outside the scan window. Write only that row's Notes cell (see Step 5), using the bold rule if it is overridden.

## Step 4: Classify the outcome

Only **human** activity counts. Ignore every message and every reaction from the bot (`U0C54DM6YDP`). The bot adds `:eyes:` to messages it picks up; that is never a signal.

**Positive signal (P):** any human gave a thumbs up anywhere in the thread:
- a reaction named `+1` or `thumbsup`, including skin-tone variants (`+1::skin-tone-2` etc.), on the parent or on any reply, or
- a human reply whose text contains 👍 or `:+1:` / `:thumbsup:`.
If a `+1` reaction is present, call `slack_get_reactions` on that message to confirm at least one reactor is not the bot, and to get the reactor's name for Notes.

**Negative signal (N):** any human reply (not the parent question) that:
- tags kyle.cornetta (`<@U02T5TTJ3`), or
- is negative about the bot's answer: says it is wrong, incorrect, incomplete, doesn't answer the question, failed, or corrects the bot's numbers or method, or expresses frustration with the bot's result (e.g. "this should really be a solved problem by now").
Clarifications, follow-up instructions ("use whatever definition you have"), requests to resume, and neutral or positive comments are not negative.

**Outcome:**

| P | N | Outcome | Notes must say |
|---|---|---|---|
| yes | no | `Successful` | who gave the 👍 and on which message |
| no | yes | `Not successful` | what triggered it: "Kyle tagged by <name>: '<short quote>'" and/or "Negative comment by <name>: '<short quote>'" |
| yes | yes | `Unknown` | both signals, e.g. "Conflicting: 👍 from <name>; Kyle tagged by <name>: '<quote>'" |
| no | no | `Unknown` | "No feedback" or the most relevant human comment, e.g. "Positive comment, no 👍: 'Answer matches my own calculations.'" |

**Bot timeouts.** A timeout message from the bot looks like ":stopwatch: The agent run timed out before completing". What it means depends on when it happened:

- **Before the bot answered the original request** (no substantive answer to the original request had been posted yet, as defined for the Answer column in Step 3): the Outcome is `Unknown` whatever the P and N signals say. This includes a timeout after which the asker had to ask the bot to resume. Notes must then say, in this order:
  1. `Bot run timed out (Outcome kept Unknown).`
  2. Whether the bot went on to give a full answer (e.g. after the asker asked it to resume): `Run completed after resume.` or `No answer after timeout.`
  3. What the feedback says about whether the run worked: `👍 from <name> (would be Successful).`, `Kyle tagged by <name>: '<quote>' (would be Not successful).`, `Conflicting: …`, or `No 👍 or negative feedback.`
  Example: "Bot run timed out (Outcome kept Unknown). Run completed after resume. 👍 from Melissa on the final answer (would be Successful)."
- **After the bot had already answered the original request** (the timeout happened while it worked on a follow-up request in the same thread): ignore the timeout when choosing the Outcome, and classify with the normal P and N table. Add to Notes: `Bot run timed out later, during a follow-up request (<short description>); the original answer was already complete.`

Also add to Notes, after the reason, anything a reviewer would want: the repeat note from Step 3b, a Kyle tag that looks like it is about process rather than the answer, the bot stopped to ask a clarifying question, etc. Keep Notes to two or three short sentences. Keep quotes under about 120 characters.

## Step 5: Write to the sheet

- **New threads:** one `append_values` call to `'Log'!A1` with all new rows (columns A–L, with J = D), oldest thread first. Write the Thread ID with a leading `'` (e.g. `'1796307655.380579`) so it stays text. Date as `YYYY-MM-DD`.
- **Updated rows (not overridden):** `update_values` on `'Log'!A<row>:L<row>` for each row whose content changed, sending all 12 values in column order, with J = D. When an Outcome changes, start Notes with the old value, e.g. "Was Unknown. Successful: 👍 from Melissa on bot answer."
- **Updated rows (manually overridden):** write every column except D. Re-read D just before writing (`get_values` on `'Log'!D<row>`) and leave it as it is.
- **Bold "Manual override" in Notes.** Plain value writes clear rich-text formatting, so whenever you write Notes for an overridden row (including the first time you detect the override), write that Notes cell with `update_spreadsheet` instead, using `updateCells` with `fields: "userEnteredValue,textFormatRuns"` and runs that make characters 0–14 bold and the rest plain:
  `{"updateCells": {"start": {"sheetId": 0, "rowIndex": <row-1>, "columnIndex": 4}, "rows": [{"values": [{"userEnteredValue": {"stringValue": "Manual override: …"}, "textFormatRuns": [{"startIndex": 0, "format": {"bold": true}}, {"startIndex": 15, "format": {"bold": false}}]}]}], "fields": "userEnteredValue,textFormatRuns"}}`
  Write the other columns of that row with `update_values` on ranges that skip both D and E (e.g. `'Log'!A<row>:C<row>` and `'Log'!F<row>:L<row>`), so the bold formatting isn't wiped. If a reviewer removes an override (D set back to equal J), rewrite Notes without the "Manual override" sentence as plain text.
- **Write only the cells you mean to change.** When only some columns of an existing row change (for example adding the "Asked again" note to an attempt-1 row, or updating Last checked), write just those cells, e.g. `'Log'!E<row>` alone. Never write a partial row into a range that starts at column A. Before every `update_values`, check that the range's first column matches the first value you are sending and that there is exactly one value per column in the range. A date written into column B is the typical sign this went wrong.
- Rows that were checked and did not change: update only column I (Last checked) when convenient; this is optional.
- Never delete rows. If a thread in the sheet no longer exists in Slack, leave the row and mention it in the Run log notes.
- **Run log:** append one row to `'Run log'!A1`: Run at (`YYYY-MM-DD HH:MM`), Mode, Window (`YYYY-MM-DD to YYYY-MM-DD`), Threads scanned, Rows added, Rows updated, Notes (errors, skipped threads, overrides kept, new repeats, cells restored, anything odd).

## Step 6: Verify and report

1. `get_values` on `'Log'!A:L` again. Check: no duplicate Thread IDs, every row in the window has an Outcome, a Rule outcome, a Question group and an Attempt, attempts in each group run 1, 2, 3… in date order with no gaps, no manually overridden Outcome was changed, every overridden row's Notes starts with "Manual override", no `#ERROR!`/`#NAME?` in column G.
   Also compare every row that existed before this run with the Step 1 read: Date (A), Question (B), Answer (C) and Thread ID (H) must be unchanged unless you meant to change them. Column B must always hold question text, never a date or a number. If anything changed by mistake, restore the Step 1 value (writing column B with `updateCells` and `fields: "userEnteredValue,userEnteredFormat.numberFormat"` so a stray date format is cleared too) and note it in the Run log.
2. Reply with a short summary: window, threads scanned, rows added, rows updated (each with old → new outcome), new repeats found (row → group and attempt), and current totals for the window by outcome. Link the sheet.
3. In sanity check mode, also list any thread whose Question or Answer text was corrected, and every manually overridden row (Outcome vs Rule outcome).

## Edge cases

- **Thread still in progress** (bot hasn't answered yet): log it with `(no answer yet)` and `Unknown`. It will be re-checked on the next scheduled run because it is Unknown.
- **Kyle starts the thread himself:** the parent is the question, not a comment, so it is not a negative signal. Only replies count.
- **Someone asks a second, different question inside the same thread:** still one row per thread, grouped by the original question. Mention it in Notes ("follow-up request in thread").
- **Re-asking inside the same thread** (e.g. "resume" or asking again in the replies) is not a new attempt; only a new top-level thread is.
- **Deleted parent message:** skip the thread and mention it in the Run log.
- **More than 100 replies:** follow the `cursor` on `slack_read_thread`.
- **Slack or Sheets call fails:** retry once. If it still fails, write what you could, log the error in the Run log, and say so in the reply.
