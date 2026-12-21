# Tryvoha Poruch — widget 1.0.5

Android home-screen widget for local air-alert status in Ukraine. **[Українська](README.md)**

## Downloads

- **[Phone APK](https://github.com/Alex-bc21/tryvoha-poruch-android/releases/download/v1.0.5/TryvohaPoruch-Phone-1.0.5.apk)**
- [Complete source archive](https://github.com/Alex-bc21/tryvoha-poruch-android/releases/download/v1.0.5/TryvohaPoruch-1.0.5-source.zip)
- [SHA-256](https://github.com/Alex-bc21/tryvoha-poruch-android/releases/download/v1.0.5/SHA256SUMS.txt) · [All releases](https://github.com/Alex-bc21/tryvoha-poruch-android/releases)

**Android 8+ / API 26. Ukrainian interface. Archived prerelease.** No GitHub account is required to download public files.

Share the [project page](https://github.com/Alex-bc21/tryvoha-poruch-android). [Report an issue](https://github.com/Alex-bc21/tryvoha-poruch-android/issues).

## Purpose and status

The home-screen widget and persistent indicator display the locality, location-based air-alert status and published threat messages.

This release preserves the signed APK from the September 2026 project. Package: `com.sasha.tryvohaporuch`; versionCode: **6**. It differs from `ua.yermolenko.tryvoha` in Google Play and cannot update that application in place.

**This information indicator does not replace official alerts.** Follow official warnings and instructions. Current network sources, GPS and background updates have not been retested on a device for this archived release.

As of 21 December 2026, the verified status of the separate development is **Phone 1.2.2-dev and Wear 1.2.1-dev; a public release is not ready**. Installation and verification of Wear, current-version screen-off testing, and prolonged background and battery checks for this pair remain incomplete. Its features are not included in the 1.0.5 APK linked above.

## Installation

1. Download and open the APK on your phone. Android may request installation permission for the app opening the file.
2. Grant the location and notification permissions required by the application.
3. Add the widget using your home-screen menu.
4. To update an existing installation, use the same package and signing certificate. Avoid uninstalling if you need to preserve settings.

The **Phone APK is for phones only**. The source archive includes a separate Wear OS 1.1.1 module, but its APK is not included in this release.

## Build

Use `TryvohaPoruch-1.0.5-source.zip`. Linux/macOS prerequisites: JDK 17, Android SDK Platform 35 and Build Tools 35.0.0.

```sh
export ANDROID_SDK_ROOT=/path/to/android-sdk
bash build-apk.sh
```

The script creates its own local key if one is missing. The original signing key is not published. An APK signed with your key cannot update an installation signed with the original certificate.

## Verification and documentation

APK signature/integrity, Java/resource compilation and `ThreatRepositorySelfTest` were checked. These checks do not establish source freshness or reliable background delivery.

Documentation is available in Ukrainian and English: [user guide](USER-GUIDE.en.md), [data and permissions](PRIVACY.en.md), [verification report](VERIFICATION.en.md). Signing keys and personal data are excluded from the public project. The owner has not yet selected a separate code license.
