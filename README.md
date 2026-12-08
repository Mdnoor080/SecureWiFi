# SecureWiFi

A small Android app with two tools, built to help you judge and improve Wi-Fi security — not to attack it.

## Features

### 🔑 Password Strength Checker
- Type a password you're considering for your router
- Get an entropy (bits) estimate, a strength verdict, and a rough offline crack-time estimate
- Flags common/leaked passwords instantly
- Concrete suggestions: length, symbols, avoiding dictionary words
- **Nothing is sent anywhere or stored** — pure on-device math

### 📶 Wi-Fi Network Scanner
- Lists nearby Wi-Fi networks already broadcasting publicly: SSID, signal strength, channel, frequency, and security type (Open / WEP / WPA / WPA2 / WPA3)
- Color-coded by security strength
- **Read-only** — never attempts to join, authenticate, or guess a password for any network

## Why it needs Location permission

Android requires `ACCESS_FINE_LOCATION` for any app that lists nearby Wi-Fi networks — this is an OS-level requirement for all apps, not something this app uses to track your location. The app never reads your GPS coordinates.

For the scan to return results, your phone's **Location** toggle must also be switched on in system settings, separately from granting the app permission.

## Tech stack

- Kotlin + Jetpack Compose (Material 3)
- Min SDK 26, Target/Compile SDK 35
- No external backend, no analytics, no ads

## Known limitations

- Android throttles Wi-Fi scans to about 4 per app every 2 minutes — rapid repeated refreshes will return the same cached list.
- Password crack-time estimates are rough approximations for education, not a security guarantee.

## Building

This repo builds automatically via GitHub Actions (`.github/workflows/build.yml`) on every push, or can be triggered manually from the **Actions** tab. The resulting debug APK is uploaded as a workflow artifact — download it from the completed run.

To build locally instead, you'll need Android Studio (Koala or newer) with JDK 17.

## Disclaimer

This app is for personal, defensive use — checking and strengthening your own passwords and understanding the networks around you. It does not perform, and will never be extended to perform, any form of unauthorized network access.
