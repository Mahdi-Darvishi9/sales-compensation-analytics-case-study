# Original Compensation Model — Technical Architecture

**Status:** Documentation of the actual June 2026 hiring-assessment workbook. This is **not** the simplified synthetic demo.

## Scope and verified workbook structure

The submitted archive contains one formula-driven Excel workbook with **27 worksheets**, including **11 supplied source tabs** and additional calculation, validation, and reporting layers.

| Scope | Observed in the workbook |
| --- | ---: |
| Sales roster | 80 representatives |
| Opportunity records | 815 |
| Canonical account population | 761 |
| App activity records | 107,052 shift rows |
| GTM-classified accounts | 40 |
| Accounts with multiple opportunities | 53 |
| Final payout statuses | 79 READY; 1 ZERO PAYOUT |

The original source roster uses fictional character names. Source identifiers and transaction records were supplied as part of the assessment; they are not included in this document.

## Model architecture

```text
SOURCE EXTRACTS (11 tabs)
    Sales Roster · HR Export · Exchange Rates · Ramp Terms
    Compensation · Accelerators · Opportunity-to-ID Mapping
    Opportunity Export · App Export · Billing Export · Slack Scrape
           |
           v
CANONICALIZATION / REFERENCE
    00_Control
    CALC_Account_Population
    CALC_App_Account
    Account_Master_Live
           |
           v
TRANSACTION AND ACCOUNT ECONOMICS
    Calculation_App_Activity
    CALC_Billing
    CALC_Account_Month
           |
           v
REP-LEVEL COMPENSATION
    CALC_Rep_Comp
           |
           +--------------------------+
           |                          |
           v                          v
FINAL OUTPUTS                   ASSURANCE / REVIEW
    Final_Payouts                  Validation_Summary
    Scenario_SMB_AE...             Validation_Flags
                                   CALC_Duplicate_Exposure
                                   Exceptions
                                   Assumptions
```

## 1. Canonical account mapping

`Account_Master_Live` resolves CRM, App, and Billing account identifiers into one canonical record per account. The selected commercial record is based on the earliest valid Closed Won opportunity rather than naively multiplying shift rows by the number of opportunities.

`CALC_Duplicate_Exposure` independently quantifies the consequences of an incorrect one-to-many Opportunity-to-App join.

**Verified sensitivity:** 6,178 extra App rows across the full extract; 1,795 extra June-posted rows; 1,731 extra June-worked rows; $645,200 duplicated June worked net revenue; $2,624,300 duplicated posted GSV. The modeled **$43,052.51 potential commission overstatement** affects 52 payout calculations under the specified counterfactual. This is **not an actual overpayment**.

## 2. Revenue and activity recognition

`Calculation_App_Activity` applies the correct date basis and account properties at the shift level.

- **Worked net revenue:** Recognized from shifts actually worked in the compensation period.
- **Posted GSV:** Retained separately for GTM treatment under the assessment's rules.
- **First-ever worked date:** Uses the supplied field; missing historical coverage is not inferred from a truncated extract.

`CALC_Account_Month` aggregates activity at account-month grain and applies new-customer F1/F31/F61 recognition windows, approved existing-customer credits, GTM equivalent-credit treatment, and employment-date credit eligibility.

## 3. Representative compensation

`CALC_Rep_Comp` applies the written role-specific rules, including:

- AE credit and marginal accelerators.
- AM existing-customer revenue, approved billing adjustments, and retention incentives.
- Inclusive employment dates and role-start ramp eligibility.
- Manager and leadership rollups.
- USD calculation followed by employee-country FX conversion for final local-currency presentation.

The `Final_Payouts` tab presents 80 roster-level outputs with role, credited metrics, quotas, attainment, ramp status, USD/local payout, and a payout-status flag.

## 4. Review and reconciliation

`Validation_Summary` contains **35 numbered checks**, while `Validation_Flags` identifies source-level review conditions. The `Exceptions` ledger quantifies material issues and records their treatment and payroll/reviewer implications.

The original submitted workbook includes:

- 21 `PASS` controls, 3 `INFO`, 4 `REVIEW`, 6 `CRITICAL CONTROL`, and **1 `FAIL`** in cached validation results.
- One cached `#VALUE!` in an account-month diagnostic labeled *GTM Conversion Factor Mismatches*.

A separate **post-submission portfolio review copy** addresses these two diagnostics after an independent check of the underlying cached account records. This distinction matters: **the reviewed copy is not byte-identical to the submitted assessment**. A final desktop Excel recalculation is still required before relying on those updated control results.

## 5. Scenario modeling

The scenario worksheet reprices the SMB AE accelerator bands from **1.2x / 1.3x** to **1.3x / 1.5x**, holding other plan rules constant.

| Measure | Modeled result |
| --- | ---: |
| Baseline commission | $412,299.34 |
| Repriced commission | $413,931.79 |
| Incremental modeled expense | **$1,632.45** |
| SMB AEs with higher payout | 13 |

This is a hypothetical change, not an implemented compensation plan.

## 6. Excel compatibility and reproducibility

The workbook uses Microsoft 365 dynamic-array functions and structured references, including `XLOOKUP`, `MAP`, `LAMBDA`, `UNIQUE`, `FILTER`, `VSTACK`, `SORT`, and `SEQUENCE`. **Desktop Excel for Microsoft 365** is recommended for opening and recalculating it; older Excel versions or third-party spreadsheet applications may not evaluate all formulas correctly.

The original file also contained extensive formatting on blank rows extending to Excel's last row in three sheets. A separate optimized copy removes **only unused, empty formatted tail rows**. Its populated rows, formulas, cached results, and all other original package components were preserved before the separate QA corrections noted above.

## Publication boundary

The case study was an assessment, **not a production commission or payroll deployment**. The original workbook contains company-provided source records. The portfolio's owner should confirm redistribution rights before making the full workbook publicly available.

For the optional small, fully invented example, see [Synthetic Demonstration](../demo/README.md).
