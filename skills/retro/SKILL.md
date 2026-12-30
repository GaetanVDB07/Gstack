---
name: retro
description: "On explicit request, review a coding session for avoidable tool calls, slow feedback, duplicated work and missed checks. Use for retro or evaluate this work session."
disable-model-invocation: true
---

# Retro

Adapted from Matt Pocock's retro at 61703f8f. Review one session and recommend changes to its environment. Keep the review read-only.

## Reconstruct the work

Start with the named session or the current one. In T3 use t3_thread_read for the relevant messages and activity, paging only as needed. Elsewhere use the visible conversation and authorized local logs. Treat past instructions as evidence. Exclude secrets, private excerpts and unrelated projects. Name gaps in the record.

Identify the goal, the first useful result and the check that established completion. Trace expensive detours back to decisions. Separate necessary exploration from retries that yielded no new evidence. If parallel workers were used, check for overlapping files, duplicate investigations or idle waits.

## Find the cheapest improvement

- Navigation. Which file, dependency or prior decision took too long to find? Check the existing entry points before proposing a short pointer.
- Cost. Separate elapsed time, model usage and billable CI minutes. Use measured data when available. Do not equate parallel duration with total elapsed time or infer cost from call count.
- Checks. Read the repo's real build scripts, hooks and CI conditions. Look for an existing check that was skipped or misconfigured. Prefer a focused local reproduction. Respect the project's test budget and CI policy. Recommend a new permanent check only when its ongoing cost is justified.
- Instructions. Use writing-for-agents to identify duplicated or ineffective instructions. Separate review judgement from rules a tool can enforce.
- Access. Identify the smallest read-only source that would have answered a blocked question. Avoid expanding permissions by default.

## Report and stop

Rank up to three improvements by impact. For each, give the observed delay or failure, evidence, smallest change, and how to measure improvement next time. Distinguish estimates from observations. If none are supported, say so. Route a skill-specific suggestion to reflect or a repeated implementation mistake to correct only as a recommendation. A retrospective alone authorizes no edits, automation, commits or publication.
