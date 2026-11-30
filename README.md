# MMS — Meal Management System (Flutter)

Flutter Android project implementing the first version of the requested offline meal-management app.

## Included
- Seven sections: Dashboard, Members, Deposit, Bazar, Meals, Extras (Bibid), Monthly Record.
- SQLite local database (`mms_database.db`) for persistent, month-separated records.
- Month selector; date fields default to today and allow past dates in the selected month.
- Decimal meal quantities; automatic meal rate and individual balances.
- Delete entries and members; confirmation before deleting/resetting.
- Monthly PDF report with dashboard, meal, bazar, extras and member balance tables.

## Build APK
1. Install Flutter stable and Android Studio (Android SDK + command-line tools).
2. From this folder run `flutter pub get`.
3. Run `flutter create . --platforms=android` to generate the Android platform folder.
4. In `android/app/src/main/AndroidManifest.xml`, set the application label to `MMS`.
5. Run `flutter build apk --release`.
6. APK output: `build/app/outputs/flutter-apk/app-release.apk`.

## Important data note
Records are stored in the app's private SQLite database. They survive normal app closes and device restarts, but uninstalling/clearing app data or losing the phone can erase them. Export/restore backup is planned for a later version and is not yet implemented in this v1 source.
