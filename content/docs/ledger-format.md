---
title: The ledger format
weight: 7
---

Books are plain text in BranchBooks' own format, `.bbook` (format 5): blocks of named fields that explain themselves,
in any text editor. The full description is
[FORMAT.md](https://gitlab.com/branchbooks/branchbooks/-/blob/main/docs/format-5/FORMAT.md) in the repository.

## Files

A book is a folder, and a git repository:

- `book.bbook` holds the `book` block (the format and the book's currency), one `account` block per account and the schedules.
- One file per year, such as `2026.bbook`, holds that year's transactions, budget entries and loan terms.

## Accounts and budget settings

```
account 4KQ9M2X7HD
  name: Checking
  type: bank
  was: Everyday Checking
  opened: 2025-12-01
  currencies: USD
  budget: on
```

Each account has an id, a name in plain words (`Food:Groceries`, `Chase Visa`) and a **type**: `bank`, `cash`, `investment`,
`property`, `credit-card`, `loan`, `income`, `expense` and a few more. The type says whether it is an asset, a liability,
income or an expense; the name never has to. Renaming an account keeps its old names in `was`, so entries written
before the rename still mean the same account.

`budget` is `on` or `off` for accounts, `excluded` for categories that never use an envelope, and `placeholder` for
a parent that only groups its sub-accounts. A category with no setting is budgeted.

## Transactions

```
txn 7Q2M4K9XHD
  date: 2026-01-15
  payee: Employer
  note: Paycheck
  post -2000.00 USD Salary
  post  2000.00 USD Checking
```

Every posting has its amount, and the amounts in each currency add up to zero. Every block has a random id after its
keyword, so two devices adding entries on the same day rarely touch the same lines, and a sync can merge them block by block.

## Budget entries

Assignments, moves, targets and loan terms are blocks of their own:

```
assign 5D1R7TXK2M
  date: 2026-10-01
  envelope: Food:Groceries
  amount: 600.00 USD
```

See [Loans](loans.md) for the `loan` block.

## Every change is a commit

Each change you make is one small edit to the text and one git commit, so a book's history shows what changed and
when. Nothing outside the edited blocks changes.

## Growing without breaking

The `book` block lists the **features** a book uses, such as prices or bank import, once BranchBooks has them. An app
that doesn't know an optional one still opens the book and keeps its text exactly; one that doesn't know a required
one says so and doesn't write. A field or block keeps its meaning for good, so a book you write today opens in later
versions.

## Older books and Beancount

Books in the older format (`.branchbooks`, formats 1 to 4) still open and save. **Settings → This book → Convert to the
new book format** makes a new book in format 5 and leaves the old one as it is.

Beancount files come in through an import (**Files**, or a [GnuCash](gnucash.md) file), which writes them in this
format. Some Beancount syntax isn't read yet, such as `pad`, costs and prices on postings, and `pushtag`; the
import reports it as an error and never miscounts.
