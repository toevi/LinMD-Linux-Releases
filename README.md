# LinMD for Linux (beta)

A lightweight Markdown editor and viewer for Linux, packaged as a `.deb`. It opens in a rendered preview, with the
editor one click away. The Linux edition of [WinMD](https://github.com/toevi/WinMD) for Windows. Free, no account,
no ads, works offline.

- Formatting toolbar, undo and redo, find and replace in the editor.
- Preview with a table of contents, light and dark theme, find in the preview.
- Export to PDF (through Chrome or Chromium) and to HTML.
- Opens `.md` files from the file manager; English and Polish user interface.

**Beta:** it works for daily use on the tested system, but it has not been tried on many others yet. Please report
problems in [Issues](https://github.com/toevi/LinMD-Linux-Releases/issues).

This repository holds only the releases; the source code is private.

## Get it

| Platform | Where |
|---|---|
| **Linux** (amd64, `.deb`) | [![Download from GitHub Releases](https://img.shields.io/badge/GitHub_Releases-download_.deb-2E9E5B?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/toevi/LinMD-Linux-Releases/releases/latest) |
| **Windows** (x64, ARM64) | [WinMD](https://github.com/toevi/WinMD): `winget install toevi.WinMD` or the [Microsoft Store](https://apps.microsoft.com/detail/9P8C7S5SD3VP) |

The Linux app is distributed **only through this project's Releases page and its APT repository**. A copy from
anywhere else may have been altered.

Tested on Linux Mint 22.3 (MATE, X11). Other Debian-based systems may work but are not tested yet. 64-bit (amd64) only.

### Install

On Linux Mint, double-click the downloaded file and follow the installer. Or in a terminal, in the folder with the
downloaded file:

```sh
sudo apt install ./linmd_*_amd64.deb
```

Use `apt` rather than `dpkg -i`: apt also installs what the app needs from your system's repositories (WebKitGTK for
the preview).

PDF export uses Google Chrome or Chromium if one of them is installed; everything else works without them.

### Updates

Installing the package also adds this project's APT repository to your system: the source
`/etc/apt/sources.list.d/linmd.list` and the signing key `/usr/share/keyrings/linmd-archive-keyring.gpg`. New
versions then appear in your Update Manager and in `apt upgrade` like any other package, and apt checks their
signature.

- To turn this off and keep the app, delete the source: `sudo rm /etc/apt/sources.list.d/linmd.list`. Later upgrades
  do not bring it back.
- Uninstalling the app removes the source and the key.

### Check the download (recommended)

Every release carries `SHA256SUMS`, its signature `SHA256SUMS.gpg` and the public key `linmd-signing-key.asc`.
Key: `tmfgroup <tomek.maselko@gmail.com>` (the same publisher key as RadioA and CUE Divider for Linux), fingerprint:

```
7B94 EDA6 999D F3F0 E34A  7D3C 8548 DB28 19D9 7E04
```

```sh
gpg --import linmd-signing-key.asc
gpg --show-keys --fingerprint linmd-signing-key.asc   # compare with the fingerprint above
gpg --verify SHA256SUMS.gpg SHA256SUMS                # must say "Good signature"
sha256sum -c SHA256SUMS --ignore-missing              # must say "OK"
```

## License

[MIT](LICENSE.txt). Third-party components and their licenses are listed in `/usr/lib/linmd/Licenses` after
installation.
