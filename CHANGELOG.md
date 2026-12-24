# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Support additional Linux distribution packaging formats (`.rpm` for Fedora/RHEL/openSUSE and a portable x86-64 `AppImage`) alongside `.deb`.

### Fixed

- Added credential remark to text on start and upload summary screen.

### Changed

- ...

### Removed

- ...

### Deprecated

- ...

### Security

- ...

## [1.0.2] - 2026-11-18

### Fixed
- Add missing repository checkout to the release publish job.

## [1.0.1] - 2026-11-18

### Fixed
- Fix directory creation in release workflow

## [1.0.0] - 2026-11-18

### Added
- Upload photos from local folders to Google Photos albums on Windows, macOS, and Linux.
- Folder structure is automatically mapped to Google Photos albums using the folder name as the album name.
- Select which folders and photos to include before uploading.
- Rename albums and photos before uploading.
- Pre-upload summary showing the number of albums to create and photos to upload.
- Post-upload report showing upload results per album, including skipped and failed photos.
- Cancel an ongoing upload at any time.
- Google account sign-in and sign-out.
- Language preference: English, Dutch, or system default.
- Terms of Service, Privacy Policy, Licenses and Third-party software attributions (NOTICES) are accessible in the app.
