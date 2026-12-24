<!--
  SignPath Foundation requires a section called "Code signing policy" on the project home page
  AND on the download/release pages. 
  This file is the basis for the "Code signing policy" web page in the landing page project 
  PhotoUploaderWeb. 
  Keep the quoted sentences as they are.
-->

## Code signing policy

### Windows

**Current status:** Windows downloads are not signed yet. Signing starts with the first
release after SignPath Foundation issues our certificate.

Free code signing is provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org).

From then on, the installer, PhotoUploader.exe and the uninstaller will be signed with the
publisher name SignPath Foundation. They are built by GitHub Actions from the source code in
[TruePineApps/PhotoUploader](https://github.com/TruePineApps/PhotoUploader), and each
signing request is approved manually.

### macOS

The macOS app bundles and disk images are signed with our Developer ID and notarized by Apple.

### Linux

The `.deb`, `.rpm` and `.AppImage` packages and the `SHA256SUMS.txt` checksum list have
GPG signatures. The public key is published with each release and on our website.

### Team roles

- Committers and reviewers: [True Pine Apps Team](https://github.com/orgs/TruePineApps/people)
- Approvers: [Marcel van Heerwaarden](https://github.com/mvanheerwaarden)

### Privacy policy

With your authorization, Photo Uploader sends your photos and authentication data to Google Photos and other Google services. To use the app, you currently need to give us your Google account email address, which we add to the list of approved test users in Google Cloud so the app can access Google Photos. 

The App contacts `photouploader.truepineapps.com` on launch to check whether the Privacy Policy or the Terms of Service have been updated, and downloads the new versions when available. The app does not send your photos or Google sign-in data to servers controlled by True Pine Apps.

For full details, see our [Privacy Policy](PRIVACY.md).
