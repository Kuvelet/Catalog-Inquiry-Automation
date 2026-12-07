# AZ NYA — Parts Inquiry Desktop App

**A Windows application that turns vehicle and part inquiries into a completed parts-and-availability report.**

An inquiry identifies a vehicle and the component being requested. The catalog team needs matching parts, branded part numbers, and availability information. AZ NYA brings that work into one desktop application: select an Excel workbook, check the shared mappings, run the audit, and open the completed report.

I built the application to replace an existing Microsoft Access macro workflow, from investigating its queries and clarifying matching rules to designing the interface and delivering a shared app for coworkers.

**Status:** Deployed for internal use on Windows.  
**Built with:** C# · .NET · Windows Forms · SQL Server · Excel/Open XML

![The AZ NYA desktop application showing workbook selection and a preview of sample inquiries](assets/app-workbook.png)

*Actual application interface with fictional sample records. Demonstration results were computed by the application's matching and report code without a live SQL connection. Contact and connection labels are adapted for the portfolio, and new submissions are disabled in this demonstration.*

## What people do in the app

1. **Select the workbook.** Browse to the Excel file and preview its sheets. The app processes all worksheets and checks every inquiry for missing part mappings.
2. **Check part mappings.** Review the editable list connecting the workbook's part groups to catalog part-type IDs. Add a missing mapping in the app or leave the affected inquiries marked for review.
3. **Check status mappings.** Review the shared list that turns availability codes into descriptions such as Part Available, Discontinued, and Obsolete. Valid edits save for future runs.
4. **Run the audit and open the report.** Submit the workbook, follow percentage progress, and select the completed run from history. The app opens the report folder containing one comprehensive Excel output and an unchanged copy of the input.

![The editable Part mappings page connecting sample inquiry part groups to their catalog part-type IDs](assets/app-mappings.png)

*The mapping lists can be maintained directly in the app. Each submitted run keeps a copy of the mappings it used.*

![The AZ NYA Run and results page showing a completed sample run, inquiry totals, and access to its report folder](assets/app-results.png)

*This sample contains eight inquiries across two sheets. The actual matching code produced nine report rows: seven original inquiries are OK and one needs REVIEW.*

Coworkers use the shared Windows app without installing Access or a separate .NET runtime, and without direct SQL access. Processing runs on a designated host computer, so closing the desktop app does not cancel a submitted job.

## What the report tells the team

The output keeps the original worksheet names, order, and inquiry information. It adds the matching base part, branded equivalents, availability codes and descriptions, the matching level used, and short reasons for anything needing review.

One inquiry can have several catalog answers. The app gives each original inquiry a **Meta_ID** and keeps its distinct answers together. In the sample shown above, inquiry 2 requests a throttle position sensor for a 2023 Ford F-150 XLT, with no engine ID supplied. The fictional catalog returns two answers at the vehicle, part-type, and submodel level:

| Meta_ID | Base part | DUR part | Availability | Status |
| --- | --- | --- | --- | --- |
| 2 | DEMO-BASE-T02A | DEMO-TPS-201 | Part Available | OK |
| 2 | DEMO-BASE-T02B | DEMO-TPS-202 | Part Available | OK |

*These are values from the generated demonstration report. Its vehicle IDs, part numbers, and applications are fictional and provide no real-world fitment guidance. The table shows selected report columns.*

Both answers remain visible, and the history counts the inquiry once. Multiple answers alone are OK. A confirmed conflict with a supplied engine or submodel ID instead adds a REVIEW reason while keeping the part visible.

## Why I rebuilt the Access process

The existing macro used a sequence of saved queries and updates whose matching decisions were difficult to follow. Tracing individual inquiries exposed ambiguous updates with several possible part matches and joins that did not consistently preserve the requested part type.

I worked through those cases and defined explicit rules. Every lookup keeps the vehicle and part type together, follows the agreed engine/submodel matching order, and preserves alternatives. The output makes those decisions inspectable through match levels, conditions, and review reasons.

## My contribution

- Investigated the Access macro and traced representative inquiries through its queries and outputs.
- Turned unclear matching behavior into explicit business rules and review conditions.
- Designed and iterated the desktop workflow, editable mappings, progress display, run history, and Excel report.
- Delivered the shared client and host processing setup, and verified matching behavior and report integrity.

I used AI coding assistance while defining requirements, directing changes, and reviewing the application's behavior.

## How the application works

The desktop client submits work through a shared queue. A host worker starts the .NET processor, SQL Server retrieves the relevant catalog records, and C# applies the matching rules and creates the workbook. Jobs run one at a time, with completion published after the output files are saved and verified.

Each run retains its input, mappings, catalog extract, and matching evidence. The [architecture notes](docs/architecture.md) explain the data connections, matching order, and processing setup.

## Tested with a complete workbook

Recorded validation on December 3, 2026 covered **98,209 inquiries across nine worksheets**, producing **113,272 output rows** because some inquiries had multiple matching answers. The automated suite recorded **452 passing checks**. The [verification notes](docs/verification.md) describe the checks and their limits.

The application depends on the configured catalog sources, network storage, and processing host. It produces reports for review and does not update the source catalog. The recorded volume demonstrates a tested workload; time savings and financial impact have not been measured.

This repository documents the application. Production source, data, connection settings, and internal deployment identifiers remain private.

Built by [Can Kuvelet](https://kuvelet.github.io/portfolio/).
