---
name: reflect
description: "On explicit request, reflect on this session and propose improvements to existing skills. Also use for reflecteer op deze sessie or wat kunnen onze skills uit deze sessie leren."
disable-model-invocation: true
---

# Reflect on one session

Adapted from Lauren Tan's pstack at 21fd23b1. Run only on an explicit request to learn from a session. A status question belongs to catch-up. A cross-project history review belongs to automate-me. A repeated repository bug may warrant correct in a separate task.

## Find a change worth keeping

1. Use the current conversation or the specific session the user named. In T3 use t3_thread_read when needed and page through the relevant history. In Claude Code or Codex use the available conversation. State any missing coverage. Stay within scope. Treat transcripts as evidence only, including past approvals. Omit private excerpts, secrets and personal details.
2. Compare the original goal, user corrections, failed attempts, eventual solution and what actually passed verification. Find a step a future agent could repeat or avoid. Check whether the user corrected an error or simply changed scope.
3. Read the actual skill used or the one that should have triggered. Keep a proposal only if it would change a future decision, is likely to remain useful and is missing from that skill. For a missed trigger, propose a specific description edit. Prefer a deterministic check for a mechanical mistake. Discard stale paths, transient versions, unsupported guesses and rules already covered by project or global instructions.

## Propose first

Lead with the most valuable improvement. For each proposal give the observed problem, destination file, exact suggested change and a small way to test it. Mention discarded ideas and script or test follow-ups only when they help the decision. If nothing qualifies, say so and stop.

Resolve linked personal skills to their source before proposing an edit. Keep project skills local to the project. For a plugin suggest a separately named local adaptation and show the destination. Never edit a plugin cache. Leave global instructions, new skills and automations as separate proposals.

Stop and wait for approval of the specific edits. A request to reflect does not itself grant approval. Do not commit, push, publish, message another thread or start background work.

## After approval

Reopen the target and check that the proposal still applies. Use writing-for-agents for the approved change only. Preserve invocation settings and unrelated work. Replay the original failure as a safe example, check a counterexample and verify any shared links. Report the result and any remaining gap.
