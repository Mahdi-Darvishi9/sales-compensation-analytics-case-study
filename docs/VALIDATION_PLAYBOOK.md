# Validation Playbook — Synthetic Demonstration

> All test inputs and outputs below are invented for the public-safe demonstration. **CONTROLLED** means a deliberately planted source anomaly was identified and quarantined; it does not mean the source itself is clean.

## Baseline control matrix

| Control in `Validation` | Expected result | Expected status |
| --- | ---: | --- |
| Duplicate shift rows | 1 | CONTROLLED |
| Unmapped account rows | 1 | CONTROLLED |
| Accounts with opportunity fanout | 2 | CONTROLLED |
| Naive-join excess recognized net revenue | $4,500.00 | CONTROLLED |
| Denied credits included in eligible reductions | $0.00 | PASS |
| New-logo credits included in eligible reductions | $0.00 | PASS |
| Raw-to-accepted net revenue reconciliation difference | $0.00 | PASS |
| Payout total reconciliation difference | $0.00 | PASS |
| Scenario delta reconciliation difference | $0.00 | PASS |

The fixed **Expected** column is a test fixture for the supplied synthetic dataset. If you intentionally change inputs, the expected baseline may need updating; a `REVIEW` flag is then an appropriate prompt to investigate.

## Baseline outputs

| Metric | Expected, before display rounding |
| --- | ---: |
| Accepted worked net revenue | $15,500.000 |
| Total modeled commission, USD | $888.080 |
| Repriced commission, USD | $916.950 |
| Accelerator scenario delta, USD | $28.870 |
| Potential naive-join net revenue duplication | $4,500.000 |

The synthetic demonstration rounds each representative's final commission to two decimals before summing totals; the manager's credited revenue is a **rollup** of accepted team revenue; do **not** sum manager carry and individual rep credited revenue to calculate unique business revenue. The payout total is valid because it sums *commissions*, not duplicated revenue.

## Manual test 1 — Source value propagates to payout and sensitivity

1. Save a copy of the workbook.
2. Change `Shifts!F6` (fictional customer charge) from **900** to **1,000**.
3. Recalculate the workbook.

Expected effects, all before display rounding:

- Recognized margin for `S001` increases by **$100**.
- AE101 baseline commission increases by **$6.75** (top marginal band).
- Manager override increases by **$1.00**.
- Total baseline commission increases by **$7.75**.
- The naive-join excess NR sensitivity increases by **$100** because `AC01` has two opportunities.
- The scenario delta increases by **$0.75**.

This verifies source-to-account-to-rep traceability, marginal banding, manager carry, and join-fanout sensitivity.

## Manual test 2 — Approved versus denied billing credits

1. Restore the original workbook.
2. Change `Credits!E7` for synthetic ticket `CR002` from **Denied** to **Approved**.
3. Recalculate.

Expected effects:

- The eligible credit for AM201 increases by **$70**.
- AM201 credited revenue decreases by **$70**.
- AM201 commission decreases by **$2.10** at the fictional 3% AM rate.
- The manager's override remains unchanged because the demo manager carry is based on accepted activity margin, not AM credits.

This tests approval gating and separation of adjustments from activity recognition.

## Manual test 3 — Duplicate record quarantine

1. Restore the original workbook.
2. Change `Shifts!A36` (the second `S014`) to a new unique ID such as `S032`.
3. Recalculate.

Expected effects:

- The previously quarantined $500 of worked margin becomes accepted.
- AM202's commission increases by **$15**.
- The manager override increases by **$5**.
- Total baseline commission increases by **$20**.
- The duplicate-row control changes from 1 to 0; its fixed baseline expectation now displays `REVIEW`, as intended.

This demonstrates why source controls must be interpreted alongside the expected dataset state.

## Manual test 4 — Employment cutoff

In the baseline, fictional AM202 has an inclusive employment end date of **June 15**. Worked activity recognized after that date is excluded from the AM's personal credit, but the manager's illustrative carry includes the accepted margin.

If you change `Roster!E9` to **June 30**, an additional **$1,300** of existing-account margin becomes personally eligible for AM202. This increases the AM's base commission by **$39**; because the illustrative same-book retention threshold is then met, the synthetic **$100 SPIFF** also becomes eligible. The manager carry does not change.

This test highlights the interaction between employee eligibility and downstream incentives.

## Audit checklist for a real workflow

- [ ] Confirm source row counts, keys, and extraction periods.
- [ ] Validate one-to-one versus one-to-many mapping cardinality.
- [ ] Reconcile posted activity separately from recognized worked revenue.
- [ ] Resolve unknown owners, duplicate identifiers, and invalid values.
- [ ] Verify employment and role effective dates against authoritative records.
- [ ] Apply approved credits by the correct recognition month and account type.
- [ ] Test payout calculations at every threshold and boundary.
- [ ] Compare current-period totals to prior-period expectations and investigate material changes.
- [ ] Obtain documented business-owner decisions for ambiguous plan rules.
- [ ] Preserve traceability and approval evidence before a production payroll handoff.

The checklist is general professional guidance. **No production payroll run was performed for this case study or demonstration.**
