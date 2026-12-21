# Verification — Tryvoha Poruch 1.0.5

**[Українська](VERIFICATION.md)** · [Overview and downloads](README.en.md)

## Historical verification: 24 November 2026

The published artifact is the original signed APK retrieved with its corresponding source files from a saved chat. Signing keys and caches were removed from the public ZIP. Compilation was checked separately without code changes; the published APK was not replaced with that build’s output.

The recorded checks passed Java/resource compilation, APK signature and integrity verification, and `ThreatRepositorySelfTest`. There was no new device run. These checks do not establish current network-source freshness, GPS operation, reliable background updates or long-term battery use.

| Parameter | Value |
|---|---|
| Package | `com.sasha.tryvohaporuch` |
| versionName / versionCode | `1.0.5` / `6` |
| minSdk / targetSdk / compileSdk | `26` / `35` / `35` |
| Certificate | `CN=Tryvoha Poruch, O=Local Build, C=UA` |
| Certificate SHA-256 | `ada970954ccb3df9745fddeb061787b603a00e1b2abc8d0eedb7f1cd868871c4` |
| Phone APK SHA-256 | `7aa2aa95c8e69aaca3d638852af81320cd179bcec9be0dcede667047f2da933e` |

## Scope and limitations

- This report covers Phone APK 1.0.5. It does not establish readiness of the new Phone/Wear development.
- The source archive includes Wear module 1.1.1, but its APK is not published in this release.
- References to WFF, Android SDK 36.1 and XSD in the earlier combined report concerned separate watch faces. They are not checks of this Phone APK.
- Historical `VALIDATION.md`, if present in the archive, describes September checks, not a new test run.
- The package differs from Google Play’s `ua.yermolenko.tryvoha`.

Ukrainian and English documentation was updated on 21 December 2026. The application was not rebuilt and no new tests were run. The version, tag and release assets were preserved.
