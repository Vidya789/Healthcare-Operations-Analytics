# Project Build Guide

This guide describes the Power BI report **Healthcare Operations Analytics** and the steps used to build its four pages.

## 1. Prepare the data

1. In Power BI Desktop, select **Home → Transform data**.
2. Check that patient, organization, encounter, and condition IDs use compatible data types.
3. Set `encounters[visit_date]` to the Date type. Set `total_claim_cost` and `payer_coverage` to Decimal Number or Fixed Decimal Number.
4. Check for missing dates, duplicate encounter IDs, and unmatched patient or organization IDs. Investigate unexpected records before removing them.
5. Select **Close & Apply** to load the prepared tables.

The source is a synthetic Synthea sample. These records are simulated and do not describe a real hospital or the French healthcare system.

## 2. Create and check the model

In Model view, create these one-to-many relationships:

| One side | Many side |
|---|---|
| `patients[id]` | `encounters[patient]` |
| `organizations[id]` | `encounters[organization]` |
| `Calendar[Date]` | `encounters[visit_date]` |
| `encounters[id]` | `conditions[encounter]` (if used) |

Use the Calendar table for year filtering and time charts. Confirm that the date relationship is active and that IDs match before using the report slicers.

## 3. Add the measures

Create the measures in [DAX Measures](DAX_Measures.md) with **Modeling → New measure**. Add the core measures first, then check their totals against the report table or source data. Format percentage measures as percentages and claim cost measures as currency.

## 4. Build the report pages

### Healthcare Utilization Overview

- Add cards for Total Visits, Unique Patients, Emergency Visit %, Emergency Visits, and Average Visits per Patient.
- Add a **Top 10 Organizations by Visits** horizontal bar chart.
- Add a **Share of Visits by Encounter Class** column chart.
- Add an **Annual Visits (2010–2019)** chart and a Year slicer.
- Add a note that 2020 is partial, with records through 28 April.

### Organization Detail

- Add an organization table with organization name, city, total visits, unique patients, emergency visits, and emergency visit percentage.
- Add a Year slicer.
- The sample has one state, so the state field does not add useful comparison. Leave it out of the main table and slicers.

### Visit Cost and Coverage

- Add cards for Total Claim Cost, Average Claim Cost per Visit, Total Payer Coverage, Cost Remaining After Coverage, and Payer Coverage %.
- Add a **Claim Cost by Year (2010–2019)** chart.
- Add a **Claim Cost Coverage by Encounter Class** 100% stacked bar chart.
- Add a **Top 10 Organizations by Claim Cost** horizontal bar chart.
- Keep the note that 2020 is partial through 28 April. Treat recorded amounts as claim costs, not hospital operating costs.

### Condition Profile

- Add cards for Condition Records, Patients with Recorded Conditions, and Unique Condition Codes.
- Add a **Top 10 Recorded Conditions** horizontal bar chart. Set a Top N filter of 10 using Condition Records.
- Add a decomposition tree with Condition Records as **Analyze** and encounter class and condition description as **Explain by** fields.
- A separate Year slicer can filter the tree if needed. Avoid adding too many breakdown fields at once because the tree becomes crowded.

## 5. Check the report

1. Select different years and organizations. Confirm that the cards, charts, and tables respond as expected.
2. Compare a few displayed values with the underlying data.
3. Check that the annual charts do not treat partial 2020 as a full year.
4. Use clear titles, readable labels, and consistent colors across pages.
5. Describe findings as patterns in this synthetic sample, not conclusions about real hospitals or patients.

## 6. Prepare the GitHub project

1. Keep `README.md`, `DAX_Measures.md`, `Project_Guide.md`, the PBIX file, and the `Screenshots` folder together in the repository.
2. Check that image paths in the README match the folder and screenshot names exactly.
3. Do not include the raw CSV files. Link to the Synthea source in the README instead.
4. Open the README on GitHub and check that all four screenshots display and both project-file links open.

## Limits

The data is synthetic and comes from a sample. Counts describe only the records in that sample. The observed encounter date range is 21 July 1912 to 28 April 2020; 1912 and 2020 are partial boundary years. Annual visits are compared for 2010–2019. Claim amounts are not hospital operating costs, and the report does not include staffing, bed availability, or waiting times.
