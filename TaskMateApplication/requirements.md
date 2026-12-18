# 📋 Requirements

Everything you need to build and run **TaskMate**.

## 1. Software

| Tool | Version | Notes |
|---|---|---|
| Android Studio | Ladybug 2024.2 or newer | Includes the Android SDK |
| JDK | 17 or 21 | Bundled with Android Studio |
| Gradle | 8.9 | Downloaded automatically by the wrapper |
| Android Gradle Plugin | 8.7.3 | Set in `build.gradle` |
| Android SDK | Platform 35 | Install from SDK Manager |

## 2. Device

| | Requirement |
|---|---|
| Minimum Android | 7.0 (API 24) |
| Target Android | 14 (API 34) |
| Internet | Needed for login, sync and the quote |
| Notifications | Allow on Android 13+ for reminders |

## 3. Accounts

- A free **Google account** for the Firebase Console.
- No paid plan is needed (Spark plan is enough).

## 4. Libraries (added automatically by Gradle)

| Library | Version | Used for |
|---|---|---|
| `androidx.appcompat:appcompat` | 1.7.0 | Activities, theming |
| `androidx.activity:activity` | 1.9.3 | Permission launcher |
| `androidx.recyclerview:recyclerview` | 1.3.2 | Assignment list |
| `androidx.work:work-runtime` | 2.10.0 | Scheduled reminders |
| `com.google.android.material:material` | 1.12.0 | Material 3, dynamic colour |
| `com.google.firebase:firebase-bom` | 33.7.0 | Firebase versions |
| `firebase-auth` | via BOM | Login and signup |
| `firebase-firestore` | via BOM | Cloud database |
| `com.google.gms.google-services` | 4.4.2 | Reads `google-services.json` |

## 5. Permissions

| Permission | Why |
|---|---|
| `INTERNET` | Firebase and quote API |
| `POST_NOTIFICATIONS` | Deadline reminders (Android 13+) |

## 6. Firebase setup

- [ ] Create a project in the [Firebase Console](https://console.firebase.google.com)
- [ ] Add an Android app, package `com.studenttask.manager`
- [ ] Download `google-services.json` into `app/`
- [ ] Authentication → Sign-in method → enable **Email/Password**
- [ ] Create a **Firestore** database
- [ ] Publish the rules from `firestore.rules`

## 7. Build steps

```bash
git clone https://github.com/<your-username>/TaskMate.git
cd TaskMate
# add app/google-services.json first
./gradlew assembleDebug        # Windows: gradlew.bat assembleDebug
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`

## 8. Troubleshooting

<details>
<summary><b>Gradle sync fails: "Plugin was not found"</b></summary>

Gradle cannot reach the internet. Check for a stale proxy in `%USERPROFILE%\.gradle\gradle.properties` (lines starting with `systemProp.http`), remove it if your network does not need one, and sync again.

</details>

<details>
<summary><b>Build fails: "google-services.json is missing"</b></summary>

Download it from Firebase and place it in `app/`, next to `build.gradle`.

</details>

<details>
<summary><b>Login says "operation not allowed"</b></summary>

Enable Email/Password under Authentication → Sign-in method.

</details>

<details>
<summary><b>Data does not save: "permission denied"</b></summary>

Publish the rules from `firestore.rules` in the Firestore Rules tab.

</details>

<details>
<summary><b>No reminder arrives</b></summary>

Allow notifications for the app, and note Android may delay background work when battery saver is on.

</details>
