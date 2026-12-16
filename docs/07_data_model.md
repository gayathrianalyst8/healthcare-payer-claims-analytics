
# Data Model

## 1. Overview

The project uses a beneficiary-centered analytical model.

The beneficiary dataset provides population and enrollment information. Medical claims and Part D prescription drug event datasets provide information about healthcare services and prescription drug activity.

The datasets are related primarily through the BENE_ID field, subject to the documented source relationships and reporting-period limitations.

## 2. Source Datasets

| Dataset | Description | Candidate Key / Grain |
|---|---|---|
| Beneficiary | Annual beneficiary enrollment and demographic snapshot. | BENE_ID; one record per beneficiary per annual file. |
| Inpatient | Hospital inpatient claims. | CLM_ID + CLM_LINE_NUM, subject to source-specific grain confirmation. |
| Outpatient | Hospital outpatient claims. | CLM_ID + CLM_LINE_NUM, subject to source-specific grain confirmation. |
| Carrier | Professional and supplier claims. | CLM_ID + LINE_NUM. |
| DME | Durable Medical Equipment claims. | CLM_ID + LINE_NUM. |
| HHA | Home Health Agency claims. | CLM_ID + CLM_LINE_NUM. |
| Hospice | Hospice claims. | CLM_ID + CLM_LINE_NUM. |
| SNF | Skilled Nursing Facility claims. | CLM_ID + CLM_LINE_NUM. |
| PDE | Part D prescription drug events. | PDE_ID. |

The candidate keys were tested for nulls and duplicate combinations in the supplied synthetic data. They should not be interpreted as official CMS primary-key declarations without confirmation from the relevant documentation.

## 3. Logical Relationships

- Beneficiary records are associated with medical claims through BENE_ID.
- Beneficiary records are associated with PDE records through BENE_ID.
- Claim header and line-level fields must be interpreted according to each source file's record grain.
- Annual beneficiary files represent different reporting-year snapshots and should not be combined without considering their year context.

## 4. Conceptual Relationship Diagram

```text
              Beneficiary
                BENE_ID
                   |
       +-----------+-----------+
       |                       |
   Medical Claims          PDE Events
       |                       |
   +---+---+---+             PDE_ID
   |   |   |   |
 Inpatient
 Outpatient
 Carrier
 DME
 HHA
 Hospice
 SNF
```

This is a conceptual relationship diagram, not a finalized physical database schema.

## 5. Planned Analytical Model

The analytical model may include:

- Beneficiary dimension or annual beneficiary snapshot.
- Claims fact datasets at their appropriate claim or claim-line grain.
- Prescription drug event fact dataset.
- Date and reporting-period attributes.
- Derived beneficiary segments and utilization measures.

## 6. Modeling Considerations

- Avoid double-counting claims when joining claim-line data to beneficiary records.
- Use distinct beneficiary counts for beneficiary-level metrics.
- Preserve claim-line grain when analyzing individual service lines.
- Define the correct claim-level aggregation before calculating financial KPIs.
- Handle annual beneficiary snapshots carefully when analyzing multiple years.
- Document the relationship between source records and analytical tables.

## 7. Implementation Status

The logical model is preliminary. Physical BigQuery tables, field selection, transformation logic, and final relationships will be documented after analytical scope finalization.
s