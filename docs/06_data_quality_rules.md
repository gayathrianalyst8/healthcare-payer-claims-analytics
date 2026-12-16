
# Data Quality Rules

## 1. Purpose

This document describes the data quality checks applied to the CMS synthetic Medicare dataset.

The objective is to assess whether the source data is sufficiently structured and reliable for the planned healthcare analytics.

The detailed profiling and validation results are maintained in:

- `reports/data_profiling_report.xlsx`
- `reports/enhanced_profiling_report.xlsx`
- `reports/key_validation_report.xlsx`
- `docs/05_data_quality_assessment.xlsx`

## 2. Data Quality Dimensions

| Dimension | Description |
|---|---|
| Completeness | Measures whether expected field values are populated. |
| Uniqueness | Checks whether candidate identifiers or key combinations contain duplicates. |
| Referential Integrity | Checks whether beneficiary references exist in the beneficiary dataset. |
| Validity | Checks whether values follow expected formats or documented rules. |
| Consistency | Checks whether data structures and values are consistent across relevant files and reporting periods. |
| Accuracy | Assesses whether values correctly represent the intended real-world information; this cannot be fully established from synthetic data alone. |

## 3. Initial Validation Rules and Status

| Rule ID | Validation Rule | Current Status |
|---|---|---|
| DQ001 | Profile completeness across source fields. | Profiling completed; missingness requires interpretation. |
| DQ002 | Check BENE_ID uniqueness in annual beneficiary files. | Passed candidate-key uniqueness checks. |
| DQ003 | Check candidate claim and PDE key uniqueness. | Passed candidate-key uniqueness checks. |
| DQ004 | Check claims and PDE BENE_ID references against beneficiary IDs. | Passed against combined beneficiary IDs; year-specific matching not tested. |
| DQ005 | Validate beneficiary birth date values. | Planned - only validate if used in analysis. |
| DQ006 | Validate STATE_CODE against applicable CMS definitions. | Planned - validate if used in analysis. |
| DQ007 | Validate SEX_IDENT_CD against applicable CMS definitions. | Planned - validate if used in analysis. |
| DQ008 | Validate selected claims and PDE date fields. | Planned - targeted validation. |
| DQ009 | Validate selected claims amount fields. | Planned - targeted validation. |
| DQ010 | Validate selected beneficiary coverage-month fields. | Planned - targeted validation. |

## 4. Initial Profiling Results

The initial profiling covered:

- 19 source CSV files.
- Approximately 2.49 million records.
- 2,947 file-column combinations.
- Completeness, populated values, blank values, sample values, and preliminary formats.

The enhanced profiling also identified completely blank fields, low-completeness fields, beneficiary schema differences, and rows with column-count mismatches.

All 19 source files were processed without row-level column-count mismatches.

## 5. Data Quality Handling Approach

- Preserve original source files.
- Do not automatically replace missing values with zero.
- Do not remove records or columns solely because they contain blanks.
- Validate business rules only for fields selected for analysis.
- Document assumptions and limitations.
- Record confirmed issues and remediation decisions in the data quality assessment workbook.

## 6. Important Limitations

Passing a candidate-key test does not establish that CMS officially designates that field as a primary key.

The beneficiary referential integrity check used the combined beneficiary identifiers from 2015 through 2025. Year-specific matching has not been performed.

Synthetic data profiling does not establish the accuracy or completeness of actual Medicare operational data.
