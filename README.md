# My Meal

My Meal is an Android app for recording daily meal choices in a shared Google Sheet. Members sign in with an authorized Google account, view the day's menu, choose a regular or alternative meal, and see their meal summary. Administrators can manage member access and set menu changes for specific dates.

## Download and install

Download the latest APK from the [Releases page](https://github.com/Mahbubul-Islam/my-meal/releases/latest). Open the APK on an Android 8.0 or newer device and follow Android's installation prompts. The app requires an account authorized by the meal administrator.

The current release is **v2.9** (version code 19). Later updates can be installed over it when they use the same signing key and a higher version code.

## Features

- View the daily menu and choose a regular or alternative meal.
- Add guest meals and view current and previous month summaries.
- Receive a daily reminder and submit a choice from its notification.
- Queue a choice while offline and sync it when connectivity returns.
- Let administrators manage members and override the menu for a date.
- Check GitHub Releases for app updates.

## Important timing

Meal choices and guest orders must reach the Google Sheet before **11:30 AM Asia/Dhaka time**. An offline choice remains pending until the server confirms it. Reminder delivery can vary with Android notification and alarm settings.

## Project components

The Android app is in `android/`. Its backend is the administrator-owned Google Apps Script in `apps-script/MealApi.gs`, which reads and writes the meal register in Google Sheets. The app uses Google sign-in; it does not use Firebase services.

## Build and deployment

Open `android/` in Android Studio with JDK 21 and Android SDK 35. Configure `MEAL_WEB_CLIENT_ID`, `MEAL_SCRIPT_URL`, and `MEAL_UPDATE_REPO` in `android/gradle.properties`, then build the release APK with `:app:assembleRelease`.

Release builds require a private signing keystore and `android/signing/release.properties`. Keep both outside the public repository and back them up securely. Register the release certificate's SHA-1 with the Google OAuth Android client for package `com.sarpzie.mealday`.

Deploy the Apps Script as an administrator-owned web app and configure its `WEB_CLIENT_ID` script property to match the Android app. Access to the Sheet and administrative actions is checked by the script.

## Privacy

The app stores limited meal and status information on the device for offline use. The Apps Script backend verifies the signed-in account before allowing access to meal data. Do not publish signing keys, member lists, or private Sheet data in this repository.
