# GIF Wallpaper (Android): project handoff

Paste this into a new chat to pick up where we left off.

## What this is
An **Android** live wallpaper for a Galaxy S25+ in the GitHub repo **wyze1/gifwallpaper-android**, branch **`ccr-f912ad8e-ynokh4`** (`app/`, Kotlin, version 2.5 / versionCode 16). It plays GIFs, animated WebP and videos (MP4 etc.).

The Windows 11 tray app was split out into its own repo, **wyze1/gifwallpaper-windows**.

## How builds and installs work
- Nothing is built locally (the session container can't download the Android SDK).
- Every push runs GitHub Actions (`.github/workflows/build.yml`). It builds `GifWallpaper.apk` and publishes it to the **"latest" release** at github.com/wyze1/gifwallpaper-android/releases.
- **Phone update:** download the APK and open it. It installs over the old version (fixed signing key in `app/debug.keystore`).

## Features
- Pick a file: Google Photos button and file picker.
- Fill (crop) / Fit (no crop).
- Zoom 10–1000% (log scale), Speed 0.1–5× (log scale).
- Pan: drag the preview plus a **Center** button.
- Flip horizontal and vertical.
- Colors, combined into one affine color matrix (`ColorFx.kt`): hue (±180°), brightness 0–300%, saturation 0–400%, contrast 0–300%, tint color + strength, invert, and color cycling (seconds per rainbow cycle).
- **Breathing:** slow zoom in/out. Depth 1–50%, length 1–30 s. Focus mode is Center, Point 1–4, or Cycle through points. The 4 focal points are stored as image fractions: tap **Set N**, then tap the preview.
- **Swirl / twirl warp:** depth −3…+3 turns, size, motion (back-and-forth period), endless **spin** (turns/min, ±60; the inside spins as one piece and fades into the still picture at the edge), center = picture center or a focal point. GL shader for videos, `drawBitmapMesh` for GIFs, AGSL preview on Android 13+.
- **UI:** scrollable settings screen; every slider has **− / +** buttons (hold to repeat) and Reset.

## Key files (`app/src/main/java/com/gifwall/`)
- `GifWallpaperService` (engine; GIF via AnimatedImageDrawable or Movie for custom speed)
- `VideoRenderer` (OpenGL video, swirl/color shader)
- `MainActivity` (settings UI, `addSlider` helper)
- `Prefs` (keys; `LIVE_KEYS` apply without reload)
- `ColorFx`, `Hue`, `Breath`, `Swirl`, `FocalOverlay`, `Fmt`
- `art/make_icons.py` generates the app icons.

## Status / caveats
- The build passes, but **no feature has been tested on a real device yet**, especially Android video rendering and rotation, and the breathing and swirl look.
- Color cycling isn't animated in the in-app preview, and video previews don't show colors or swirl (the wallpaper itself does).

## Ideas not done yet
- Playlist / rotate wallpapers
- Separate home and lock screen wallpapers
- Double-tap to pause
- Frame-rate cap / battery saver options
- Auto-update button
- Presets
