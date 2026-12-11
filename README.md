# Flutter Dart starter: Remote Exam Proctoring Identity Check

Verify test takers at the start of an online exam and during the session.

Use this template to explore remote exam proctoring identity check with the FaceOnLive SDK on Flutter (Dart).

## Why this starter

- Identity check before the exam starts
- Periodic liveness checks during the session
- Matching against the registered student photo
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter), written in Dart
- Includes starter Dart source files for the app

## Setup

1. Download the SDK files from [Face-Recognition-SDK-Flutter releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter).
4. Open the project in VS Code or Android Studio with the Flutter extension and run it on a test device.

Tip: Run `flutter doctor` before you start so missing toolchains show up early.

## Prerequisites

- Flutter SDK
- An Android or iOS test device
- The FaceOnLive Flutter plugin from its repository

## Use case notes

Proctoring checks run at the start of an exam and at random points during it. Store each result with a timestamp and let reviewers see the match outcome rather than the full video.

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Files

```
flutter-exam-proctoring-demo/
├── README.md
├── .gitignore
├── lib/main.dart
├── lib/verification_service.dart
└── pubspec.yaml
```

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Thanks for looking. The backend layer is intentionally small so you can swap in your own service code.
