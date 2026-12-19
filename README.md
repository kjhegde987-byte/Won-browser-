# own Browser (Android)

A minimal Android WebView browser with an embedded WireGuard tunnel integration.

## Features in this starter project

- Search / URL address bar (Google search for search terms)
- Back, forward, reload
- Bookmarks and a simple recent-history list
- Incognito session toggle (does not record history and clears WebView cache/cookies when enabled)
- Import a WireGuard `.conf` profile using Android's document picker
- Connect / disconnect using the official WireGuard Android tunnel library

## Important VPN requirement

This app is a WireGuard **client**, not a VPN provider. You must have access to a working WireGuard server and import its client `.conf` file. The project does not include a server, free VPN endpoint, private key, or credentials.

The imported configuration is stored in the app's private internal files directory. Android app sandboxing and `allowBackup=false` reduce exposure, but this starter project does not encrypt the config file with an app-managed key. Do not use a profile you cannot afford to expose; production release should add Android Keystore-backed encryption and a clear profile-delete feature.

## Build with Android Studio

1. Install the latest stable Android Studio.
2. Install Android SDK Platform 35 and Android SDK Build-Tools from SDK Manager.
3. Extract `own-browser-android.zip`.
4. In Android Studio choose **Open** and select the extracted `own-browser-android` folder.
5. Allow Gradle sync. Internet access is required to download Android and WireGuard dependencies.
6. If prompted, install JDK 17. Android Studio's bundled JBR 17 is suitable.
7. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
8. The debug APK will be created at:
   `app/build/outputs/apk/debug/app-debug.apk`
9. Transfer that APK to your Android phone and install it. If Android blocks installation, allow “Install unknown apps” for the app you used to open the APK.

## Build from a terminal

From the project root:

```bash
gradle wrapper --gradle-version 8.9
./gradlew assembleDebug
```

On Windows:

```bat
gradlew.bat assembleDebug
```

Output:
`app/build/outputs/apk/debug/app-debug.apk`

For a signed release APK, use **Build > Generate Signed Bundle / APK** in Android Studio and create a private keystore. Keep the keystore and passwords backed up securely; never commit them to source control.

## First VPN connection

1. Open own Browser.
2. Tap **Import WireGuard**.
3. Select your provider/server's client `.conf` file.
4. Android will show a VPN connection permission dialog. Approve it.
5. Tap **Connect VPN**. Tap again to disconnect.

A successful tunnel requires a valid server endpoint, reachable UDP port, matching peer keys, and correct `AllowedIPs` / DNS settings in the profile. If the server is offline or the profile is invalid, the tunnel will fail.

## Package details

- Application ID: `com.ownbrowser`
- Display name: `own Browser`
- Minimum Android: 6.0 (API 23)
- Compile / target SDK: 35
- Kotlin: 2.0.21
- WireGuard tunnel library: `com.wireguard.android:tunnel:1.0.20260102`

## Security notes / known limitations

- WebView JavaScript and DOM storage are enabled for modern websites. No JavaScript bridge is exposed to web pages.
- HTTPS is preferred; cleartext HTTP is disabled. Mixed content and local file/content access are disabled.
- This is a starter browser, not a hardened replacement for Chrome/Firefox. It does not yet implement download management, multi-tab browsing, tracker blocking, password storage, sync, or encrypted bookmark/history storage.
- Incognito here is a basic local-history mode, not a guarantee of anonymity. Websites, network providers, DNS resolvers, and the VPN operator may still observe activity.
- Before publishing, add a privacy policy, test on supported Android versions, encrypt WireGuard profiles at rest, add profile removal, and review Play Store VPN-service disclosure requirements.
