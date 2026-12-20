# Sparky Screensaver

Clock, weather, battery and music for a spare or fridge tablet.

> **Turn a spare tablet into a kitchen display.** Large clock, date, weather, battery and YouTube Music shortcuts, with burn-in movement.

## Download

Download **Sparky-Screensaver.apk** from the **Releases** page of this repository. Check the SHA-256 in `SHA256SUMS.txt` before installing. Sideloaded APK, not on Google Play unless stated otherwise.

## Screenshots

Device screenshots to be added.

## Privacy

Weather place is typed by you; blank turns weather off. YouTube needs internet. Cannot replace a secure lock screen.

## Features


- Made for a spare or fridge tablet
- Large clock and date you can read at a glance
- Weather and battery information
- Weather location setting: type a town or postcode area in the app, or leave it blank to turn weather off
- YouTube Music playlist shortcuts for one-tap music
- YouTube playlists in the screensaver
- Customisable clock
- Burn-in movement to help protect the screen
- Android screensaver (Dream) component
- Home-screen widgets (small, medium and music layouts in the APK)
- Notification-listener component declared in the APK

## Why choose Sparky Screensaver?


Stock Android screensavers are often just a clock, photos, or a
blank screen. Sparky Screensaver turns a spare tablet into a useful
kitchen display: time, date, weather, battery and music shortcuts
in one place, with movement to reduce burn-in risk.

Honest limits: it cannot replace a secure lock screen. The Gemini
voice button behaviour is unresolved.

## Download


Get `Sparky-Screensaver.apk` from the **Releases** page of this repository.

Verify your download (SHA-256):

```
a73aca2382519138131992008352ae2c0b4ab6536bc47d738b2db482f09dfbcc  Sparky-Screensaver.apk
```

## Install and set up


1. Download `Sparky-Screensaver.apk` from Releases and verify the SHA-256.
2. If you have an older version installed, uninstall it first. The signing certificate changed in 6.5, so Android will not install this version over the older one and app settings will reset.
3. Install the APK (allow installs from your browser/files app if Android asks).
4. Open Sparky Screensaver and set up your playlist, clock and weather location.
5. Choose it as your screensaver in Android Settings > Display > Screen saver (wording varies by device).
6. Grant notification access only if you want Now Playing track information.

Weather uses Open-Meteo. The town or postcode area you type is sent to Open-Meteo when the screensaver starts. Leave the weather location blank to turn weather off.

YouTube playback needs an internet connection and is subject to YouTube's own availability and terms.

## App details


| | |
|---|---|
| Package | `com.mark.sparkyscreensaver` |
| Version | 6.5 (versionCode 56) |
| Android | 8.0+ (minSdk 26), targetSdk 35 |
| APK size | 165,617 bytes |
| Permissions | `INTERNET` |

## Permissions


| Permission | Why |
|---|---|
| `INTERNET` | Weather lookup and YouTube Music links. |

## Source code


Source is included in `Sparky-Screensaver-Source.zip`. Build with JDK 17 and the Android SDK. Set `JAVA_HOME`, `ANDROID_HOME` and `KEYSTORE` before running `build.sh`. No licence is granted for redistribution beyond downloading and using the APK for personal use unless the owner states otherwise.

## Honest notes


- This is a personal project shared as-is. It is sideloaded, not on Google Play.
- Verify the SHA-256 above matches before installing, and only download from this repository's Releases.
- Other devices may behave differently. Please report issues with your device model and Android version.
