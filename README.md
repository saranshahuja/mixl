# Mixl

Mixl is a Flutter-based audiobook companion that lets users authenticate, browse uploaded titles from Firebase Storage, and listen via text-to-speech with adjustable playback controls. The app includes separate experiences for admins and listeners so that you can manage and consume content from the same codebase.

## Features
- **Firebase authentication with roles**: Email/password login backed by Firebase Auth and Firestore role checks to direct admins and standard users to the correct home screen.
- **Cloud-hosted library**: Lists audio/PDF items stored in Firebase Storage and opens them directly in the app.
- **Text-to-speech playback**: Converts PDF content to audio with controllable volume, pitch, and speech rate using `flutter_tts` and `audioplayers`.
- **Search and settings views**: Bottom navigation provides quick access to keyword search and user settings pages.
- **Cross-platform Flutter project**: Android and iOS configurations are included alongside shared Dart code.

## Project structure
- `lib/main.dart` – App entrypoint that initializes Firebase and sets the theme.
- `lib/Pages/` – UI screens including login, admin dashboard, user home, search, settings, and the audio player view.
- `lib/widgets/` – Reusable UI components.
- `lib/assets/` – Image assets bundled with the app (declared in `pubspec.yaml`).
- `android/`, `ios/` – Platform-specific build configurations.

## Prerequisites
- Flutter SDK (2.19.3 compatible with Dart < 3.0 as defined in `pubspec.yaml`).
- A configured Firebase project with Authentication, Firestore, and Storage enabled.
- Android Studio or Xcode for platform builds.

## Setup
1. Install dependencies:
   ```bash
   flutter pub get
   ```
2. Configure Firebase:
   - Add your `google-services.json` to `android/app/`.
   - Add your `GoogleService-Info.plist` to `ios/Runner/`.
   - Confirm Firebase products used: Auth, Firestore (for user roles), and Storage (for file hosting).
3. (Optional) Update assets in `lib/assets/` and keep the path declared in `pubspec.yaml`.

## Running the app
```bash
flutter run
```
Pick a connected device or simulator when prompted. The login screen will route you to either the admin dashboard or the user experience depending on the role stored in Firestore.

## Testing
The repository currently includes the default Flutter test harness. Run the suite with:
```bash
flutter test
```

## Troubleshooting tips
- If Firebase initialization fails, verify that the platform-specific config files are present and that the package IDs match your Firebase project settings.
- Network errors when listing files typically indicate missing Storage rules or incorrect bucket configuration.
- For text-to-speech playback, ensure the host device has TTS services available and permissions to access audio output.
