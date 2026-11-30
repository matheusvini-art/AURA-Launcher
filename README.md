# AURA Launcher

AURA is a native Android home-screen launcher built with Kotlin and Jetpack Compose.

## Current implementation

The current codebase (version 0.3.1) includes:
- Android Home role request and system-settings fallback.
- Home dashboard, app library, search and app launch.
- Favorites, hidden apps, recent-app ordering and user-created collections.
- Graphite / AMOLED appearance, accent colors, icon sizing, library columns and labels.
- Local preferences; no account, analytics SDK, advertising SDK or INTERNET permission.
- Android system hand-off for app information and uninstall requests.

## Build locally

Requirements: Android Studio with Android SDK Platform 35 and Build Tools 35.0.0, JDK 17 and Gradle 8.9.

```bash
gradle --no-daemon assembleDebug
```

The APK is generated at `app/build/outputs/apk/debug/app-debug.apk`.

Install on a connected device:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## GitHub Actions

The workflow at `.github/workflows/android.yml` builds the debug APK on pushes to `main` and `stabilization/**`, pull requests targeting `main`, and manual runs. Download the `aura-launcher-debug` artifact from the completed Actions run.

## Privacy and permissions

The current manifest does not request Internet access, contacts, SMS, location, microphone or notification-listener access. Installed-app discovery is limited to launcher activities using the Android package visibility query. User preferences are stored locally using private app preferences.

The manifest currently declares `REQUEST_DELETE_PACKAGES` for uninstall requests; review this against the intended distribution channel before release. Do not add permissions without a user-visible feature and a clear explanation.

## Known limitations — not yet implemented

Do not advertise these as available until implemented and tested:
- Native Android AppWidgetHost add / resize / remove flows.
- Third-party icon pack discovery and application.
- Notification dots / notification-listener integration.
- Export and import of layout backups.
- Full drag-and-drop home-screen placement and configurable gesture mapping.
- Release signing configuration and Play-ready AAB validation.

## Release checklist

Before public distribution:
1. Configure a release signing key outside the repository (never commit keystores or passwords).
2. Add protected GitHub Actions secrets and a dedicated release signing workflow.
3. Test install, upgrade and uninstall on Android 10+ devices from multiple manufacturers.
4. Verify widget, package visibility, role selection, backup and notification behavior on physical devices.
5. Review permissions, dependencies, privacy disclosures and crash reports.
6. Build and test a signed APK and AAB.

## License

No license has been selected. All rights reserved unless the repository owner adds a license.
