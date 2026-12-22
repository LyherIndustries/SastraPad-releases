# SastraPad Releases

Official Windows downloads for **SastraPad**, a lightweight offline editor for code, notes and tasks by [Lyher Industries](https://github.com/LyherIndustries), an independent technology initiative from Cambodia.

## Download

**Status:** v0.1.1 is the latest release (22 Dec 2026).

- [View v0.1.1 release and changelog](https://github.com/LyherIndustries/SastraPad-releases/releases/tag/v0.1.1)
- [Download Windows x64 setup (.exe, 2.60 MB)](https://github.com/LyherIndustries/SastraPad-releases/releases/download/v0.1.1/SastraPad_0.1.1_x64-setup.exe)
- [Download Windows x64 MSI (3.43 MB)](https://github.com/LyherIndustries/SastraPad-releases/releases/download/v0.1.1/SastraPad_0.1.1_x64_en-US.msi)
- [Download portable Windows EXE (6.44 MB)](https://github.com/LyherIndustries/SastraPad-releases/releases/download/v0.1.1/SastraPad.exe)
- [View all releases](https://github.com/LyherIndustries/SastraPad-releases/releases)

GitHub-reported SHA-256:

- Setup EXE: `a0eba8c4e8bc9075e02a5161273f8d9d0e1bdb319348885557f45c0f31a91c2e`
- MSI: `44cf05705513f5b5d2a73c9af549c7108e27f914b0f696fa33de96da6f088279`
- Portable EXE: `9f723c70071b8163f88beb7a90b83d0c2b73fd791f0907b184cb3813fe225d4b`

Windows installation testing, signature verification and independent checksum verification are pending.

This repository distributes compiled application installers and release documentation only. The application source code is maintained separately.

## Installing

1. Open the Releases page and select the latest release.
2. Read its release notes and system requirements.
3. Download the Windows installer matching your architecture, or the portable EXE.
4. Verify the SHA-256 checksum against the release asset digest or published checksum list.
5. Run the verified installer or portable executable. If Windows reports an unsigned or untrusted publisher, do not bypass the warning blindly; check the release signing status and download origin first.

## Release format

Each release will include, when applicable:

- Versioned Windows installer (.exe or .msi).
- Portable Windows executable.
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
