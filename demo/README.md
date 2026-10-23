# Synthetic Excel Demonstration

This directory is reserved for `Sales_Compensation_Synthetic_Technical_Demo.xlsx`, a **fully synthetic**, formula-driven example of commission calculations and data-quality controls.

**Nothing here comes from the original hiring assessment dataset or submitted workbook.** The sample contains fictional employee names, account IDs, activity records, credits, rates, and payout figures. It intentionally simplifies several rules and is **not a production payroll tool**.

## What to inspect in the workbook

1. `START_HERE`: navigation and illustrative KPIs.
2. `Accounts` and `Opportunities`: canonical account grain versus one-to-many opportunity relationships.
3. `Shifts`: worked-date revenue recognition, duplicate/unmapped row quarantine, naive-join sensitivity, and recognition-date eligibility.
4. `Credits`: approval and existing-account filters.
5. `Payouts`: marginal accelerators, AM adjustments, fictional SPIFF, manager carry, and currency conversion.
6. `Scenario`: hypothetical accelerator repricing.
7. `Validation`: nine control results and reconciliation checks.

**Expected synthetic results:** $888.08 total modeled commission; $4,500.00 excess *net revenue* under an incorrect one-to-many join; $28.87 incremental commission under the fictional accelerator scenario; one intentionally duplicated shift and one intentionally unmapped account.

Read the [formula walkthrough](../docs/TECHNICAL_WALKTHROUGH.md), [validation tests](../docs/VALIDATION_PLAYBOOK.md), and [data dictionary](../docs/DATA_DICTIONARY.md) for the detailed explanation.

*Workbook upload is pending final repository review.*
