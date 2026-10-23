# Technical Walkthrough — Synthetic Commission Model

> **Data safety:** Every identity, account, transaction, date, rate, and threshold in the accompanying demonstration is fictional. This is a simplified, independent illustration of analytical methods used in the [sales compensation case study](../README.md), **not** the original assessment workbook or compensation plan.

## Model at a glance

The downloadable Excel demonstration contains **11 worksheets**:

| Layer | Worksheet | Role |
| --- | --- | --- |
| Guide | `START_HERE` | Navigation, illustrative KPIs, and formula map |
| Configuration | `Parameters` | Editable, invented plan rates, bands, dates, and FX assumptions |
| Inputs | `Roster`, `Accounts`, `Opportunities`, `Shifts`, `Credits`, `May_Book` | Fictional employee, CRM, activity, adjustment, and comparison records |
| Calculations | `Payouts` | Role-based credit, commission, SPIFF, and local-currency results |
| Scenario | `Scenario` | Marginal accelerator repricing |
| Quality control | `Validation` | Expected anomalies, reconciliation checks, and status flags |

Blue-font cells are source inputs or assumptions; green-font formulas pull from other worksheets. Changing an input recalculates the downstream results.

## 1. Establish the correct account grain

The fictional CRM `Opportunities` tab contains multiple opportunity records for accounts `AC01` and `AC03`. Activity is recorded at the **shift** level, while ownership and new/existing classification are resolved through **one canonical row per account** in `Accounts`.

`Accounts!H6` counts opportunity records for the account:

```excel
=COUNTIF(Opportunities!$B$6:$B$14,A6)
```

`Shifts!O6` illustrates the incorrect result of joining each shift to every opportunity:

```excel
=IF(M6="OK",N6*COUNTIF(Opportunities!$B$6:$B$14,B6),0)
```

`Shifts!P6` calculates the **excess recognized net revenue** in that naive-join sensitivity:

```excel
=O6-N6
```

The synthetic dataset produces **$4,500 of excess net revenue** from this one-to-many join. That figure is **not a commission overpayment**; it is a deliberately constructed data-integration sensitivity.

**Principle:** Normalize identifiers and relationship cardinality *before* aggregating commissionable activity.

## 2. Recognize activity using the correct date

`Shifts!H6` recognizes margin only for shifts actually worked in the demo month:

```excel
=IF(AND(E6=1,D6>=Parameters!$B$6,D6<=Parameters!$B$7),F6-G6,0)
```

- `C`: posted date
- `D`: worked date
- `E`: worked flag (1 or 0)
- `F`: customer charge
- `G`: worker pay
- `H`: recognized June net revenue

The workbook deliberately includes a shift **posted in May but worked in June**, a shift **posted in June but worked in July**, and **unworked postings**. They demonstrate why posting activity and recognized worked margin must not be conflated.

The `June posted GSV` column is retained as an illustration of a distinct date basis, but **GTM payout rules are not implemented in this simplified demonstration**.

## 3. Quarantine invalid source rows

`Shifts!M6` is a row-level exception flag:

```excel
=IF(COUNTIF($A$6:A6,A6)>1,"DUPLICATE_SHIFT",
   IF(J6="MISSING","UNKNOWN_ACCOUNT",
      IF(G6>F6,"NEGATIVE_MARGIN","OK")))
```

Only accepted records flow into commissionable net revenue:

```excel
=IF(M6="OK",H6,0)
```

The synthetic source intentionally contains **one repeated shift ID** and **one unknown account**. These are detected and excluded from the accepted calculation rather than silently assigned or paid.

## 4. Apply recognition-date employee eligibility

`Shifts!Q:R` separately calculates eligible AE and AM credited revenue. The formulas check the source row, new/existing classification, owner ID, worked date, and the employee's inclusive employment dates in `Roster`.

For example, the AM eligibility formula in `Shifts!R6` follows this structure:

```excel
=IF(AND(
  M6="OK",
  J6="EXISTING",
  L6<>"",
  D6>=IFERROR(VLOOKUP(L6,Roster!$A$6:$H$10,4,FALSE),DATE(2099,1,1)),
  D6<=IFERROR(VLOOKUP(L6,Roster!$A$6:$H$10,5,FALSE),DATE(1900,1,1))
),N6,0)
```

A fictional AM leaves partway through June. Their personal credit excludes later-recognized activity; the simplified manager carry (`Shifts!S`) still retains accepted team revenue. `2099-12-31` is a documented placeholder for an active employee.

## 5. Apply approved credits only to eligible existing revenue

`Credits!H6` uses approval status, billing month, and account category:

```excel
=IF(AND(E6="Approved",C6=Parameters!$B$6,G6="EXISTING"),D6,0)
```

`Payouts!G` aggregates eligible credits by owning AM; `Payouts!H` subtracts them from AM eligible worked margin.

The synthetic input includes a **denied** credit, an **out-of-month** credit, and an **approved credit on a new account**. None reduces June existing-customer credit.

## 6. Calculate marginal AE accelerators

For non-ramping AEs, the illustrative commission calculation is:

```excel
=MIN(credited_NR,threshold_1)*base_rate
 +MAX(0,MIN(credited_NR,threshold_2)-threshold_1)*base_rate*multiplier_1
 +MAX(0,credited_NR-threshold_2)*base_rate*multiplier_2
```

The workbook implements this with cell references in `Payouts!K`, not hardcoded plan values. The sample `AE101` has **$5,850** in credited revenue and **$357.38** in final baseline commission after a synthetic two-decimal payout rounding rule. The hypothetical revised accelerators produce **$386.25**, a **$28.87** increase after final-payout rounding.

The fictional `AE102` is ramping. The demonstration uses a simplified month-end ramp test and a credited-revenue floor; the rep does not receive accelerators while ramping.

## 7. Retention SPIFF, manager carry, and currency

- `May_Book` supplies **invented same-book prior-month comparison figures**. `Payouts!M` awards the fictional AM SPIFF when the current eligible book meets the assumed retention threshold and the rep is not ramping.
- `Payouts!H` uses a **simplified** manager override on accepted team margin. It does not reproduce the original assessment's full reporting-chain and quota rules.
- `Payouts!O:P` converts calculated USD commission to local currency using fictional `Parameters` FX rates. Intermediate tier calculations retain precision; the demonstration rounds each rep's final commission to cents before payout aggregation.

## 8. Reconcile before presenting payouts

`Validation` checks that:

1. Known duplicate and unmapped records are identified.
2. Opportunity fanout is visible and controlled.
3. Denied and ineligible new-logo credits do not reduce AM revenue.
4. Raw worked margin equals accepted margin plus explicitly excluded margin.
5. Total payout equals commission plus SPIFF.
6. Scenario deltas equal repriced totals minus baseline totals.

See [Validation Playbook](VALIDATION_PLAYBOOK.md) for expected results and manual tests.

## Boundaries

This demonstration intentionally **does not replicate** the assessment's complete multi-window new-customer recognition, GTM treatment, full role-specific compensation tables, multi-level leadership rollups, or payroll approval workflow. The rates and results here are fictional. The [main README](../README.md) describes the separately completed hiring case study and its reported findings.
