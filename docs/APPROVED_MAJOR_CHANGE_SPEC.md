# Rudraksha ERP — Approved Major Change Specification

Date: 2026-12-20
Status: Requirements captured; implementation not yet applied.

## A. Staff attendance and monthly salary
- Reuse the existing staff attendance calendar pattern.
- Unmarked working dates remain PENDING.
- Do not finalize a salary while any eligible working date is pending; show the pending dates/count and require completion.
- Salary period is calendar month. For mid-month joiners, calculate from join date through month end.
- Weekly holiday is configurable per staff member (existing field: weekly_holiday).
- Base daily rate = monthly salary / scheduled working days in the salary period, excluding the configured weekly holiday.
- Absent days deduct one daily rate; half-days deduct half a daily rate.
- Sunday/weekly-holiday work is recorded explicitly. First use it to offset one absence/weekly leave in the same week. Any un-offset weekly-holiday work is paid as extra, separately itemized on the salary slip.
- Record advance entries with selectable transaction dates.
- Salary slip must itemize basic salary, working-day divisor, present/absent/half-day counts, weekly-holiday work, adjusted weekly-holiday days, extra weekly-holiday payment, advance adjustment, and net payable.
- Incentives: support per-shutter, fixed bonus, and other incentive entries, with date, quantity, rate, amount, and optional order/customer reference. Show separately on salary slip.
- Payment/settlement record must be created even when net payable is zero or negative. Do not silently clamp or discard negative balances; preserve amount due/advance balance distinctly.

## B. Labour advance monthly settlement
- Every labour payroll period can be settled even if net payable is zero or negative.
- Include opening advance balance, advances issued in the period, gross earned amount, amount adjusted, cash paid (if any), and closing advance balance.
- Once finalized, period transactions are locked against accidental re-adjustment in later months.
- Carry only the closing outstanding advance into the next period as opening balance.
- Prevent duplicate adjustment of the same advance and preserve an auditable correction path.

## C. Vendor transaction management and attachments
- Existing vendor transaction entry remains amount/date/type/notes based; no mandatory invoice number.
- Permit optional attachment of one or more images/PDFs to a transaction.
- Opening a transaction shows its attachments inline; allow preview, replace, and remove.
- Add edit and delete actions for vendor transactions, with confirmation and ledger recalculation.
- Deletion must be safe for linked/reconciled transactions; preserve audit history rather than silently erasing financial history.

## D. Automatic accounting links
- Customer receipt/payment: automatically create linked Income on the same transaction date and link to customer/bill/payment reference.
- Vendor purchase on credit: increases vendor payable only; does not create cash expense at purchase entry.
- Vendor payment: reduces vendor payable and automatically creates linked Expense on payment date.
- Cash book entry is linked to the same underlying transaction.
- Idempotency/unique source reference is required to prevent duplicate income/expense.
- Editing/deleting/reversing source transactions must update linked accounting records safely.
- This is the user's operational cash-based management view; statutory/GST accounting may require separate treatment.

## E. Quotation search
- Search quotation list by partial customer name.
- Show all matching quotations, newest first.
- Also support quotation number/date search if practical.
- Selecting a result opens the existing quotation editor/details.

## Safety and implementation notes
- Preserve existing local SQLite data and existing app.
- Do not migrate production data during feature implementation.
- Before schema changes, inspect current database version, create-table definitions, upgrade paths, indexes, and existing payroll/ledger methods.
- Add backward-compatible SQLite migrations; test against a copy of the user's database.
- Keep cloud schema work separate until local app changes are validated.
- Bill display/calculation refinements are intentionally deferred and will be raised during usage.
