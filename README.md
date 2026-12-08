# AI Helpers CAI — Q&A tracker

A Claude skill that logs the questions people ask the CAI helper bots in Slack, with the bot's answer and whether it worked, to a Google Sheet. Outcomes come from reactions and comments in each thread: a 👍 means Successful; a tag of the escalation person or a negative comment means Not successful; otherwise the outcome is Unknown.

## Layout

- `skills/cai-bot-qa-tracker/SKILL.md`: the current skill. It is set up for the Brightspeed bot only, and matches the version saved to Toby's Claude account.
- `skills/cai-helper-qa-tracker/SKILL.md`: the general version, in progress on branch `general-skill`. Each bot's settings come from the Config tab of its own `<Customer> Slack Agent Q&A Log` sheet. Not saved to any Claude account yet.
- `docs/multi-bot-qa-tracking-plan.md`: the plan for a general version that any bot owner can set up, including the build plan, decisions made so far and lessons learned.

## Current state

| Item | Where |
|---|---|
| Live skill | `cai-bot-qa-tracker`, saved to Toby's Claude account. This repo holds a copy. |
| Scheduled task | `cai-bot-qa-tracker-run`: 14:00 every 2 days, in Toby's Claude desktop app |
| Brightspeed test log | Google Sheet `1iKzDei87ablDnxZgQ0JIy-PAAhmZA4hYHwysMIvqcdc` (TEST sheet) |
| Template for the general version | [Generic CAI Team Slack Agent Q&A Log](https://docs.google.com/spreadsheets/d/1vYL9K7rzclNLwARrfvRsXM41pyUOel04mG_PIe_mgYI/edit), in the `ai-helper-cai-testing-suite` Drive folder |

## Updating the skill

The repo copy doesn't update the live skill automatically. After changing `SKILL.md` here, save it to the Claude account again (ask Claude to save the skill from this file), and commit the change here in the same session.
