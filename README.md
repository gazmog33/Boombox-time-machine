# Boombox Time Machine — iOS app

A native iOS wrapper around the Boombox Time Machine web app: all 98
vintage boomboxes, their original designs, and their 1:1 sound chains,
bundled inside the app so it works offline. MP3s load from the Files
app through the native document picker — the same proven path as the
Philips player.

- App name: **Boombox Time Machine**
- Bundle ID: `com.bot.boombox`
- Minimum iOS: 15.0 · iPhone + iPad · portrait + landscape
- Audio: playback session + background-audio mode, so the sound keeps
  going with the screen locked.

## What is inside

| Path | What it is |
|---|---|
| `BoomboxTimeMachine/` | Swift sources (`AppDelegate`, `SceneDelegate`, `ViewController`) + `Info.plist` + asset catalog + launch screen |
| `BoomboxTimeMachine/www/index.html` | The full Boombox Time Machine web app (exported from the live build), self-contained |
| `BoomboxTimeMachine/www/fonts/` | Archivo + IBM Plex Mono bundled locally — no network fonts, works offline |
| `BoomboxTimeMachine.xcodeproj/` | The Xcode project |
| `.github/workflows/build-ipa.yml` | GitHub Actions workflow that builds an **unsigned .ipa** on a free macOS runner |

The web app's manual-source links still point at the web (archive.org,
audiocircuit.dk, etc.) — those open in Safari when tapped and need
internet, like any link. The app itself, all 98 boomboxes and all
sound processing run fully offline.

## How the MP3 picker works

The web app uses a native in-page `<input type="file" accept="audio/*">`.
On iOS, WKWebView handles that input itself: tapping it opens the
system picker (Browse / Files app / Photos). The file you pick is
handed straight to the web app and played through the boombox's radio
chain. No custom bridge, no detached input — this is the exact path
already proven in the Philips player.

## Route 1 — Get the .ipa from the cloud (no Mac needed)

This is the route for sideloading. It needs one thing first: the
project pushed to a GitHub repo with Actions enabled.

1. Connect GitHub (Muse will push this project to a repo for you).
2. The workflow in `.github/workflows/build-ipa.yml` runs on GitHub's
   free macOS runner and builds an **unsigned** `.ipa` — no Apple
   Developer account, no certificates, no Apple ID needed for the build.
3. Download the `BoomboxTimeMachine-unsigned-ipa` artifact from the
   Actions run.
4. Sideload it on your iPhone with **AltStore** (free, altstore.io) or
   **Sideloadly** (free, sideloadly.io):
   - Install AltStore/Sideloadly on your computer, plug in your iPhone.
   - Open the unsigned `.ipa` in it and sign in with **your own Apple
     ID** when it asks — that is how a free personal signing works.
     Your Apple ID password goes only to Apple / the sideload tool on
     your own computer, never to anyone else.
   - Free Apple IDs: the app stays installed for 7 days, then you
     re-sign it (AltStore does this automatically over Wi-Fi).
   - The app is unsigned until you sign it this way — that is normal
     for sideloading and exactly why no paid developer account is needed.

## Route 2 — Build it yourself on a Mac

What you need: a Mac with Xcode (free from the App Store) and your
Apple ID.

1. Open `BoomboxTimeMachine.xcodeproj` in Xcode.
2. Plug in your iPhone (or pick a simulator).
3. Xcode → Settings → Accounts → add your Apple ID.
4. Select the `BoomboxTimeMachine` target → Signing & Capabilities →
   check "Automatically manage signing" → pick your Personal Team.
5. Press Run (▶). Xcode installs it on your phone.

## Route 3 — TestFlight / App Store (later, optional)

That needs a paid Apple Developer account ($99/year) in your name.
Nothing in this project creates one, and no signing identity is baked
in — when you are ready, open the project in Xcode, set your team,
and use Product → Archive → Distribute App.

## Known limits

- A real `.ipa` **cannot** be built on Linux — Xcode/macOS is required,
  which is why the build runs on GitHub's macOS runner (Route 1).
- This project was validated on Linux as far as possible without Xcode
  (see below); the first real compile happens on the macOS runner or
  your Mac.
- Free personal signing lasts 7 days per install (Apple's rule, not
  this app's). AltStore re-signs automatically.
- The app wraps the web build faithfully — no sound or design changes
  were made for iOS.

## Validation done on Linux (no Xcode available here)

- `project.pbxproj`: brace-balanced, every referenced UUID defined,
  every referenced file exists on disk, Sources/Resources/Frameworks
  phases complete.
- `Info.plist`: valid plist, bundle ID `com.bot.boombox`, background
  audio mode set, scene manifest present.
- `AppIcon.appiconset/Contents.json`: valid JSON, all 13 icon PNGs
  present at the declared sizes.
- `LaunchScreen.storyboard`: well-formed XML.
- Swift sources: reviewed line by line (no `swiftc` on Linux, so no
  compile check was possible here — the GitHub Actions run is the
  first real compile).
- `www/index.html`: the full exported web app, Google Fonts replaced
  with the three bundled local woff2 files, no external assets
  required at runtime.
