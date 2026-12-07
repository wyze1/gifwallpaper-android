<img src="art/icon.png" width="96" align="right">

# GIF Wallpaper

A tiny Android app that plays any GIF, animated WebP, or MP4 video as a live wallpaper. Built for the Galaxy S25+ (works on Android 9+).

## Install
1. On your phone, open this repo's **Releases** page and download `GifWallpaper.apk` from the "latest" release.
2. Open the file. If asked, allow your browser/My Files to "Install unknown apps".

## Use
1. Open **GIF Wallpaper**, tap **Choose from Google Photos** (or **Choose from files**) and pick a GIF or video. Videos play muted and on loop.
2. Pick **Fill screen (crop)** or **Fit (no crop)**, then adjust the sliders: **Zoom** (10%–1000%), **Hue** (−180° to +180°), **Brightness** (0%–300%), **Saturation** (0% = black & white, up to 400%), **Contrast** (0%–300%), **Tint color** + **Tint strength**, **Color cycling** (rainbow every N seconds), an **Invert colors** switch, and **Speed** (0.1×–5×). Drag the preview to move (pan) the picture; **Center** resets it, plus the **Flip ↔ / Flip ↕** switches. Each slider has **− / +** buttons for fine steps (hold to repeat) and a reset button.
3. **Breathing** (optional): turn it on to make the picture slowly zoom in and out. Set **Depth** and **Length**, then choose **Focus on**: Center, one of 4 focal points, or **Cycle through points** (each breath moves to the next). To place a point, tap **Set 1–4**, then tap the spot on the preview.
4. **Swirl** (optional): twists the picture around a point. **Depth** = turns of twist (negative = other direction), **Size** = how far it reaches, **Motion** = twist back and forth every N seconds (0 = still), **Spin** = endless whirlpool spin in turns per minute (negative = other direction), **Swirl center** = picture center or one of the 4 focal points.
5. Tap **Set as wallpaper** → **Set wallpaper** → choose Home screen or Home and lock screens.

To change the GIF later, just open the app and choose a new one; the wallpaper updates right away.
The animation pauses whenever the wallpaper isn't visible, to save battery.

## Build yourself
`./gradlew assembleRelease` (needs the Android SDK). GitHub Actions builds it on every push.

Looking for the Windows 11 version? It lives in its own repo: github.com/wyze1/gifwallpaper-windows
