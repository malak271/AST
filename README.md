# PalAST — Mobile App for Automated Antibiotic Susceptibility Testing

PalAST is a cross-platform mobile app (Android and iOS) that reads disk diffusion antibiotic susceptibility test (AST) plates from a phone photo. A lab user photographs an agar plate. The app returns the diameter of every inhibition zone in millimetres, plus a **Susceptible / Intermediate / Resistant** result for each antibiotic.

Manual reading of AST plates is slow and subjective. PalAST automates the measurement and interpretation, and the user can still check and correct every result.

> 📄 The system is described and evaluated in a peer-reviewed paper:
> **PalAST: A Cross-Platform Mobile Application for Automated Disk Diffusion Antimicrobial Susceptibility Testing**,
> *International Journal of Interactive Mobile Technologies (iJIM)*, 17(22), 85–99, 2023.
> [doi.org/10.3991/ijim.v17i22.41815](https://doi.org/10.3991/ijim.v17i22.41815)

This repository contains the **Flutter mobile application**, which I designed and built as its sole developer.

---

## Screenshots

<!-- Add 3–5 screenshots to a /screenshots folder and update the names below -->
| Capture | Results | Review & correct | Report |
|---|---|---|---|
| ![](screenshots/capture.png) | ![](screenshots/results.png) | ![](screenshots/verify.png) | ![](screenshots/report.png) |

---

## Features

- **Guided capture**: take a photo of the plate with in-app instructions, or pick one from the gallery, then crop it.
- **Automated analysis**: the image goes to the analysis server, which returns the detected antibiotic disks, their labels and the inhibition-zone circles.
- **Annotated results**: the app draws the predicted circle, the antibiotic label and the zone diameter (mm) on the plate image.
- **Human-in-the-loop review**: each zone is shown one by one, and the user can adjust the circle or fix the antibiotic label before results are final.
- **Interpretation**: zone diameters are mapped to S / I / R using breakpoint tables based on CLSI standards.
- **Test history**: past tests are kept for each user, with specimen and bacteria selection.
- **PDF reports**: export the final result table and annotated image as a PDF to share.
- **Accounts**: registration and login with session cookies.

## How it works

```
 ┌──────────────────────┐   image (REST)    ┌──────────────────────────────┐
 │  Flutter app (this)  │ ────────────────▶ │  Analysis server (Flask)     │
 │                      │                   │  • OpenCV plate cropping     │
 │  capture → review →  │ ◀──────────────── │  • pre-trained zone detector │
 │  interpret → report  │   results (JSON)  │  • OCR for disk labels       │
 └──────────────────────┘                   │  • pixel → mm scaling        │
                                            └──────────────────────────────┘
```

The server converts pixels to millimetres using the antibiotic disk itself as the scale reference, since disks have a standard 6 mm diameter. That way measurements work whatever the camera distance or zoom.

## Tech stack

| Area | Tools |
|---|---|
| Framework | Flutter (Dart), Android & iOS |
| State management | BLoC / Cubit, Provider |
| Networking | Dio (REST/JSON), cookie-based sessions |
| Local storage | Hive, SQLite (sqflite), Shared Preferences |
| Camera & images | camera, image_picker, image_cropper |
| Reports | Syncfusion Flutter PDF |
| Reference data | breakpoint, bacteria and specimen tables loaded from Excel assets |

## Project structure

```
lib/
├── screens/        # login, register, home, new test, capture, preview, result drawing
├── shared/
│   ├── ast_cubit/      # test flow: upload, results, corrections, interpretation, PDF
│   ├── login_cubit/
│   ├── register_cubit/
│   └── components/     # reusable widgets
├── models/         # AST, result, standard (breakpoint) and user-test models
├── network/
│   ├── remote/     # Dio client
│   └── local/      # local cache
└── styles/
assets/             # breakpoint, bacteria and specimen tables (.xlsx)
dataset/            # 14 real AST plate photos used to evaluate the system
```

## Evaluation (from the paper)

The system was tested on 14 real agar plates holding 138 antibiotic disks of 12 different antibiotics. That set is in [`dataset/`](dataset).

| Task | Precision | Recall | Other |
|---|---|---|---|
| Inhibition-zone detection | 0.858 | 0.795 | F1 0.825, mean IoU 0.706 |
| Antibiotic-label recognition | 0.733 | 0.810 | — |

Domain experts also assessed usability with a questionnaire. Most errors came from blurred photos or light reflection on the plate.

## Getting started

**Requirements:** Flutter SDK (Dart ≥ 2.17, < 3.0) and a running instance of the PalAST analysis server.

```bash
git clone https://github.com/malak271/AST.git
cd AST
flutter pub get
```

Set the server address in `lib/network/remote/dio_helper.dart`:

```dart
baseUrl: 'http://<your-server-ip>:5000/',
```

Then run:

```bash
flutter run
```

The analysis server is in a separate repository: [AST-Flask](https://github.com/GhadeerHayek/AST-Flask).

## Author

**Malak Ghabayen**, Flutter mobile application
[LinkedIn](https://www.linkedin.com/in/malak-ghabayen-941352356/) · malakghabayen396@gmail.com

Developed as a graduation project at the Faculty of Information Technology, Islamic University of Gaza (2023). The project won the Eng. Zuhair Hijjawi Award for Scientific Research.
