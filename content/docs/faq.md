---
title: FAQ
weight: 9
---

## Does BranchBooks see my data?

No. There is no BranchBooks server. Your books stay on your device, and on the git host you choose if you
sync. The Windows app's only other network request is the update check, on `branchbooks.dev` and GitLab.

## Can I keep my books private from the git host?

Yes: [encrypt the book](encryption.md). The host then stores only encrypted blocks, and each of your devices holds a key.

## Can I edit my books by hand?

Yes. They are plain text. BranchBooks refuses to save over a file you've edited but not committed, so
commit your edits with git first.

## Which git hosts work?

Any host that serves git over HTTPS with a token, such as GitHub, GitLab or your own server. SSH isn't
supported.

## Does it connect to my bank?

Not yet. Importing CSV, OFX and QIF files and connecting to banks through SimpleFIN are planned. See the [roadmap](roadmap.md).

## Does it handle more than one currency?

A book budgets in one currency. Accounts in other currencies are kept off budget. Prices and other currencies on budget are planned.

## Is there a phone app?

Yes, for Android 8.0 and later, with the same features and version as the Windows app. See [Install](install.md#android).
There is no iPhone app.

## How do I contact the project?

Write to [hello@branchbooks.dev](mailto:hello@branchbooks.dev).

## How do I report a problem?

Open an issue on [GitLab](https://gitlab.com/branchbooks/branchbooks/-/issues). Report security problems
privately, as [SECURITY.md](https://gitlab.com/branchbooks/branchbooks/-/blob/main/SECURITY.md) describes.
