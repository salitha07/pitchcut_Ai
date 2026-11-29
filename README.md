# PitchCut AI

**An intelligent presentation video editor and speaking coach for students and job seekers.**

PitchCut AI is a mobile app (Flutter) that helps you record, edit and improve short presentation videos. Besides the usual editing tools, it analyses your video and tells you how to present better: where you paused too long, whether your face is well framed, how steady the camera was, and how you scored overall.

> Status: in active development as a university group project (7 members). Android first, iOS later.

---

## Table of contents

1. [Features](#features)
2. [Tech stack](#tech-stack)
3. [Project structure](#project-structure)
4. [Getting started](#getting-started)
5. [Common commands](#common-commands)
6. [Design system](#design-system)
7. [Architecture notes](#architecture-notes)
8. [Team and workflow](#team-and-workflow)
9. [Git rules](#git-rules)
10. [Roadmap](#roadmap)
11. [Troubleshooting](#troubleshooting)
12. [Documentation](#documentation)

---

## Features

### Record and import
- Record with the in-app camera (front/back, countdown timer, face framing guide)
- Import an existing video from the gallery
- Motion-sensor logging (accelerometer and gyroscope) while recording, used later for the stability score

### Edit
- Trim, split, merge, crop and rotate clips
- Timeline with thumbnails and a preview player (play, pause, seek)
- Undo and redo
- Export with a progress bar and cancel option

### Analyse (the "coach")
- **Pause detection:** finds long silences and suggests one-tap cuts
- **Face positioning:** checks the face is centred and large enough (ML Kit)
- **Camera stability:** turns sensor data into a shakiness score
- **Speaking pace:** words per minute from captions
- **Performance score (0-100)** with up to three plain-English tips

### Captions
- Add, edit, delete and re-time captions
- Burn captions into the exported video

### Projects and history
- Save projects, clips, captions and reports
- Score-over-time chart to see your progress
- Email sign-in with Firebase Authentication

### Ideas under consideration
- Google, Facebook and Apple sign-in
- Background removal and replacement with good real-looking backgrounds (not AI-generated)
- Live coaching while recording, filler-word counter, smart auto-edit
- Modern app icon and branding

### Progress checklist

- [x] Repository, CI, branch protection, project board
- [x] Firebase connected (Android)
- [x] App shell: theme, routing, bottom navigation
- [x] Shared widget library and widget gallery
- [x] Data layer: auth, project, caption, report and storage repositories
- [x] Redesigned Home screen
- [ ] Recording and import (Studio-style Capture screen)
- [ ] Android editing engine (Media3)
- [ ] Editor UI, preview and export
- [ ] AI analysis and score
- [ ] Captions and history
- [ ] Social sign-in
- [ ] iOS support

*(Tick boxes as parts are merged into `develop`.)*

---

## Tech stack

| Area | Technology |
|---|---|
| App framework | Flutter (Dart) |
| State management | Riverpod |
| Navigation | go_router |
| Backend | Firebase Authentication, Cloud Firestore |
| Video editing (Android) | Android Media3 Transformer through a Kotlin MethodChannel |
| AI / vision | Google ML Kit (face detection) |
| Camera and media | `camera`, `image_picker`, `video_player` |
| Sensors | `sensors_plus` |
| Captions | `speech_to_text` (live) with manual editing |
| Testing | `flutter_test`, `fake_cloud_firestore`, `firebase_auth_mocks` |
| CI | GitHub Actions (`flutter analyze` and `flutter test`) |

**Platform:** Android first. Media3 is Android-only, so iOS will get its own editing engine (AVFoundation) later behind the same interface.

---

## Project structure

```
pitchcut_Ai/
├── android/                     Android project (Kotlin Media3 engine lives here)
├── ios/                         iOS project (not supported yet)
├── lib/
│   ├── core/                    App widget, router, theme
│   │   ├── router/
│   │   ├── theme/
│   │   └── app.dart
│   ├── data/                    Repositories (auth, project, caption, report, storage)
│   ├── models/                  Project, Clip, Caption, PerformanceReport...
│   ├── providers/               Riverpod providers
│   ├── shared/widgets/          Reusable UI (buttons, cards, loading, error, empty...)
│   ├── features/
│   │   ├── auth/                Login and sign-up
│   │   ├── home/                Home screen
│   │   ├── capture/             Record and import
│   │   ├── editor/              Timeline, tools, preview, export
│   │   ├── analysis/            Pause, face, stability, score
│   │   ├── captions/            Caption editor
│   │   ├── history/             Past projects and score chart
│   │   └── profile/             Account
│   ├── firebase_options.dart
│   └── main.dart
├── test/                        Unit and widget tests
├── integration_test/
├── docs/                        Contracts and handoff notes
└── .github/                     CI workflow, PR template
```

Each feature folder has one owner, so merge conflicts stay rare. See [Team and workflow](#team-and-workflow).

---

## Getting started

### Prerequisites

- **Flutter 3.47.0 (stable)** (run `flutter --version` to check)
- **Android Studio** with an Android SDK and at least one emulator, or a physical Android phone
- **Git**
- At least **15 GB free** on the drive where Flutter and Android Studio are installed (builds need it)

Run `flutter doctor` and fix anything marked red. To accept Android licences:

```bash
flutter doctor --android-licenses
```

### Install and run

```bash
git clone https://github.com/salitha07/pitchcut_Ai.git
cd pitchcut_Ai
git checkout develop
flutter pub get
flutter run
```

Start an **Android emulator** (or plug in a phone) before `flutter run`, and choose it when asked. Do not pick Chrome or Edge: the project is Android-only.

**Success looks like:** the app opens on Home with the bottom tabs Home, Record, History and Profile.

### Firebase

The Firebase configuration files (`lib/firebase_options.dart` and `android/app/google-services.json`) are already in the repository, so you do **not** need to run `flutterfire configure`.

To see the data, ask the team lead to add your Google account as an **Editor** in the Firebase console.

> Never commit service-account JSON files or anything containing a private key.

---

## Common commands

```bash
flutter pub get      # install packages
flutter analyze      # static analysis, must show "No issues found"
flutter test         # run all tests, must pass
flutter run          # run on the emulator or phone
flutter clean        # reset build files when something behaves oddly
```

Press `r` in the terminal for hot reload and `R` for a full hot restart (needed after theme or router changes).

---

## Design system

The app uses a dark "Studio" look with a single shared theme, defined in `lib/core/theme/app_theme.dart`.

| Role | Colour |
|---|---|
| Background | `#11111D` |
| Surface | `#191929` |
| Card | `#202033` |
| Accent | `#8B7CFF` |
| Recording red | `#FF5B68` |
| Success | `#43D9A3` |

**Rules for contributors**
- Use `Theme.of(context).colorScheme` instead of hard-coded colours so every screen follows the theme.
- Use the shared widgets from `lib/shared/widgets/widgets.dart` (`AppButton`, `AppCard`, `ProjectTile`, `SectionHeader`, `LoadingView`, `ErrorView`, `EmptyState`, `ConfirmDialog`).
- Reserve red for recording and errors.

---

## Architecture notes

1. **Contracts first.** Data models, repository interfaces, the editing-engine API and routes are defined in [`docs/contracts.md`](docs/contracts.md). Code against that file, and change it through a PR if something must change.
2. **Platform code stays behind interfaces.** Screens never call Media3 directly. They use the `EditorEngine` interface, so the iOS engine can be added later without touching the UI.
3. **Units:** all times are in milliseconds and all file paths are absolute.
4. **Videos stay on the device** by default. Firestore stores project details, captions and reports.
5. **State:** Riverpod providers expose repositories and streams. Create a stream once in a provider, not inside `build`.

---

## Team and workflow

We build as a **relay**: each member finishes their whole part, writes a handoff note in `docs/handoff/`, and then the next member starts.

| Order | Member | Responsibility | Folders |
|---|---|---|---|
| 1 | M1, Team Lead | Setup, CI, shell, theme, shared widgets, contracts, releases | `core/`, `shared/`, `.github/`, `docs/` |
| 2 | M2 | Models, auth, repositories, profile | `models/`, `data/`, `features/auth/`, `features/profile/` |
| 3 | M3 | Recording, import, sensor logging | `features/capture/` |
| 4 | M4 | Android editing engine (Media3) | `android/.../media3/`, `features/editor/engine/` |
| 5 | M5 | Editor UI, preview, export | `features/editor/`, `features/export/` |
| 6 | M6 | AI analysis and performance score | `features/analysis/` |
| 7 | M7 | Captions, history, usability testing, demo | `features/captions/`, `features/history/` |

Progress is tracked on the **PitchCut AI Relay** GitHub Project board. Every task is an Issue with an owner.

---

## Git rules

- **Branches:** `main` (releases only), `develop` (team branch), and `feature/m<number>-<task>` for your work, for example `feature/m3-camera-preview`.
- Never push directly to `main` or `develop`. Open a **Pull Request** into `develop`.
- Every PR needs **1 reviewer** and a **green CI check**.
- **Commit style:** `feat:`, `fix:`, `docs:`, `style:`, `test:`, `chore:`.
- Pull from `develop` every morning and keep PRs small (under about 300 lines when possible).
- Start your part only after the previous member's handoff note is merged.
- Link your issue in the PR (`Closes #12`) so the board updates automatically.

### PR checklist

- [ ] CI is green
- [ ] Only touched your own folders (or told the owner)
- [ ] No secrets or private keys committed
- [ ] Added or updated tests
- [ ] Added screenshots for UI changes

---

## Roadmap

1. **Foundation** (done): repo, CI, Firebase, shell, widgets, contracts
2. **Data and auth:** repositories, email sign-in, profile
3. **Capture:** recording, import, sensor logging, Studio UI
4. **Editing engine:** Media3 trim, cut, merge, crop, rotate, export
5. **Editor:** timeline, tools, preview, export screen
6. **Analysis:** pause detection, face position, stability, score
7. **Captions and history:** caption editor, burn-in, score chart
8. **Polish:** usability testing, performance on low-end phones, release APK
9. **Later:** social sign-in, background replacement, live coaching, iOS

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `flutterfire` not recognised on Windows | Add `%LOCALAPPDATA%\Pub\Cache\bin` to PATH (only needed if you re-run Firebase setup) |
| Gradle fails in `firebase_core` with "different roots" | Project and Flutter are on different drives. `android/gradle.properties` already contains `kotlin.incremental=false` |
| "There is not enough space on the disk" | Free space on **C:**: clear `%TEMP%`, delete unused emulators, clean the Gradle cache, or move `PUB_CACHE` and `GRADLE_USER_HOME` to another drive |
| "The Dart compiler exited unexpectedly" | Usually low disk space. Run `flutter clean`, then `flutter pub get` |
| `flutter test` passes in CI but fails locally | Run `flutter clean` and check free disk space |
| Screen still shows old UI after a code change | Do a hot **restart** (`R`), not just a hot reload |
| Red import errors after pulling | Run `flutter pub get`, then **Dart: Restart Analysis Server** in VS Code |
| App opens in Chrome | Pick the Android emulator, because the project is Android-only |

---

## Documentation

- [`docs/contracts.md`](docs/contracts.md): data models, repositories, editing-engine API, routes and folder owners
- [`docs/handoff/`](docs/handoff/): one handoff note per relay step
- [`CONTRIBUTING.md`](CONTRIBUTING.md): short contribution guide (if present)

---

## Contributing

1. Pick your issue on the project board and move it to **In Progress**.
2. Create a branch from `develop`.
3. Build in small steps, running `flutter analyze` and `flutter test` often.
4. Open a PR into `develop`, request a review, and move the issue to **Review**.

## License

This project is a university coursework project. Add a licence here if the team decides to publish it.

## Acknowledgements

Built with Flutter, Firebase, Android Media3 and Google ML Kit.
