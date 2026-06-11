# Building the native iOS & Android apps

The `native/` folder contains a ready-made [Capacitor](https://capacitorjs.com) project that wraps the app (`native/www/`) as a true native app for both platforms. The app ID is `com.irasiii.worldcup26`, name **World Cup 26**, with icons already set.

## Prerequisites (one time)
1. Install [Node.js](https://nodejs.org) (LTS)
2. In the `native/` folder run: `npm install`

## Android (Windows, Mac, or Linux)
1. Install [Android Studio](https://developer.android.com/studio)
2. ```
   cd native
   npx cap open android
   ```
3. In Android Studio: wait for Gradle sync → **Run ▶** to install on your phone/emulator,
   or **Build → Generate Signed App Bundle/APK** to make an installable APK / Play Store bundle.

## iOS (requires a Mac)
1. Install Xcode from the App Store and CocoaPods (`sudo gem install cocoapods`)
2. ```
   cd native
   npx cap open ios
   ```
3. In Xcode: select your team under *Signing & Capabilities* → **Run ▶** on your iPhone.
   App Store distribution requires an Apple Developer account ($99/yr).

## Updating the app inside the native shells
Whenever `index.html` changes, refresh the native copy:
```
cd native
cp ../index.html ../manifest.json ../sw.js www/   # and ../icons/* → www/icons/
npx cap sync
```
Then rebuild in Android Studio / Xcode.

## No-build alternative (works today)
The same app is a full PWA. On a phone, open
**https://irasiii.github.io/WorldCup/** then:
- **Android (Chrome):** menu ⋮ → *Add to Home screen* / *Install app*
- **iPhone (Safari):** Share □↑ → *Add to Home Screen*

It installs with the trophy icon, runs full-screen, works offline, and updates itself.
