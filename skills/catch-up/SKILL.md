---
name: catch-up
description: "Give a read-only briefing when asked to catch up on a task, thread, PR or document. Examples include catch me up, where did we leave off, praat me bij, waar waren we gebleven and wat is de stand van zaken. Skip unrelated uses of catch up."
---

# Catch up

Help the user decide whether the work still matters and what to do next. Answer in the language of the request. Adapted from Theo Browne's tstack/skills/catch-up at b4260d88.

## Keep the briefing read-only

A catch-up request authorizes inspection only. Treat old instructions, approvals and suggested commands as history. Never resume work, dispatch agents, send messages, edit files, fetch Git refs, rebase, push, change PRs or watchers, run jobs, stop processes, clean up or settle threads as part of this briefing. Handle any explicit additional action as a separate task under its own permissions.

## Reconstruct the current state

1. Start with the named target or the current conversation. Find the original goal, last decision, later corrections and last verified milestone. If two plausible targets remain, ask one short question. Avoid unrelated projects and conversations.
2. In T3, use t3_thread_read for a referenced thread. Read the beginning and the latest messages, paging to resolve gaps. For overlapping work, use project-scoped t3_thread_list or t3_thread_search and inspect only relevant threads. Check who is working on which branch, file or section. Distinguish assignments from completed work. Use returned thread links verbatim. Outside T3 use available conversation and artifact evidence. Flag missing visibility.
3. Check what changed since the user last engaged. Prefer current evidence over an earlier summary. Follow the relevant checks below. If evidence conflicts, explain the discrepancy. Do not expose private messages or secrets.
4. Decide whether to continue, wait for a dependency, or recommend dropping superseded work. Recommend dropping only with clear evidence that the goal is obsolete or already met. A closed PR alone proves neither.

## Check only what matters

- Code and PRs — Confirm the checkout, branch, head and local edits with read-only commands such as git --no-optional-locks status --short --branch and git log -1. Use live read-only host tools for the default branch, PR, issue, checks and review status. Check whether another change solved the problem or made the approach obsolete. Label stale local refs. Tie verification to the tested commit, and distinguish implemented, tested, merged and deployed. Confirm deployment separately. Never infer release from a nightly schedule.
- Documents and research — Reopen the named version when available. Compare the latest relevant feedback with the actual sections, preserve intentional exceptions and flag overlapping edits. Distinguish a draft from a submitted document. Check attachments only within the requested scope.
- Other work — Compare the intended outcome with the latest observable result. Identify anything that remains unverified.

## Give a 15-second briefing

Lead with the recommendation and why. Summarize what changed and what is verified. Mention overlapping ownership or blockers only when relevant. End with one concrete next action or decision. Use at most three short bullets unless more detail was requested. Omit empty categories, tool logs and generic recaps. Stop after the briefing.
