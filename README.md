# SastraPad Releases

Official Windows downloads for **SastraPad**, a lightweight offline editor for code, notes and tasks by [Lyher Industries](https://github.com/LyherIndustries), an independent technology initiative from Cambodia.

## Download

**Status:** v0.1.0 is available as an early preview. No stable release yet.

- [View v0.1.0 preview release](https://github.com/LyherIndustries/SastraPad-releases/releases/tag/v0.1.0)
- [Download Windows x64 setup (.exe, 2.59 MB)](https://github.com/LyherIndustries/SastraPad-releases/releases/download/v0.1.0/SastraPad_0.1.0_x64-setup.exe)
- [View official releases](https://github.com/LyherIndustries/SastraPad-releases/releases)

GitHub-reported SHA-256: `9a2770b98b04a8582e326d58cbe5184e4e6cded601b08c09d7fb65d92df1a88a`

The preview predates the latest logo update. Windows installation testing, signature verification and independent checksum verification are pending.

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
