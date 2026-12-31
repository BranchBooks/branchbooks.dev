---
title: Targets
weight: 3
---

A target says what an envelope needs, and BranchBooks works out how much that is each month. It doesn't move any
money: you assign it, by hand or with **Fill targets**.

## Kinds of target

- **Monthly:** refill the envelope to an amount each month, such as rent. By default a month that falls
  short starts fresh next month. With **carry shortfall**, next month also asks for the difference.
- **By a date:** save an amount by a due month, such as a car fund. BranchBooks spreads what's left over
  the months remaining, and the due month takes the remainder.

## Filling targets

The Budget page shows what each category still needs this month. **Assign** gives a category money, and
**Fill targets** assigns what is still needed, earliest due first and then by name, until Unassigned is used up.
It never takes Unassigned below zero. What a category still needs when the month ends is its shortfall.

## Books made before 0.7.0

In a book made with an earlier version, targets move money by themselves until you choose **Switch** on the Budget
page. Switching writes the money the targets added as assignments, so every balance stays the same. Update every
device that uses the book first: 0.6.7 and older can't open a switched book.

## Changing a target

A change takes effect from the month you make it, so earlier months stay as they were. Setting the amount
to zero ends a target.
