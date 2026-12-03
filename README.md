<p align="center"><img src="docs/icon.png" width="160" alt="PrismKey icon"></p>

# PrismKey (Android)

A floating **Glassmorphism** Android keyboard built with **Kotlin + Jetpack Compose**, featuring English & Myanmar Unicode layouts and daily productivity tools.

## How to Build APK via GitHub Actions
1. Unzip `PrismKey-Android.zip` and upload all files (including the `.github` folder) to your GitHub repository's `main` branch.
2. Open the **Actions** tab on GitHub — **Build PrismKey APK** runs automatically.
3. Download **PrismKey-APK** from the Artifacts section and install `app-debug.apk`.

## Design & Controls (v1.1)
- Keyboard UI follows the glass mockup: AI badge, Text Preview pill (EN⇄MM), suggestion chips + emoji, shortcut row, round glass keys, glowing shift, drag handle.
- Open the **PrismKey** app → live preview + controls: width, key height, key spacing, roundness, text size, one-handed Left/Center/Right, bottom margin, theme (Smoke/Light/Night), glass opacity, background blur, show/hide rows, haptic strength, click sound.
- Mic button uses the system speech recogniser (EN / my-MM).

## v1.3 changes
- Keyboard window is fully transparent (no grey frame); in Floating mode only the glass panel and drag handle take touches.
- Glass look re-tuned to the mockup (rim light, milky keys, darker function keys, pastel shift key, AI badge).
- New app icon layers (no dark box around the keyboard).
- Myanmar layout follows the Gboard-style 10/10/10/8 layout with a second (shift) page.
- Shift: tap = next letter only, double tap = caps lock, tap again = off.
- Window blur removed (it blurred the whole strip and created the frame).
