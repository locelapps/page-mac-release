<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/page-dark.svg">
  <img src="pictures/page.svg" width="96" alt="">
</picture>

# Page for Mac

**Every page. Yours.**<br>
A private app to read, comment, sign, edit and redact PDFs. It opens books too.

<a href="https://github.com/locelapps/page-mac-release/releases/latest/download/locel-page_apple-silicon.dmg"><img src="pictures/download-apple-silicon.svg" width="300" alt="Download Page for Macs with an M chip (beta)"></a>
<a href="https://github.com/locelapps/page-mac-release/releases/latest/download/locel-page_intel.dmg"><img src="pictures/download-intel.svg" width="300" alt="Download Page for Macs with an Intel processor"></a>

These buttons always give you the newest version. They need macOS 14 or newer.<br>
Free for 30 days, with no account. [See what's new](CHANGELOG.md) · [About Page](https://locel.in/page/) · [Get help](https://locel.in/support/)

<img src="pictures/page-reading.png" width="820" alt="Page with a report open, page pictures on the left and the tools below">

</div>

## Which one is mine?
Open the Apple menu and choose **About This Mac**.

| It says | Download |
|---|---|
| **Chip:** Apple M1 or newer | Apple silicon. **In beta testing**, so please tell us what you find at support@locel.in |
| **Processor:** Intel | Intel |

## Install
1. Open the file you downloaded and drag **Page** onto **Applications**.
2. Open Page from Applications. The first time, macOS says it was not opened. Choose **Done**.
3. Open **System Settings > Privacy & Security**, scroll down to Security, and choose **Open Anyway** next to Page.

You do this once, because Page isn't registered with Apple yet.

<details>
<summary><b>Check your download first</b> (recommended)</summary>

In Terminal, in the folder you saved it to, run the line for your file. The result must be the same as the checksum in [the newest release](https://github.com/locelapps/page-mac-release/releases/latest).

```sh
shasum -a 256 locel-page_apple-silicon.dmg
shasum -a 256 locel-page_intel.dmg
```
</details>

## About this place
This page is only for official installers. Page's source code is not public. GitHub adds two "Source code" files to every release by itself. They hold only this front page, not the app, so you don't need them.

**On Windows?** [Get Page for Windows](https://github.com/locelapps/page-win-releases).

Help and bug reports: [locel.in/support](https://locel.in/support/) or support@locel.in.

© 2026 locel
