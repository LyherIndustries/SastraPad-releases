# SastraPad Releases

Official Windows downloads for **SastraPad**, a lightweight offline editor for code, notes and tasks by [Lyher Industries](https://github.com/LyherIndustries), an independent technology initiative from Cambodia.

## Download

[View official releases](https://github.com/LyherIndustries/SastraPad-releases/releases)

**Status:** No installer has been published yet. The first public build will be listed here after testing and approval.

This repository distributes compiled application installers and release documentation only. The application source code is maintained separately.

## Installing

1. Open the Releases page and select the latest non-prerelease version.
2. Read its release notes and system requirements.
3. Download the Windows installer matching your architecture.
4. Verify the SHA-256 checksum against the release's published checksum list.
5. Run the verified installer. If Windows reports an unsigned or untrusted publisher, do not bypass the warning blindly; check the release's signing status and download origin first.

## Release format

Each release will include, when applicable:
- Versioned Windows installer (.exe or .msi).
- SHA256SUMS.txt.
- Release notes, supported architecture, known issues and signing status.
- Installation and upgrade instructions.

## Maintainer checklist

Before publishing an installer:
- Build from the intended verified source revision; record version, source commit and build date.
- Verify Windows installation, launch, core features and uninstall/upgrade on supported systems.
- Review bundled licenses and scan the release artifact; confirm no secrets, personal data or development files are included.
- Sign the installer when available, record actual signing status, and generate SHA-256 checksums.
- Create a version tag (for example v0.1.0), attach the tested binaries and checksum file to a GitHub Release, and clearly mark preview builds as prereleases.
- Test the public download link and verify checksums after upload. Do not publish untested files.

## Support

Report reproducible issues using this repository's [Issues](https://github.com/LyherIndustries/SastraPad-releases/issues). Do not include passwords, credentials, private files or vault contents in public reports.

SastraPad is a project of Lyher Industries.
