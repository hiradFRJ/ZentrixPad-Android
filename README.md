<div align="center">

# ZentrixPad Android

**Minecraft: Java Edition on Android, with a launcher experience built around ZentrixPad.**

[Website & Downloads](https://hiradfrj.github.io/ZentrixPad/) ·
[Android Builds](https://github.com/hiradFRJ/ZentrixPad-Android/actions/workflows/android.yml) ·
[Windows Edition](https://github.com/hiradFRJ/ZentrixPad) ·
[Issues](https://github.com/hiradFRJ/ZentrixPad-Android/issues)

</div>

ZentrixPad Android is an Android launcher for Minecraft: Java Edition. It combines the OpenJDK runtime, LWJGL and native rendering stack with a mobile-first interface and the ZentrixPad visual identity.

## Features

| Area | Included |
|---|---|
| Accounts | Separate **Microsoft Account** and **Local Account** options |
| Local profiles | Create multiple offline player profiles without signing in to Microsoft |
| Game versions | Minecraft releases, snapshots and older versions supported by the launcher core |
| Java runtimes | OpenJDK 8, 17 and 21 runtime support |
| Mod loaders | Fabric and Forge, with additional loader workflows available in the launcher |
| Rendering | OpenGL ES renderers, Vulkan options and device-specific compatibility handling |
| Controls | Touch controls, customizable layouts, keyboard and controller support |
| Storage | Separate launcher data and game directories, with migration from the previous storage folder |

## Choose an account type

ZentrixPad provides two independent account options:

- **Microsoft Account:** Sign in through the Microsoft authentication flow. Use this account type for Minecraft services and servers that require an authenticated Minecraft session.
- **Local Account:** Create an offline player profile using a username. This option does not require Microsoft sign-in and can be used for local play or servers explicitly configured for offline-mode.

Local profiles do not authenticate ownership of Minecraft and cannot join servers that require a valid authenticated session. Switching between the two account types does not require deleting the other saved profiles.

Local usernames must contain 3–16 letters, numbers or underscores.

## Download

Open the [ZentrixPad website](https://hiradfrj.github.io/ZentrixPad/) and select the latest successful Android build. The Android download entry opens its matching GitHub Actions artifact.

You can also browse all [Android workflow runs](https://github.com/hiradFRJ/ZentrixPad-Android/actions/workflows/android.yml). GitHub Actions artifacts may expire according to their retention period.

## Build from source

### Requirements

- JDK 21 for building.
- Android SDK and NDK components as configured by the Gradle Android plugin.
- Git with submodule support.
- The bundled OpenJDK runtime assets used by the CI workflow.

### Build

```bash
git clone --recursive https://github.com/hiradFRJ/ZentrixPad-Android.git
cd ZentrixPad-Android
./gradlew :app_pojavlauncher:assembleDebug
```

On Windows, use `gradlew.bat`.

The debug APK is written to:

```
app_pojavlauncher/build/outputs/apk/debug/app_pojavlauncher-debug.apk
```

The [Android CI workflow](https://github.com/hiradFRJ/ZentrixPad-Android/blob/v3_openjdk/.github/workflows/android.yml) builds the installable APK and publishes it as a downloadable workflow artifact.

## Project identity

- Application ID: `co.glide.zentrixpad`
- Display name: `ZentrixPad`
- Main development branch: `v3_openjdk`
- Android module: `app_pojavlauncher`

## Third-party licenses

This project contains third-party components. Their original copyright notices and license terms are preserved in [LICENSE](LICENSE) and the license files under `app_pojavlauncher/src/main/assets/licenses/`. The project is distributed under the applicable GNU LGPLv3 terms; review the included notices before redistribution.

---

© ZentrixPad · Independent community project
