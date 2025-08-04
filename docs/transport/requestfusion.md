# Merging/Fusing Transport Requests

Sometimes, you need to combine objects from multiple TRs into a single Transport Request (e.g., to simplify imports, avoid conflicts, or clean up fragmented changes). Here’s how to do it safely:

## Method 1: Manual Merge (Using SE09/SE10)
Best for: Small-scale merges where you manually move objects between TRs.

### Steps:
1. Open SE09 (Workbench) or SE10 (Customizing)

2. Use SE09 for development objects (programs, classes).

3. Use SE10 for customizing (SPRO) changes.

4. Identify the Target TR

5. Decide which TR will receive the objects (usually the newest or most relevant one).

6. Ensure it’s modifiable (not yet released).

7. Move Objects from Source TRs

8. Open the source TR (the one you’re merging from).

9. Click "Display Objects" (or double-click the TR).

10. Select the objects you want to move → Click "Move" (or press Shift+F6).

11. Enter the target TR number and confirm.

12. Release the Target TR

13. Once all objects are moved, release the target TR (now containing all merged objects).

The source TRs can be deleted if empty (or kept for audit purposes).

## Limitations:
❌ Customizing (C) vs. Workbench (W) TRs cannot be mixed.
❌ Released TRs cannot be modified (only modifiable TRs allow object moves).

## Method 2: Using "Transport of Copies" (For Released TRs)
Best for: Merging already-released TRs (where objects can’t be moved directly).

### Steps:
1. Create a New TR

2. In SE09, create a new modifiable Workbench Request.

3. Manually Reimplement Changes

4. Open each released TR in SE09 → Display Objects.

5. Manually reimplement the changes in your system (e.g., re-edit the program, table, etc.).

6. The changes will auto-capture into the new TR.

7. Release the New Merged TR

8. Once all objects are captured, release the new TR.

### Limitations:
⚠ Time-consuming (manual reimplementation required).
⚠ Risk of inconsistencies if changes aren’t reapplied exactly.

## Method 3: Using SAP Note 2237144 (Advanced Merge)
Best for: Large-scale merges (requires Basis support).

SAP provides tools like RDDMOVE or RDDNEWPP for programmatically merging TRs.

Typically used by Basis teams during system upgrades/migrations.

## Common Pitfalls during Merging

### Object locked in transport

Unlock via SE03 (Transport Repair) or ask Basis to force-unlock.

### TR is released, cannot modify

Use Method 2 (Transport of Copies) instead.

### Customizing vs. Workbench conflict

Split objects into separate TRs by type.