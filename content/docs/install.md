---
title: Install
weight: 1
---

## Windows

Download `BranchBooks-setup.exe` from the
[latest release](https://gitlab.com/branchbooks/branchbooks/-/releases/permalink/latest) and run it. Setup first asks
who BranchBooks is for:

- **For all users** (the default): Windows asks for an administrator. It installs into Program Files, and everyone on
  the computer gets it in their Start menu. Each person still has their own books.
- **Only for me**: for a computer where you have no administrator rights. There is no admin prompt. It installs into
  `%LOCALAPPDATA%\Programs\BranchBooks`, and only your Windows user sees it.

BranchBooks needs Windows 10 (version 1809) or later, 64-bit. It brings its own .NET, so there is nothing else to
install.

> [!NOTE]
> The app isn't code-signed yet, so Microsoft Defender SmartScreen may say it is unrecognized the first
> time you open it. If you downloaded it from the BranchBooks repository, choose **More info**, then
> **Run anyway**.

### Updates

Each time it starts, BranchBooks asks `branchbooks.dev` for a newer release, which forwards to the latest
release on GitLab, and downloads it in the background. Before offering it, the app checks the download against
the release's checksum.
**Restart to update** then appears beside the book switcher: it closes the app, installs the update, and opens
the app again. If BranchBooks is installed for all users, Windows asks for an administrator first; say no and
nothing changes. If you ignore the button, it's back the next time you open the app. Offline, the app just runs
as it is. To check again without restarting, use **Check for updates** in [Settings](settings.md), where you can
also turn off the check at start.

That check is the only network traffic BranchBooks makes apart from syncing your books with the remote you
chose, and it carries nothing about you or your books.

### Where your books are

Books are kept in `BranchBooks` in your user folder (`C:\Users\you\BranchBooks`), one git repository each;
**Settings → Data and backups** opens the folder. Back it up like any folder. It isn't under Documents on purpose:
OneDrive and other sync services can damage a git repository when two copies write it. To use a book on more than
one computer, give it a remote and sync. BranchBooks warns you if you choose a folder that a sync service or a
network share manages.

Books that an earlier version kept in `%LOCALAPPDATA%\BranchBooks Data\books` or `%APPDATA%\BranchBooks` move to
the books folder the first time the app starts.

### Uninstalling

Uninstall from Windows' **Installed apps**. If BranchBooks was installed only for you, Setup then asks whether to
delete your books and settings too. **No** keeps them, and is the default. A books folder you chose yourself is
never deleted. Books you sync to a remote are still on the remote either way; books only on this computer are gone
for good if you choose **Yes**. Uninstalling a
copy installed for all users never deletes anyone's books.

## Android

BranchBooks runs on Android 8.0 and later. Download `BranchBooks.apk` from the
[latest release](https://gitlab.com/branchbooks/branchbooks/-/releases/permalink/latest) on the phone and open it;
Android asks you to allow installing apps from your browser.

The app doesn't update itself. To be offered each new release, add
`https://gitlab.com/branchbooks/branchbooks` to [Obtainium](https://github.com/ImranR98/Obtainium).

Books are in the app's private storage, and Android's backup leaves them out. **Uninstalling the app deletes them**,
so [sync](sync.md) each book to a git host; the app warns you about a book that is only on the phone.
