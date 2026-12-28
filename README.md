# Healthcare Operations Analytics

A Power BI project that explores visits, emergency care, recorded conditions, and claim costs in a synthetic healthcare dataset.

## Report screenshots

| Healthcare Utilization Overview | Visit Cost and Coverage |
|---|---|
| <img src="Screenshots/healthcare-overview.png" width="420" alt="Healthcare Utilization Overview report page"> | <img src="Screenshots/Visit%20Cost%20and%20Coverage.png" width="420" alt="Visit Cost and Coverage report page"> |

| Organization Detail | Condition Profile |
|---|---|
| <img src="Screenshots/Organization%20Detail.png" width="420" alt="Organization Detail report page"> | <img src="Screenshots/Condition%20Profile.png" width="420" alt="Condition Profile report page"> |

## Project question

How do recorded visits differ by year, organization, and encounter class?

The report helps users explore patterns in the sample and decide what to review. It does not include staffing, bed availability, or waiting-time data, so it cannot recommend how many staff or beds a facility needs.

## Data

This project uses the **Synthea 1K Sample Synthetic Patient Records, CSV**. Synthea creates simulated records. They are based on a US healthcare setting and do not come from a real hospital or from a French healthcare system.

- [Download Synthea sample data](https://synthetichealth.github.io/downloads.html). Look under **Previous Versions (2019–2021)**.
- [CSV data dictionary](https://github.com/synthetichealth/synthea/wiki/CSV-File-Data-Dictionary)
- [Synthea research paper](https://doi.org/10.1093/jamia/ocx079)

The tables used in the report are:

| Table | Each row represents |
|---|---|
| `encounters` | One healthcare visit or encounter |
| `patients` | One synthetic patient |
| `organizations` | One healthcare organization |
| `conditions` | One condition recorded for an encounter, when available |

## Report pages

1. **Healthcare Utilization Overview:** visit totals, unique patients, emergency visits, encounter-class share, and yearly visits.
2. **Organization Detail:** visit and emergency measures by organization.
3. **Visit Cost and Coverage:** recorded claim costs, payer coverage, yearly cost patterns, and organization comparisons.
4. **Condition Profile:** recorded condition counts and an interactive breakdown by encounter class and condition.

## Dates and year comparisons

The recorded encounter dates in this sample range from **21 July 1912 to 28 April 2020**. The first and last years in that range are partial years. The overview's annual visits chart focuses on **2010–2019**, so it does not compare the partial 2020 total with full years.

For each year, the first and last dates in the report mean the earliest and latest visits found in the sample for that year. They do not prove that every day or every visit is included. The results describe only the records in this sample.

## Tools

- Power BI Desktop
- Power Query for preparing the data
- DAX for calculations and measures

## Data model

The `encounters` table is the main table. Patients, organizations, and the calendar filter encounters through one-to-many relationships. The conditions relationship is optional and should use matching encounter IDs.

| One side | Many side |
|---|---|
| `patients[id]` | `encounters[patient]` |
| `organizations[id]` | `encounters[organization]` |
| `Calendar[Date]` | `encounters[visit_date]` |
| `encounters[id]` | `conditions[encounter]` (optional) |

## Project files

- [DAX measures and examples](DAX_Measures.md)
- [Step-by-step build guide](Project_Guide.md)

The original CSV files are kept outside this repository. Download them from Synthea to reproduce the project, and check the source terms before sharing any data files.

## Findings

Add findings here after checking the report numbers. For each one, state the time period, the count or percentage, and a useful question for a manager to investigate.

## Limits

- The records are synthetic and come from a sample. Visit counts do not represent the full workload of the organizations.
- The first and last years, 1912 and 2020, are partial. The overview's annual comparison uses 2010–2019.
- Claim costs are recorded claim amounts, not hospital operating costs.
- The report does not include staffing, bed availability, or waiting times.
- Any planning scenario is based on user-entered assumptions. It is not a forecast.
