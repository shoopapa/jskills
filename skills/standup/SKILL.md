---
name: standup
description: Draft the user's async Slack standup without sending it. Use when the user asks to write, draft, or prep their standup post.
---

Draft the standup in Slack and leave it for the user to send. Never send it.

## Gather

Cover work since the user's last standup post. If a `brief` ran in this conversation, reuse its evidence. Otherwise check the same sources the `brief` skill names: Jira, GitHub, Slack, and T3 Code. Find the standup channel and the template from the user's recent standup posts, and match their tone, casing, and level of detail.

## Choose what goes in

Write for teammates. They want outcomes and progress on deliverables, not the mechanics behind them.

- Include finished work, verified results, what the user is driving today, and PRs waiting on review.
- Leave out git and agent housekeeping: rebases, restacks, conflict fixes, CI reruns, local environment setup, and which tools or agents did the work.
- Lead with the result, not how you got there: "found 2 services that break after the backfill", not "checked who reads site IDs, found 2 that break".
- Leave out notes about plan order or sequencing ("it now runs before the writes deploy").
- Keep each item to one short line. Link evidence by its title, not a bare URL.

## Format

Use the user's template. The usual one:

```
- What you’ve worked on since last update
    - <item>
- What you’re working on today
    - <item>
- What’s blocking you
    - :hourglass: [<PR title>](<PR URL>) (<who it's waiting on>)
```

After each blocking PR, say in parentheses who it's waiting on: a team (`(strat conn)`) or an @mention with a short ask (`(@name mind taking a look)`). Take the reviewer from the PR's review requests or the team that owns the code, and flag a guessed name so the user can change it.

Write real markdown nested lists: `- ` bullets with sub-items indented four spaces. Don't type literal `•`, `◦`, or `▪︎` characters. The Slack draft tool treats them as text and collapses each section onto one line. For PRs, use `:hourglass:` while waiting on review and `:white_check_mark:` once approved.

## Save the draft

Create it with the Slack draft tool in the standup channel. Slack allows one draft per channel. If one already exists, ask the user to delete it and then retry. Show the user the draft text, and flag any line that may be stale by the time they post.
