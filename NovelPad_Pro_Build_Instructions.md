# NovelPad Pro — Step-by-Step Build & APK Compilation Guide (For Non-Coders)

Because an installable Android `.apk` must be compiled using the Android SDK and Gradle, this project includes an automated **GitHub Actions Cloud Builder** (`.github/workflows/build-apk.yml`). You can compile and download your real installable `NovelPad_Pro-debug.apk` directly from your browser—even from your Android phone—without installing Android Studio or writing a single line of code.

---

## Method 1: Zero-Code Cloud APK Build via GitHub (Recommended — 5 Minutes)

1. **Create a free GitHub account** at https://github.com (if you do not already have one).
2. Tap **+** → **New repository**.
   - Name it `NovelPadPro`
   - Choose **Private** (recommended so your source stays private)
   - Click **Create repository**.
3. **Upload the unzipped project files:**
   - Extract `NovelPad_Pro_Source_Code.zip` on your phone (using File Commander / ZArchiver) or PC.
   - Inside the GitHub repository page, click **uploading an existing file** (or use GitHub Desktop / Git).
   - Upload all folders and files (`app/`, `.github/`, `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`, etc.) preserving the exact folder structure, then click **Commit changes**.
4. **Automatic Cloud Compilation:**
   - Tap the **Actions** tab at the top of your GitHub repository.
   - You will see **Build NovelPad Pro APK** running automatically (or click **Run workflow**).
   - Wait ~3–5 minutes while GitHub installs JDK 17 + Gradle 8.7, runs the automated unit tests (`TamilTextMetricsTest` and `ExportFormatValidationTest`), and compiles the APK.
5. **Download & Install Your APK:**
   - Click the completed green workflow run.
   - Scroll to **Artifacts** and download **`NovelPad_Pro-APK`**.
   - Unzip it to get **`NovelPad_Pro-debug.apk`**.
   - Tap the APK on your Android phone (Android 8.0+), allow "Install unknown apps" when prompted, and install **NovelPad Pro**!

---

## Method 2: Local Build Using Android Studio (Windows / macOS / Linux)

1. Download and install **Android Studio** (Ladybug or newer) from https://developer.android.com/studio.
2. Unzip `NovelPad_Pro_Source_Code.zip`.
3. Open Android Studio → **Open** → select the extracted `NovelPadPro` folder.
4. Wait for Gradle Sync to finish automatically (requires internet for first-time dependency download).
5. To test unit tests: click **Run** on `app/src/test/java/com/novelpad/pro/`.
6. To build the installable APK:
   - Menu bar → **Build** → **Build Bundle(s) / APK(s)** → **Build APK(s)**.
   - For a Play Store / signed release APK: **Build** → **Generate Signed Bundle / APK** → create your own private `.jks` keystore (keep the keystore file and password strictly private—never commit it to Git).
7. Locate the compiled APK at `app/build/outputs/apk/debug/app-debug.apk`.
