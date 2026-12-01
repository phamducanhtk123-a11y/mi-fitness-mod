# Band 9 Install Test

A tiny Xiaomi Vela Quick App used only to test whether the paired Smart Band 9 accepts a third-party RPK and can launch it.

## Successful test

1. Mi Fitness Mod reports installation completed.
2. The watch shows BAND 9 - INSTALL TEST.
3. APP RUNNING is visible.
4. Tapping KIEM TRA CAM UNG increments the counter.

This app does not request health, location, network, or phone permissions. It does not read personal data, change watch settings, or modify firmware.

## Build

Open this folder as a Xiaomi Vela JS Quick App project in Xiaomi AIoT-IDE and use its build/package command to generate the RPK file. The Vela toolchain and signing configuration are not bundled in this repository, so the Android APK build script does not produce the RPK.

## Install test

Target setup: Mi Fitness 3.60.0i + Xiaomi Smart Band 9 firmware 2.3.98.

1. Build the project to an RPK file in AIoT-IDE.
2. Pair and connect the Band 9 in Mi Fitness Mod.
3. Open the mod's Third-party apps screen.
4. Choose the generated RPK; check that the package is vn.phamducanh.band9installtest.
5. Confirm installation and wait for the final status.
6. Open the app on the band and verify the screen and touch counter.

If installation fails, record the exact status/error from Mi Fitness Mod and the model/firmware shown in the app. An app appearing in the list is not proof that it launches; verify the screen on the band too.

## Package

- Package: vn.phamducanh.band9installtest
- App name: Band9
- Version: 1.0.0 (versionCode 1)
- Target: Vela watch (deviceTypeList: watch)
- Design width: 96 dp, intended for the 192 px wide Smart Band 9 screen
