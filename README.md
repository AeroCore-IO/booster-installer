# AeroCore Booster Releases

This repository is the official public release repository for
**AeroCore Game Booster**, the installer distribution for AeroCore's game
booster product line. It provides release artifacts for installation and
update delivery.

It contains installers and release metadata only. Product source code is
maintained separately.

## Downloads

Download published builds from the
[Releases](https://github.com/AeroCore-IO/booster-installer/releases) page.

A stable release normally includes these downloadable assets:

- `AeroCore-Booster-Setup_linux-x86_64.AppImage` — small online installer.
  It downloads the release bundle and checksum when installation is requested;
  it does not contain the application runtime.
- `AeroCore-Booster-v<VERSION>_linux-x86_64.tar.gz` — complete application
  and runtime bundle, including `install.sh` and `manifest.yaml`.
- `AeroCore-Booster-v<VERSION>_linux-x86_64.tar.gz.sha256` — SHA-256 checksum
  for that bundle.
- `AeroCore-Booster-Full-Setup_v<VERSION>_linux-x86_64.AppImage` — offline
  installer; a release may include this asset.

Release candidates use tags such as `v0.1.0-rc.1` and are marked as
pre-releases. They are intended for testing and may be incomplete or unstable.

## Verifying a Download

When a SHA-256 file is provided, verify the downloaded artifact before running
it:

```bash
sha256sum --check AeroCore-Booster-v<VERSION>_linux-x86_64.tar.gz.sha256
```

Compare the result with the checksum published in the same release.

To install from the desktop, double-click an AppImage and follow its prompts.
From the command line, extract the `.tar.gz` bundle and run `./install.sh`.

## Licensing

AeroCore Game Booster distributions may contain components under different
licenses:

- Components derived from GPL-licensed projects remain available under their
  applicable GPL terms.
- HHD-derived components and libraries may be covered by LGPL or by
  file-specific licenses.
- Separately executed AeroCore Game Booster runtime services may be proprietary.
- Other third-party libraries retain their respective licenses and copyright
  notices.

The license and notice files accompanying each release identify the terms that
apply to its individual components. No proprietary term restricts rights
granted for GPL- or LGPL-covered components.

See [LICENSE](LICENSE) for the repository-level distribution notice. When a
release contains copyleft-covered binaries, its release notes or accompanying
materials identify how recipients can obtain the corresponding source code.

## Support

Use the support channel identified by AeroCore Game Booster or its release
notes.
Do not report security-sensitive information in a public issue.
