---
name: file-pr
description: "Prepare or open a pull request when asked to file a PR, write a PR description, maak een PR or stel een PR op. A request for text only stays local."
---

# File a pull request

Adapted from Theo Browne's tstack at b4260d88.

## Establish scope

Distinguish local title/body, an explicitly requested GitHub draft, and a published PR. For text only, return the text without pushing or posting. For an ambiguous request to draft, prepare local text first. An explicit request to open a PR defaults to ready for review unless the user or repo specifies a draft. Filing does not authorize merging, deploying or ongoing monitoring.

Check the latest project instructions, PR template, recent title conventions, target remote, base branch and intended head. Inspect the base-to-head diff and local changes. Preserve unrelated work, including another agent's edits. Check for an existing PR for this exact head repository, branch and base. Reuse its link and update only within scope. Recheck before retrying an uncertain submission.

## Write for the reviewer

- Lead with the user-visible problem and why it matters. Use a short title in the repository's language. Quantify improvements only with measurements.
- Explain the fix and important limitations. Show the reproduction, before/after result, checks actually run and any unverified behavior. Report retained tests when useful. Follow the repository's testing policy.
- Keep local evidence, customer data, private paths, credentials and internal thread details out of the public body. Include tool attribution only when requested or required and verified. For the user's evidence and approval workflow use pr-approval. Keep its evidence package local.
- Respect the target repository's test and CI policy. Use runtime-verify for a user-facing proof when applicable.

## Publish and confirm

In T3 use pull_request_create when available. It pushes and links the PR. For other authorized creation routes use the host's available tools and immediately link the PR in T3 when applicable. Verify the live URL, base, head SHA and draft state. Report the link and what remains unchecked. If also asked to monitor, continue with babysit-pr. No unsolicited comments or status changes.
