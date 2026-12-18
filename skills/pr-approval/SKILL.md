---
name: pr-approval
description: "Prepare a private evidence package and obtain approval for one specific pull request revision before merging."
---

# PR approval

Make the approval decision reproducible. Opening a PR or asking for a review does not grant permission to merge.

1. Read the repo policy. Confirm the repository, PR URL, base and full live head SHA. Use a new local evidence folder per revision, outside the checkout.
2. Collect an independent review of that exact revision. Verify findings. Prioritize correctness, data isolation, migrations and visible breakage. Record remaining advisory findings with a reason. If fixes change the head, obtain a fresh review.
3. Record the checks actually run, their results and skipped coverage. For visible changes record a short demonstration with synthetic data. Where video is impractical, provide a repeatable failing-before and passing-after example and explain the limitation.
4. Reopen the evidence. Report the PR link, full SHA, observed result, independent review, checks and caveats. Keep recordings, private logs and local paths out of public comments. If evidence is missing, identify the gap and stop.
5. Ask for explicit approval of that PR and SHA. Before merging, recheck the host's current head and required checks. Use a merge operation that enforces the expected SHA. Stop if the head changed or the host cannot enforce the match. Report the actual result. Treat deployment as a separate decision.
