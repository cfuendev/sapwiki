# Transport Requests

A Transport Request (TR) (Known as "OT" in Latin American SAP circles) is SAP’s way of tracking changes to objects (code, configurations, customizing) as they move between systems (Dev → QAS → Prod).

Every change in SAP must be recorded in a TR (enforced in non-modifiable clients).

TRs are containers for modified objects (programs, tables, screens, etc.).

They ensure controlled promotion of changes across landscapes.

## Status

Transport Requests can have the following statuses:

| **Status (EN)**      | **Meaning**                                               |
|----------------------|-----------------------------------------------------------|
| Modifiable           | Changes can still be added (before release).              |
| Released             | TR is finalized and ready for import into target systems. |
| Locked/Blocked       | TR is stuck (e.g., import conflict, system issue).        |
| Imported             | Successfully moved to target system.                      |
| Compressed/Compacted | SAP optimizes storage by merging TRs (irreversible).      |


## Request Type (Workbench vs. Customizing)

There are two types of TRs:
- Workbench
- Customizing

### Workbench Requests

Workbench Requests are for ABAP development (cross-client).

### Customizing Requests

Customizing Requests are for configuration (client-dependent).