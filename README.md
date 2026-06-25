# Flight Ops — native app (Android + iOS)

Wraps the existing flight-planning pages as a native app using **Capacitor**, so the
HTML/JS, nav database and world coastlines ship **inside the app**. No website / Cloudflare
site Worker is needed. Only live weather (Open-Meteo GFS) still goes out to the network.

Bundled pages (in `www/`, shown by the in-app landing screen):
- `index.html` — landing
- `global.html` — Global ops (cross-section + Wind/Temp corridor)
- `brief.html` — Phenom Ops route brief
- `cruise_calc.html` — Phenom Performance calculator

App id `com.comms5b2.flightops`, name **Flight Ops**, version 1.0 (versionCode 1).

---

## What's offline vs online

- **Offline:** the entire app shell, nav DB, coastlines, cross-section maths, the Phenom
  calculator — all local, works with no signal.
- **Online (only thing that needs network):** the live GFS fetch for winds/temps/CAT and the
  Wind/Temp chart. It uses the same `wx-proxy` Worker (cached) with a direct Open-Meteo
  fallback. The app's web origin is allow-listed because the proxy returns `*` CORS.

To change web content later: edit files in `www/`, then `npx cap sync`, then rebuild.

---

## Prerequisites (your dev machine — cannot be done in this sandbox)

- Node.js 18+ and `npm`
- **Android:** Android Studio (Giraffe+) with Android SDK + a JDK 17
- **iOS:** a **Mac** with Xcode 15+, CocoaPods, and an Apple Developer account

First, from the project root, restore the Capacitor packages the native builds reference:

```bash
npm install
```

---

## Build the Android APK

### Option A — GitHub Actions (no local tooling) ✅ recommended if you don't have Android Studio

This repo includes `.github/workflows/android.yml`. GitHub's hosted runners already have the
JDK + Android SDK, so they build the APK for you in the cloud.

1. Create a new GitHub repo and push this project to it:
   ```bash
   git init && git add . && git commit -m "Flight Ops app"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
2. The build starts automatically on push. Watch it under the repo's **Actions** tab.
3. When it finishes (~3–5 min), open the run and download the **`flight-ops-debug-apk`**
   artifact — that zip contains `app-debug.apk`. Install it on the device (enable "install unknown
   apps") or push it via MDM.
4. To cut a versioned build with a downloadable **Release**, push a tag:
   ```bash
   git tag v1.0 && git push origin v1.0
   ```
   The APK is attached to the GitHub Release automatically.

You can also trigger a build manually from **Actions ▸ Build Android APK ▸ Run workflow**.

Note: this produces a **debug-signed** APK — fine for sideloading/MDM. For Google Play you need a
release-signed build (see "Signing" below); that means adding your keystore as repo secrets and
switching the workflow to `assembleRelease`. Happy to wire that up when you're ready.

### Option B — locally with Android Studio + SDK

```bash
npm install                 # once
npx cap sync android        # copies www/ + plugins into the android project
npx cap open android        # opens Android Studio…
```

In Android Studio: **Build ▸ Build Bundle(s) / APK(s) ▸ Build APK(s)** → produces a debug APK
under `android/app/build/outputs/apk/`.

Or fully from the command line:

```bash
cd android
./gradlew assembleDebug                      # debug APK (sideload/testing)
# release (signed) — see "Signing" below:
./gradlew assembleRelease
```

**Sideloading:** copy the APK to the device and install (enable "install unknown apps"), or push
it through your MDM. For Google Play internal distribution you need a signed **release** build.

### Signing a release APK
Create a keystore once and reference it in `android/app/build.gradle` (a `signingConfigs` block),
or set it up via Android Studio ▸ **Build ▸ Generate Signed Bundle / APK**. Keep the keystore
safe — Play requires the same key for every update.

---

## Build the iOS app  ⚠️ read this first

iOS cannot run an APK and cannot be built off a Mac. The Xcode project is already generated in
`ios/`, but turning it into something that runs on your **locked company iPads** is the real
hurdle:

```bash
# on a Mac:
npm install
cd ios/App && pod install && cd ../..
npx cap open ios            # opens Xcode
```

Then set a **Team** (Signing & Capabilities) and build.

**Getting it onto locked/MDM iPads** — pick the channel that matches your fleet:
- **Apple Business Manager + MDM (custom app)** — the normal EFB route for managed devices.
  Distribute privately without the public App Store. Requires an Apple Developer account and your
  app uploaded as a custom/unlisted app, then assigned via MDM.
- **TestFlight** — quick internal testing (up to 90-day builds), needs Apple Developer.
- **App Store / unlisted** — public or unlisted listing, needs review.
- Free-Apple-ID sideloading via Xcode expires in 7 days and an MDM-locked iPad will typically
  block it — not viable for a fleet.

There is no way to produce an installable, signed `.ipa` for locked iPads without an Apple
Developer account and (for managed devices) MDM/ABM. That's an Apple policy, not a project limit.

---

## Icons & splash (optional)
Default Capacitor icons are in place. To brand it, drop a 1024×1024 `icon.png` (and optional
`splash.png`) in a `resources/` folder and run `npx @capacitor/assets generate`.

---

## Note
This project was scaffolded but **not compiled** in the environment it was generated in (no Android
SDK / Xcode there). The `android/` and `ios/` projects are complete and ready to build on a machine
with the tooling above.
