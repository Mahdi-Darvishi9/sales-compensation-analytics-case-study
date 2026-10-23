# Model architecture and calculation approach

> **Project context:** This is a completed hiring case study using company-provided, simulated operational datasets. It is not evidence of administering live commission payments. The original assessment, source extracts, and full workbook are not distributed here.

## Objective

Create a repeatable, auditable Excel model for a monthly sales compensation close covering **80 representatives**. A reviewer should be able to trace a modeled payout through the applicable plan logic to its source activity, account attribution, employee eligibility, and adjustments.

## Conceptual data flow

```mermaid
flowchart TD
    A[Sales roster and HR] --> D[Validated employee and role mapping]
    B[CRM opportunities and account mapping] --> E[Canonical account layer]
    C[Shift activity and billing credits] --> F[Activity and billing calculations]
    E --> F
    D --> G[Role-specific credited revenue]
    F --> G
    G --> H[Commission rules, ramp, and incentives]
    H --> I[Manager and director rollups]
    I --> J[Rep-level payout outputs]
    H --> J
    J --> K[Validation and exception reporting]
    J --> L[Plan-change scenario]
```

The important design decision was **not to join raw opportunities directly to activity rows**. A facility could have multiple CRM opportunity records; joining at the wrong grain would multiply shift activity and inflate credited revenue. I built a one-row-per-account layer first, then connected activity and billing to the resolved account.

## Calculation principles

| Control area | Treatment in the model |
| --- | --- |
| Source separation | Keep raw extracts, derived calculations, and final payout outputs in distinct worksheets. |
| Account identity | Resolve account mappings and ownership at the correct grain before calculating revenue. |
| Revenue recognition | Distinguish activity worked during the month from activity merely posted; apply the relevant metric by account/role. |
| Commission attribution | Apply the case's account-closing owner versus current-book owner logic to the appropriate sales roles. |
| Timing | Apply account windows, employee eligibility, and month-specific credits using their governing dates. |
| Incentives | Calculate standard payouts, eligible accelerators, ramp floors, and retention incentives under the supplied plan. |
| Management rollups | Aggregate eligible credited amounts through the employee reporting hierarchy, without assuming all management payouts are direct-rep payouts. |
| Currency | Calculate in USD first, then translate the final rep-level amount to local currency using the supplied exchange-rate table. |
| Exceptions | Preserve source anomalies and plan ambiguities in a separate review ledger; distinguish calculated payouts from recommended holds. |
| Scenarios | Change only the requested accelerator assumptions while holding all other case conditions constant. |

## Validation strategy

1. **Check completeness:** confirm the 80-person roster is represented in the payout output and investigate missing identifiers or unmatched mappings.
2. **Check grain and duplication:** test account-to-opportunity relationships before connecting transactional activity.
3. **Check status and approval:** ensure only governing CRM statuses and approved billing credits affect the relevant calculation.
4. **Check date boundaries:** test account recognition windows, role start dates, leaver dates, and the month in which adjustments belong.
5. **Check rollups:** reconcile individual contributor credit with manager and director hierarchy calculations.
6. **Check outputs:** reconcile role-level and overall commission totals; make exceptional treatments and assumptions visible.
7. **Check scenario isolation:** compare baseline and repriced results without modifying the underlying source data.

## Key distinction: calculated versus payable

The modeled **$412,299.34** is the June commission total *under the written case plan*, not independently confirmed payroll disbursement. One anomalous account was included by the written rules but recommended for investigation and a possible hold before payroll approval. This distinction is central to a governed compensation process.

## What is not included

- Original assessment instructions or company-provided datasets
- Full submitted Excel workbook or confidential plan tables
- Employee-level commission statements
- A claim that the workbook was deployed to a company's live payroll or incentive compensation management system

See [Findings and decisions](findings-and-decisions.md) for quantified risks and recommendations.
