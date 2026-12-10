# Handing a Q&A log over to a bot owner

Use this when one person (e.g. Toby) creates a bot's Q&A log sheet, and the bot's owner (e.g. Teodora) runs the scheduled updates on their own machine. The runs read Slack as whoever runs them, so the scheduled task must live on the owner's machine.

## Part 1: before handing over (done by whoever creates the sheets)

For each bot:

1. **Create the sheet with "setup for another owner".** In Cowork, ask:
   > Use the cai-helper-qa-tracker skill to set up Q&A tracking for TDS for Teodora Filip.

   The skill runs setup without creating a scheduled task (steps S1–S6, then S7H). It:
   - creates `<Customer> Slack Agent Q&A Log` in the `ai-helper-cai-testing-suite` folder and fills in Config, with **Bot owner** set to the owner
   - checks the sheet's formatting and protections against the template
   - adds the owner to the Config protection, so their repair run can record its task ID
   - shares the sheet with the owner as **Editor**
   - ends with a summary, including the owner's next steps ready to paste

   If it reports a protection or sharing change it couldn't make, do it by hand (for Config: Data › Protect sheets and ranges › Config › add their email).
2. **Give them the skill** `cai-helper-qa-tracker`, in either of two ways:
   - Share it from your Claude account, if your organisation allows sharing skills.
   - Have them save it themselves: they open `skills/cai-helper-qa-tracker/SKILL.md` from the repo (they need access to it) and ask Claude: *"Save this file as a skill."*

## Part 2: instructions for the owner

**You need:**

- the Claude desktop app with Cowork
- the `cai-helper-qa-tracker` skill in your account (see Part 1, step 2)
- the **Slack** connector (signed in as yourself), plus **Google Sheets** and **Google Drive**
- membership of each bot's Slack channel (e.g. `#cai-helper-tds`, `#cai-helper-astound`)
- edit access to each bot's Q&A log sheet, including its Config tab

**Set up the runs, once per bot:**

1. **Start the setup.** In a new Cowork task, type:
   > Use the cai-helper-qa-tracker skill to repair the TDS Q&A log.

   The skill finds the existing sheet, checks its Config and formatting, and creates a scheduled task on your machine (e.g. `cai-qa-log-tds`).
2. **Answer its questions.** When it asks when the task should run, pick a time your computer is usually on and awake, outside 15:00–18:00 (e.g. 13:00 for TDS, 13:30 for Astound).
3. **Approve the task once.** Open **Scheduled** in the sidebar, open the new task, click **Run now**, and when asked, choose **"always allow"** for the Google Sheets (and Slack) tools. Without this, unattended runs stop at their first write.
4. **Check it worked.** Open the sheet's **Run log** tab: the newest row should show Status **completed**.

Repeat steps 1–4 for the next bot, e.g. *"…repair the Astound Q&A log."*

**After that:**

- The task runs every two days while the Claude app is open. A run your computer missed (closed or asleep) catches up on the next run.
- **Checking a period:** to re-check a stretch of time, ask *"Use the cai-helper-qa-tracker skill to sanity check the TDS log for the last 7 days."*
- **Correcting an outcome:** change the **Outcome** cell. The skill treats it as a manual override, keeps your value and marks it in Notes. Don't edit the other columns or the Config tab by hand.
- **Outcome rules:**
  - 👍 on the question or the bot's answer = Successful
  - 👎, a tag of the escalation person about the answer, or a negative comment = Not successful
  - conflicting or no feedback = Unknown

  A bot timeout before the answer follows the Config setting.
