# Release notes

The installed version is shown at the top of this guide. Its last number goes up with every update, so 1.2.12 is the twelfth update after 1.2.0. The first two numbers go up for a bigger step, and each one has a section here.

## 1.2 (2026-12-26): A version for every update

- Every update has its own version number, also as a tag of the published image.
- Updates keep a customized ribbon. It is reset only when the default ribbon has changed, so new buttons appear.

## 1.1.0 (2026-11-17): Personal expenses

- Personal split (P): an expense the payer keeps. It counts in the payer's spending, category totals and charts, and never changes the balance.
- P is offered in the entry row, the Properties panel, Change selected, recurring bills and the split filter, and shows as a grey P in the list.
- Summary: Personal tile, and a personal column for each person in the month-by-month table and the Excel export.
- Balance panel: each person's personal spending for the period.
- Import: P in the Joint Expense column imports as personal.
- Exports: the Joint (Y/N) column is now Split (Y/N/P).

## 1.0.0 (2026-11-17): First release

- Shared expense book for two people, with accounts, sign-in and one editor at a time.
- Expenses with date, vendor, category, who paid, joint (Y) or for the other person (N), amount, cash back, amount saved and notes.
- Entry row for typing expenses one after another, vendor suggestions and category recall.
- Balance today, per month and per year, using the same rules as the old Monthly Expenses sheet, rounded to whole cents per expense.
- Settle-up payments, credits and adjustments.
- Recurring bills, including bills whose amount changes each month.
- Categories that can be renamed, reordered and deleted.
- Summary view with the month-by-month table and category totals.
- Charts of each person's share, spending by category and the balance.
- To-do panel for expenses that need a look.
- Import from the old Excel workbooks, with duplicate checks and review flags.
- Export to CSV and Excel; backup download and restore; 60 daily server backups.
- Ribbon, menus, dockable panels, workspaces, command line, keyboard shortcuts, light and dark themes.
- Demo book and this guide.
- Docker image for amd64 and arm64, ready for a Dockhand Git stack.
