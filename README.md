# Parts Inquiry App

**A Windows application that helps a catalog team answer vehicle-and-part inquiries in Excel.**

A request for an automotive part starts with a vehicle and a component. Answering it requires connecting that information to the company’s catalog, finding the corresponding branded part numbers, and checking their catalog availability status.

I built Parts Inquiry App to replace an existing Microsoft Access reporting workflow with a shared desktop application. Users select a workbook, check two editable mapping lists, and generate one report containing matching parts, alternative answers, and explanations for records that need review.

**Status:** Deployed for internal use on Windows.  
**Technology:** C#, .NET, Windows Forms, SQL Server, and Excel.

[View the application walkthrough](https://kuvelet.github.io/portfolio/az-nya/)

## The business problem

The existing Access process already automated report generation, but its decisions were spread across saved queries and successive table updates. Understanding why a particular part appeared required tracing the inquiry through that sequence.

This became especially important when several catalog records matched the same request. Some updates did not clearly define which answer should win, and some later joins did not consistently preserve the requested part type.

The challenge was to make those decisions explicit while giving coworkers a practical way to run the process without needing Access, direct SQL Server access, or knowledge of the underlying queries.

## What I built

Parts Inquiry App brings workbook selection, shared mappings, processing, and report history into one desktop interface.

It processes every worksheet in an input workbook and produces one comprehensive Excel report, preserving the original sheet names, sheet order, and inquiry information. A copy of the original input is saved alongside it.

The application adds the internal catalog part number, corresponding branded part numbers, catalog availability, the matching level used, and short review reasons.

![Parts Inquiry App showing workbook selection and an inquiry preview](https://raw.githubusercontent.com/Kuvelet/Catalog-Inquiry-Automation/main/assets/app-workbook.png)

*The actual application interface, shown with fictional sample records and adapted connection labels. The demonstration uses the application’s matching and report code without connecting to the production database.*

## From workbook to report

| Step | What happens |
|---|---|
| **1. Select the workbook** | The app reads all worksheets and checks every inquiry for missing part mappings. Each input row receives a unique identifier called `Meta_ID`. |
| **2. Check the shared mappings** | Users can edit two translation lists: one connects the workbook’s part descriptions to catalog part types; the other turns availability codes into readable descriptions. |
| **3. Find catalog matches** | The app retrieves relevant records from SQL Server and applies the agreed vehicle, part-type, submodel, and engine matching rules. |
| **4. Connect branded parts and availability** | Internal catalog numbers are connected to their branded equivalents. Availability is looked up using both the branded part number and its brand. |
| **5. Open the completed report** | Users can inspect the answers, filter records needing review, and return to earlier runs through the app’s history. |

An **internal base part number** identifies the part in the company’s catalog. A **branded equivalent** is the corresponding number sold under a particular brand. Catalog availability describes statuses such as “Part Available” or “Discontinued”; it is not a live inventory count.

### How matching works

Every matching level keeps the vehicle and requested part type together. The app then tries:

1. Submodel and engine.
2. Submodel.
3. Engine.
4. Vehicle and part type alone.

A **submodel** is a vehicle trim or variant, such as XLT. Matching uses identifiers rather than make or model names. Levels requiring information missing from the input are skipped, and the first level with matches supplies the answers.

If a broader match produces an answer that explicitly conflicts with a supplied engine or submodel identifier, the part remains visible and receives a short **REVIEW** explanation.

### Why one inquiry can produce several rows

The app preserves different answers instead of silently selecting one.

In the demonstration workbook, a 2023 Ford F-150 XLT inquiry requests a throttle position sensor—a component that reports throttle position—but provides no engine identifier. Two distinct answers match at the vehicle, part-type, and submodel level:

| Inquiry (`Meta_ID`) | Internal part number | Branded part number | Catalog availability | Status |
|---|---|---|---|---|
| 2 | DEMO-BASE-T02A | DEMO-TPS-201 | Part Available | OK |
| 2 | DEMO-BASE-T02B | DEMO-TPS-202 | Part Available | OK |

*These fictional part numbers come from the generated demonstration report, not a real vehicle compatibility recommendation.*

Both answers retain the same inquiry identifier. Multiple answers alone do not trigger review, and the run history counts them as one original inquiry.

Missing mappings and confirmed engine or submodel conflicts can trigger **REVIEW**. An inquiry with no catalog match remains in the report. **OK** means none of the application’s review rules were triggered; catalog conditions remain available for the reviewer to inspect.

## My contribution

I worked through the project from investigating the existing process to delivering the shared application:

- **Investigated the Access workflow:** traced individual inquiries through its queries and compared the resulting parts.
- **Defined the matching behavior:** clarified fallback order, treatment of multiple answers, and the conditions that should require review.
- **Shaped the user workflow:** iterated on workbook selection, editable mappings, progress reporting, run history, and Excel output.
- **Directed delivery and verification:** established the shared deployment approach and checked that changes preserved the agreed rules and report contents.

I used AI-assisted development while defining requirements, directing implementation changes, and reviewing the application’s behavior.

## Why it matters

The report gives reviewers the answer and the context behind it. They can see which matching level was used, compare alternatives under the same inquiry identifier, and understand why a record needs attention.

Shared mappings let the team maintain the translations used by future runs through the application. Saved run evidence preserves the input and mappings used for earlier results.

The project’s value is a more understandable and accessible reporting process. I have not measured time savings, financial impact, or adoption rates.

## Technical design and reliability

The Windows client submits work to a shared queue. A designated host computer processes jobs one at a time, so coworkers do not need direct database access or a separate .NET installation. Processing continues if the submitting user closes the client.

SQL Server supplies the catalog records; C# applies the matching rules and generates the workbook. The application reads the source catalog without modifying it.

Each run retains its input, mappings, catalog extract, and result evidence. Before publishing a report, the application reopens the generated workbook and checks its worksheet structure, headers, and values against the expected output.

A documented verification on **December 3, 2026** covered **98,209 inquiries across nine worksheets**, producing **113,272 report rows**. The recorded test suite had **452 passing checks**. These demonstrate tested workload and behavior, not proof that every source catalog record is correct.

## Repository scope and deployment

This repository is a public case study. Production source code, business data, connection settings, and the internal executable are not distributed here.

The deployed application depends on the shared network location, the processing host, and access to the configured catalog sources.

- [Architecture and matching rules](https://github.com/Kuvelet/Catalog-Inquiry-Automation/blob/main/docs/architecture.md)
- [Verification evidence and limitations](https://github.com/Kuvelet/Catalog-Inquiry-Automation/blob/main/docs/verification.md)

Built by [Can Kuvelet](https://kuvelet.github.io/portfolio/).
