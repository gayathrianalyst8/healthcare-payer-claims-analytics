
# Business Requirements

## 1. Business Background

Healthcare payers need to understand how beneficiaries use healthcare services, how claims and spending patterns change over time, and how utilization differs across population segments.

This project uses CMS synthetic Medicare data to demonstrate how data analytics can support healthcare utilization, beneficiary population, and spending analysis.

## 2. Business Goals

1. Understand the Medicare beneficiary population.
2. Analyze healthcare service utilization across different claim categories.
3. Examine claims volume and spending patterns.
4. Identify utilization trends across time periods.
5. Compare utilization across beneficiary demographic segments.
6. Present findings through interactive dashboards.

## 3. Key Business Questions

### A. Beneficiary Population Analysis

- How many beneficiaries are represented in the selected annual data?
- How is the beneficiary population distributed across age groups?
- What is the distribution by sex and geographic location?
- How do beneficiary coverage patterns vary?
- How does the population change across reporting years?

### B. Claims Utilization Analysis

- How many claims are recorded by claim category?
- How does inpatient utilization compare with outpatient utilization?
- What are the trends in claim volume over time?
- How many claims are associated with each beneficiary?
- Which beneficiary segments have higher service utilization?

### C. Healthcare Spending Analysis

- What are the total claim amounts available for analysis?
- How do claim amounts vary across claim categories?
- What is the average claim amount?
- Which service categories contribute most to observed spending?
- How do spending patterns change over time?

### D. Prescription Drug Event Analysis

- How many prescription drug events are recorded?
- How do PDE event volumes vary over time?
- What are the available prescription drug spending measures?
- How do prescription drug event patterns vary across beneficiaries?

## 4. Proposed Key Performance Indicators

| KPI | Description |
|---|---|
| Total Beneficiaries | Distinct beneficiaries in the selected population and reporting period. |
| Total Claims | Count of claims using the appropriate claim-level identifier and grain. |
| Total Claim Lines | Count of individual claim lines where applicable. |
| Total PDE Events | Count of unique prescription drug event identifiers. |
| Average Claims per Beneficiary | Total claims divided by the applicable distinct beneficiary population. |
| Average Claim Amount | Average of the selected claim amount measure at the appropriate grain. |
| Total Allowed Amount | Sum of the applicable allowed amount field. |
| Total Paid Amount | Sum of the applicable paid amount field. |
| Inpatient Utilization | Selected inpatient claim or beneficiary utilization measure. |
| Outpatient Utilization | Selected outpatient claim or beneficiary utilization measure. |

KPI calculations will be finalized after confirming the available fields, their definitions, and the appropriate record grain.

## 5. Reporting Requirements

The Tableau dashboards are expected to include:

- Summary KPI indicators.
- Beneficiary population distribution.
- Claims volume by category.
- Utilization trends over time.
- Spending analysis by claim category.
- Beneficiary segment comparisons.
- Interactive filters for reporting year and relevant population segments.

## 6. Business Rules and Considerations

- Beneficiary counts must use distinct beneficiary identifiers.
- Claims must be counted at the correct claim grain.
- Claim lines must not be mistaken for unique claims.
- Financial amounts must be aggregated at the appropriate level.
- Beneficiary and claims relationships must be checked before combining datasets.
- Comparisons across years must account for the available reporting periods.
- All findings must be interpreted in the context of synthetic data.

## 7. Expected Business Value

The project demonstrates how healthcare payer data can be transformed into meaningful measures of beneficiary population, healthcare service utilization, and claims spending.

The analysis is intended for demonstration and portfolio purposes, not actual Medicare program decision-making.
