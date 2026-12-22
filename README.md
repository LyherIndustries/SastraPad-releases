# SastraPad Releases

Official Windows downloads for **SastraPad**, a lightweight offline editor for code, notes and tasks by [Lyher Industries](https://github.com/LyherIndustries), an independent technology initiative from Cambodia.

## Download

**Status:** v0.1.1 is the latest preview (22 Dec 2026). No stable release yet.

- [View v0.1.1 preview release and changelog](https://github.com/LyherIndustries/SastraPad-releases/releases/tag/v0.1.1)
- [Download Windows x64 setup (.exe, 2.60 MB)](https://github.com/LyherIndustries/SastraPad-releases/releases/download/v0.1.1/SastraPad_0.1.1_x64-setup.exe)
- [Download Windows x64 MSI (3.43 MB)](https://github.com/LyherIndustries/SastraPad-releases/releases/download/v0.1.1/SastraPad_0.1.1_x64_en-US.msi)
- [View all releases](https://github.com/LyherIndustries/SastraPad-releases/releases)

GitHub-reported SHA-256:

- Setup EXE: `01f36fc0d962b350e6870212691c58d19bbaa7133b6d0e488c026358be6acb75`
- MSI: `8bdb9d74c0daaafa94e373e3f5f86748ea9fafea4fdc0d8e44c50700db43829a`

Windows installation testing, signature verification and independent checksum verification are pending.

This repository distributes compiled application installers and release documentation only. The application source code is maintained separately.

## Installing

1. Open the Releases page and select the latest stable version when available, or the preview if you wish to evaluate it.
2. Read its release notes and system requirements.
3. Download the Windows installer matching your architecture.
4. Verify the SHA-256 checksum against the release asset digest or published checksum list.
5. Run the verified installer. If Windows reports an unsigned or untrusted publisher, do not bypass the warning blindly; check the release signing status and download origin first.

## Release format

Each release will include, when applicable:

- Versioned Windows installer (.exe or .msi).
- SHA256SUMS.txt or a published SHA-256 digest.
- Release notes, supported architecture, known issues and signing status.
- Installation and upgrade instructions.

## Maintainer checklist

Before publishing a stable installer:

- Build from the intended verified source revision; record version, source commit and build date.
- Verify Windows installation, launch, core features and uninstall/upgrade on supported systems.
- Review bundled licenses and scan the release artifact; confirm no secrets, personal data or development files are included.
- Sign the installer when available, record actual signing status, and generate SHA-256 checksums.
- Create a version tag, attach tested binaries and checksums to a GitHub Release, and clearly mark preview builds as prereleases.
- Test the public download link and verify checksums after upload. Do not publish untested files as stable.

## Support

Report reproducible issues using this repository’s [Issues](https://github.com/LyherIndustries/SastraPad-releases/issues). Do not include passwords, credentials, private files or vault contents in public reports.

SastraPad is a project of Lyher Industries.
