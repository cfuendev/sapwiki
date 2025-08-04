# Transport Organizers (SE09 & SE10)

SE09 & SE10 are the primary SAP GUI transactions used for managing TRs.

## SE09 (Extended Transport Organizer)

Used for Workbench Requests (W).

Shows all TRs (modifiable, released, imported).

Key Actions:

Create/Release TRs

Add/Remove objects

Display object list

## SE10 (Customizing Transport Organizer)

Used for Customizing Requests (C).

Focuses on client-specific configurations.

Key Actions:

Assign SPRO changes to TRs

Track client-dependent transports

## Workflow

The flow of operations when organizing development in Transport Requests via SE09/SE10 usually goes like this:

1. Create TR (via SE09/SE10 or automatically when saving an object).

2. Add objects (manually or auto-captured).

3. Release TR (locks changes and prepares for export).

4. Import TR (via STMS in target system).