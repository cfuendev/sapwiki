---
sidebar_position: 1
---

# CDS Views

Core Data Services (CDS) Views are a powerful framework for defining and consuming data models directly in the database layer of SAP HANA or other supported databases. It is a central part of SAP's modern data modeling approach, replacing older techniques like Database Views, SE11 DDIC Views, and ABAP Dictionary Structures.

## Features

### Database-Independent Data Modeling

CDS Views are defined in the ABAP layer but are translated into optimized SQL for execution in the underlying database (e.g., SAP HANA).

They allow for advanced SQL features like associations, aggregations, and joins.

### Enhanced Performance

Leverages SAP HANA’s in-memory processing for faster data retrieval.

Supports push-down operations (processing at the database level rather than application server).

### Rich Annotations

Uses metadata annotations (@) to define UI behavior, access control, and OData exposure.

Example: @AbapCatalog.sqlViewName: 'ZCDS_SQLVIEW'

### Associations & Joins

Simplifies complex joins using ASSOCIATIONS (similar to foreign key relationships).

Reduces manual coding compared to traditional Open SQL.

### Integration with ABAP & SAP Fiori

Can be consumed in ABAP programs via Open SQL.

Easily exposed as OData services for SAP Fiori apps.