# Synthetic Workbook — Data Dictionary

All records, names, rates, IDs, and amounts in this demonstration are **invented**. This dictionary describes the synthetic Excel model, not the original hiring assessment's schema.

| Worksheet | Primary columns / fields | Purpose |
| --- | --- | --- |
| `START_HERE` | KPI values, navigation, formula map | Read-first guide and cross-sheet links |
| `Parameters` | B6:B23 | Invented compensation period, rates, thresholds, ramp assumptions, SPIFF, and FX |
| `Roster` | A:H | Fictional rep IDs, role, inclusive employment dates, role start, manager, currency |
| `Accounts` | A:I | One row per fictional account; go-live, owners, new/existing category, opportunity count, join flag |
| `Opportunities` | A:D | Fictional CRM opportunity records, intentionally including multiple opportunities per account |
| `Shifts` | A:G | Fictional source shift ID, account, posting/work dates, worked flag, charge, pay |
| `Shifts` | H:I | June worked net revenue and June posted gross services value |
| `Shifts` | J:L | Canonical account category and resolved AE/AM owners |
| `Shifts` | M:N | Row-level data-quality flag and accepted June net revenue |
| `Shifts` | O:P | Incorrect naive-join NR and excess NR sensitivity |
| `Shifts` | Q:S | Employment-eligible AE credit, AM credit, and simplified manager carry |
| `Credits` | A:H | Fictional billing tickets, approval, owning AM, account type, eligible June credit |
| `May_Book` | A:C | Fictional prior-month same-book comparators |
| `Payouts` | A:D | Rep identity, role, and currency |
| `Payouts` | E:H | AE credit, AM credit, approved credit reductions, net credited revenue |
| `Payouts` | I:M | Ramp status, payout basis, base commission, May comparator, retention SPIFF |
| `Payouts` | N:Q | Total USD commission, FX, local-currency payout, simple output control |
| `Scenario` | A:H | Baseline versus repriced commission, delta, affected-rep flag |
| `Validation` | A:E | Control description, calculated amount/count, expected value, status, interpretation |

## Data lineage

```text
Roster ────────────────┐
                       ├──> Shifts eligibility ──────┐
Accounts <─ Opportunities                            │
   │                   └──> Shifts recognition ───────┤
   └──> Credits eligibility ──────────────────────────┤
May_Book ─────────────────────────────────────────────┤
Parameters ───────────────────────────────────────────┤
                                                     v
                                                  Payouts
                                                     │
                                       ┌─────────────┴─────────────┐
                                       v                           v
                                    Scenario                   Validation
```

## Calculation and formatting conventions

- Currency is computed in **USD** and converted at the end for display in the rep's local currency.
- `2099-12-31` in the synthetic roster is an explicit placeholder for no known end date.
- Intermediate tier calculations retain precision; this fictional demo rounds each representative's final commission to two decimals before payout aggregation, then rounds local-currency conversions to two decimals.
- The manager rollup is **not additive** to unique business revenue.
- Blue inputs are intended for scenario changes; formula outputs are styled separately.
- A `CONTROLLED` validation result means an intentionally planted anomaly is being detected and excluded.
- The sample month-end ramp test, retention comparator, manager override, and plan rates are deliberately simplified and fictional.

For formulas, see [Technical Walkthrough](TECHNICAL_WALKTHROUGH.md). For verification steps, see [Validation Playbook](VALIDATION_PLAYBOOK.md).
