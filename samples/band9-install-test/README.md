# Band 9 Install Test

A tiny Xiaomi Vela Quick App used only to test whether the paired Smart Band 9 accepts a third-party RPK and can launch it.

## Successful test

1. Mi Fitness Mod reports installation completed.
2. The watch shows BAND 9 - INSTALL TEST.
3. APP RUNNING is visible.
4. Tapping KIEM TRA CAM UNG increments the counter.

This app does not request health, location, network, or phone permissions. It does not read personal data, change watch settings, or modify firmware.

## Build without a laptop

This project includes the public AIoT-toolkit CLI as a pinned development dependency.

Run from this folder:

```bash
npm install
npm run build
```

The build should create a debug RPK under dist/. The GitHub Actions workflow also runs this build when the sample project changes and uploads the RPK as the artifact named Band9-Install-Test-RPK.

You can download that artifact from the Actions run page. The RPK is not an Android APK; it is the app package for the watch.

## Install test

Target setup: Mi Fitness 3.60.0i + Xiaomi Smart Band 9 firmware 2.3.98.

1. Download the RPK artifact produced by GitHub Actions.
2. Open Mi Fitness Mod and make sure the Band 9 is paired and connected.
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
