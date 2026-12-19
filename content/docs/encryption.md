---
title: Encrypted books
weight: 6
---

A book can be encrypted, so that the git host that syncs it, the host's backups, and anyone who copies the book's folder
or a backup file see no dates, names, amounts, payees or notes. Encryption is optional for each book.

## Turning it on

In **Settings → This book**, choose **Encrypt this book…**. BranchBooks shows a **recovery code**: write it down and keep it
somewhere safe, because it opens the book when no device of yours can. Type it back, name the new book and choose
**Encrypt**. Encrypting makes a new book with a new history and leaves the old one as it is, because the old history can't be
made unreadable.

## Sharing an encrypted book

Each device that can read the book is a **member**. A device that doesn't have access yet shows the book as locked, with a
code. A member opens **Settings → This book**, checks that the code under **Asking to join** matches the one on the new
device, and chooses **Approve**. **Remove** takes a device out; the book's key changes for what is written after.

## What it protects

It protects the book against the git host, the host's backups and a copied or stolen book folder or backup. It doesn't
protect against malware, or someone using your signed-in Windows session, or a member who keeps a copy of what they could read.

The host can still see how many blocks the book has, when versions were saved and by whom (the name on the change), and how
many scenarios and closed months there are. It can't see dates, names, amounts, notes, commit messages, scenario names or
which months are closed.

## How it works

The design is written down in [ENCRYPTION.md](https://gitlab.com/branchbooks/branchbooks/-/blob/main/docs/format-5/ENCRYPTION.md),
and uses only .NET's own cryptography: AES-256-GCM for the blocks, ECDH on P-256 for each device's key. The book's text is
checked against an independent model written from that document alone.
