# Installation Guide

## Android (Smartphones & Tablets)

1. Download the latest release APK from [GitHub Releases](https://github.com/SkRamjan9615/orixon/releases/latest/download/Orixon.apk).
2. Open the downloaded `Orixon.apk` file from your file manager or browser downloads.
3. If prompted, allow **Install unknown apps** for your browser or file manager.
4. Tap **Install** and launch **ORIXON**.

### Verifying APK Integrity (Optional)
Compare your downloaded APK checksum against `SHA256SUMS.txt` on the [Releases page](https://github.com/SkRamjan9615/orixon/releases):
```bash
sha256sum Orixon.apk
```

## Android TV & Fire TV

1. Enable **Apps from Unknown Sources** (or **Install unknown apps**) in your TV Settings.
2. Transfer `Orixon.apk` using a USB drive, local network share, or a TV downloader app pointing to:
   `https://github.com/SkRamjan9615/orixon/releases/latest/download/Orixon.apk`
3. Install the APK and open **ORIXON**.
4. Go to **Settings → Android TV Interface** and toggle it **ON** for full D-pad remote control and landscape lock.

## iPhone & iPad (iOS)

ORIXON includes native iOS configuration (`org.orixon.app`). Because iOS requires Apple code signing, build from source on macOS with Xcode:
```bash
git clone https://github.com/SkRamjan9615/orixon.git
cd orixon
flutter pub get
flutter build ios --release
```
