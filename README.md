# Page for Mac downloads

This page holds the official installers for **Page for Mac**, the private PDF reader and editor by [locel](https://locel.in).

**Get Page from [locel.in/downloads](https://locel.in/downloads/#page).** Read more about it on [locel.in/page](https://locel.in/page/).

| File | For |
|---|---|
| `locel-page_apple-silicon.dmg` | Macs with an M chip. **In beta testing** |
| `locel-page_intel.dmg` | Macs with an Intel processor |

Both need macOS 14 or newer. Not sure which Mac you have? Open the Apple menu and choose About This Mac.

The Apple silicon version is a beta: it has had less testing. Please tell us what you find at support@locel.in.

**On Windows?** The Windows installer is in [page-releases](https://github.com/locelapps/page-releases).

## Opening Page the first time
Page isn't registered with Apple yet, so macOS asks you to confirm once. Check the file first (below).

1. Open the file and drag **Page** onto **Applications**.
2. Open Page from Applications. When macOS says it was not opened, choose **Done**.
3. Open **System Settings > Privacy & Security**, scroll down to Security, and choose **Open Anyway** next to Page.

## Check a download
In Terminal, in the folder you saved it to, run the line for your file and compare the result with the checksum in the release.

```sh
shasum -a 256 locel-page_apple-silicon.dmg
shasum -a 256 locel-page_intel.dmg
```

What changed in each version is in the [changelog](CHANGELOG.md). Page's source code isn't published here. This repository only holds release files.

Help and bug reports: [locel.in/support](https://locel.in/support/) or support@locel.in.

© 2026 locel
