# Noska Desktop Releases

Public distribution point for the **Noska desktop application**.

This repository contains only release artifacts: installers, update
signatures and the auto-update manifest. The Noska source code lives in a
private repository.

## Download

Grab the latest build for your platform from
[Releases](https://github.com/shrikrishna-lab/noska-desktop-releases/releases/latest)
or directly from the in-app updater / https://noska.me/download

| Platform | Files |
|---|---|
| Windows 10/11 (64-bit) | `Noska_*_x64-setup.exe` · `Noska_*_x64_en-US.msi` |
| macOS 10.15+ (Apple Silicon + Intel) | `Noska_*_universal.dmg` |
| Linux | `Noska_*_amd64.AppImage` · `*_amd64.deb` · `*_x86_64.rpm` |

Every release also ships `.sig` signatures and a `latest.json` manifest used
by the built-in signed auto-updater.
