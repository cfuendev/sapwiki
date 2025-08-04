# Troubleshooting

Shit can go VERY wrong while messing with Transport Requests. These literally group series of objects and configurations handled by different users in a SAP environment, so it's expected that one will walk into problems while creating, modifying, transporting or migrating these.

## Transport Conflicts

Two TRs modify the same object → Import fails.

Fix: Manually merge changes in target system.

## Stuck TRs (Blocked/Locked)

Caused by system crashes, user locks.

Fix: Use SM12 (lock removal) or STMS → Unlock.

## SOLMAN WorkItem Migration Issues

If a TR is linked to a Solution Manager WorkItem, migration can fail when:

- WorkItem is not properly released.
- Transport layer mismatch.

Fix: Check SOLMAN logs + realign transport routes.

## How to Avoid Transport Problems?
- Never transport $TMP objects (local, unsaved work).
- Always release TRs in order (dependencies matter).
- Use STMS logs to diagnose import failures.