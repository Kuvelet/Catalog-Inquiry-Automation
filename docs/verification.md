# Verification and evidence

These figures describe recorded checks of the internal application on December 3, 2026. They are not a live usage dashboard or a measurement of time saved.

## Workbook validation

| Measure | Recorded result |
| --- | ---: |
| Input worksheets | 9 |
| Original inquiries | 98,209 |
| Output rows | 113,272 |
| Original inquiries counted as OK | 93,837 |
| Original inquiries counted as REVIEW | 4,372 |

Output rows exceed the number of inquiries because distinct matching alternatives can appear under the same original Meta_ID. The OK and REVIEW counts refer to original inquiries, not expanded output rows. These counts do not measure unique parts, confirmed vehicle fitments, or business savings.

A later layout-only refresh removed internal run and candidate identifiers from the public workbook. It used the saved matching results rather than querying SQL again. Verification compared **4,644,521 retained cells**, including the remaining headers, across all nine worksheets. It confirmed unchanged values, row order, worksheet names and order, inquiry coverage, header colors, and no-wrap formatting. The saved matching results and run-status records remained byte-identical.

This comparison shows that the presentation change preserved the existing report. It does not independently prove that every underlying catalog answer is correct.

## Automated checks

The recorded Release test run completed with **452 passing checks**. One filesystem symbolic-link fixture was skipped because the test host could not create it.

The suite exercises ID-based matching order, fallback behavior, equivalent and distinct answers, brand-specific availability, applicability codes, base parts without equivalents, engine/submodel review reasons, multi-sheet output, inquiry identities, report publication, progress states, and run deletion. It tests the implemented business rules; it is not a physical-fit certification or a substitute for source-catalog quality checks.

The subsequent desktop update was built and inspected separately. Visual checks confirmed that Workbook opens first, Info sections remain visible, the narrow layout stays readable, and headings remain selectable. The text-preservation comparison found the 63 Info content strings unchanged.

## Practical limits

- The application depends on available catalog sources, network storage, and its designated Windows processing host.
- The sequential SQL extract and unchanged catalog refresh marker do not guarantee that every source represents the same refresh instant.
- Broader fallback answers remain visible with the defined review reasons. Users should read those reasons and the application conditions.
- Recorded volume demonstrates a tested workload, not a throughput guarantee. Runtime varies with workbook size, matching alternatives, SQL performance, and network conditions.
- Time savings, adoption, and financial impact have not been quantified in this case study.

Detailed workbooks, database extracts, identifiers, and operational verification logs remain private. This documentation-only repository summarizes the dated evidence and does not bundle the internal test suite or production application.
