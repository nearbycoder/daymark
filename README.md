# Daymark

Daymark is an offline habit tracker for iPhone and Android. Tap a habit to check it off. Select any of the last seven days to review or correct it. **Reset day** clears that date, and **Undo reset** restores it.

Both apps store checkmarks on the device and work without a network connection or account. They use the same four sample habits. To personalize them, change the labels and goals near the top of [Daymark.m](ios/Sources/Daymark.m) and [MainActivity.java](android/app/src/main/java/dev/websim/daymark/MainActivity.java). Each habit's history follows its position in the list.

## Run on an iPhone

Open [Daymark.xcodeproj](ios/Daymark.xcodeproj) in Xcode, choose the Daymark scheme, select an iPhone simulator and run. For a physical iPhone, select your development team in Signing & Capabilities and set a unique bundle ID. The deployment target is iOS 16.

## Run on Android

Open the android directory in Android Studio or use JDK 21 and the Android SDK with platform 35 installed. The minimum device version is Android 8.

```sh
cd android
./gradlew :app:assembleDebug
./gradlew :app:installDebug
```

## Verify native builds

Run **Native builds** manually from Actions to build an unsigned iOS device archive, launch the app on an iPhone simulator, and build the Android debug APK and unsigned release bundle. The unsigned iOS archive is useful for inspecting the app in Web Sim. An iPhone needs a signed, provisioned build.

The projects were created with Web Sim Studio. The mobile apps use UIKit and Android framework views directly. Both can be built independently of Web Sim.
