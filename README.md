# Catalog Inquiry Automation

**From an Access macro to a shared reporting application.**

AZ NYA matches vehicle and part inquiries from an Excel workbook to automotive catalog data. It connects matching base parts to branded equivalents and returns one workbook containing part numbers, availability, matching details, and reasons for review.

I rebuilt the existing Access workflow as a C#/.NET Windows application connected to SQL Server. The work covered understanding the original process, clarifying its matching rules, and making the resulting tool available to coworkers through a shared shortcut.

**Status:** Deployed for internal use on Windows.  
**Built with:** C# · .NET · Windows Forms · SQL Server · Excel/Open XML

![Workflow illustration showing an Excel workbook passing through the shared application and catalog matching to an Excel report](assets/workflow-overview.png)

*Workflow illustration of the implemented process. This is not an application screenshot or a recording of a report run.*

## The business problem

A vehicle inquiry can have more than one catalog answer. Matching depends on the requested part type, vehicle identity, and available engine or submodel information. A base part also needs to connect to the appropriate branded part number and its availability.

The existing Access macro performed these lookups through a sequence of saved queries and updates. Understanding that sequence exposed cases where the intended matching rules and actual query behavior differed, including updates with several possible matching parts and joins that did not consistently preserve the requested part type.

The replacement makes those rules explicit and gives the team a repeatable way to produce and inspect the report.

## What users provide and receive

Users select an Excel workbook and check two shared mapping lists: one connects requested part groups to catalog part-type IDs; the other explains availability codes. The application validates every input sheet before processing.

The completed report preserves the original worksheet names, order, and inquiry information. It adds matching base parts, branded equivalents, availability codes and descriptions, the matching level, and concise review reasons. A copy of the original workbook accompanies the report.

Each inquiry receives a **Meta_ID**, unique across the workbook. When several answers apply, they appear on separate rows under that same ID. Original inquiry counts therefore remain distinct from the number of output rows.

## Making the matching rules explicit

Every lookup keeps the **Base Vehicle ID and Part Type ID** together. The application then uses the first level that returns matches:

1. Submodel and engine IDs.
2. Submodel ID.
3. Engine ID.
4. Base vehicle and part type alone.

Levels that require missing input IDs are skipped. All distinct answers at the selected level remain visible; equivalent duplicates are combined. Availability is matched using **part number and source brand** together.

If a broader match produces an answer that conflicts with a supplied engine or submodel ID, the part stays visible with a REVIEW reason. Missing mappings and other defined data issues also receive review reasons. Multiple matching parts alone do not make an inquiry an error.

## A shared tool for the team

Coworkers open the desktop app from a shared shortcut, select their workbook, submit a run, and follow its progress. A background worker on a designated Windows computer processes queued jobs one at a time. Closing the desktop app does not cancel a submitted run.

SQL Server retrieves the relevant catalog records. The .NET processor applies the matching rules and creates the report. Coworkers do not need Access, direct SQL access, or a separately installed .NET runtime.

Each run retains its input, mapping version, catalog extract, and internal matching evidence. Shared mapping edits apply to future runs, keeping earlier results tied to the information used to generate them.

The [architecture notes](docs/architecture.md) explain the data connections, processing boundary, and matching decisions.

## My contribution

I investigated the Access workflow, traced representative inquiries through its queries, and translated the findings into explicit business rules. I directed the iterative development of the desktop workflow, matching behavior, report layout, shared deployment, and verification checks, using AI coding assistance throughout.

The project connects catalog knowledge with application delivery: understanding what an answer means, deciding how ambiguous cases should appear, and making the process usable by the team.

## Verification and scope

Recorded validation on December 3, 2026 covered **98,209 inquiries across nine worksheets**, producing **113,272 output rows** because some inquiries had multiple matching answers. The automated suite recorded **452 passing checks**. The [verification notes](docs/verification.md) distinguish these checks from measured business impact and explain their limits.

The application relies on the configured catalog sources, shared network storage, and an available processing host. It produces reports for review and does not update the source catalog.

This repository is a documentation case study. Production source, data, connection settings, and internal deployment identifiers are not included.

Built by [Can Kuvelet](https://kuvelet.github.io/portfolio/).
