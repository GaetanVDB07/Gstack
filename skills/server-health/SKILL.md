---
name: server-health
description: "Prepare a read-only health report for an explicitly authorized server using existing monitoring and backup evidence."
---

# Server health

Confirm the intended host and available read-only access. Prefer existing monitoring. Keep raw output private and avoid dumping environment variables, credentials or customer data.

- Record observation time, uptime, resource pressure, disk and inode headroom. Compare with the last known baseline. Identify the affected volume or workload before recommending cleanup.
- Compare expected services with actual status, recent failures and restart counts. Distinguish intentionally disabled services from outages.
- Check backup schedule, last successful completion and latest restore-test evidence separately. A scheduled job alone does not establish recoverability.
- Check pending maintenance from existing status data. Explain the effect of any failed probe. Mark unknowns explicitly.
- Return a short local report with overall status, evidence for each finding and up to three prioritized actions. Include dates and units. Do not restart, patch, delete, change access or send the report as part of this check.
