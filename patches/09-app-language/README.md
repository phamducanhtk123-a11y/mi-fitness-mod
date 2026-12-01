# App language selection

This patch exposes the app's existing localized React Native bundles through Android's
per-app language picker on Android 13 (API 33) and newer.

- `locales_config.xml` lists the languages shipped by the 3.60.0i app bundles, including Vietnamese (`vi`).
- `build.sh` merges patch resources and adds `android:localeConfig="@xml/locales_config"`
  to the application manifest.
- The app's existing React Native locale resolver can then receive the app-specific
  locale selected in Android Settings. The choice is managed by Android and survives
  app restarts/reinstallation settings backup where supported.
- On Android 12 and older, the app continues to follow the device language; this patch
  does not add an in-app language menu.

To change it on Android 13+: Settings → Apps → Mi Fitness Mod → Language → Tiếng Việt.

The separate Smart Band language setting remains in the core patch. It sends `vi_VN`
through the existing Bluetooth language sync path. Whether the band displays Vietnamese
depends on the installed Smart Band 9 firmware containing Vietnamese UI resources; the
phone app cannot add missing watch firmware translations.
