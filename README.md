# AI Helpers CAI — Q&A tracker

Claude skills that log the questions people ask the CAI helper bots in Slack, with the bot's answer and whether it worked, to a Google Sheet. Outcomes come from reactions and comments in each thread:

- 👍 on the question or the answer: **Successful**
- 👎, a tag of the escalation person about the answer, or a negative comment: **Not successful**
- conflicting or no feedback: **Unknown**

Each row records the reason in Notes. Repeated questions are grouped, and reviewers can override any outcome by hand.

## Layout

- `skills/cai-helper-qa-tracker/SKILL.md`: **the general skill**, for any CAI helper bot. Each bot's settings come from the Config tab of its own `<Customer> Slack Agent Q&A Log` sheet. It has setup, scheduled, sanity-check and backfill modes.
- `skills/cai-bot-qa-tracker/SKILL.md`: the original skill, for Brightspeed only. It still runs alongside the general skill as a baseline, and will be retired at switch-over (plan, Phase 4).
- `docs/owner-handover.md`: how to hand a bot's log over to its owner, who runs the scheduled updates on their own machine.
- `docs/multi-bot-qa-tracking-plan.md`: the plan, decisions, test results, open questions and lessons learned. Start with its **Status** section.

## Current state (8 December 2026)

| Item | General skill (new) | Original skill (to be retired) |
|---|---|---|
| Skill on Toby's Claude account | `cai-helper-qa-tracker` | `cai-bot-qa-tracker` |
| Scheduled task | `cai-qa-log-brightspeed`, 14:30 every 2 days | `cai-bot-qa-tracker-run`, 14:00 every 2 days |
| Brightspeed log | [Brightspeed Slack Agent Q&A Log](https://docs.google.com/spreadsheets/d/130iGl2RfAXYPcix6dyST30qocD2JF_xOnDlGNCeP-cM/edit), in the `ai-helper-cai-testing-suite` Drive folder | TEST sheet `1iKzDei87ablDnxZgQ0JIy-PAAhmZA4hYHwysMIvqcdc` |

- **Protection** (on the Brightspeed log and the template, so every new sheet gets it):
  - **Config tab:** locked to the sheet's owner (and Toby).
  - **Log tab:** warning-only on every column except Outcome (D), which reviewers can change freely to override.
  - **Run log tab:** warning-only.
  "Warning-only" shows a confirmation pop-up before an edit but doesn't block it. The skill's runs write as the owner and aren't affected.
- **Template:** [Generic CAI Team Slack Agent Q&A Log](https://docs.google.com/spreadsheets/d/1vYL9K7rzclNLwARrfvRsXM41pyUOel04mG_PIe_mgYI/edit), in the same Drive folder. Setup mode copies it for each bot. Don't edit it except to change the template on purpose.
- **Bots on the general skill:** Brightspeed. A second pilot bot is still to be chosen.

## Setting up a new bot

In Claude (Cowork), ask: *"Use the cai-helper-qa-tracker skill to set up Q&A tracking for <Customer>"*. You need:

- the Slack and Google Sheets connectors, signed in as yourself
- membership of the bot's Slack channel
- edit access to the `ai-helper-cai-testing-suite` folder

Setup asks a few questions, then creates the sheet, checks its formatting and protections against the template, and creates the scheduled task. **Finish by opening the new task under Scheduled, clicking "Run now" once and choosing "always allow" for the Google Sheets writes.** Without that, unattended runs stop at the first write.

**Setting up for someone else.** The scheduled runs read Slack as whoever runs them, so they should run on the bot owner's machine. To create the sheet for an owner, ask *"Use the cai-helper-qa-tracker skill to set up Q&A tracking for <Customer> for <owner>"*. This creates and checks the sheet, shares it with the owner and unlocks Config for them, but doesn't create a scheduled task. The owner then runs *"…repair the <Customer> Q&A log"* on their own machine, which creates the task there. See `docs/owner-handover.md`.

## Updating a skill

The repo copy doesn't update the live skill automatically. After changing a `SKILL.md` here:

1. Save it to the Claude account again: ask Claude to save the skill from this file. The skill description must not contain `<…>`-style text.
2. Commit the change here in the same session.

A saved update goes live once its security scan finishes.
