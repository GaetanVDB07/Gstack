---
name: runtime-verify
description: "Verify a change through a real user journey in an isolated local build, including privacy and persistence checks."
---

# Runtime verification

Choose one outcome a user can observe and write down what would falsify it.

1. Confirm the checkout, commit, local edits and project runbook. Identify existing processes and occupied ports. Keep those processes untouched.
2. Use an isolated test database and synthetic fixtures. Confirm the target is local and external writes, mail and scheduled jobs are disabled. Stop if isolation is uncertain.
3. Build with the project's documented production-like command. Start a dedicated instance and record its process handle. Verify the served version.
4. Drive the actual UI from the entry point. Check initial state, action and persisted result after reload. For a user-scoped feature, verify a second test user cannot see the first user's data. For an import, try replaying the same input.
5. Compare the observation with the expected outcome. Record a redacted screenshot or reproduction steps. Report the exact revision and any untested case.
6. Stop only processes started for this check, matching the recorded handle and command. Remove only disposable fixtures created here. Preserve user work and evidence.
