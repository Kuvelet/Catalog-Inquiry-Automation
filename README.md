# Parts Inquiry App

**A Windows desktop application that turns vehicle and part inquiries into reports of matching catalog parts, branded equivalents, and availability status.**

Answering a parts inquiry requires connecting a vehicle and requested component to the company’s catalog, identifying the corresponding branded part numbers, and interpreting their availability codes.

I rebuilt an existing Microsoft Access workflow as a shared desktop application with explicit matching rules, editable mappings, and traceable reports. Coworkers can submit a workbook, follow processing, and review the returned answers without operating Access queries or connecting directly to SQL Server.

Built with **C#/.NET, Windows Forms, and SQL Server**. The application appears as **AZ NYA** in its interface and internal implementation.

## The business problem

The existing Access process already automated reporting, but its logic was distributed across saved queries and successive table updates. Understanding why a particular part appeared required tracing an inquiry through that sequence.

This mattered when several catalog records matched the same request. Some updates did not clearly establish which answer should win, and some later joins did not consistently preserve the requested part type.

The work therefore involved both clarifying the business rules and delivering a practical interface for the team. The resulting report needed to preserve alternative answers and explain when a record required further attention.

## What I built

Parts Inquiry App brings workbook selection, shared mapping maintenance, processing, and report history into one Windows interface.

It processes every worksheet in the selected workbook and produces one comprehensive report, preserving the original worksheet names, order, and inquiry information. Each inquiry receives a unique identifier, `Meta_ID`, which connects its returned answers to the original request.

The report adds:

- Internal catalog part numbers and their branded equivalents.
- Catalog availability descriptions.
- The matching level used.
- Application conditions and review reasons.

An **internal base part number** identifies a part in the company catalog. A **branded equivalent** is its corresponding number under a particular brand. Availability describes catalog statuses such as “Part Available” or “Discontinued”; it is not a live inventory count.

### Application interface

![Parts Inquiry App showing workbook selection and an inquiry preview](https://raw.githubusercontent.com/Kuvelet/Catalog-Inquiry-Automation/main/assets/app-workbook.png)

*Application interface shown with fictional records and adapted connection labels. The presentation uses results prepared beforehand by the actual matching and report code, without a production database connection. New submissions are disabled in this presentation.*

[View the application walkthrough](https://kuvelet.github.io/portfolio/az-nya/)

## How the workflow works

1. **Select a workbook.** The application reads all worksheets, previews the inquiries, and identifies missing part mappings.

2. **Check the shared mappings.** One mapping connects incoming part descriptions to catalog part-type identifiers. Another translates availability codes into readable descriptions.

3. **Retrieve the relevant catalog records.** The processing host queries SQL Server for the requested vehicle and part-type combinations, related branded equivalents, and availability records.

4. **Apply the matching rules.** The C# processor selects the appropriate matching level and retains distinct answers with their supporting application details.

5. **Generate and verify the report.** The application writes the output, checks it against the expected results, and publishes it alongside a copy of the original input. Users can return to completed runs through the application’s history.

### Matching and review decisions

Every matching level retains the **vehicle identifier and requested part-type identifier**. Within that scope, the processor tries:

1. Submodel and engine.
2. Submodel.
3. Engine.
4. Vehicle and part type alone.

A **submodel** is a vehicle trim or variant. Levels requiring identifiers absent from the inquiry are skipped, and the first level with matches supplies the application set.

Distinct answers remain visible under the same inquiry identifier. Multiple matches alone do not trigger review. For example, an inquiry without an engine identifier can legitimately return multiple parts at the vehicle, part-type, and submodel level.

Confirmed engine or submodel conflicts and defined mapping problems receive **REVIEW** explanations. Inquiries with no match and base parts without branded equivalents remain visible.

**OK** means the application’s review rules were not triggered. Supporting catalog conditions remain available for the reviewer to inspect.

## Technologies and system design

| Technology or component | Role |
| --- | --- |
| **C# / .NET 10** | Matching rules, processing, report generation, and shared application logic. |
| **Windows Forms** | Workbook preview, mapping editors, submission, progress, and run history. |
| **SQL Server / Microsoft.Data.SqlClient** | Retrieval of catalog applications, part translations, and availability records. |
| **ExcelDataReader** | Reading inquiry workbooks. |
| **Open XML SDK** | Writing and verifying report workbooks. |
| **Shared-folder queue and host worker** | Separating coworker submissions from processing and database access. |

```mermaid
flowchart LR
    Workbook["Inquiry workbook"] --> Client["Windows desktop client"]
    Mappings["Shared mappings"] --> Client
    Client --> Queue["Shared job queue"]
    Queue --> Worker["Host worker"]
    Worker --> Processor[".NET processor"]
    SQL["SQL Server catalog sources"] --> Processor
    Processor --> Report["Verified report and input copy"]
    Processor --> Evidence["Run history and supporting evidence"]
```

Coworkers launch a self-contained Windows client from a shared shortcut. A designated host processes queued jobs one at a time. Closing the client does not cancel submitted work.

### Design choices and reliability

**Keep matching decisions explicit.** The fallback order is defined in application logic, and each answer identifies the matching level used.

**Preserve meaningful alternatives.** Equivalent displayed answers are consolidated while their evidence is retained. Distinct answers remain separate rather than being silently replaced.

**Match availability by brand and part number.** This avoids treating identical part-number text under different brands as the same availability record.

**Retain run evidence.** Each run preserves its input, mapping copy, catalog extract, and matching results. Later mapping changes apply to future submissions.

**Verify the written workbook.** Before publication, the application reopens the report and compares worksheet structure, headers, rows, and values with the expected output.

The application reads the source catalog without modifying it.

[Architecture and matching rules](https://github.com/Kuvelet/Catalog-Inquiry-Automation/blob/main/docs/architecture.md)

## My contribution

My work covered investigating the Access workflow, defining the matching and review policies, shaping the desktop experience, and directing delivery and verification.

I traced inquiries through the existing queries, clarified how fallback matching and multiple answers should behave, and iterated on workbook selection, shared mappings, report contents, progress, and run history.

I used AI-assisted development while defining requirements, directing implementation changes, and reviewing application behavior. The catalog systems and their records were existing resources; my work focused on the application and business logic connecting them to the inquiry process.

## Results and practical value

The report provides both the returned parts and the context behind them. Reviewers can compare alternatives, inspect the matching level, and understand why an answer needs attention.

Recorded verification on **December 3, 2026** covered:

| Measure | Recorded result |
| --- | ---: |
| Original inquiries | 98,209 |
| Input worksheets | 9 |
| Report rows | 113,272 |

Report rows exceed inquiries because one inquiry can produce several distinct answers. Run-history totals count each original inquiry once.

These figures establish a tested workload. Time savings, adoption, and financial impact have not been measured.

## Current scope

Parts Inquiry App is deployed internally on Windows. It supports multi-sheet inquiry processing, editable shared mappings, catalog matching, branded-part and availability lookup, report generation, and run history.

The recorded automated verification completed with **452 passing checks**, with one filesystem symbolic-link fixture skipped. The checks cover matching and fallback behavior, alternative answers, brand-specific availability, review reasons, workbook output, and publication behavior.

The public repository is a documentation-only case study containing the project explanation, interface captures, architecture, and summarized verification evidence. Production source, operational configuration, company data, the internal test suite, and executables remain private.

## Technical review

The published documentation explains the implementation without requiring access to the company environment:

| Review area | Reference |
| --- | --- |
| Component responsibilities and data flow | [Architecture](https://github.com/Kuvelet/Catalog-Inquiry-Automation/blob/main/docs/architecture.md) |
| Matching hierarchy, alternatives, and review rules | [Matching decisions](https://github.com/Kuvelet/Catalog-Inquiry-Automation/blob/main/docs/architecture.md#choosing-and-preserving-answers) |
| Recorded workbook and automated checks | [Verification evidence](https://github.com/Kuvelet/Catalog-Inquiry-Automation/blob/main/docs/verification.md) |
| Desktop workflow and report presentation | [Application walkthrough](https://kuvelet.github.io/portfolio/az-nya/) |

Built by [Can Kuvelet](https://kuvelet.github.io/portfolio/).
