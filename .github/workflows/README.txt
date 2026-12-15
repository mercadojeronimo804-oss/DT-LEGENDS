DT LEGENDS - Android Studio project

Application ID: com.dtlegends.footballmanager
Target SDK: 36
Minimum SDK: 23
Version: 1.0.0 (versionCode 1)

HOW TO OPEN
1. Install Android Studio (current stable version) on a computer.
2. Open this folder as an existing project.
3. Allow Gradle sync and install Android SDK Platform 36 if requested.
4. Connect an Android phone with USB debugging enabled to run a test build.
5. For Google Play: Build > Generate Signed Bundle / APK > Android App Bundle.
   Create and securely store the upload key. Never share the keystore/password.

IMPORTANT
- This is an Android Studio project scaffold, not a compiled APK/AAB.
- The release build must be tested on real devices before publication.
- Google Play listing, Data safety form, content rating, privacy policy and
  any required closed testing must be completed by the Play Console account owner.
- The game loads its HTML locally. Google Fonts are imported by the HTML and
  therefore require internet; if unavailable, system fallback fonts are used.
- WebView JavaScript and DOM storage are enabled because the game needs them.
  No native JavaScript bridge is exposed.
