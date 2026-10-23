# Original Excel Model

This folder is intended for the **actual 27-sheet June 2026 compensation case-study workbook**, not the simplified synthetic example.

A local **portfolio-reviewed** copy has been prepared that:
- Removes unused formatting from three sheets, reducing the Excel file from about 298 MB to **29.6 MB** without removing populated records or calculation formulas.
- Corrects two post-submission diagnostic issues after an independent check: a stale `FAIL` in the supplied-first-worked-date control and a `#VALUE!` in the GTM conversion-factor mismatch diagnostic.
- Updates two stale `July Rerun` section labels to `Monthly Refresh`.

**The workbook is uploaded:** [Download the portfolio-reviewed Excel model](Sales_Compensation_Portfolio_Reviewed_NOT_SANITIZED.xlsx). GitHub may display only a raw-file download because of the workbook's size. The reviewed copy contains the original company-provided assessment data, so it is **not a sanitized dataset** and should be kept private until the owner confirms the right to redistribute it.

Before publishing, open the file in desktop Microsoft Excel 365, force a full recalculation, and verify:
- `README!B4`: **$412,299.34** total commission.
- `README!E4`: **$1,632.45** accelerator scenario delta.
- `Validation_Summary!F46`: **PASS**.
- `CALC_Account_Month!BM61`: **0**.
- `Final_Payouts`: **80 representatives** (79 READY, 1 ZERO PAYOUT).

See [Original Model Architecture](../docs/ORIGINAL_MODEL_ARCHITECTURE.md) for a detailed technical explanation. The original submitted ZIP is retained separately and is not changed.
