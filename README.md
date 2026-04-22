# Nutrology

Nutrology is a Flutter-based mobile app focused on food transparency, product scanning, and nutrition-aware choices.

## Project Status

This repository is currently based on the upstream `smooth-app` codebase and is being rebranded to Nutrology.

Because of that history:
- You may still see references to the old project in some files.
- Contributor counts include upstream contributors from the original codebase history.

## Quick Start

### Requirements
- [Flutter](https://docs.flutter.dev/get-started/install)
- [FVM](https://fvm.app/documentation/getting-started/installation) (recommended)

### Flutter Version

The project currently uses Flutter `3.38.5`.

```bash
fvm install 3.38.5
fvm use 3.38.5
fvm flutter --version
```

### Run the app

From `packages/smooth_app`:

```bash
flutter pub get
flutter run -t lib/entrypoints/android/main_google_play.dart
```

For iOS/macOS:

```bash
flutter run -t lib/entrypoints/ios/main_ios.dart
```

## Troubleshooting

If dependency resolution fails, clear pub cache and retry:

```bash
flutter pub cache clean
flutter pub get
```

## Contributing

Please open issues and pull requests in this repository.
Project-specific contribution guidelines will be added as Nutrology branding migration continues.
