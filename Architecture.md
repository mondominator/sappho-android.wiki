# Architecture

Technical documentation for developers.

## Technology Stack

- **Framework**: Flutter 3.x
- **Language**: Dart
- **State Management**: Provider
- **Audio**: just_audio + audio_service
- **Storage**: flutter_secure_storage
- **HTTP**: http package

## Project Structure

```
lib/
├── main.dart              # App entry point
├── models/                # Data models
│   ├── audiobook.dart
│   ├── user.dart
│   └── ...
├── providers/             # State management
│   ├── auth_provider.dart
│   ├── player_provider.dart
│   └── ...
├── screens/               # UI screens
│   ├── home/
│   ├── library/
│   ├── player/
│   └── ...
├── services/              # Business logic
│   ├── api_service.dart
│   ├── auth_repository.dart
│   └── audio_handler.dart
└── theme/                 # Styling
    ├── app_theme.dart
    └── colors.dart
```

## State Management

The app uses Provider for state management:

| Provider | Purpose |
|----------|---------|
| `AuthProvider` | Authentication state |
| `PlayerProvider` | Audio playback state |
| `HomeProvider` | Home screen data |
| `LibraryProvider` | Library browsing |
| `DetailProvider` | Book details |
| `SearchProvider` | Search functionality |
| `ProfileProvider` | User profile |
| `DownloadProvider` | Offline downloads |

## Audio Architecture

```
┌─────────────────┐
│  PlayerProvider │  ← UI state
└────────┬────────┘
         │
┌────────▼────────┐
│ SapphoAudioHandler│  ← Background service
└────────┬────────┘
         │
┌────────▼────────┐
│   just_audio    │  ← Playback engine
└─────────────────┘
```

## API Communication

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  Provider   │ ──▶ │  ApiService  │ ──▶ │   Server    │
└─────────────┘     └──────────────┘     └─────────────┘
                           │
                    ┌──────▼──────┐
                    │AuthRepository│
                    └─────────────┘
                    (secure storage)
```

## Platform-Specific Code

### Android
- `android/` - Android platform files
- Custom launcher icons
- Android Auto support via `automotive_app_desc.xml`

### iOS
- `ios/` - iOS platform files
- Custom app icons
- CarPlay entitlements (basic support)

## Building

See [Building](Building) for build instructions.
