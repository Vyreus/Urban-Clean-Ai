# Urban Clean AI - setup

1. flutter create --org com.example --project-name urban_clean_ai urban_clean_ai
2. Copy this folder's lib/, test/, .github/ and pubspec.yaml over the new project (replace).
3. flutter pub get
4. Edit android/app/src/main/AndroidManifest.xml (see below), then set minSdk to 24 in android/app/build.gradle(.kts) if the build complains.
5. flutter analyze && flutter test
6. Connect an Android phone (USB debugging on) and run: flutter run

## AndroidManifest.xml
Inside <manifest> (above <application>):

    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.CAMERA"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_MEDIA_LOCATION"/>
    <queries>
      <intent>
        <action android:name="android.intent.action.VIEW"/>
        <data android:scheme="https"/>
      </intent>
    </queries>

## iOS (only if you demo on iPhone) - ios/Runner/Info.plist
NSCameraUsageDescription, NSPhotoLibraryUsageDescription,
NSLocationWhenInUseUsageDescription (each with a short reason string).

## Demo
- Admin PIN: 1234
- Print a label "KHI-0042" and stick it on a real bin (or a box standing in for one).
- Bin IDs must look like KHI-0000.
