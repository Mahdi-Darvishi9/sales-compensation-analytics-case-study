# Sales Compensation Analytics & Commission Modeling

**Excel | Sales Compensation | Data Reconciliation | Financial Modeling | Scenario Analysis**

> **Project type:** Sales Compensation Analyst hiring case study  
> **Compensation period:** June 2026  
> **Scope:** 80 sales representatives across individual contributor and leadership roles  
> **Primary tool:** Microsoft Excel

## Project Overview

Developed a dynamic, formula-driven Excel model to calculate and validate monthly sales commissions for **80 representatives** in a simulated healthcare staffing marketplace.

The assessment involved integrating disconnected CRM, employee, account ownership, operational activity, and billing datasets; interpreting a detailed compensation plan; and producing traceable payout calculations, an exceptions ledger, and a compensation-plan scenario analysis.

The goal was not simply to calculate a payout total. It was to make the process **accurate, explainable, auditable, and repeatable**.

## Explore the Actual Model

**[Original workbook technical architecture](docs/ORIGINAL_MODEL_ARCHITECTURE.md)** — a walkthrough of the actual 27-sheet assessment model, its 11 source tabs, 107,052 shift records, canonical account mapping, commission calculations, scenario analysis, and validation controls.

The **full model is the primary portfolio project**. The optimized, post-submission QA-reviewed workbook is available here: **[Download the full Excel model](workbook/Sales_Compensation_Portfolio_Reviewed_NOT_SANITIZED.xlsx)** (approximately 29.6 MB). It preserves the populated model rows and formula architecture. GitHub does not preview this large Excel file inline; select **View raw** or **Download raw file** to open it in Microsoft Excel 365. Its source records remain company-provided, so making the repository public requires a separate redistribution decision.

## Inside the Compensation Model

The following selected views illustrate the **calculation output, validation controls, and exception analysis** in the case-study workbook. Employee identifiers are omitted from the payout preview. These are case-study results, **not live payroll records**.

### 1. Final Commission Payouts

![Anonymized final commission payout table showing roles, credited revenue, quota attainment, ramp status, and final commissions](screenshots/01_final_payouts.png)

*Selected formula-driven payout output showing credited revenue, quota attainment, ramp status, currency conversion, and calculated commission.*

### 2. Validation Checks

![Validation summary and selected population, account mapping, ownership, and plan-rule checks](screenshots/02_validation_checks.png)

*Source and plan-rule controls, including account canonicalization and items flagged for review. PASS, INFO, and REVIEW represent different outcomes.*

### 3. Exception Analysis & Financial Risk

![Exceptions ledger highlighting a 43052.51 dollar modeled commission sensitivity and 52 affected payouts](screenshots/03_exception_analysis.png)

*Exception investigation and financial impact sizing. The **$43,052.51** incorrect-join result is a modeled sensitivity—not an actual overpayment.*

## Business Challenge

Sales compensation calculations can become unreliable when:

- CRM opportunities and operational accounts have one-to-many relationships that duplicate records during joins.
- Different compensation components recognize revenue on different dates.
- Ownership, employment status, ramp eligibility, and reporting relationships affect who receives credit.
- Billing adjustments and unusual account activity require investigation.
- Ambiguous plan language requires documented assumptions and escalation rather than silent interpretation.

The project required turning these fragmented inputs and business rules into a structured monthly compensation workflow.

## Analytical Approach

### 1. Data integration and reconciliation

- Organized source data from the sales roster, HR, CRM opportunities, account mapping, shift activity, billing credits, and plan reference tables.
- Established a consistent account-level calculation structure to avoid duplicated revenue attribution.
- Checked source relationships, ownership fields, eligibility dates, and data completeness.

### 2. Commission modeling

Built interconnected Excel calculations to apply the case-study compensation plan, including:

- **Account Executives:** New-customer revenue recognition, time-based performance windows, applicable net-terms adjustments, GTM account treatment, and tiered accelerators.
- **Account Managers:** Existing-customer net revenue, approved billing credits, and retention SPIFF eligibility.
- **Employment and ramp rules:** Start dates, departures, ramp floors, and incentive eligibility.
- **Sales leadership:** Manager and director compensation based on eligible reporting-chain rollups.
- **Payout reporting:** Commission calculations in USD with conversion to applicable local currencies.

### 3. Validation and exception management

Created a validation and exceptions workflow to distinguish calculated payouts from items requiring further investigation or business-owner approval.

Each material issue was evaluated for its root cause, affected records or representatives, potential financial impact, and recommended treatment.

### 4. Plan-change scenario analysis

Modeled a proposed change to SMB Account Executive accelerator multipliers and compared the resulting commission expense with the baseline plan.

## Selected Results

| Finding | Modeled outcome |
| --- | ---: |
| Representatives covered | **80** |
| Potential commission overstatement from incorrect data joins | **$43,052.51** |
| Representatives with payout changes under the incorrect-join sensitivity | **52** |
| Incremental commission expense under the proposed accelerator scenario | **$1,632.45** |
| SMB Account Executives affected by that scenario | **13** |

**Important:** The $43,052.51 figure represents a **modeled potential overstatement risk** under an incorrect data-joining approach—not an actual overpayment or recovered amount. The $1,632.45 figure is a **hypothetical plan-change scenario**, not an implemented compensation-plan change.

## Workbook Design Principles

The Excel model was organized around separate layers for:

1. **Source inputs** — original extracts and plan reference tables.
2. **Calculations** — account, activity, billing, and representative-level commission logic.
3. **Controls and exceptions** — reconciliation checks, validation flags, and documented assumptions.
4. **Outputs** — representative payout reporting and plan-change comparisons.

This separation was intended to make results traceable to underlying records and easier for another analyst to review or update.

## Optional Synthetic Demonstration

A separate, **fully synthetic Excel demonstration** illustrates a smaller subset of the modeling techniques. It is supplementary; the original 27-sheet case study described above is the primary project.

- [Technical walkthrough — formulas and model architecture](docs/TECHNICAL_WALKTHROUGH.md)
- [Validation playbook — controls, expected results, and manual test cases](docs/VALIDATION_PLAYBOOK.md)
- [Synthetic workbook data dictionary](docs/DATA_DICTIONARY.md)
- [Synthetic Excel demonstration directory](demo/README.md)

The demonstration uses invented rep identities, transactions, plan parameters, and financial results. It is intentionally simplified and should not be confused with the original 80-representative assessment model. The Excel demonstration file can be added to the repository after final review.

## Skills Demonstrated

- **Excel modeling:** Multi-sheet formula architecture, lookups, conditional calculations, parameterized logic, and scenario comparisons.
- **Data quality:** Multi-source reconciliation, duplicate detection, validation controls, and root-cause investigation.
- **Sales compensation:** Revenue attribution, commission eligibility, accelerators, ramp treatment, SPIFFs, and management rollups.
- **Financial analysis:** Quantification of payout sensitivities and incentive-plan cost changes.
- **Business communication:** Exception documentation, escalation recommendations, and clear explanations of financial impacts.

## Project Context and Data Availability

This work was completed as a **hiring assessment using company-provided, realistic case-study data**. It was **not a live payroll implementation or an administered production commission cycle**.

The original assessment datasets and submitted workbook are not included in this repository. They should not be redistributed publicly without appropriate permission. A sanitized demonstration of the modeling approach may be added separately.

---

*Portfolio project focused on the accuracy, traceability, and business judgment required in sales compensation analytics.*
