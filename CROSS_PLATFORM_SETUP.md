# Æ-Y DHIKR — Android + iOS project

This source now includes a Capacitor wrapper configuration so the existing app
can be packaged as an Android app and an iOS app from the same web codebase.

## What this provides

- Shared HTML/CSS/JavaScript application for Android and iOS.
- Capacitor configuration (`capacitor.config.ts`).
- Native platform dependencies and setup scripts.
- iOS home-screen metadata and safe-area layout support.
- Existing PWA install support remains available in supported browsers.

## Build requirements

### Android
- Node.js 20+ and npm
- Android Studio
- Android SDK and a supported JDK

### iOS
- A Mac running a supported macOS version
- Xcode and its iOS SDK
- Apple Developer account for device distribution / TestFlight / App Store
- Node.js 20+ and npm

An iOS app cannot be compiled or signed on Windows, Linux, or this hosted
workspace: Apple's Xcode toolchain is required. The project can be prepared
here, but final iOS build, signing, device testing, and App Store submission
must be done on a Mac.

## First-time setup

Run these commands from the project directory:

```bash
npm install
npm run ios:add
npm run android:add
npx cap sync
```

Open the native project:

```bash
npm run ios:open
npm run android:open
```

In Xcode, select an iPhone simulator or connected iPhone, set your Apple
Developer Team and a unique Bundle Identifier if needed, then build and test.
In Android Studio, select an emulator or connected Android device and run.

After changing web files, run:

```bash
npx cap sync
```

## Important feature limitations

The Capacitor wrapper is a cross-platform foundation, not a guarantee that
every browser feature behaves identically on both platforms. Native prayer
alarms, background Azan audio, notification permissions, file persistence,
and reliable scheduling still need platform-specific plugins and testing.

The current in-app prayer timers can be suspended by either operating system.
Do not advertise them as guaranteed background reminders until native
notification/alarm integration has been implemented and verified.

## iOS distribution

For personal testing, Xcode can install the app on a connected iPhone with
appropriate signing. TestFlight and App Store distribution require Apple's
developer distribution process and review. This ZIP is source code; it is not
a signed iOS IPA or a newly compiled Android APK.
