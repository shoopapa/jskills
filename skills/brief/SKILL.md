---
name: brief
description: Create a personal daily sprint brief from Jira, GitHub, Slack, and recent T3 Code threads. Use for morning planning, standup prep, or deciding what to tackle today to meet the sprint goal.
---

Give the user a short, evidence-backed plan they can act on immediately. Work read-only. Leave tickets, branches, messages, and threads unchanged. The one exception is the standup draft described at the end.

## Establish scope

Use the user's local date and any requested project or time window. Otherwise cover changes since the previous working day, including intervening weekend activity. Include older unfinished sprint commitments and pending reviews. Identify the user separately in each service and respect repository-specific account instructions. In a scratch thread, use recent work and active assignments to find the relevant projects. Keep unrelated teams and sprint goals separate.

## Gather evidence

Attempt all four sources using available integrations or authenticated read-only clients. Follow issue keys, branch names, PR links, and feature names across sources.

- **Jira** — Find the active sprint, its stated goal, end date, and remaining acceptance criteria. Start with `assignee = currentUser() AND sprint in openSprints()`. Inspect linked dependencies, blockers and recently completed work, including team-owned items that gate the goal.
- **GitHub** — Check authored PRs, recent commits and merges, review requests and follow-ups. Inspect current checks, unresolved feedback, draft status and dependencies on relevant open PRs. Look for work already merged against tickets still marked open.
- **Slack** — Search the user's posts, mentions, and relevant project discussions for commitments, decisions, changed scope and unblock requests. Read replies to verify which requests still stand. Look back to sprint planning for the goal if Jira lacks it.
- **T3 Code** — Use `t3_thread_list` and `t3_thread_search` to find other recent work, then `t3_thread_read` for relevant threads. Check the latest outcome, unfinished local changes, failed tests and pending decisions. Distinguish proposals from executed work. Use the returned thread links verbatim.

If a source is unavailable, report the specific gap and continue. Distinguish missing access from an empty result. If no goal is documented, label any inferred objective and cite its basis. If evidence is too thin, give a provisional plan and ask only for the missing context that would change priorities.

## Write the brief

Combine records for the same deliverable. Use Jira for agreed scope, GitHub for merge and check state, and recent discussions for intent. Flag material disagreements. A merged PR alone does not establish deployment or acceptance.

Lead with the date, sprint goal, deadline if known, and the biggest risk to reaching it. Then provide:

- **Today** — Rank up to three concrete actions. Put time-sensitive dependencies and work that unblocks others first, then close gaps in the goal. For each, say why it matters today and what outcome would count as done. If waiting, name the next useful action within the user's control.
- **Recent progress** — Summarize what the user finished and what remains in flight. Separate team progress from personal contributions.
- **Blockers and decisions** — Identify who can help when known and the specific ask. Omit if empty.

Link evidence inline, keep recommendations distinct from commitments, and mention missing coverage briefly. Prefer a single screen. Skip activity that has no bearing on today's decisions or recent meaningful progress.

## Standup

After the brief, check the user's standup channel for a post of theirs since local midnight today. If there isn't one, run the `standup` skill with the Skill tool and reuse the evidence you just gathered. If there is one, skip it and say so in one line.
