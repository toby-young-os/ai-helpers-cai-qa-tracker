# Q&A tracking for all CAI helper bots

A plan to extend the CAI Brightspeed Helper Q&A tracker to every CAI helper bot, so that each bot owner can set up and run logging for their own bot.

## Status (9 December 2026)

- **9 December:** both scheduled runs completed cleanly; reaction and Last checked rules updated (section 9, "Scheduled runs of 9 December"). TDS and Astound setup can go ahead.
- **Switch-over plan (Phase 4) — ask Toby before doing any of it.** After the 11 December run, check that row 25 became Successful under the new reaction rule and that Last checked was updated on checked rows. If that's clean, *propose* retiring the old skill, and only go ahead once Toby says yes:
  1. Delete the scheduled task `cai-bot-qa-tracker-run`.
  2. Remove the `cai-bot-qa-tracker` skill from Toby's Claude account.
  3. Delete `skills/cai-bot-qa-tracker/` from the repo (git history keeps it).
  4. Archive or trash the TEST sheet `1iKzDei87ablDnxZgQ0JIy-PAAhmZA4hYHwysMIvqcdc`.
  5. Remove "Not for the older Brightspeed TEST sheet…" from the general skill's description, re-save the skill, and update the README and this plan.
  The skill shared with Teodora is only `cai-helper-qa-tracker`; she never needs the old one.

- **General skill `cai-helper-qa-tracker`:** built, saved to Toby's account; branch `general-skill` is being merged into `main`. Phases 1 and 2 of section 9 are done.
- **Brightspeed on the general skill:**
  - [Brightspeed Slack Agent Q&A Log](https://docs.google.com/spreadsheets/d/130iGl2RfAXYPcix6dyST30qocD2JF_xOnDlGNCeP-cM/edit), backfilled from 24 November.
  - Its task `cai-qa-log-brightspeed` runs at 14:30 every 2 days. Toby ran it once by hand and approved the Sheets writes, and it completed cleanly.
- **Running side by side:** the original skill `cai-bot-qa-tracker` (task at 14:00, TEST sheet) continues as a baseline until the Phase 4 switch-over.
- **Open:**
  - Do negative comments about follow-up answers count (section 9, Phase 2 "Still open")?
  - Which value should the timeout setting have for each bot?
  - Which bot is the second pilot?
  - The points under section 9, "Points to decide".
- **Next:** watch a few scheduled runs, compare both Brightspeed sheets, then switch over (Phase 4) and pilot a second bot (Phase 3).

The sections below are the history of the plan, kept as written; section 9 has the detail of what was built and tested.

## Where we were on 4 December (before the general skill)

The skill `cai-bot-qa-tracker` is live for the Brightspeed bot (on a test sheet):

- **Every two days**, a scheduled task logs each new request made to the bot in `#cai-helper-brightspeed` (last 3 days) to a Google Sheet: date, question, answer and outcome.
- **Outcome rules:**
  - a 👍 from a person means Successful
  - a negative comment, or a tag of the escalation person (kyle.cornetta), means Not successful
  - both signals, or neither, means Unknown, with the reason in Notes
  - a bot timeout is always Unknown, and Notes say what the feedback suggests
- **Manual overrides:** a reviewer can change the Outcome by hand. The skill keeps their value, records what the rules gave in a "Rule outcome" column, and marks the row with a bold "Manual override" at the start of Notes.
- **Repeated questions:** each thread stays as its own row, and repeats share a Question group (from the test tag, e.g. `Q15`, or by near-identical text, e.g. `G4`) with an Attempt number. This shows whether the bot answers the same question consistently.
- **Modes:** scheduled (the default), sanity check over the last X days, and backfill from a date.
- **Safeguards:** it writes only the cells that change, and after each run it checks that earlier rows were not altered by mistake.

Everything specific to Brightspeed is currently written into the skill itself: the channel, the bot's Slack ID, the escalation person, the sheet ID and the time zone. That is the one thing that stops other bot owners from using it as it is.

## The idea in one paragraph

Turn the skill into **one shared, general skill** and move each bot's details into a **Config tab inside that bot's own log sheet**. Add a **setup mode**, so a bot owner can say "set up Q&A tracking for my bot" and the skill builds their sheet, fills in the Config tab and creates their scheduled task. There is then one copy of the rules for everyone, and owners manage their own bot's details by editing a cell in their own sheet.

## 1. Move the bot-specific details into a Config tab

Each bot's log sheet gets a third tab, `Config`, next to `Log` and `Run log`. The skill reads it at the start of every run, and the run stops if a required value is missing.

| Setting | Example (Brightspeed) | Required | Notes |
|---|---|---|---|
| Bot name | CAI Brightspeed Helper | yes | Used in summaries |
| Slack channel name | `#cai-helper-brightspeed` | yes | For people to read |
| Slack channel ID | `C0C4WNNR44T` | yes | What the skill uses |
| Bot user ID | `U0C54DM6YDP` | yes | The bot's own messages and reactions are ignored |
| Escalation user(s) | kyle.cornetta (`U02T5TTJ3`) | yes | A tag of any of them means Not successful. Several are allowed, comma-separated |
| Bot owner | Toby Young | yes | Who to contact about this log |
| Time zone | Europe/Paris | yes | For the Date column and the scan window |
| Scan window (days) | 3 | no, default 3 | Days covered by each scheduled run |
| Unknown re-check (days) | 30 | no, default 30 | How far back Unknown rows are re-checked |
| Answer length cap | 1500 | no, default 1500 | Characters kept in the Answer column |
| Test tag pattern | `Q<n>A<n>` | no | Used to group test-suite repeats |
| Timeout message text | "The agent run timed out" | no | In case a bot platform words it differently |
| Workspace URL | `https://comlinkdata.slack.com` | yes | For thread links |

**Why the sheet and not the skill or the scheduled task:**

- The owner can see and change the settings without editing a skill or a task.
- The settings travel with the sheet, so moving to a new sheet just means copying the tab.
- The scheduled task only needs the sheet's link. Everything else comes from Config, so tasks stay short and identical across bots.

The skill itself keeps only rules that are the same for every bot: outcome classification, overrides, grouping, timeouts, the write safeguards, formatting and verification.

## 2. Add a setup mode

A new mode, triggered by something like *"Set up Q&A tracking for #cai-helper-cableone"*. Steps:

1. **Find the channel and the bot.** Search Slack for the channel, read recent messages and identify the bot's user ID from the account that replies to tagged requests. Confirm both with the owner.
2. **Agree the escalation person(s).** Ask the owner who should be tagged when an answer is wrong, then look up their Slack IDs.
3. **Create the log sheet** in the owner's Google Drive, named for example `CAI Helper <Bot> – Q&A Log`, with:
   - `Log` tab: columns A–L (Date, Question, Answer, Outcome, Notes, Asked by, Thread link, Thread ID, Last checked, Rule outcome, Question group, Attempt), the header style, frozen header row, column widths, the Outcome dropdown and the three colour rules (green, red, yellow)
   - `Run log` tab with its headers
   - `Config` tab filled in from steps 1 and 2
4. **Create the scheduled task** for every two days, at a morning time outside 15:00–18:00, with a short prompt: *"Run the cai-bot-qa-tracker skill in scheduled mode for the sheet <link>."*
5. **Offer a backfill.** Suggest a start date and say roughly how many threads it covers first, because test-suite channels can hold over 100 threads in two weeks.
6. **Check it works.** Do one short scheduled run, check the sheet, and tell the owner what to look for.

Setup must also work when the sheet already exists, for example to repair missing formatting or fill in a Config tab that is only partly complete.

## 3. Share the skill with the team

**How to share it** (check with the Claude admin which options are turned on for the organisation):

- **Plugin:** package the skill, optionally with a setup command, as a plugin in an internal marketplace. Owners install it once and get updates automatically.
- **Skill sharing:** share the skill directly with each owner, or with the team.

Either way, changes to the rules are made once and reach every bot.

**What each bot owner needs:**

| Requirement | Why |
|---|---|
| Claude desktop app with Cowork | To run the skill and the scheduled task |
| Slack connector, signed in as themselves | To read their bot's channel |
| Membership of their bot's channel | Most CAI helper channels are private |
| Google Sheets connector (and Drive for setup) | To create and update the log sheet |
| App open when the task is due | Scheduled tasks run while the app is open. A missed run happens the next time the app opens, and the 3-day window covers a missed day |

**Who owns what:**

| Who | Responsible for |
|---|---|
| Skill maintainer (initially Toby) | The shared rules, releasing updates, helping owners with setup |
| Each bot owner | Their Config tab, their scheduled task, reviewing their sheet and setting overrides |
| Bot users and testers | Giving feedback in threads: 👍 when an answer is right, tag the escalation person when it isn't |

## 4. Optional: a combined view across bots

Every sheet has the same layout, so a combined view is straightforward:

- **Summary sheet:** one row per bot, pulling each bot's `Log` tab in with `IMPORTRANGE`, and showing for the last 7 and 30 days:
  - requests, and Successful / Not successful / Unknown counts and rates
  - share of requests with no feedback, which shows where testers need prompting
  - consistency: question groups where attempts disagree (one Successful and one Not successful)
  - regressions: groups whose latest attempt is worse than an earlier one (the Brightspeed churn question is a real example)
- **Or a weekly summary task** that reads every bot's sheet and posts a short digest to a team channel or a doc.

`IMPORTRANGE` needs a one-off "Allow access" click in each source sheet. A weekly task avoids that, but uses more tokens.

## 5. Rollout plan

| Step | What | When |
|---|---|---|
| 1 | Let the Brightspeed tracker run on the test sheet for about a week, then review: classification errors, grouping mistakes, missed threads, anything odd in the Run log | Week 1 |
| 2 | Fold any rule changes from step 1 into the skill | End of week 1 |
| 3 | Make the skill general: remove the Brightspeed details, add the Config tab, add setup mode | Week 2 |
| 4 | Move Brightspeed to the real log sheet using setup mode, which tests setup on a known bot | Week 2 |
| 5 | Pilot with one more bot owner, with them running setup themselves | Week 2–3 |
| 6 | Package as a plugin or share the skill, and write a one-page "how to set up your bot" guide | Week 3 |
| 7 | Roll out to the other bot owners, then build the combined view if wanted | Week 3+ |

## 6. Questions to settle first

- **Feedback rules:** are the outcome rules the same for every bot? Do some teams use a different escalation route, or other signals such as ✅ / ❌ reactions?
- **Sheet ownership:** should the sheets live in each owner's Drive or in a shared team drive? A shared drive is better if owners change.
- **Where testers comment:** do all bots' testers give feedback in the bot's channel threads, or do some use DMs or other channels? DM threads aren't covered by this design.
- **Test tags:** do other bots' test suites use the same `Q<n>A<n>` tags? If not, the tag pattern in Config handles it.
- **Data sensitivity:** the sheet copies questions and answers out of Slack. Should some bots, such as client-facing ones, keep only the question and a link rather than the answer text?
- **Who sees the combined view:** owners only, or wider (e.g. Phillip and leadership)?
- **Running when the app is closed:** if runs are often missed because an owner's app is closed, consider running the tasks in the cloud or from one shared machine.

## 7. Note for later: owners with several bots

*Not decided yet. Recorded here to think about before the general version is built.*

Some people, including Toby, will own several bots, each with its own Slack channel, escalation person and Google Sheet. One skill can cover this without changes to the per-bot design above. Each bot's details stay in its own sheet's Config tab, and each owner adds a short list of the bots they look after.

**"My bots" list for each owner.** A small Google Sheet, or one tab in a shared team sheet, with one row per bot:

| Bot | Log sheet | Active |
|---|---|---|
| CAI Brightspeed Helper | link | Yes |
| CAI Cable One Helper | link | Yes |
| CAI ... Helper | link | No (paused) |

The list only points to the sheets; the details stay in each sheet's Config tab. Adding a bot is one row, and pausing one is a single cell.

**One scheduled task per owner, not per bot.** The owner's task says "Update all my bots". The skill works through every active row in turn and runs the normal scheduled update for each bot, reading that bot's Config tab.

- **Failures stay contained.** If one bot's channel or sheet fails, the skill logs it and moves on to the next bot.
- **One summary per run.** For example: "Brightspeed: 3 new, 1 Not successful. Cable One: 0 new. Fiber X: Slack access error."
- **Each sheet keeps its own Run log,** so every bot's history stays separate.

**Running it by hand.**

- "Update all my bots" runs every active bot.
- "Update the Cable One bot" or "Sanity check Brightspeed for the last 7 days" runs just that one.
- "Set up Q&A tracking for #cai-helper-x" creates the sheet with its Config tab (section 2) and adds the bot to the owner's list.

**Things to keep in mind.**

- **Runs take longer.** Time and tokens grow with the number of bots and how busy their channels are. A few bots every two days is fine; a test-suite channel with dozens of threads a day adds up.
- **Channel access.** The owner's Slack account must be a member of every bot channel on their list, because the task reads Slack as them.
- **Shared bots.** If two people own the same bot, only one of them should list it as active, so it isn't updated twice. The combined view (section 4) could also show the owner of each bot.

**Open questions.**

- One "My bots" list per owner, or one shared team list with an Owner column that each owner's task filters on? A shared list makes the combined view easier and avoids two owners listing the same bot.
- Should a very busy bot get its own scheduled task, so it doesn't slow down the owner's other bots?
- Should "Active" stop only the scheduled runs, or manual runs too?

**Where it fits in the rollout.** Building the "My bots" list and the "update all my bots" mode would be a new step between steps 3 and 4 of section 5. Moving Brightspeed onto the general version would then also test it with a list of one bot.

## 8. Pending skill changes (from the first week of scheduled runs)

*Found while checking the scheduled runs on 7 December. **Done (8 December):** all three are built into the general skill `cai-helper-qa-tracker` (catch-up window, started/completed/failed Run log rows, approval step at the end of setup). They are not in the original `cai-bot-qa-tracker`, which is being retired.*

**What happened.** The run on 5 December was cut off when the computer went to sleep repeatedly, and it ended with "Request timed out". It wrote nothing and left no Run log row. The run on 7 December read Slack correctly but stopped at its first Sheets write, almost certainly because the write needed approval and nobody was there to give it. Because the next run's 3-day window started on 5 December, four threads from the evening of 4 December were missed until a manual sanity check added them.

**Changes to make:**

1. **Catch up after a failed run.** In scheduled mode, start the scan window at the date of the last successful Run log row (minus one day of overlap), not a fixed 3 days back. Keep 3 days as the minimum. Then one failed or skipped run can't leave a gap.
2. **Make failures visible.** At the start of every run, add a Run log row with status "started". At the end, complete it with the counts and set the status to "completed", or "failed" and the reason if something went wrong. A row that stays "started" shows a run that stopped partway. The next run should spot it, say so in its summary and widen its window to cover the gap (change 1).
3. **Approve the Sheets writes in advance.** Unattended runs can't approve the Google Sheets writes themselves. Setup mode (section 2) should end by asking the owner to open the scheduled task, click "Run now" and allow the Sheets writes permanently. Add this to the owner requirements in section 3 as well.

**Related setup notes:**

- **Run time:** pick a time when the owner's computer is usually on and awake. The Brightspeed task moved from 08:20 to 14:00 for this reason. Runs can also be cut off if the computer sleeps partway through.
- **Keep the after-write check (Step 6).** On 7 December B12 had once again been overwritten with a date. It changed back on 4 December, by an edit made outside the scheduled runs, and the check let the 7 December run restore it. The check against the Step 1 read is worth keeping.

## 9. Build plan for the general skill (agreed 8 December)

**Approach.** Build the general version as a new skill alongside the current one, rather than editing the working Brightspeed skill. The current skill and its scheduled task keep running on Brightspeed as the baseline until the new skill matches it.

### Where the sheets live and what they're called

- **Folder:** `ai-helper-cai-testing-suite` in Google Drive (https://drive.google.com/drive/folders/1N4NaHTleViGrBnalPCRgf8Hbr9AMHzbs). It already holds the manual test questionnaires for each customer bot.
- **Existing naming convention:** `<Customer> Slack Agent Performance Questionnaire` (Brightspeed, Astound, Breezeline, Xplore, Sasktel, IQ Fiber, GCI, CRTC, Cellcom, Charter, TDS, Cable One), plus a template called `Generic CAI Team Slack Agent Performance Questionnaire`.
- **Proposed names for the Q&A logs, following that pattern:**
  - Template: `Generic CAI Team Slack Agent Q&A Log`
  - One per bot: `<Customer> Slack Agent Q&A Log`, e.g. `Brightspeed Slack Agent Q&A Log`
  The customer name comes from the Config tab, written the same way as in the questionnaire names.
- **Template sheet: created 8 December** through the Drive connector: [Generic CAI Team Slack Agent Q&A Log](https://docs.google.com/spreadsheets/d/1vYL9K7rzclNLwARrfvRsXM41pyUOel04mG_PIe_mgYI/edit), ID `1vYL9K7rzclNLwARrfvRsXM41pyUOel04mG_PIe_mgYI`.
  - **Log:** columns A–L as in the current skill.
  - **Run log:** has a new **Status** column (B) for started / completed / failed, with matching colours. Its columns are Run at, Status, Mode, Window, Threads scanned, Rows added, Rows updated, Notes.
  - **Config:** columns Setting / Value / Required / Notes and example, with defaults filled in where they exist. Value cells are pale yellow and stored as text.

  All three tabs carry the full formatting: header style, colour rules, the Outcome dropdown, frozen header, column widths and centred K and L. The Config is empty and ready to fill in.
- **Setup mode** copies the template into the folder, renames it with the customer's name, fills in Config, and then creates the scheduled task.
- **Drive connector limit:** the Drive connector can usually only rename, move or change files that it created itself. The template must therefore be created through the connector, not by hand, and setup always works on a fresh copy. The Sheets connector can edit any sheet the user has access to, so this limit only affects file-level actions.

### Rule change: 👎 means Not successful

- **New negative signal (N):** a human 👎, meaning a `-1` / `thumbsdown` reaction (any skin tone) on the parent or any reply, or 👎 / `:-1:` / `:thumbsdown:` in a human reply. Check the reactor with `slack_get_reactions`, as for 👍.
- **Outcome table:**
  - 👎 alone → Not successful
  - 👎 plus 👍 → Unknown, with both recorded in Notes
  - 👎 plus a Kyle tag or negative comment → Not successful
- **Timeout rule unchanged:** a timeout before the original answer keeps the Outcome Unknown, and Notes say "👎 from <name> (would be Not successful)".
- **Notes wording:** `Not successful: 👎 from <name> on <message>.`

### Phase 1: Build the general skill

1. New skill (working name `cai-helper-qa-tracker`) with all current rules plus the 👎 rule.
2. Config tab instead of fixed values: customer name, channel name and ID, bot user ID, escalation users, owner, time zone, scan window, Unknown re-check period, answer length cap, test-tag pattern, timeout message wording and workspace URL. The skill stops with a clear message if a required value is missing.
3. The three pending changes from section 8:
   - catch-up scan window
   - "started" / "completed" rows in the Run log
   - an approval step at the end of setup
4. Setup mode, as described above: copy the template, rename it, fill in Config, create the scheduled task, then offer a backfill with a size estimate first.
5. A description distinct from the current skill's, so both don't trigger on the same request while testing.

### Phase 2: Test against Brightspeed

1. **Build the template** `Generic CAI Team Slack Agent Q&A Log` in the folder.
2. **Setup test:** run setup for Brightspeed to create `Brightspeed Slack Agent Q&A Log` from the template. Check the name, location, Config and formatting.
3. **Regression test:** backfill the new Brightspeed log from 24 November and compare it row by row with the current test sheet. Outcomes, groups, attempts and Notes should match, except where a rule changed on purpose (👎). Copy the one manual override across by hand and check it stays.
4. **Failure test:** mark a run as failed in the Run log and check that the next run widens its window to catch up.

### Phase 3: Pilot on a second bot

Choose one of the other customer bots, run setup as a new owner would, and let it run on its own schedule for about a week. Then check it against Slack.

### Phase 4: Switch over

1. Point Brightspeed's scheduled task at the new skill and the new Brightspeed log.
2. Retire the old skill, its task and the TEST sheet.
3. Write a one-page owner guide, and share the skill (or a plugin) with the other owners.
4. Make sure every owner has edit access to the folder.

### Later

The "My bots" list and the "update all my bots" mode (section 7).

### Success criteria

- The regression test matches the current Brightspeed sheet, apart from deliberate changes.
- Setup produces a correctly named, fully formatted sheet in the folder and a working scheduled task, with no manual fixes.
- The pilot bot runs unattended for a week with no missed threads and no stray writes.
- A failed run shows in the Run log and is caught up by the next run.

### Decisions (8 December)

- **Brightspeed** is the first bot on the general skill.
- **The second pilot bot** will be chosen later; Toby is checking which one is suitable.
- **Timeouts are a Config setting**, so the rule doesn't have to be fixed in the skill. The template's Config tab has a row *Timeout before answer counts as*, with a dropdown of `Unknown` (the default, matching the Brightspeed skill) or `Not successful` (matching how the test questionnaires treat "Timed Out"). Timeouts during later follow-up requests never change the outcome. Toby will confirm which value each bot should use.
- **The template** is created through the connector (done).

### Progress

- **Phase 1, step 1 (8 December):** the general skill is drafted at `skills/cai-helper-qa-tracker/SKILL.md` on branch `general-skill`. It reads every bot-specific setting from Config, and includes:
  - the 👎 rule
  - the catch-up scan window
  - started / completed / failed rows in the Run log, with unfinished runs closed by the next run
  - the timeout setting
  - checks on Config and the sheet layout that leave a `failed` row in the Run log
  At this step setup mode was a placeholder and the skill wasn't saved yet. Both followed later the same day (below).
- **Phase 1, step 2 (8 December):** setup mode written, in nine steps:
  - S1: customer name spelled as in the questionnaire files, the channel, and a check that the owner can read it
  - S2: if a sheet already exists, switch to repair mode instead of creating a duplicate
  - S3: find the bot and the escalation people, and confirm the time zone and timeout setting
  - S4: copy the template into the folder, checking where the copy landed
  - S5: fill in Config cell by cell and read it back
  - S6: check the tabs, headers and colour rules
  - S7: create the scheduled task `cai-qa-log-<customer>` and record its ID in Config
  - S8: offer a backfill, with a thread count first
  - S9: ask the owner to "Run now" and approve the Sheets writes
  Tested in Phase 2 (below).
- **Phase 2 test, Brightspeed (8 December):**
  - **Setup:** the general skill (saved to Toby's account) was run by hand.
    - Created [Brightspeed Slack Agent Q&A Log](https://docs.google.com/spreadsheets/d/130iGl2RfAXYPcix6dyST30qocD2JF_xOnDlGNCeP-cM/edit) (ID `130iGl2RfAXYPcix6dyST30qocD2JF_xOnDlGNCeP-cM`) in the testing-suite folder.
    - Config filled in: kyle.cornetta as escalation person, timeout counted as Unknown.
    - Scheduled task `cai-qa-log-brightspeed` created at 14:30 every two days.
  - **Backfill** from 24 November, run by a separate agent working only from the skill file: 21 threads, 21 rows.
  - **Regression result:** outcomes, Thread IDs, question groups and attempts **match the TEST sheet on all 21 rows**. The only difference was the manual override on row 3, which was copied across by hand.
  - **Fixes found by the test:**
    - *Clear fixes:*
      1. Write dates and times as text with a leading `'`. Sheets turned them into date values and dropped the leading zero from hours.
      2. Allow the window to go into the first Run log append when it's already known.
      3. Spot deleted parents: they're posted by Slackbot without the bot mention, so look for the bot's `eyes` reaction or reply. Say whether skipped threads count as scanned.
      4. Put `[files: …]` after the truncation marker and inside the length cap.
      5. Say whether the `Q15A1:` tag stays in the Question, and match it inside `*…*` bold.
      6. Repeat-note wording for attempt 1 should include the date and asker, plus an order for the parts of Notes.
      7. Number new G groups in date order within a batch.
      8. Last checked = the run's start time.
      9. Re-read only the needed Log columns in Step 9, and write in batches to keep token use down.
      10. Name the answer message more precisely: the main answer, not a trailing note or a SQL-links message, and handle answers split across messages posted in the same second.
      11. Tighten the Slack-to-plain-text rules: inline code, bullets, footnote `*`, code-block tables, underscores in identifiers.
      12. Setup S2: compare titles exactly. Drive's "title contains" also returned the Brightspeed questionnaire.
    - *Need a decision from Toby:*
      - A. Should an escalation tag that is about process (e.g. asking kyle to check knowledge uploads, or for file access) count as Not successful? Today it does (rows 6 and 10).
      - B. Should a 👍 on the question or on a progress message count, or only one on the answer? Must it come from the asker? (Row 12 is Successful only from Toby's 👍 on the question and the SQL file.)
      - C. Where is the line between a neutral question and a correction ("can you tell me why my numbers aren't matching yours?")?
    - *Decisions (8 December):*
      - A. Process escalation tags don't count; only tags about the answer do.
      - B. 👍 / 👎 count on the question and on the main answer, not on progress messages, files or follow-up answers.
      - C. "Why don't my numbers match yours?" counts as negative.
      All 12 fixes and these three decisions are in the skill (commit `9909fdb`, saved to the account).
    - *Re-check of the new Brightspeed log under these rules:*
      - Row 10 (G7) Not successful → Unknown (the tag was about process).
      - Row 17 (G11) Successful → Unknown (👍 on the answer, plus Melissa's "numbers aren't matching" comment).
      - All other outcomes unchanged.
    - *Still open:* row 17's comment was about a **follow-up** answer in the thread, not the original answer. The skill's wording ("negative about the bot's answer") could be read as covering the original answer only. To be confirmed: do negative comments about follow-up answers count?
    - *Cost:* the backfill took about 280k tokens for 21 threads. Long answers dominate, because they're passed into the sheet through the tool calls.
- **First scheduled run of the general skill (8 December, 10:12, started by Toby with "Run now"):**
  - It completed with Status `completed`.
  - The window (6–8 December) came out right from the catch-up rule.
  - It scanned 11 threads (3 already logged, plus 8 Unknown rows re-checked) and changed nothing.
  - The Run log row was written as text, with two-digit hours.
  - Toby approved the Sheets writes for the task.
  - *Minor:* the Notes list "rows 2, 6, 9, 10, 13, 14, 18, 19" as the re-checked Unknown rows, but rows 6 and 19 aren't Unknown (the Unknown rows are 2, 7, 9, 10, 13, 14, 17 and 18). The row numbers in the Notes look off; nothing in the Log was written. Check this on the next runs.
- **Formatting incident (8 December):** the backfill and the first runs appended rows with `append_values`. That copied the header's dark-blue, bold format into all 21 Log rows and the Run log rows, and pushed the colour rules down to row 23 (Log) and row 5 (Run log). Repaired by hand: body formatting, dropdowns and colour rules restored to match the template, with the override's bold "Manual override" kept. The skill was changed to never append (see section 10). The template was not affected.
- **Override handling (8 December):**
  - Every run, including scheduled ones, now records new manual overrides straight away: it adds the bold "Manual override" note to any row where Outcome ≠ Rule outcome and the Notes don't say so yet, without reading Slack.
  - When a later re-check makes the rules agree with an override, the note becomes plain "Earlier manual override; rules now agree.".
- **Sharing and protection (8 December):**
  - The Brightspeed log is shared with Melissa, Emily and Julia as editors. Kyle, Jacky, Phillip and Teodora already had edit access through the folder.
  - Protected ranges are added to the Brightspeed log and the template: Config locked to Toby, Log warning-only except column D (Outcome), Run log warning-only.
  - Copies made by setup keep these protections. The person who runs setup owns their copy, so they can still edit Config, and Toby stays on Config's allowed list as maintainer.
  - ~~The skill doesn't check protections in setup S6 yet.~~ Done on 10 December (see "Setup for another owner" below).
- **Setup for another owner (10 December, branch `setup-handover`):**
  - Setup S6 now checks protections against the template (Config locked to the maintainer plus the bot owner; Log warning-only except column D; Run log warning-only) and restores what's missing. If the person running it can't change protections, it reports instead of stopping.
  - New way to run setup, "set up Q&A tracking for <Customer> for <owner>": steps S1–S6, then S7H, which shares the sheet with the owner and unlocks Config for them, without creating a scheduled task. The owner's "repair" run then creates the task on their machine.
  - Used for TDS and Astound (owner Teodora), once the re-saved skill has passed its security scan.
- **Next bots: TDS and Astound (agreed 8 December; to set up after a clean Brightspeed run on 9 December):**
  - **Owner:** Teodora Filip, recorded as Bot owner in each Config.
  - **Runs:** on **Teodora's** machine (corrected 8 December). Toby creates the sheets with "setup for another owner" (no task; the skill shares them with her and adds her to the Config protection) and gives her the skill. Teodora then runs "repair" for each bot, which creates the scheduled task on her machine, and approves it with "Run now". See `docs/owner-handover.md`.
  - **Escalation person:** Jacky Cheng (`jacky.cheng`, Slack ID `UMR6YBT52`) for both.
  - **Timeout before answer counts as:** Unknown.
  - **Backfill:** none. Logging starts with the first scheduled run.
  - **Channels:**
    - TDS: `#cai-helper-tds`, `C0C4XQ9M5BP`
    - Astound: `#cai-helper-astound`, `C0C52Q8UXS6`
    Check the bot user IDs during setup.
  - **Suggested run times** (on Teodora's machine, her choice): TDS 13:00, Astound 13:30, every 2 days.
  - **Sheets:** `TDS Slack Agent Q&A Log` and `Astound Slack Agent Q&A Log`, spelled as in the questionnaire names. After setup, share them with Teodora, and Jacky if wanted, and check the protections came across from the template.
- **Clean-up (8 December):**
  - The old working folder `logging-skill` was deleted; everything in it is in this repo.
  - `general-skill` pushed; Toby is merging it into `main`.
- **Scheduled runs of 9 December (both skills, unattended):**
  - Both completed. They found the same 4 new threads (G17–G20) and agreed on them except row 25. Formatting stayed intact (no appended rows, colour rules in place, dates as text).
  - **Row 17 (G11):** the new skill recorded a new manual override (Unknown → Successful). Toby confirmed he set it. This is evidence on the follow-up comment question below: Melissa's "numbers aren't matching" comment was on a follow-up, and Toby judged the main answer Successful.
  - **Row 25 (G19):** Julia, the asker, gave a 👍 on the bot's slide preview image, posted just before the main answer. The old skill counted it (Successful); the new one didn't (Unknown), because of decision B. **Decision (9 December):** reactions count on every bot message that delivers the first answer, posted before the first human reply (preview images, files, SQL or links, trailing notes), but still not on progress messages or answers to follow-ups. The next scheduled run re-checks row 25 and should change it to Successful.
  - **Last checked:** runs only updated col I on rows they changed. **Decision (9 December):** every row a run checks against Slack gets Last checked updated, even if unchanged.
  - Both decisions are in the skill.
- **Note for the Phase 2 test:** running setup for Brightspeed creates a second scheduled task (`cai-qa-log-brightspeed`) next to the existing `cai-bot-qa-tracker-run`. Both read the same channel but write to different sheets, so running them side by side for a few days is a useful comparison. Retire the old task at the Phase 4 switch-over.

### Points to decide

- **Follow-up comments:** do negative comments about follow-up answers (not the original answer) count? See row 17 under Phase 2. On 9 December Toby overrode row 17 to Successful, which suggests they shouldn't; not yet a rule.
- **Timeouts:** the questionnaires' dashboard counts "Timed Out" as a fail, but the Q&A log treats a timeout before the answer as Unknown. Should the two be consistent? The value is a per-bot Config setting (Brightspeed: Unknown); Toby is checking which value to use.
- **Links to the questionnaire:** should test-suite rows (tags like `Q1A1`) link to the matching question in that customer's questionnaire, so manual test results and the bot log can be compared?
- **Other reactions:** should other reactions count, such as ✅ / ❌?
- **Pilot:** which customer bot to use for Phase 3.

## 10. Lessons from the Brightspeed build to keep

- Read threads in Slack's **detailed** format. The concise format leaves out reactions, so 👍s are missed.
- Check who added each 👍 (`slack_get_reactions`). The bot adds 👀 itself, and must never count as feedback.
- When only some cells of an existing row change, write only those cells, and afterwards check that earlier rows weren't altered. One run wrote a date into a Question cell.
- Writing a plain value into a cell clears bold text in it, so Notes for overridden rows must be written as rich text.
- Formatting rules: Sheets applies only the first matching rule, so an override style with no fill blocked the colour rules. Override marking now lives in Notes, not in the Outcome colour.
- Backfilling test-suite channels is large: about 140 threads in two weeks for Brightspeed. Estimate the size before starting.
- Confirm each rule with the bot owner before relying on it. Timeouts, conflicting signals and duplicates each needed a decision.
- **Never append rows to a sheet that starts empty** (found 8 December on the new Brightspeed log). `append_values` inserts rows under the last filled row and copies its formatting, so the first rows on an empty sheet copy the dark-blue, bold header. It also shifts the colour rules below the data. The general skill now writes new rows into the existing empty rows with `update_values` at an exact range, and its Step 9 checks that the colour rules start at row 2 and new rows aren't bold. The Brightspeed log was repaired by hand the same day.
