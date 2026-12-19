---
title: Settings
weight: 8
---

Open **Settings** from the foot of the sidebar.

## This book

The book's name, its remote and access token (see [Sync](sync.md)), and who its changes are recorded as.
Leave the name and email blank to use git's own identity on this computer.

**Convert to the new book format** makes a new book in format 5 from a book in the older format, and leaves the old
one as it is. **Encrypt this book…** and the members of an encrypted book are in [Encrypted books](encryption.md).

**Back up to a file…** writes the whole book and its history to one `.bbookz` file, with no access token in it.
**Export as JSON…** (for a book in the new format) writes the book's blocks, each account's balance and any errors as text for other programs.

**Replace the remote with this book** is for a book whose history has split from the remote's.
**Delete this book** moves it to a `.deleted` folder, so it can be restored by hand.

## Appearance

**Match Windows**, **Light** or **Dark**. The choice is kept on this device and doesn't sync with your
books.

## Currencies

The currencies offered when an account or a new book names its currency, besides the book's own and the
ones its accounts use. Type a code, such as EUR, and choose **Add currency**; **Remove** takes one off the
list. The list is kept on this device. A new book starts in USD unless you choose another.

## Updates and about

The version you're running, and **Check for updates**. When an update has downloaded, the button
becomes **Restart to update**. **Check for updates when BranchBooks starts** is on unless you turn it
off; **Check for updates** works either way. Links go to this website, what's new, reporting a problem, the licence
and the trademark policy.

## Data and backups

Where your books are kept, with a button to open the folder. Each book is a git repository, so back up
the folder, back up to a file from the book's settings, or sync each book to a remote.

**Choose another folder** keeps your books somewhere else, such as another drive. The books move the next time
BranchBooks starts, because a book you have open can't move. **Use the default folder** goes back to
`BranchBooks` in your user folder. BranchBooks refuses Program Files, and warns about a folder that OneDrive,
Dropbox or another sync service manages, or a network share, because they can damage a git repository.

It also shows where BranchBooks writes down a crash, if it ever closes unexpectedly. That file stays on
your device and can include text from your books, so check it before sharing it in a bug report.
