# Architecture and matching decisions

AZ NYA separates the desktop experience from the work that requires catalog access. The shared Windows client submits a job; a worker on a designated host starts the .NET processor. SQL Server retrieves the relevant catalog records, and C# applies the matching and report rules.

```mermaid
flowchart LR
    A[Excel workbook] --> B[Shared Windows app]
    M[Part and status mappings] --> B
    B --> C[Shared job queue]
    C --> D[Host worker]
    D --> P[.NET processor]
    S[SQL Server catalog sources] --> P
    P --> E[Excel report and input copy]
    P --> I[Internal evidence and run history]
```

## What connects to what

| Source | Connection | Result |
| --- | --- | --- |
| Input workbook and part mappings | Requested part group to its mapped catalog part-type ID | The part type to investigate for each inquiry |
| Catalog applications | Base Vehicle ID and Part Type ID; then the selected submodel/engine level | Base parts and application details |
| Part translations and eligible-brand mappings | Matched base part to branded part numbers | Branded equivalents and their source brands |
| Availability records | Branded part number and source brand together | Raw availability codes |
| Status mappings | Availability code to its description | Readable meanings in the report |

A catalog application connects a vehicle configuration and part type to a base part or an applicability result. The SQL extraction first limits the applications to the vehicle/part-type pairs requested in the workbook. It then retrieves the related translations and availability records. It uses temporary SQL tables without modifying the source catalog.

## Choosing and preserving answers

Every matching level includes Base Vehicle ID and Part Type ID. The processor tries submodel plus engine IDs, submodel ID, engine ID, and finally the base-vehicle/part-type pair alone. Missing input IDs skip the levels that require them. The first level with matches determines the application set; finding no branded equivalent does not trigger a broader search.

The selected applications supply the base parts. The processor keeps every distinct displayed answer and combines equivalent answers while retaining their underlying evidence. Independent alternatives for different brands are not multiplied into every possible cross-brand combination.

Multiple parts, unknown availability, and base parts without branded equivalents do not independently require review. Base parts without an equivalent remain visible. Applicability results such as Not Required also remain represented. No-match inquiries stay in the report.

Confirmed engine and submodel conflicts are checked against the supplied IDs. An answer receives a mismatch reason when all of its contributing applications conflict with that input ID. A matching or unspecified catalog ID is not treated as a confirmed conflict. Names, engine-liter descriptions, notes, and other catalog conditions are shown as context rather than additional matching restrictions.

Missing part mappings, unusable Base Vehicle IDs, conflicting part mappings, and conflicting descriptions for a status code can require review. The displayed answer remains available for inspection.

## Team operation and traceability

The worker handles one queued job at a time and starts processing on demand. Closing the desktop client does not cancel the submitted work. Completion is published after the report files have been saved and verified.

Each run preserves its workbook, mapping copy, catalog extract, and matching results. A later edit to the shared mappings applies to a future submission. The saved extract is a record of the data read for that run; it does not establish that all SQL sources were refreshed together. The sources are read sequentially, with a catalog refresh marker checked before and after extraction.

The public report keeps the original worksheet names and order. Its Meta_ID is unique across that workbook and repeats for expanded answers belonging to one inquiry. Run and candidate identifiers remain in the internal evidence. Run-history totals count original inquiries once; an inquiry counts as REVIEW if any retained answer requires review.

## Deployment boundary

Coworkers launch a self-contained Windows client from a shared shortcut. The designated processing host holds the database configuration and SQL access. This avoids separate Access, SQL, or .NET runtime setup on each coworker's computer, while retaining dependence on the shared network and processing host.

This public repository documents the implementation. It does not include a public service, executable, database, operational configuration, or source package.
