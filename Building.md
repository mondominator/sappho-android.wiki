# Building from Source

## Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) 3.0 or later
- For Android: Android SDK (via Android Studio)
- For iOS: Xcode 14+ (macOS only)

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/mondominator/sapphoapp.git
cd sapphoapp
```

### Install Dependencies

```bash
flutter pub get
```

### Verify Setup

```bash
flutter doctor
```

## Building for Android

### Debug Build

```bash
flutter build apk --debug
```

Output: `build/app/outputs/flutter-apk/app-debug.apk`

### Release Build

```bash
flutter build apk --release
```

### Install on Device

```bash
# List connected devices
flutter devices

# Install debug build
adb install build/app/outputs/flutter-apk/app-debug.apk
```

## Building for iOS

> **Note**: iOS builds require macOS with Xcode installed.

### Debug Build (Simulator)

```bash
flutter build ios --debug --simulator
```

### Release Build

```bash
flutter build ios --release
```

### Install on Simulator

```bash
# List simulators
xcrun simctl list devices

# Install
xcrun simctl install <device-id> build/ios/iphonesimulator/Runner.app
```

## Running in Development

```bash
# Run on connected device (auto-selects)
flutter run

# Run on specific device
flutter run -d <device-id>

# Run with hot reload
flutter run --hot
```

## Code Quality

### Analyze Code

```bash
flutter analyze
```

### Format Code

```bash
dart format lib/
```

## Troubleshooting

### Clean Build

```bash
flutter clean
flutter pub get
flutter build apk --debug
```

### iOS Pod Issues

```bash
cd ios
pod deintegrate
pod install
cd ..
flutter build ios
```
