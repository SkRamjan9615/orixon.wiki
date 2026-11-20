# Building from Source

## Prerequisites
- **Flutter SDK** (3.x stable channel)
- **Android SDK & NDK** (for Android builds)
- **Xcode** on macOS (for iOS builds)
- **Git**

## Clone & Install Dependencies
```bash
git clone https://github.com/SkRamjan9615/orixon.git
cd orixon
flutter pub get
```

## Build Release APKs (Split-per-ABI — Recommended)
Building split-ABI APKs keeps the package lightweight (~34–37 MB) and ensures clean in-place upgrades:
```bash
flutter build apk --release --split-per-abi --target-platform android-arm,android-arm64 --tree-shake-icons
```

Output files:
- `build/app/outputs/flutter-apk/app-arm64-v8a-release.apk` (Modern 64-bit Android devices)
- `build/app/outputs/flutter-apk/app-armeabi-v7a-release.apk` (Older 32-bit Android devices)

## Package Information
- **Application ID / Bundle ID:** `org.orixon.app`
- **License:** Apache License 2.0
