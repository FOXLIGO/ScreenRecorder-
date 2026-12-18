# ScreenRecorder-

Lightweight Android screen recording utility built with **Kotlin** for **Android 7.0 (API 24)** and above.

## Features

- **Floating Control Widget:** Overlay controls to start and stop recordings without leaving your current app (`SYSTEM_ALERT_WINDOW`).
- **Quick Presets & Custom Mode:** Switch between **Low Size**, **Medium**, **High Quality**, or full **Custom Settings** (`480p` / `720p` / `1080p`, `250 Kbps`–`8 Mbps`, `15`–`60 FPS`).
- **Flexible Audio Capture:** Choose **Internal Audio Only**, **Microphone Only**, **Internal + Microphone**, or **Mute (No Audio)**.
- **Foreground Recording Service:** Uses `mediaProjection | microphone` foreground service types for reliable background capture.

## Presets

| Preset | Resolution | Bitrate | Frame Rate |
| --- | --- | --- | --- |
| **Low Size** | 480p (854 × 480) | 500 Kbps (~5 MB/min) | 15 FPS |
| **Medium (Balanced)** | 720p (1280 × 720) | 1 Mbps | 24 FPS |
| **High Quality (Gaming)** | 1080p (1920 × 1080) | 4 Mbps | 60 FPS |
| **Custom Settings** | 480p / 720p / 1080p | 250 Kbps – 8 Mbps | 15 / 24 / 30 / 60 FPS |

## Permissions Used

- **Display over other apps (`SYSTEM_ALERT_WINDOW`):** Shows the floating widget.
- **Microphone (`RECORD_AUDIO`):** Records microphone audio when selected.
- **Foreground Service (`FOREGROUND_SERVICE`, `MEDIA_PROJECTION`, `MICROPHONE`):** Keeps screen and audio capture active.
- **Notifications (`POST_NOTIFICATIONS` on Android 13+):** Displays the active recording notification.
- **Storage (`WRITE_EXTERNAL_STORAGE`, Android 9 and below):** Saves recordings on legacy Android versions.

## Download

Download the latest built APK from [GitHub Releases](https://github.com/FOXLIGO/ScreenRecorder-/releases/latest) or from the `ScreenRecorder-App` artifact in [GitHub Actions](https://github.com/FOXLIGO/ScreenRecorder-/actions).

## Signing & CI Updates

APKs are built via GitHub Actions and signed using a persistent keystore stored securely in **GitHub Actions Secrets** (`SIGNING_KEYSTORE_BASE64`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD`) so future builds update cleanly over previous installs without keeping keystore files or passwords in the repository tree.

## Build Locally

```bash
gradle assembleDebug
```

When building locally without CI signing environment variables, Gradle automatically falls back to your local Android debug keystore.
