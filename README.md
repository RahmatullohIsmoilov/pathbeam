# Pathbeam

A fast, modern file manager for Windows 10 and 11 (64-bit), with instant file-name search.

> **Beta.** Version 1.0 has been tested on two PCs (a current one and an old Core i3 machine). Please report anything odd in
> [Issues](../../issues).

## What it does

* Tabs, a folder tree with Quick Access and This PC, a dual-pane mode, a preview and details pane.
* Opens ZIP, 7z, TAR and RAR archives like folders (read-only), including password-protected ZIP and 7z.
* Light and dark themes in the style of Windows 11.
* Search that replaces the file list in place and comes back to your folder when you clear it.
* **Instant search** (optional): a small background service keeps an index of the file names on your fixed NTFS drives, so results
  appear at once. Each user sees only the folders that user may open.

## Download

Go to **[Releases](../../releases)** and take one of:

| File | Use it for |
|---|---|
| `Pathbeam-1.0.0-setup.exe` | Normal install (per machine, in Program Files; asks for administrator rights). Needed for instant search. |
| `Pathbeam-1.0.0-win-x64.zip` | Portable copy: unzip and run `pathbeam.exe`. Instant search cannot be turned on from here. |
| `SHA256SUMS.txt` | Checksums to verify your download. |

Nothing else needs to be installed (no Visual C++ Redistributable, no .NET).

### Windows says "Windows protected your PC"

The installer is **not code-signed yet**, so Windows SmartScreen shows a warning the first time. Check your download against
`SHA256SUMS.txt`, then click **More info** and **Run anyway**. To check:

```
certutil -hashfile Pathbeam-1.0.0-setup.exe SHA256
```

The result must match the line for that file in `SHA256SUMS.txt`.

## Instant search

* It is off until you tick the option in the installer, or click **Enable instant search** in the app (one administrator prompt).
* It runs a service, `pathbeam-search.exe`, which indexes every file name on fixed NTFS and ReFS drives and returns only names,
  paths, sizes, dates and attributes. It never returns file contents.
* It works only from the **installed** copy, because a service that runs with system rights must not start from a folder that
  ordinary users can change.
* Remove it by uninstalling Pathbeam, or run `pathbeam-search.exe --uninstall --delete-index` as administrator.

The privacy rules of the service are described in the open-source core: see
[`docs/privacy.md`](https://github.com/RahmatullohIsmoilov/pathbeam-core/blob/main/docs/privacy.md).

## Requirements

Windows 10 (version 1809 or later) or Windows 11, 64-bit. The interface is English only in version 1.0.

## Source and licence

The engine (folder scanning, file operations, archives, the index and the search service) is open source:
**[pathbeam-core](https://github.com/RahmatullohIsmoilov/pathbeam-core)** (Apache License 2.0). Pathbeam is released under the
Apache License 2.0 too; the licence text is shown by the installer and included in the download, together with the licences of
the third-party components (`THIRD_PARTY_NOTICES.txt`).

## Reporting problems

Open an [issue](../../issues) and tell us your Windows version, what you did and what you expected. For search or index problems,
say whether instant search was turned on.
