# Tarmim Mobile App

Tarmim is a Flutter-based mobile client for a trades marketplace connecting customers with local craftsmen — electricians, plumbers, carpenters, and more. Think of it as a Fiverr-style app focused on manual trades and on-site services.

This repository contains the Flutter mobile client (Android & iOS), assets, and platform configuration. The backend/API is expected to be provided separately.

## Key features

- User authentication (sign up / sign in)
- Post job requests with description, location and attachments
- Contractors browse requests and submit proposals/bids
- View job details, proposal history and basic notifications
- Persistent local storage for sessions and caches
- Cross-platform: Android and iOS (built with Flutter)

## Project status and tech

- Language: Dart (Flutter)
- Platforms: Android, iOS (web folder present but primary target is mobile)
- Branch: main

## Quick file map

- `lib/` — main Dart source, screens, controllers, services, models
- `assets/` — images, icons and other static assets
- `android/`, `ios/` — native platform projects and config
- `dotenv/` — environment configuration (API keys, endpoints)
- `test/` — widget/unit tests

## Prerequisites

Install the tools below before working with the project:

- Flutter SDK (stable) — https://flutter.dev/docs/get-started/install
- Android SDK & Android Studio (or command line tools) for Android builds
- Xcode (macOS) for iOS builds
- Optional: Firebase project if you use push notifications / analytics

## Setup (first-time)

1. Clone the repo and change into the project folder:

```bash
git clone <repo-url>
cd tarmim-mobile-app
```

2. Install Dart/Flutter packages:

```bash
flutter pub get
```

3. Environment variables

Create an `.env` file at the project root or use the `dotEnv/` folder depending on how environment variables are loaded in the code. Keep secrets out of version control.

Create `.env` (example values):

```env
API_BASE_URL=https://api.example.com
GOOGLE_MAPS_API_KEY=your_google_maps_key
FIREBASE_API_KEY=your_firebase_api_key
```

I recommend adding `.env.example` with the required keys (no secret values) so other developers know what to provide.

4. Android specific

- Confirm `android/app/google-services.json` matches your Firebase project if you intend to use Firebase.
- Configure an emulator or connect a device and ensure Android SDK is available.

5. iOS specific (macOS only)

- Open `ios/Runner.xcworkspace` in Xcode to manage signing and capabilities.
- Add `GoogleService-Info.plist` for Firebase if required.

## Common commands

Run the app on a connected device or emulator:

```bash
flutter devices            # list connected devices
flutter run               # run on default device
flutter run -d <deviceId> # run on a specific device
```

Install dependencies (same as pub get):

```bash
flutter pub get
```

Build release artifacts:

Android APK:
```bash
flutter build apk --release
```

Android App Bundle (recommended for Play Store):
```bash
flutter build appbundle --release
```

iOS (archive & distribute via Xcode, macOS required):
```bash
flutter build ios --release
# then open ios/Runner.xcworkspace in Xcode to archive and sign
```

Run tests and static analysis:

```bash
flutter test
flutter analyze
```

Troubleshooting tips:

- If packages fail: `flutter pub cache repair` then `flutter pub get`
- For iOS build issues: open `ios/Runner.xcworkspace`, clean build folder in Xcode, and check signing
- For Android SDK license errors: run `flutter doctor --android-licenses`

## Project structure (high level)

- `lib/main.dart` — app entry point
- `lib/controllers/` — state controllers and logic
- `lib/models/` — data models (user, demande, proposition, etc.)
- `lib/screens/` — UI screens and navigation
- `lib/services/` — API and business logic services
- `lib/utils/` — helpers, constants, UI utilities
- `assets/`, `icons/`, `images/` — static assets

## API & data contracts (overview)

- Authentication endpoints for sign-in / sign-up that return a session token
- Requests (demande): create, list, update, detail
- Proposals (proposition): create, list by demande, accept/reject
- The client expects JSON responses and standard HTTP status codes; implement retries and token refresh as needed.

## Edge cases and considerations

- Offline behavior: cache critical lists and show cached data when offline
- Large file uploads: validate file size client-side before upload
- Permissions: request runtime permissions (location, camera, storage) with clear UX
- Prevent duplicate submissions by disabling buttons while requests are in-flight

## Contributing

- Fork and create a branch per feature: `git checkout -b feat/your-feature`
- Run app and tests locally before opening a PR
- Keep secrets out of the repo; use `.env` or secret manager
- Add tests for new features when possible

## Suggested follow-ups (low-risk enhancements)

- Add `.env.example` to the repo listing required keys
- Add screenshots and a short demo GIF to this `README.md` to help onboarding
- Add GitHub Actions workflow to run `flutter analyze` and `flutter test` on PRs
- Add simple E2E or integration tests for critical flows

## License

Add a LICENSE file for your preferred open-source license (e.g., MIT). If you'd like, I can add an MIT license file.

## Contact

Add maintainer or team contact information here (email or project link).

---

Assumptions made while writing this README

- This repository is the Flutter mobile client for a trades/services marketplace (Tarmim).
- Backend/API endpoints and secret keys are not included in the repo and must be provided via environment variables or a secure config.
- The project uses a `.env`-style loader or a `dotEnv/` folder; adjust the README if your project uses a different configuration mechanism.

If you want, I can also:

- Add this README directly to the repository (done).
- Create `.env.example` with required keys.
- Add a minimal GitHub Actions CI workflow to run analyzer/tests on PRs.

Thank you — tell me which of the follow-ups you'd like me to add next and I will implement them.
