---
title: Roadmap
weight: 10
---

What BranchBooks is growing into: a complete personal finance app for Windows, with your books still plain text in
git, double entry and envelope budgets. Everything below is **planned, not built**. The order is the plan; there are
no dates. Progress is on [GitLab](https://gitlab.com/branchbooks/branchbooks/-/milestones).

## Next: the Windows app

- **Windows interface.** Accounts grouped by type with their own icons and screens, installed in Program Files by
  default, books kept in a `BranchBooks` folder in your user folder, and a plan for every screen to come.
- **Interface polish.** Recording the value of a retirement or property account on a date, a calmer top bar, register
  tabs that scroll and are remembered, undo for the last change, more keyboard shortcuts, and screen reader names and
  a visible focus ring throughout.
- **Reports and planning.** The standard reports with a date range and filters, custom and saved reports, printing
  and export, a tax summary, planners for debt and savings goals, and a calendar of bills.
- **Everyday banking.** Rules that clean up and categorize payees, then import of CSV, OFX and QIF files with a
  preview before anything is kept, and receipts and attachments.
- **Complete.** A guided import from other finance apps, regional dates and numbers, signed releases, and a checklist
  of everyday jobs, each tried in the app, before 1.0.
- **Bank connections.** Connect to banks through SimpleFIN.
- **Prices and currencies.** Prices kept in the book, and accounts in other currencies on a budget.
- **Investments and assets.** Securities, buys, sells and dividends, cost basis and gains, performance and allocation,
  and property with its value over time.

## Last: Android

An Android app comes after the Windows app is complete, so every screen it shows already exists. It keeps each book
in the app's own storage and syncs through a git remote, the same as Windows.

## What stays the same

- Books are readable text in git, and the format only grows by adding to it, so a book you write today opens in later versions.
- No account and no BranchBooks server. The only network traffic is syncing with the git host you chose and the update check.
- Free and open source, GPL-3.0.
