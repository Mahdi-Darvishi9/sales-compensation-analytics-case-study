# Findings, exception decisions, and scenario analysis

> **Interpretation:** All amounts below are results from a **simulated hiring case study**. They are not verified real-world overpayments, recoveries, approved payroll amounts, or production financial results. Error scenarios may overlap, so their impacts should **not** be summed.

## Executive result

- **Population:** 80 sales representatives and sales leaders
- **Modeled June commission under the written plan:** **$412,299.34**
- **Largest modeled data-quality risk:** **$43,052.51** potential commission overstatement from a naïve many-to-many data join
- **Requested accelerator scenario:** **+$1,632.45** in modeled commission, affecting 13 SMB account executives

The modeled baseline includes a flagged account whose payout was recommended for further validation before payroll approval.

## Priority findings

| Issue | Quantified modeled impact | Root cause / action |
| --- | --- | --- |
| Duplicate activity caused by CRM opportunity joins | **$43,052.51** potential commission overstatement; **52** payouts would change | Multiple opportunities can reference one account. Create a canonical one-row-per-account mapping before joining to shift-level data. |
| Unusual GTM posting activity | Approximately **$8,653.51** in related AE and leadership commission exposure | A facility had **293** June-posted shifts, of which **31** were worked. The written plan counted posted gross value for this account type. Include the rule-based calculation, but flag the unusual activity and recommend a hold pending validation. |
| Incorrect billing-credit filter | **$3,330.14** potential overstatement when certain approved credit types are omitted | Filter by approval status and the governing month, not by a single descriptive ticket category; apply to the eligible existing-customer metric only. |
| Recognition-date employment eligibility | **$1,936.28** potential personal-commission overstatement if eligibility dates are ignored | Evaluate employee eligibility on the date credit is recognized, while preserving eligible manager rollup treatment. |

The first finding is the most material. The error was not a wrong commission rate: it was a **data-grain mistake upstream of the compensation formulas**. That is why reconciling source rows and establishing a canonical account layer mattered.

## Additional review items

The model also documented cases requiring careful treatment rather than automatic correction:

- Differences between CRM segment labels and the HR role governing the employee's plan
- Missing account-closing owners that should remain unallocated rather than reassigned without authority
- Stale dates on opportunities that no longer had a qualifying closed-won status
- Accounts with no observed activity history in the supplied extract
- A partial-month ramp ambiguity that required plan-owner confirmation

These issues were recorded with their recommended treatment and escalation path. The goal was not simply to produce a total, but to make the total **explainable and reviewable**.

## Accelerator sensitivity analysis

The case asked for a hypothetical change to the SMB AE accelerator multipliers, with all other assumptions held constant.

| Metric | Baseline | Repriced | Change |
| --- | ---: | ---: | ---: |
| Total modeled June commission | $412,299.34 | $413,931.79 | **+$1,632.45** |
| SMB AE modeled commission | $125,510.52 | $127,142.97 | **+$1,632.45** |

**Interpretation:** The total increase was approximately **0.40%**, and **13 SMB AEs** were affected. The change only repriced revenue already reaching the relevant accelerator bands; it did not raise every representative's payout.

This was a **scenario**, not a change adopted or paid by the company.

## Judgment under ambiguity

**Partial-month ramp eligibility.** The written case plan did not fully specify whether a rep who completed ramp partway through June could receive an accelerator for that same month. The model used a conservative whole-month treatment and documented an alternative that would increase modeled commission by **$338.88**. The recommendation was to seek a written ruling from the plan owner rather than silently changing the logic.

**Suspicious activity versus plan compliance.** The unusual GTM account was included in the rule-based baseline because the governing plan called for it. The exception ledger separately recommended investigation and a potential payout hold. This avoids confusing a data-quality concern with authority to rewrite an approved plan.

**Overlapping errors.** Error impacts were sized independently and labeled as sensitivities. They were not added together into a misleading combined loss estimate.

## Lessons demonstrated

1. **Data correctness precedes formula correctness.** An accurate rate applied to duplicated activity still produces a wrong payout.
2. **Governance matters.** Analysts should document and escalate ambiguities rather than invent new compensation policy.
3. **Financial impact should guide review priority.** A five-figure reconciliation risk deserves more attention than a minor display discrepancy.
4. **Traceability is part of the deliverable.** An answer should be reproducible by a reviewer without relying on the original analyst's memory.

[Back to project overview](../README.md)
