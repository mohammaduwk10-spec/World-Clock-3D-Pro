# World Clock 3D Pro — v1.8.0

Premium offline Android world clock with a layered metallic watch bezel, glass-like dial reflections, 12 metallic finishes, 9 case shapes (108 combinations), searchable city time zones, up to six saved world-city clocks, 12/24-hour display, optional seconds, and Arabic/Roman numerals.

## What's new in 1.8.0
- Independent **Metal** and **Case** controls.
- Manual finish/case changes automatically turn Auto mode off to preserve the chosen design.
- Improved metallic hand gradients, center cap, glass highlights, bezel reflections, and dial depth.
- Fixed city search hiding cities that share the same time zone (for example, Alexandria and Cairo).
- Improved design setting normalization and added app description metadata.
- Preserved offline operation, saved cities, and stored preferences.

## Build the APK from GitHub on Android
1. Upload all ZIP contents to the repository root, preserving folder structure and replacing previous files.
2. Open **Actions** and enable workflows if requested.
3. Run **Build Android APK** (or push to `main` / `master`).
4. Open the completed workflow run and download **World-Clock-3D-Pro-debug-apk**.
5. Extract the artifact ZIP and install `app-debug.apk`.

The app runs offline after installation. The dial uses layered CSS perspective and gradients for a 3D visual effect; it is not a polygonal 3D model. GitHub Actions creates a debug APK for testing, not a Play Store-signed release.
