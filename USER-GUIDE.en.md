# User guide — Tryvoha Poruch 1.0.5

**[Українська](USER-GUIDE.md)** · [APK, sources and requirements](README.en.md)

## Version covered

This guide covers the archived Phone 1.0.5 prerelease: Android 8+ / API 26, package `com.sasha.tryvohaporuch`, versionCode 6. It cannot update the Google Play package `ua.yermolenko.tryvoha` in place.

The description below reflects features of the preserved project. Their operation with current network sources, GPS and Android background restrictions has not been retested on a device. This is an information indicator: follow official alerts and instructions from the relevant authorities.

## Installation and indicators

1. Download the Phone APK linked in the [README](README.en.md).
2. Open the file on your phone and, if Android asks, grant installation permission to the app opening the APK.
3. Grant the required location and notification permissions.
4. Add the vertical 1×2 widget through the home-screen menu. The project supports resizing and Samsung widget stacks; availability depends on the launcher.
5. Use the widget’s update button for a manual refresh.

The widget uses location to determine the city, district, region and local alert status. Coordinates outside Ukraine are ignored; the last confirmed location in Ukraine is used.

In the persistent status-bar indicator, a solid dot means an alert, a ring means no alert, and a ring with a dot means the status is being determined. The expanded notification panel uses red, green or amber accents. During an alert, the widget displays its duration.

## Sources and freshness

The project uses `map.ukrainealarm.com` for alert status and the public Ukrainian Air Force channel `t.me/kpszsu` for the threat type and published direction of movement.

Operational text supplements the alert status. The project provides source and message-time labels, hides operational information older than 10 minutes, and uses a neutral pending state when no fresh message is available for the region. This does not guarantee timely receipt of data.

The code includes guards against retaining a stale green status after connectivity loss, status reset after reboot, and restoration of the persistent indicator after reboot or an app update. Reliable long-running background operation is not established by this release.

The historical alert layout uses vertical section proportions of 1.46 / 2.36 / 1.46 / 0.90. These are design parameters, not evidence of readability on every screen.

## Watch and Wear module

The source archive contains a separate Wear OS 1.1.1 module with `AlarmComplicationService` to supply status to compatible watch faces. **Its APK is not included in public release 1.0.5. Install the Phone APK on a phone only.**

The Wear module description uses green for no alert, red for an active alert, and amber for unknown or stale data. Tapping opens the city, start time and duration. This describes the source module, not a verified Phone/Wear pairing.

The new Phone/Wear development is separate from this archived release. See the [README](README.en.md) for its current status.

## Building and updating

Phone prerequisites are JDK 17, Android SDK Platform 35 and Build Tools 35.0.0. Extract the complete source ZIP. On Linux/macOS:

```sh
export ANDROID_SDK_ROOT=/path/to/android-sdk
bash build-apk.sh
```

Phone output directory: `app/build/outputs/apk/debug/`.

The historical guide gives this command for the separate Wear module:

```sh
./gradlew :wear:assembleDebug
```

The expected Wear APK directory is `wear/build/outputs/apk/debug/`, version 1.1.1. This documentation change does not establish a new successful build or installation of the Wear module.

The Phone script creates a local key if one is missing. The original `signing/tryvoha-poruch.keystore` is not published. Updating an existing installation requires the same package and signing certificate. An APK signed with another key cannot update it in place. Keep your signing key private and out of the repository.

Documentation updated on 21 December 2026. See the [verification report](VERIFICATION.en.md) for historical checks and their limits, and [PRIVACY](PRIVACY.en.md) for data handling.
