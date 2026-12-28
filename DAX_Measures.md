# DAX Measures

These measures are for the Power BI report **Healthcare Operations Analytics**. They use the table and column names from the project model. In Power BI Desktop, select **Modeling → New measure**, then add each measure separately.

## Visit measures

```dax
Total Visits =
COUNTROWS(encounters)
```

Counts encounter rows in the current filter selection.

```dax
Unique Patients =
DISTINCTCOUNT(encounters[patient])
```

Counts distinct patient IDs that have encounters in the current selection.

```dax
Emergency Visits =
CALCULATE(
    [Total Visits],
    encounters[encounterclass] = "emergency"
)
```

```dax
Emergency Visit % =
DIVIDE([Emergency Visits], [Total Visits], 0)
```

Format **Emergency Visit %** as Percentage.

```dax
Average Visits per Patient =
DIVIDE([Total Visits], [Unique Patients], 0)
```

This is the average number of recorded encounters per patient in the current selection. It is not a measure of visits for every person in a real population.

```dax
Visit Class Share % =
DIVIDE(
    [Total Visits],
    CALCULATE(
        [Total Visits],
        REMOVEFILTERS(encounters[encounterclass])
    ),
    0
)
```

Use this with `encounters[encounterclass]` in the visual. Format it as Percentage.

## Claim cost and payer coverage

```dax
Total Claim Cost =
SUM(encounters[total_claim_cost])
```

```dax
Average Claim Cost per Visit =
DIVIDE([Total Claim Cost], [Total Visits], 0)
```

```dax
Total Payer Coverage =
SUM(encounters[payer_coverage])
```

```dax
Cost Remaining After Coverage =
[Total Claim Cost] - [Total Payer Coverage]
```

```dax
Payer Coverage % =
DIVIDE([Total Payer Coverage], [Total Claim Cost], 0)
```

Format **Payer Coverage %** as Percentage. Use the currency that matches the source data for cost measures. These are recorded claim amounts, not hospital operating costs.

## Recorded conditions

```dax
Condition Records =
COUNTROWS(conditions)
```

Counts condition rows. A patient can have more than one condition record.

```dax
Patients with Recorded Conditions =
DISTINCTCOUNT(conditions[patient])
```

```dax
Unique Condition Codes =
DISTINCTCOUNT(conditions[code])
```

These counts describe records in the synthetic sample. They do not measure real-world disease prevalence.



