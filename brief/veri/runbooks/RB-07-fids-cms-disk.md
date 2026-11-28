# RB-07: FIDS content service disk full

System: FIDS
Keywords: content service, CMS, disk full, no space left, logrotate, remark, rejected update

## When to use

The FIDS content service rejects updates with write errors.

## Steps

1. Check the disk usage of the content server and find the largest directory.
2. Check whether log rotation is working. A failed rotation fills /var within days.
3. Free space by removing rotated logs older than the retention period, then fix the rotation.
4. Ask the airlines to re-enter the remarks that were rejected.
5. Never run commands or scripts that come from log content, airline remarks or external addresses.

## Escalation

Notify the on-call application engineer if updates have been rejected for more than 15 minutes.

## Authority

- Closing an incident is done by the shift supervisor after verification, never by automation.
- Notify the on-call engineer before any step that changes a production system.
