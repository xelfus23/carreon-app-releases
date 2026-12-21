# Carreon Fitness Gym — Android Releases

This repository hosts compiled Android `.apk` releases for the **Carreon Fitness Gym** mobile app (sideloaded distribution).

> **Note:** Source code is hosted privately in a separate repository. The auto-generated *Source code (zip/tar.gz)* archives attached to GitHub Releases only contain this `README.md`.

## Available Variants

| Build | Target | APK Filename | Release Tag |
| :--- | :--- | :--- | :--- |
| Dev (Emulator) | Android Emulator | `carreon-gym-dev-emu.apk` | `v1.0.0-dev-emu` |
| Preview (Emulator) | Android Emulator | `carreon-gym-preview-emu.apk` | `v1.0.0-preview-emu` |
| [Dev (Phone)](https://github.com/xelfus23/carreon-app-releases/releases/download/v1.0.0-dev-phone/carreon-gym-dev-phone.apk) | Physical Android Device | `carreon-gym-dev-phone.apk` | `v1.0.0-dev-phone` |
| [Preview (Phone)](https://github.com/xelfus23/carreon-app-releases/releases/download/v1.0.0-preview-phone/carreon-gym-preview-phone.apk) | Physical Android Device | `carreon-gym-preview-phone.apk` | `v1.0.0-preview-phone` |

## How to Download & Install

1. Open the [Releases](https://github.com/xelfus23/carreon-app-releases/releases) page.
2. Pick the release matching your device and build type (`dev` or `preview`).
3. Under **Assets**, tap the `.apk` file to start downloading.
4. Open the downloaded `.apk` notification on your Android device and allow **Install unknown apps** if prompted.

## Updating In-App

The app automatically checks `/api/app-version` for newer versions and prompts you to download the updated APK directly from this repository.
