StyleTS - CSS3344 Lab 04
Source: Lab 4 StyleTS App.pdf (December 2026), final versions of exercises 4.2–4.13.
The added theme_prefs.dart, main/theme/wardrobe changes and adaptive screen colours implement the page 48 task. Default is dark; camera and full-screen photo viewer retain black backgrounds for media contrast.

INSTALL (Windows, existing D:\FlutterProjects\style_ts):
1. Stop running app. Copy the extracted lib and test folders into the existing project root; replace main.dart. Delete test/widget_test.dart (the default counter test).
2. In Android Studio terminal at the project root run:
   flutter pub add camera sqflite path crypto flutter_secure_storage
   flutter pub add --dev sqflite_common_ffi
3. In android/app/build.gradle.kts, set minSdk = 24 (or keep a higher value).
4. In android/app/src/main/AndroidManifest.xml, add <uses-permission android:name="android.permission.CAMERA"/> inside <manifest>, above <application> if absent. For secure storage on Android, consider setting android:allowBackup="false" on the existing application tag to avoid restoring encrypted preferences without their keys.
5. Run dart format lib test, flutter analyze, then flutter run -d <actual emulator ID> (or Android Studio Run). Stop and start after installing plugins.
6. Sign up, pick a style, take 5 real camera photos, delete one (4 remain), test logout/relogin and close/reopen, and test theme persistence. Use a demo email/password, not real credentials.
7. flutter test -j 1 -r expanded (expected 11 tests, not executed here).
8. Android Studio Database Inspector: select running debug com.example.style_ts, styles.db, new query:
SELECT u.email, o.title, o.category, length(o.image) AS bytes,
       hex(substr(o.image, 1, 4)) AS start
FROM outfits o JOIN users u ON u.id = o.user_id;
9. Capture actual screenshots, source snippets (database.dart, camera_screen.dart, theme_prefs.dart and main.dart) and actual test output. Upload full project (not this source overlay alone) to public GitHub. Exclude generated build, .dart_tool, .idea and database files. Submit one PDF with screenshots and GitHub URL.

This is a source-code overlay, not a standalone Flutter project. Keep your existing android directory and pubspec.yaml. Source was extracted and checked for balanced delimiters; Flutter/Android SDK is unavailable in this environment, so compilation, tests, and emulator behaviour must be verified locally.
