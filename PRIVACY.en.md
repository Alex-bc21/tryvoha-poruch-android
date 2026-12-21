# Data and permissions — Tryvoha Poruch 1.0.5

**[Українська](PRIVACY.md)** · [Overview and downloads](README.en.md)

This document covers the archived Phone APK 1.0.5 (`com.sasha.tryvohaporuch`), not the current Phone/Wear development.

The application uses phone location and Android Geocoder to determine the local status. Settings and the last location are stored on the phone. The manifest permits Android backup; consider this when choosing the device’s backup settings.

Network requests access `map.ukrainealarm.com` and public messages at `t.me/s/kpszsu`. Those service operators can observe the network connection. Source availability, latency and data freshness are not guaranteed. Operation with current sources has not been retested on a device for this archived release.

The indicator requires the relevant location and notification permissions. See the [user guide](USER-GUIDE.en.md) for installation.

Secret signing keys and user settings are excluded from the public ZIP. Do not post personal coordinates, tokens or raw logs in Issues.

Documentation updated on 21 December 2026. This clarifies the data description; it is not a new privacy audit or a new application test.
