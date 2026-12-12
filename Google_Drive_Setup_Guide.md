# Google Drive Cloud Sync Setup Guide — NovelPad Pro

Per strict security best practices, **NovelPad Pro contains ZERO hardcoded OAuth client secrets or API keys**. All writing, editing, Story Bible tools, local backups, and DOCX/PDF/EPUB exports work **100% offline** without Google login.

Follow these exact steps if you want to enable optional live Google Drive Cloud Sync for your own build:

## Step 1: Create a Google Cloud Project
1. Open https://console.cloud.google.com/ and sign in with your Google account.
2. Click **Select a project** → **New Project** → name it `NovelPad Pro` → **Create**.

## Step 2: Enable the Google Drive API
1. Go to **APIs & Services** → **Library**.
2. Search for **Google Drive API** and click **Enable**.

## Step 3: Configure OAuth Consent Screen
1. Go to **APIs & Services** → **OAuth consent screen**.
2. Choose **External** (or Internal for Workspace).
3. Enter App Name: `NovelPad Pro`, support email, and developer contact email.
4. Under **Scopes**, add ONLY the minimal required scope:
   - `https://www.googleapis.com/auth/drive.file` (limits access strictly to files created by NovelPad Pro—cannot read your unrelated Drive files).
5. Under **Test users**, add your own Gmail address while in Testing mode.

## Step 4: Get Your Android SHA-1 Signing Fingerprint
- For debug builds (via Android Studio terminal or command line):
  ```bash
  keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
  ```
- For release builds, run the same command against your private release `.jks` keystore.
- Copy the **SHA-1** fingerprint.

## Step 5: Create an Android OAuth 2.0 Client ID
1. Go to **APIs & Services** → **Credentials** → **Create Credentials** → **OAuth client ID**.
2. Application type: **Android**.
3. Package name: `com.novelpad.pro`
4. Paste your **SHA-1 certificate fingerprint** → **Create**.

## Step 6: Wire Google Sign-In / Credential Manager in Your Build
1. Add `com.google.android.gms:play-services-auth` (or Android Credential Manager AuthorizationClient) to `app/build.gradle.kts` requesting scope `https://www.googleapis.com/auth/drive.file`.
2. Pass the returned short-lived OAuth access token to `container.securityManager.storeOAuthAccessToken(token)`.
3. Open **Settings → Google Drive Cloud Sync → Sync Now** to upload encrypted/verified manuscript backups cleanly.
