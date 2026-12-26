# ZimLearn HBC — Junior School (Grades 3–7)

Offline-ready learning platform curated from the **Zimbabwe MoPSE Heritage-Based Curriculum (HBC 2024–2030)** Table 4 allocation (**37.0 hrs/week**) and the **2027 Zimbabwe School Calendar**. Zero Firebase required.

## Package Contents

- `web/` — Standalone offline Progressive Web App (`index.html`, `manifest.json`, `sw.js`, `icons/`).
- `flutter_app/` — Flutter wrapper (`pubspec.yaml`, `lib/main.dart`, `assets/web/`) ready to compile into Android `.apk`/`.aab` and iOS `.ipa`.
- `.github/workflows/build-apk.yml` — GitHub Actions workflow that automatically builds `app-release.apk` in the cloud.

## Pre-Seeded Offline Demo Accounts (1-Click Quick Fill)

| Role | Email | Password | Details |
| :--- | :--- | :--- | :--- |
| Teacher (Grade 5) | `teacher.g5@zimlearn.local` | `ZimTeach#2027!` | Tendai Ncube • Bulawayo • IsiNdebele • Class `KUM-G5A` |
| Teacher (Grade 7) | `teacher.g7@zimlearn.local` | `ZimExit#2027!` | Chipo Moyo • Harare • ChiShona • Class `HRE-G7B` |
| Student (Grade 5) | `student.g5@zimlearn.local` | `ZimPupil#2027!` | Nomalanga Dube • Bulawayo • IsiNdebele • Class `KUM-G5A` |
| Parent / Guardian | `parent.g5@zimlearn.local` | `ZimParent#2027!` | Rumbidzai Dube • Bulawayo • IsiNdebele • Class `KUM-G5A` |

*(Offline password reset accepts your Class Join Code or demo PIN `2027`.)*

## Option 1 — Run Immediately Offline
Open `web/index.html` in any modern browser. Passwords use per-user salted SHA-256 (with a pure-JS fallback so hashing works even on `file://`). Open two tabs (e.g., Teacher + Student) to see live cross-tab homework and grading sync.

## Option 2 — Install as a Mobile/Desktop App (PWA)
Host the `web/` folder on HTTPS (e.g., GitHub Pages or Netlify):
- **Android (Chrome):** Menu → **Install app / Add to Home screen**
- **iOS (Safari):** Share → **Add to Home Screen**
- **Desktop (Chrome/Edge):** Click the Install icon in the address bar

## Option 3 — Build Native Android APK Locally with Flutter
```bash
cd flutter_app
cp lib/main.dart /tmp/main.dart.bak
cp pubspec.yaml /tmp/pubspec.yaml.bak
cp analysis_options.yaml /tmp/analysis_options.yaml.bak
flutter create --org zw.edu.zimlearn --project-name zimlearn_hbc --platforms=android,ios .
cp /tmp/main.dart.bak lib/main.dart
cp /tmp/pubspec.yaml.bak pubspec.yaml
cp /tmp/analysis_options.yaml.bak analysis_options.yaml
flutter pub get
flutter build apk --release
```
Output APK: `flutter_app/build/app/outputs/flutter-apk/app-release.apk`.  
For iOS (macOS + Xcode required): `flutter build ipa`.

## Option 4 — Build Android APK Automatically in the Cloud (GitHub Actions)
Push this folder to a GitHub repository on branch `main`. Under **Actions → Build ZimLearn HBC Android APK**, download the **`zimlearn-hbc-release-apk`** artifact (`app-release.apk`).
